# Welcome to the VTTMMORPG Wiki

**VTTMMORPG** is an open-source, browser-native, gridless **real-time tactical tabletop MMO-RPG** powered by **ORC-licensed Pathfinder 2E (Remaster) open mechanics**, an **authoritative 20 Hz Node.js ESM shard server**, and a **zero-flicker 60-FPS HTML5 Canvas 2D engine** — with **zero build steps** and zero proprietary lock-in.

> **Open-Source Dual Licensing:** All software source code is released under the [MIT License](https://github.com/einfachsj/VTTMMORPG/blob/main/LICENSE); open tabletop mechanics in `shared/pf2e/` follow the [Open RPG Creative (ORC) License v1.0](https://github.com/einfachsj/VTTMMORPG/blob/main/ORC_NOTICE.md) with zero third-party Reserved Material.

---

## Quick Start (60 Seconds)

Requires **Node.js 22+** (uses the built-in `node:sqlite` WAL driver and `node:test` runner):

```bash
git clone https://github.com/einfachsj/VTTMMORPG.git
cd VTTMMORPG
npm install
npm test      # Verify all isomorphic rules, world chunks, FoW & live server suites
npm start     # Launch local MMO server at http://127.0.0.1:3010 (Admin: /admin)
```

For hot-reloading during development, run `npm run dev`. Press **`F3`** anywhere inside the running game to open the 7-tab live diagnostic, hitbox, Day/Night, and bot-swarm HUD.

---

## Architecture Highlights

```mermaid
flowchart LR
    Client["Browser Canvas 2D Client<br/>60-FPS Interpolation, Offscreen Lightmap,<br/>3-State FoW, Fullscreen Creator & F3 Lab"]
    Shared["Isomorphic shared/ ESM Core<br/>PF2e-ORC Math & Validator, 20 Hz Combat,<br/>120x90 ft Chunks, 24h Solar LUT, FoW"]
    Server["Authoritative 20 Hz Node.js Server<br/>30 ft Spatial Hash Grid AOI,<br/>Dual-Lock Escrow, AI Story-Director Hook"]
    DB["SQLite WAL Persistence<br/>11 Tables via node:sqlite"]

    Client <-->|"vttmmorpg.v2 WebSocket<br/>& REST API"| Server
    Shared -.->|"Zero-Build ESM Import"| Client
    Shared -.->|"Zero-Build ESM Import"| Server
    Server <--> DB
```

- **Zero-Build Isomorphic ESM:** Every rule calculation, collision test, chunk generator, and 24-hour lighting sample lives in `shared/` with zero Node built-ins and zero DOM globals, guaranteeing identical evaluation on client and server.
- **Simultaneous 20 Hz Real-Time 3-Action Combat:** Regenerating 3-Action Pips (`1.6 s/pip`), rolling `4.5 s` Multiple Attack Penalty (`0 / -5 / -10` or Agile `0 / -4 / -8`), exact Four Degrees of Success (`±10`, Nat 20/1 shifts), crimson ground attack telegraphs, automatic Shield Block reactions, and LoS-gated autonomous Monster AI.
- **Seamless `120 × 90 ft` World Chunks & 5-Level Globe LODs:** Walk continuously across 5 handcrafted illustrated battlemaps centered on `(0, 0)` **The Wayfarer Tavern** and straight into an infinite deterministic procedural frontier — or zoom out seamlessly through the 5-stage World Globe pyramid (`LOD 0 → LOD 4`).
- **Dynamic 24-Hour Day/Night Filter & 3-State Fog of War:** Multi-pass Canvas 2D `multiply` sky color-grading with flickering hearth/lantern pools, paired with razor-sharp endpoint raycast Fog of War, accurate oblique glass window viewing frustums, per-object collision boxes, and 22 sittable tavern chairs, bar stools, and benches.

---

## Feature Matrix

| Subsystem | Key Capabilities | Deep-Dive Documentation |
| --- | --- | --- |
| **Core Architecture** | Zero-build Node.js 22+ ESM, `30 ft` Spatial Hash Grid AOI, zero-flicker incremental/snapshot delta sync, SQLite WAL (11 tables) | [Architecture Overview](Architecture-Overview) |
| **Real-Time Combat** | 20 Hz tick, 3 regenerating Action Pips (`1.6 s`), `4.5 s` rolling MAP, crimson telegraphs, Flanking, Raise Shield + Hardness Block, LoS Monster AI | [Real-Time Combat System](Realtime-Combat-System) |
| **World Chunks & LODs** | `120 × 90 ft` standard chunks, 5 handcrafted cohesive battlemaps, infinite seeded frontier, automatic N/S/E/W edge transitions, `LOD 0 → LOD 4` globe | [Seamless World Chunks & LODs](Seamless-World-Chunks-and-LODs) |
| **Day/Night Atmosphere** | Isomorphic 24-hour solar LUT (`day-night.js`), offscreen `multiply` lightmap + warm light pools, server clock sync, `F3` time scrubber & presets | [Day/Night Atmospheric Filter](Day-Night-Atmospheric-Filter) |
| **Fog of War & Physics** | 3-state FoW (`Unexplored / Explored / Active Visible`), oblique glass windows, per-object collision boxes, 22 tavern seats + campfire logs, `F3` Hover Inspector | [Fog of War & Collision Boxes](Fog-of-War-and-Collision-Boxes) |
| **Characters & ORC Rules** | Fullscreen modular Character Creator, 16 Ancestries, 23 Classes, 32 Backgrounds, 49 Conditions, proactive Rule Coach + `422` server guard, 100% ORC-clean | [Character Creation & ORC Rules](Character-Creation-and-ORC-Rules) |
| **Economy & Trading** | Integer `cp` ledger, Bulk & Encumbrance, Settlement Level caps, 50%/100% zero-arbitrage NPC quotes, Dual-Lock Anti-Dupe P2P Escrow, OHLC Auction House, Crafting | [Economy, Escrow & Trading](Economy-Escrow-and-Trading) |
| **Narrative Extensibility** | Zero-overhead `StoryDirectorHook` pass-through architecture, floating token speech bubbles, pluggable Ollama / OpenAI-compatible / scripted providers | [AI Story-Director Hook](AI-Story-Director-Hook) |
| **Roadmap & Milestones** | Completed `v2.0–v2.2` foundations and upcoming `v2.3–v3.0` biomes, persistent world state, co-op boss telegraphs, weather, and multi-shard scaling | [Product Roadmap](Roadmap) |
| **Modding & Contributing** | Custom `120 × 90 ft` chunk authoring, `WorldPack v1` hot-swapping, adding ORC rules modules, automated test suites, and 6-gate release verification | [Contributing & Modding](Contributing-and-Modding) |

---

## Wiki Navigation Guide

- **New Players & Self-Hosters:** Start with [[Architecture Overview|Architecture-Overview]], then explore [[Character Creation & ORC Rules|Character-Creation-and-ORC-Rules]] and [[Real-Time Combat System|Realtime-Combat-System]].
- **Worldbuilders & Game Masters:** Read [[Seamless World Chunks & LODs|Seamless-World-Chunks-and-LODs]], [[Fog of War & Collision Boxes|Fog-of-War-and-Collision-Boxes]], and [[Day/Night Atmospheric Filter|Day-Night-Atmospheric-Filter]].
- **Economy & Systems Integrators:** Dive into [[Economy, Escrow & Trading|Economy-Escrow-and-Trading]] and [[AI Story-Director Hook|AI-Story-Director-Hook]].
- **Open-Source Contributors:** Review [[Product Roadmap|Roadmap]] and [[Contributing & Modding|Contributing-and-Modding]].
