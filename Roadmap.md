# Product Roadmap (`v2.2 → v3.0`)

This roadmap aligns directly with [`docs/ROADMAP.md`](https://github.com/einfachsj/VTTMMORPG/blob/main/docs/ROADMAP.md) in the main repository and outlines both the completed foundational releases (`v2.0–v2.2`) and the open-source milestones ahead (`v2.3–v3.0`).

---

## Release Timeline Overview

| Version | Focus | Status | Highlights |
| :---: | --- | :---: | --- |
| **`v2.0`** | **Core ORC Engine & Wayfarer Tavern** | ✅ Completed | 16 isomorphic PF2e-ORC modules, Strict Rule Coach (`422` server guard), Integer-`cp` Economy, Dual-Lock P2P Escrow, OHLC Auction House, 5-Stage World Globe, Wayfarer Tavern `(0, 0)` |
| **`v2.1`** | **20 Hz Real-Time 3-Action Combat** | ✅ Completed | Regenerating 3-Action Pips (`1.6 s/pip`), `4.5 s` Rolling MAP, Crimson Ground Telegraphs, Autonomous 20 Hz LoS-Gated Monster AI, Smooth Client Prediction & Reconciliation |
| **`v2.2`** | **Zero-Flicker Engine, Collision Physics, Day/Night & Seamless Chunk Streaming** | ✅ Completed | Zero-Flicker Incremental/Snapshot Delta Engine, Per-Object Collision Boxes & 22 Sittable Tavern Seats + Campfire Logs, `F3` Interactive Hitbox/FoW Hover Inspector, 24-Hour Day/Night Atmospheric Filter, Seamless `120 × 90 ft` World Chunks (5 Handcrafted Biomes + Infinite Procedural Frontier), Complete Open-Source GitHub Wiki |
| **`v2.3`** | **Expanded Biome Chunks & Persistent World State** | 🧭 Next Up | Dungeon Crypt, River Town Square, Mountain Pass Chunks + Durable SQLite Chunk State Persistence |
| **`v2.4`** | **Co-Op Encounters, Boss Telegraphs, Spatial Audio & Weather** | 📋 Planned | Party & Guild Systems, Multi-Phase Boss Telegraphs, Spatial Web Audio, Dynamic Rain / Mist / Snow Filters |
| **`v2.5`** | **Community Chunk Pack SDK & Visual Chunk Editor** | 📋 Planned | `ChunkPack v1` Validator/CLI + In-Browser WYSIWYG Collision, Seat, Light & Portal Editor |
| **`v3.0`** | **AI Story-Director Providers, Dynamic Quests & Multi-Shard Scaling** | 🔭 Horizon | Local/Cloud LLM Story-Director Adapters, Dynamic Quest Graph Engine, Horizontal Cross-Shard Handoff |

---

## Completed Foundation (`v2.2`)

- **Zero-Flicker Rendering & Delta Protocol:** Explicit `fullSnapshot` vs. `partial` incremental upserts, preloaded image caches, and 60-FPS `_renderPos` interpolation with a 500 ms AOI grace TTL.
- **Per-Object Collision Boxes & Sittable Furniture:** Explicit `rect` / `circle` collision hitboxes with decoupled `blocksMovement` / `blocksSight` flags, 22 sittable Wayfarer Tavern seats (6 bar stools, 13 table chairs, 2 study chairs, 1 oak hall bench), and campfire/brook/ridge perches across all chunks.
- **Interactive `F3` Hitbox & FoW Hover Inspector:** Live canvas hover highlighting with floating coordinate/occlusion tooltips plus 3-state Fog of War diagnostic cells and 2D visibility rays.
- **24-Hour Day/Night Atmospheric Filter:** Isomorphic 10-keyframe solar LUT (`shared/world/day-night.js`), offscreen `multiply` sky grading with flickering radial light pools, server-synced world clock, and `F3` slider + Dawn/Day/Dusk/Night presets.
- **Seamless `120 × 90 ft` World Chunks:** 5 cohesive handcrafted battlemaps centered on `(0, 0)` Wayfarer Tavern (`South Forest Road`, `East Woodland Glade`, `West Forest Brook`, `North Pine Ridge`) seamlessly stitched into an infinite deterministic procedural frontier with automatic N/S/E/W edge transitions and crossfade.

---

## Upcoming Milestones (`v2.3 → v3.0`)

### `v2.3` — Expanded Handcrafted Biome Chunks & Persistent World State 🧭

- **3 New Illustrated `120 × 90 ft` Biome Chunks:**
  - **Dungeon Crypt:** Multi-chamber stone catacombs with secret push-wall doors, flickering wall braziers, sarcophagi cover hitboxes, and patrolling undead guardians.
  - **River Town Square:** Stone bridge crossings, timber market stalls, town watch NPCs, Settlement Level 6 merchant stocks, and an expanded public auction board.
  - **Mountain Pass:** Switchback cliff trails, boulder cover clusters, elevated ambush ledges with directional sightlines, and higher-level frontier encounters.
- **Persistent Chunk & World State (`server/db/sqlite-store.js`):**
  - SQLite WAL persistence for per-chunk door open/locked states, boss respawn timers, discovered regions, interactive lever/brazier states, and graceful restart recovery back into the player's exact `(cx, cy)` chunk.

### `v2.4` — Party & Guild Encounters, Co-Op Boss Telegraphs, Spatial Audio & Weather 📋

- **Party & Guild Systems:** Instant party invites (up to 6 adventurers), persistent guild rosters, shared ally HP/Action-Pip/Condition frames, party chat, and fair-share loot/XP distribution.
- **Live Co-Op Boss Telegraphs:** Multi-phase encounter scripts supporting synchronized cooperative mechanics — soak-stack circles, expanding shockwave rings, sweeping 180° cleaves, targeted line beams, and add-wave summon portals.
- **Spatial Web Audio Engine:** Zero-dependency Web Audio API mixer panning hearth crackles, tavern ambience, river rapids, footsteps, blade clashes, and Shield Blocks by Euclidean distance and Line-of-Sight muffling.
- **Dynamic Weather Filters:** Composable offscreen **Rain** (with interior roof masking so rain stays outside tavern walls), drifting **Mist / Fog**, and parallax **Snow** plugged directly into the Day/Night pipeline.

### `v2.5` — Community `ChunkPack v1` SDK & In-Browser Visual Chunk Editor 📋

- **Community `ChunkPack v1` SDK:** Open JSON Schema and zero-dependency CLI validator verifying `120 × 90 ft` dimensions, corridor portal clearance, valid ORC stat blocks, and clean multi-chunk (`N × M`) region bundles.
- **WYSIWYG Visual Chunk Editor (`client/js/map-editor-ui.js`):** Drag-draw wall/door/window segments, stamp per-object collision boxes, place sittable anchors with visual facing vectors, paint interior roof masks, scrub the 24-hour clock live, and hot-swap chunks into a running server in one click.

### `v3.0` — AI Story-Director Providers, Dynamic Quests & Multi-Shard Horizontal Scaling 🔭

- **Turnkey AI Story-Director Adapters (`server/ai/story-director-hook.js`):** Official opt-in adapters for local self-hosted models (Ollama, `llama.cpp`), OpenAI-compatible REST endpoints, and deterministic offline narrative state machines — always strictly timeout-guarded and schema-validated.
- **Dynamic Quest Graph Engine:** Reactive quests driven by NPC conversations, cleared frontier chunks, regional Auction House shortages, and faction reputation.
- **Multi-Shard Horizontal Scaling:** Partition the `(cx, cy)` chunk lattice across multiple Node.js worker processes or containers over a pluggable pub/sub bus (Redis / NATS) with sub-50 ms cross-shard border handoffs preserving active combat, inventory, and party state.

---

## Get Involved

Want to shape or claim an upcoming milestone? Check out [[Contributing & Modding|Contributing-and-Modding]] or open a thread in [GitHub Discussions](https://github.com/einfachsj/VTTMMORPG/discussions)!
