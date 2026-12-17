# Architecture Overview

**VTTMMORPG** is engineered as a **zero-build, isomorphic ES Module (ESM) full-stack engine** that runs directly on **Node.js 22+** and modern HTML5 browsers without webpack, bundlers, transpilers, or external database daemons.

---

## 1. Zero-Build Node.js 22+ ESM Runtime

The entire runtime relies on a minimal, permissive dependency surface (`package.json`):

| Layer | Technology | Role |
| --- | --- | --- |
| **Runtime** | Node.js `>=22.0.0` (`"type": "module"`) | Native ESM execution, built-in `node:sqlite` & `node:test` |
| **HTTP / REST** | Express 5 (`express`) + `cookie-parser` | Static frontend hosting, REST APIs (`/api/*`), Admin UI (`/admin`) |
| **Real-Time Transport** | WebSockets (`ws`) | Authoritative 20 Hz state snapshots, incremental deltas, VFX & chat |
| **Persistence** | `node:sqlite` (`DatabaseSync`, WAL mode) | Durable single-file SQLite storage (`server/db/sqlite-store.js`) |
| **Client Engine** | Vanilla ES2022 + HTML5 Canvas 2D | 60-FPS interpolated rendering, offscreen lightmap & 3-state FoW |

```text
VTTMMORPG/
├── config/game.config.json    # Declarative runtime settings (start map, AOI radius, AI hook)
├── shared/                    # 100% ISOMORPHIC ESM (imported identically by server & browser)
│   ├── pf2e/                  # 16 ORC-licensed PF2e Remaster rule & combat modules
│   ├── world/                 # 9 spatial modules: chunks, tavern, FoW, Day/Night, globe, LODs
│   └── protocol/messages.js   # Canonical `vttmmorpg.v2` packet types & builders
├── server/                    # Authoritative Node.js 22+ MMO shard server
│   ├── index.js               # Express 5 + WebSocket gateway + 20 Hz simulation loop
│   ├── db/sqlite-store.js     # SQLite WAL store (11 tables)
│   ├── mmo/shard-manager.js   # SpatialHashGrid AOI, multi-chunk shards, bot swarm
│   ├── mmo/trade-market.js    # Dual-Lock P2P escrow & regional Auction House
│   ├── ai/story-director-hook.js # Zero-overhead pluggable narrative hook
│   └── routes/api-routes.js   # REST APIs (characters, world, economy, combat, admin)
├── client/                    # Zero-build browser frontend (HTML5 Canvas + ESM)
├── admin/                     # Self-hosted `/admin` operational dashboard
└── tests/                     # Automated `node:test` suites (rules, world, combat, live WS)
```

---

## 2. The Isomorphic `shared/` Law

Every module inside `shared/` is governed by a strict engineering invariant:

1. **Zero Node-Only Built-Ins:** Files under `shared/` never import `node:fs`, `node:crypto`, `node:sqlite`, or `node:path`.
2. **Zero Browser DOM Globals:** Files under `shared/` never reference `window`, `document`, `localStorage`, or `HTMLCanvasElement`.
3. **Explicit Nondeterminism Injection:** Random number generators (`rng`) and wall-clock timestamps (`nowMs`) are passed in as explicit parameters so every check, combat tick, and procedural chunk is reproducible in unit tests.
4. **Canonical Units Everywhere:**
   - Spatial physics and ranges use continuous Euclidean **Feet** (`1.0 world unit = 1.0 ft`).
   - Currencies use exact **integer copper pieces (`cp`)** (`1 pp = 1000 cp`, `1 gp = 100 cp`, `1 sp = 10 cp`).
   - Encumbrance uses exact **integer bulk units** (`1 Bulk = 10`, `1 Light = 1`).

Because the browser executes the exact same `shared/world/fog-of-war.js`, `shared/pf2e/validator.js`, and `shared/world/world-chunks.js` modules as the server, local movement prediction, Rule Coach validation, and visibility geometry never drift out of sync.

---

## 3. Authoritative 20 Hz MMO Server & `30 ft` Spatial Hash Grid AOI

The main simulation loop in `server/index.js` advances every active chunk shard at **20 Hz (`50 ms` per tick, `dtSec = 0.05`)**:

1. **World Clock Progression:** Advances the continuous 24-hour world clock (`advanceWorldHour`) when auto-cycle is enabled.
2. **Real-Time Combat & Monster AI:** Runs `stepRealtimeShard` for every occupied shard — regenerating Action Pips, decaying rolling MAP windows, stepping LoS-gated Monster AI, resolving crimson telegraphs, and emitting ephemeral `RT_VFX` / floating combat numbers.
3. **Virtual Bot Swarm:** Steps any active stress-test bots (configurable up to 500 bots via the `F3` HUD) inside the same collision and AOI pipeline.
4. **Area-of-Interest (AOI) Fan-Out (`server/mmo/shard-manager.js`):**
   - Each shard maintains a uniform **`SpatialHashGrid(30)`** (`cellSizeFt = 30`), giving $O(1)$ entity cell insert/update/remove and $O(k)$ radius queries (`aoiRadiusFt = 115` by default).
   - Instead of $O(N^2)$ full-shard broadcasts, every connected client receives updates strictly for entities within their local AOI neighborhood, recording `aoiSavedBroadcasts` for live inspection in the `F3` Profiler tab.

```mermaid
sequenceDiagram
    participant C as Client (60 FPS Canvas)
    participant S as Authoritative Server (20 Hz)
    participant G as SpatialHashGrid (30 ft cells)

    C->>S: MOVE_STEER / MOVE_INTENT (local predicted x, y)
    S->>S: resolveBoundaryCollision() + check chunk edge
    S->>G: upsert(entityId, x, y)
    S-->>C: WORLD_DELTA (partial: true, single-entity upsert)

    loop Every 50 ms (20 Hz Tick)
        S->>S: stepRealtimeShard() + advanceWorldHour()
        S->>G: queryRadius(player.x, player.y, aoiRadiusFt)
        S-->>C: RT_VFX (ephemeral slashes/hits) + WORLD_DELTA (fullSnapshot: true)
        C->>C: Smooth 60-FPS interpolation & 500 ms AOI grace TTL
    end
```

---

## 4. Zero-Flicker Incremental / Snapshot Delta Protocol (`vttmmorpg.v2`)

All WebSocket frames follow the canonical envelope defined in `shared/protocol/messages.js`:

```json
{
  "v": "vttmmorpg.v2",
  "t": "world_delta",
  "ts": 1766000000000,
  "p": {
    "sceneId": "tavern_unterwegs",
    "entities": [ ... ],
    "telegraphs": [ ... ],
    "worldTime": { "hour": 21.0, "phase": "night", "darknessAlpha": 0.54 },
    "fullSnapshot": true,
    "partial": false
  }
}
```

### How Zero-Flicker Synchronization Works

A common visual bug in naive MMO clients occurs when single-entity event deltas overwrite the entire local entity list (causing every other NPC and player to disappear for a frame until the next tick) or when AOI boundary jitter resets interpolation caches. **VTTMMORPG eliminates token flicker at three layers:**

1. **Explicit `fullSnapshot` vs. `partial` Semantics:**
   - **Incremental deltas (`partial: true`)** — emitted immediately on individual movement steps, seat toggles (`SIT_CHAIR`), or chunk arrivals — perform a surgical upsert into the client's entity map and **never wipe** unrelated tokens in the scene.
   - **Authoritative snapshots (`fullSnapshot: true, partial: false`)** — emitted on the 20 Hz AOI tick and scene joins (`SCENE_SNAPSHOT`) — reconcile the full visible entity roster cleanly.
2. **Decoupled 60-FPS Render Cache (`_renderPos`) with 500 ms Grace TTL:**
   - `client/js/canvas-engine.js` interpolates every token's displayed `(rx, ry, facingRad)` smoothly at display refresh rate (`60–144 FPS`) independently of the 20 Hz network cadence.
   - Departing entities retain their interpolation record for a **500 ms grace TTL** so rapid AOI edge crossings never cause sprite pops or facing snaps.
3. **Pre-Decoded Persistent Image Cache (`client/js/token-renderer.js`):**
   - All 5 core chunk artworks, the World Map atlas, studio portraits, and 3D token bezels (`frame_normal.png`, `frame_premium.png`) are preloaded into a persistent `imageCache` map on startup and drawn deterministically with zero per-frame asset reloads.

---

## 5. SQLite WAL Storage (`server/db/sqlite-store.js`)

Persistence uses Node.js 22+'s native synchronous SQLite engine (`node:sqlite`) configured with **Write-Ahead Logging (`PRAGMA journal_mode = WAL`)** for fast concurrent reads and atomic writes across **11 tables**:

| Table | Purpose |
| --- | --- |
| `users` | Registered player and guest identities |
| `characters` | Validated PF2e-ORC character sheets, appearance, inventory & integer `cp` coins |
| `world_packs` | Seeded globe definitions and hot-swappable `WorldPack v1` campaign maps |
| `scenes` | Saved battlemap geometry overrides (walls, doors, lights, tokens, pins) |
| `journals` | Campaign journal entries & unlocked story lore |
| `market_orders` | Active and historical Regional Auction House buy/sell orders |
| `price_history` | Completed market trades powering OHLC candles and VWAP statistics |
| `trade_ledger` | Immutable cryptographic audit trail of committed Dual-Lock P2P trades |
| `chat_messages` | Persistent scene chat and roll card log |
| `audit_logs` | Administrative actions (unstuck, teleports, grants, world swaps) |
| `server_settings` | Runtime world seed, active world pack, and operational flags |

Atomic multi-character transfers (such as P2P Escrow commits and Auction House buyouts) wrap all reads and writes inside explicit `BEGIN IMMEDIATE` / `COMMIT` / `ROLLBACK` transactions to guarantee zero item or currency duplication.

---

## Related Pages

- [[Real-Time Combat System|Realtime-Combat-System]] — Deep dive into the 20 Hz 3-Action Pip simulation.
- [[Seamless World Chunks & LODs|Seamless-World-Chunks-and-LODs]] — How `ShardManager` instantiates and transitions `120 × 90 ft` chunks on demand.
- [[AI Story-Director Hook|AI-Story-Director-Hook]] — Non-blocking narrative provider integration.
