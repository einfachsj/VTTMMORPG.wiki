# Day/Night Atmospheric Filter

**Primary Modules:** `shared/world/day-night.js`, `client/js/canvas-engine.js` (`_renderDayNightFilter`), `server/mmo/shard-manager.js`  
**Debug Controls:** **`F3` → World & FoW → Dynamic Day/Night Atmospheric Filter**

VTTMMORPG transforms every painted `120 × 90 ft` battlemap continuously across a full **24-hour atmospheric lighting cycle** — from sunlit midday clarity through amber dusk to cobalt lantern-lit midnight — using a lightweight, shader-free HTML5 Canvas 2D multi-pass compositing pipeline synchronized identically across every connected player.

---

## 1. Isomorphic 24-Hour Solar LUT (`shared/world/day-night.js`)

`shared/world/day-night.js` is 100% isomorphic ESM with zero DOM or Node built-in dependencies. It defines **10 solar keyframes** spanning `[0.0, 24.0]` hours and performs piecewise-linear interpolation via `getDayNightState(worldHour)`:

| Hour (`HH:MM`) | Phase | Ambient Multiply RGB | `darknessAlpha` | `lampIntensity` | Horizon Sun/Moon Tint RGBA |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `00:00` (`0.0`) | `night` | `rgb(104, 124, 178)` | `0.60` | `1.20` | `rgba(68, 98, 172, 0.20)` |
| `04:30` (`4.5`) | `night` | `rgb(112, 130, 184)` | `0.56` | `1.14` | `rgba(82, 108, 176, 0.18)` |
| `06:15` (`6.25`) | `dawn` | `rgb(225, 198, 178)` | `0.22` | `0.62` | `rgba(255, 192, 148, 0.14)` |
| `08:30` (`8.5`) | `day` | `rgb(248, 245, 236)` | `0.05` | `0.28` | `rgba(255, 244, 214, 0.08)` |
| `12:30` (`12.5`) | `day` | `rgb(252, 249, 242)` | `0.02` | `0.22` | `rgba(255, 250, 234, 0.06)` |
| `16:30` (`16.5`) | `day` | `rgb(252, 249, 242)` | `0.02` | `0.22` | `rgba(255, 242, 212, 0.08)` |
| `18:45` (`18.75`) | `dusk` | `rgb(214, 154, 132)` | `0.34` | `0.85` | `rgba(242, 136, 98, 0.16)` |
| `20:30` (`20.5`) | `night` | `rgb(122, 136, 186)` | `0.52` | `1.12` | `rgba(92, 112, 178, 0.18)` |
| `22:30` (`22.5`) | `night` | `rgb(108, 128, 182)` | `0.58` | `1.18` | `rgba(74, 104, 176, 0.18)` |
| `24:00` (`24.0`) | `night` | `rgb(104, 124, 178)` | `0.60` | `1.20` | `rgba(68, 98, 172, 0.20)` |

### Canonical Exports & Return Contract

- `DAY_NIGHT_PRESETS`: `{ dawn: 6.25, day: 13.0, dusk: 18.75, night: 22.5 }`
- `DEFAULT_DAY_CYCLE_MINUTES`: `24` (1 in-game hour per real-world minute; configurable from `0.25` to `1440` minutes per full day).
- `normalizeWorldHour(hour)`: Smoothly wraps any finite numeric hour into `[0, 24)`.
- `formatWorldClock(hour)`: Formats zero-padded `"HH:MM"` strings for the HUD clock pill.
- `advanceWorldHour(currentHour, dtSec, realMinutesPerGameDay)`: Advances the authoritative clock smoothly inside the 20 Hz server tick.
- `getDayNightState(worldHour)` returns:

```js
{
  hour: 22.5,
  clockLabel: '22:30',
  phase: 'night',                  // 'dawn' | 'day' | 'dusk' | 'night'
  phaseLabel: 'Night',
  icon: '🌙',
  ambientRgb: [108, 128, 182],
  multiplyColor: 'rgb(108, 128, 182)',
  darknessAlpha: 0.58,             // Clamped [0, 0.78]
  lampIntensity: 1.18,             // Clamped [0.15, 1.25]
  sunTintRgba: 'rgba(74, 104, 176, 0.18)'
}
```

---

## 2. Offscreen `multiply` Sky Grading & Flickering Warm Light Pools

Inside `client/js/canvas-engine.js` (`_renderDayNightFilter`), atmospheric lighting executes in four deterministic Canvas 2D passes using a dedicated offscreen lightmap buffer (`this._lightCanvas`):

```mermaid
flowchart TD
    P1["Pass 1 · Offscreen Lightmap Base<br/>Fill _lightCanvas with wt.multiplyColor<br/>(warm daylight white → amber dusk → cobalt night)"]
    P2["Pass 2 · Additive Warm Light Pools<br/>Composite each scene.lights[] radial gradient onto _lightCanvas<br/>using globalCompositeOperation = 'lighter' + dual-sine flicker"]
    P3["Pass 3 · Multiply Sky Color-Grade<br/>Clip to battlemap bounds & draw _lightCanvas onto main canvas<br/>with globalCompositeOperation = 'multiply'"]
    P4["Pass 4 · Daylight Lift / Horizon Glaze & Flame Blooms<br/>Midday: subtle 'screen' sunlit lift (darknessAlpha < 0.14)<br/>Dawn/Dusk: horizon sunTintRgba glaze<br/>Twilight/Night: soft 'screen' fire & lantern glow blooms"]
    P5["Pass 5 · 3-State Fog of War & Always-Crisp World UI<br/>FoW overlay, nameplates, HP/Pip arcs, speech bubbles & F3 overlays"]

    P1 --> P2 --> P3 --> P4 --> P5
```

### Why This Compositing Stack Preserves Painted Artwork

1. **Rich Wood & Stone Contrast (`multiply`):** Multiplying the ambient lightmap onto the battlemap darkens unlit exterior forest floors into cool night indigo while preserving brush texture and saturation — avoiding the muddy gray wash of naive black alpha overlays.
2. **Bright Carved Light Pools (`lighter` on `_lightCanvas`):** Every point light in `scene.lights` (e.g., `Hearth Fire`, `Bar Lantern`, `Main Hall Chandelier`, `Study Lamp`, `Courtyard Moonlight`, `Glade Campfire`, `Watchtower Iron Brazier`) adds radial warm color directly into the lightmap before multiplication, lifting pixels near fires back to warm full brightness (`rgb(255, 255, 255)` neutrality).
3. **Smooth Deterministic Dual-Sine Flicker:** Lights with `flicker: true` modulate both radius and intensity smoothly via two phase-offset sine waves seeded by light coordinates:
   ```js
   const flicker = 0.94
     + Math.sin(nowMs * 0.0073 + l.x * 0.9) * 0.042
     + Math.sin(nowMs * 0.0171 + l.y * 1.3) * 0.024;
   ```
   This delivers organic hearth and lantern shimmer with zero harsh random frame jumps.
4. **Midday Sunlit Lift & Twilight Flame Blooms:** When `darknessAlpha < 0.14`, a gentle `screen` sunlight pass (`rgba(255, 246, 218, sunLift)`) makes the exact same map read as crisp afternoon daylight; when `darknessAlpha > 0.12`, soft `screen` radial blooms highlight crackling fires and brass lanterns.

---

## 3. Server-Synced World Clock & Live `F3` Controls

The authoritative world clock lives inside `ShardManager` (`server/mmo/shard-manager.js`), initialized at **`21:00` (evening lantern light)** with `worldTimeAuto = true` and `dayCycleMinutes = 24`:

- **Continuous Broadcast Sync:** Every `WORLD_DELTA` snapshot includes the live `worldTime` object (`hour`, `clockLabel`, `phase`, `phaseLabel`, `multiplyColor`, `darknessAlpha`, `lampIntensity`, `auto`, `dayCycleMinutes`).
- **Instant Time Overrides (`DEBUG_SET_TIME` → `WORLD_TIME_SYNC`):** Updating time from the client sends `MSG.DEBUG_SET_TIME` over WebSocket; the server updates `shardManager.setWorldTime(...)` and broadcasts `MSG.WORLD_TIME_SYNC` to every connected player immediately.
- **`F3` Live Time Controls (`F3` → World & FoW):**
  - **Continuous 24-Hour Slider:** Scrub smoothly from `00:00` to `23:54` in `0.25 h` (`15-minute`) increments.
  - **4 One-Click Presets:** **`🌅 Dawn` (`06:15`)**, **`☀️ Day` (`13:00`)**, **`🌇 Dusk` (`18:45`)**, and **`🌙 Night` (`22:30`)**.
  - **Auto Cycle Toggle (`⏱️ Auto Cycle: ON / PAUSED`):** Freeze the clock on a preferred mood for a scene or resume continuous 24-hour progression.
  - **Client Render Toggle (`Enable Day/Night Filter`):** Toggle the atmospheric pass locally to compare raw painted artwork against the live lighting stack.

---

## Related Pages

- [[Fog of War & Collision Boxes|Fog-of-War-and-Collision-Boxes]] — How the 3-state Fog of War layer composites cleanly above the Day/Night pass.
- [[Seamless World Chunks & LODs|Seamless-World-Chunks-and-LODs]] — Light definitions across the 5 handcrafted biomes and procedural frontier.
- [[Architecture Overview|Architecture-Overview]] — Offscreen buffers and 60-FPS render loop architecture.
