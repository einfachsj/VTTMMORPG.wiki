# AI Story-Director Hook

**Primary Module:** `server/ai/story-director-hook.js`  
**Configuration:** `config/game.config.json` (`features.aiStoryHookEnabled`, `aiStoryDirector`)  
**Verification Suite:** `tests/server-mmo-integration.test.js`

VTTMMORPG is built to run **100% offline with zero AI API keys or external cloud dependencies** out of the box — while providing a clean, timeout-guarded, modular **`StoryDirectorHook`** extension point so server hosts and campaign creators can plug in local LLMs (Ollama, `llama.cpp`), OpenAI-compatible APIs, or scripted narrative engines without modifying core server routes.

---

## 1. Zero-Overhead Pass-Through Architecture

When players type into the centered bottom speech input bar (lobby / in-world speech bubble), the message flows through `storyDirectorHook.onPlayerSpeech(...)`:

```mermaid
flowchart LR
    Input["Player Speech Bubble Input<br/>(WS CHAT_SEND / Speech Bar)"]
    Hook["StoryDirectorHook.onPlayerSpeech()"]
    Pass["Pass-Through Mode (Default)<br/>Zero latency · Zero API calls<br/>{ handled: false, speechBubble: text, aiReply: null, storyPatch: null }"]
    Provider["Registered Async Provider<br/>AbortController timeoutMs (default 8000 ms)<br/>Local LLM / Cloud API / Quest Script"]
    Emit["Broadcast to Scene<br/>SPEECH_BUBBLE (Player & NPC)<br/>+ STORY_EVENT (Optional StoryPatch)"]

    Input --> Hook
    Hook -->|"enabled: false OR no provider"| Pass --> Emit
    Hook -->|"enabled: true AND provider registered"| Provider
    Provider -->|"Success"| Emit
    Provider -->|"Timeout / Error (Fault-Tolerant Fallback)"| Pass
```

### Design Guarantees

1. **Zero Overhead When Idle:** With `enabled: false` (default) or no provider registered, `onPlayerSpeech` records the entry into the bounded ring buffer (`maxContextMessages`, default `20`) and immediately returns `{ handled: false, speechBubble: text, aiReply: null, storyPatch: null }`.
2. **Fault-Tolerant Timeout Guard:** Every active provider invocation runs under an `AbortController` raced against `timeoutMs` (default `8000 ms`, minimum `250 ms`). If a backend times out or throws an error, the hook logs a warning, increments `stats.errors` / `stats.timeouts`, and falls back cleanly to pass-through so live multiplayer chat and the 20 Hz simulation loop **never stall**.
3. **Structured Output Normalization:** Both `aiReply` and `storyPatch` pass through strict normalizers (`normalizeAiReply`, `normalizeStoryPatch`) and independent runtime policy flags (`allowNpcSpeech`, `allowStoryPatches`).
4. **Live Telemetry (`getStatus()`):** Exposes `{ enabled, hasProvider, active, provider, timeoutMs, allowStoryPatches, allowNpcSpeech, historySize, stats: { invocations, passThroughs, handled, errors, timeouts } }` for health checks and `/admin` monitoring.

---

## 2. Lobby & In-World Speech Bubbles

VTTMMORPG favors a clean, distraction-free tabletop viewport over crowded chat walls:
- Typing in the bottom-center speech bar broadcasts `MSG.SPEECH_BUBBLE`, floating a crisp, auto-dismissing speech bubble directly above the speaker's token on the battlemap canvas (`client/js/canvas-engine.js`).
- When an active `StoryDirectorHook` provider returns an `aiReply`, the server broadcasts an NPC or Narrator `SPEECH_BUBBLE` anchored to `aiReply.positionFt` (for example, directly above Bram the Innkeeper behind the bar) and optionally emits `MSG.STORY_EVENT` when a `storyPatch` unlocks scene flags, journal entries, or encounters.

---

## 3. Data Contracts (`StoryDirectorHook`)

### Input Context Passed to Providers

```js
{
  playerId: 'client-abc123',
  playerName: 'Aric',
  character: { name: 'Aric Ironshield', ancestryId: 'dwarf', classId: 'fighter', level: 1, ... },
  text: 'Innkeeper, any rumors about the eastern glade?',
  sceneId: 'tavern_unterwegs',
  positionFt: { x: 26.8, y: 30.8 },
  nearbyNpcs: [ { id: 'npc-wirt', name: 'Bram the Innkeeper', ... } ],
  worldContext: { worldTime: { hour: 21.5, phase: 'night' } },
  timestamp: 1766000000000,
  recentHistory: [ /* Last N messages in this scene from ring buffer */ ]
}
```

### Provider Return Shape

| Field | Type | Description |
| --- | --- | --- |
| `handled` | `boolean` | `true` if the provider actively processed the speech |
| `speechBubble` | `string` | Text displayed in the player's own floating speech bubble |
| `aiReply` | `object \| null` | `{ speakerId, speakerName, text, mood?, positionFt? }` for an NPC/Narrator bubble |
| `storyPatch` | `object \| null` | `{ spawnNpcs?, updateNpcs?, sceneFlags?, triggerEvents?, journalEntries?, combatTrigger? }` |

---

## 4. Concrete Provider Integration Examples

### Example A: Rule-Based Tavern Quest & Rumor Director (Zero External Dependencies)

```js
import { StoryDirectorHook } from './server/ai/story-director-hook.js';

export const storyDirector = new StoryDirectorHook({
  enabled: true,
  timeoutMs: 4000,
  maxContextMessages: 20,
});

storyDirector.registerProvider(async (ctx) => {
  const lower = ctx.text.toLowerCase();
  if (!lower.includes('rumor') && !lower.includes('glade')) {
    return { handled: false, speechBubble: ctx.text, aiReply: null, storyPatch: null };
  }

  return {
    handled: true,
    speechBubble: ctx.text,
    aiReply: {
      speakerId: 'npc-wirt',
      speakerName: 'Bram the Innkeeper',
      text: 'Travelers spotted an orc raider creeping around the runestones east of here after sunset.',
      mood: 'cautious',
      positionFt: { x: 26.0, y: 20.5 },
    },
    storyPatch: {
      sceneFlags: { east_glade_rumor_heard: true },
      journalEntries: [
        {
          title: 'Trouble in the East Woodland Glade',
          content: 'Bram warned that an orc raider has been prowling around the carved runestones east of the tavern.',
        },
      ],
    },
  };
}, { name: 'local-tavern-quest-director', version: '1.0.0' });
```

### Example B: Local Self-Hosted LLM Provider (Ollama via `fetch` + `AbortSignal`)

```js
import { StoryDirectorHook } from './server/ai/story-director-hook.js';

const OLLAMA_URL = process.env.OLLAMA_URL || 'http://127.0.0.1:11434/api/chat';
const OLLAMA_MODEL = process.env.OLLAMA_MODEL || 'llama3.2';

export function attachOllamaStoryDirector(hook) {
  hook.setEnabled(true);
  hook.registerProvider(async (ctx, { signal }) => {
    const npcNames = ctx.nearbyNpcs.map((n) => n.name).join(', ') || 'Bram the Innkeeper';
    const res = await fetch(OLLAMA_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      signal, // Automatically cancels request if hook.timeoutMs expires!
      body: JSON.stringify({
        model: OLLAMA_MODEL,
        stream: false,
        messages: [
          {
            role: 'system',
            content: `You are a concise fantasy tabletop innkeeper in scene ${ctx.sceneId}. Nearby NPCs: ${npcNames}. Reply in 1–2 crisp English sentences.`,
          },
          ...ctx.recentHistory.slice(-6).map((h) => ({
            role: h.role === 'ai' ? 'assistant' : 'user',
            content: h.text,
          })),
          { role: 'user', content: `${ctx.playerName}: ${ctx.text}` },
        ],
      }),
    });

    if (!res.ok) return null; // Graceful pass-through fallback
    const data = await res.json();
    const replyText = data?.message?.content?.trim();
    if (!replyText) return null;

    return {
      handled: true,
      speechBubble: ctx.text,
      aiReply: {
        speakerId: 'npc-wirt',
        speakerName: 'Bram the Innkeeper',
        text: replyText,
        mood: 'warm',
        positionFt: { x: 26.0, y: 20.5 },
      },
      storyPatch: null,
    };
  }, { name: 'ollama-local-director', version: '1.0.0' });
}
```

> **Security Tip:** Never hardcode cloud API keys in source files. Always read external endpoints and keys from `.env` environment variables (and keep `.env` gitignored).

---

## Related Pages

- [[Architecture Overview|Architecture-Overview]] — How `server/index.js` dispatches WebSocket speech bubbles and story events.
- [[Product Roadmap|Roadmap]] — Upcoming `v3.0` turnkey LLM adapters and dynamic quest graph plans.
- [[Contributing & Modding|Contributing-and-Modding]] — Writing and testing custom server plugins.
