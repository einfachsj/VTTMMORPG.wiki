# Contributing & Modding Guide

Thank you for helping grow **VTTMMORPG**! Every battlemap chunk, custom `WorldPack`, ORC rules module, AI Story-Director adapter, bug report, and pull request strengthens the platform for the entire tabletop open-source community.

---

## 1. Local Development Setup & Running `npm test`

### Prerequisites
- **Node.js `22.0.0` or newer** (provides native ES Modules, built-in `node:sqlite`, and `node:test`).
- **Git** and any modern browser (Chrome, Firefox, Edge, Safari).

### Quick Local Workflow

```bash
# 1. Fork and clone the repository
git clone https://github.com/<your-username>/VTTMMORPG.git
cd VTTMMORPG

# 2. Install minimal runtime dependencies (express, ws, cookie-parser, dotenv)
npm install

# 3. Run the complete automated test suite (8 suites via node:test)
npm test

# 4. Start the development server with auto-reload
npm run dev
# Local server: http://127.0.0.1:3010
# Admin panel:  http://127.0.0.1:3010/admin (set ADMIN_PASSWORD in .env)
```

### Targeted Test Commands

| Command | Suites Covered |
| --- | --- |
| `npm test` | All automated suites under `tests/*.test.js` |
| `npm run test:pf2e` | Core math, 49 conditions, 12-case Rule Coach, combat simulator, economy & escrow |
| `npm run test:world` | World globe determinism, 5-stage LODs, gridless Feet geometry, chunks & Day/Night |
| `npm run test:server` | Live HTTP/WebSocket MMO shard integration, chunk transitions, seats & Story-Director hook |
| `npm run export:github` | Full standalone release builder & **6-Gate Compliance Audit** |

---

## 2. Authoring Custom `120 × 90 ft` World Chunks

Because all world chunks share one canonical spatial contract (`shared/world/world-chunks.js`), adding a new illustrated area takes only three steps:

1. **Create Top-Down Battlemap Artwork (`120 × 90 ft`):**
   - Paint or export original top-down artwork matching the `4:3` (`120 × 90 ft`) ratio (e.g., `1200 × 900 px` at `10 px/ft` or `2400 × 1800 px` HiDPI) into `client/assets/maps/chunk_<name>.png`.
   - Follow the lighting, perspective, and foliage cohesion guidelines in [`docs/ASSET_STYLE_GUIDE.md`](https://github.com/einfachsj/VTTMMORPG/blob/main/docs/ASSET_STYLE_GUIDE.md).
   - Keep cardinal mid-edge road/trail corridors clear (`x ∈ [46, 74]` on North/South edges; `y ∈ [33, 57]` on West/East edges) so players walking across borders arrive unobstructed.
2. **Define the Chunk Manifest (`shared/world/world-chunks.js`):**
   - Register `id: 'chunk_<cx>_<cy>'`, `chunkCoords: { cx, cy }`, `widthFt: 120`, `heightFt: 90`, `safeSpawn`, `walls` (`wall`, `door`, `window`), `obstacles` (`circle` / `rect` collision boxes), `seats` (`sittable: true`, `seatPos`, `seatFacingRad`), `lights` (`brightFt`, `dimFt`, `color`, `intensity`, `flicker`), and `npcs` (`npc`, `hostile`, `peaceful`).
   - Add your chunk coordinates to `HANDCRAFTED_TEMPLATES` and `HANDCRAFTED_CHUNKS_META`, and optionally preload its image in `client/js/canvas-engine.js`.
3. **Verify Visually with the `F3` Inspector:**
   - Start `npm run dev`, jump to `(cx, cy)` via **`F3` → World & FoW**, enable **🎯 Interactive Hitbox & Collision Inspector** and **🔦 2D Visibility Rays**, hover every wall, obstacle, and seat to verify pixel alignment, and scrub the **24-Hour Day/Night Slider** from Dawn to Midnight.

---

## 3. Swapping Entire Worlds with `WorldPack v1`

Game Masters can replace the default planetary atlas with their own custom campaign world map without changing any server code:

1. Prepare a custom map image (PNG/WebP/JPG) and a `WorldPack v1` JSON descriptor with `mode: 'custom-image'`, `name`, `author`, `milesWidth`, `settlements` (with `u, v ∈ [0, 1]` and Settlement Levels `1–20`), `battleMapAnchors`, `roads`, and story `pins`.
2. Upload and activate the pack live via the **`/admin` Dashboard** or REST endpoints:
   - `POST /api/world/packs` — saves a custom `WorldPack` into SQLite (`world_packs` table).
   - `POST /api/world/packs/:id/activate` — hot-swaps the active world and broadcasts `MSG.WORLD_SWAPPED` to all connected clients instantly.

---

## 4. Extending Isomorphic ORC Rules Modules (`shared/pf2e/`)

All tabletop mechanics live inside `shared/pf2e/`:

| Module | What You Can Add |
| --- | --- |
| `ancestries.js` | New Ancestries, Heritages, Vision modes, Speeds, and Attribute Boosts/Flaws |
| `backgrounds.js` | New Backgrounds with attribute boosts, skills, and starting feats |
| `classes.js` | New Classes, Subclasses, Key Attributes, and Level 1–20 proficiency progressions |
| `feats.js` | New Feats with structured prerequisite AST rules and Dedication locks |
| `skills.js` & `spells.js` | New Skill Actions or Spells partitioned across `Arcane`, `Divine`, `Occult`, `Primal` |
| `equipment.js` & `bestiary.js` | New Weapons, Armor, Shields, Runes, Consumables, and open fantasy Creatures |
| `validator.js` | Corresponding Rule Coach constraints so illegal combinations remain blocked client-side & server-side (`HTTP 422`) |

### Non-Negotiable `shared/` Engineering Invariants
- **100% Isomorphic ESM:** Never import Node built-ins (`node:fs`, `node:crypto`, `node:sqlite`) or access browser globals (`window`, `document`) inside `shared/`.
- **Canonical Units:** Euclidean Feet (`ft`), integer copper pieces (`cp`), integer bulk units (`1 Bulk = 10`, `1 Light = 1`).
- **100% ORC-Clean Mechanics:** Use strictly open, setting-neutral Pathfinder 2E Remaster game mechanics (ORC Licensed Material) or original creations. Never include Paizo Reserved Material / Product Identity, copyrighted setting lore, or unlicensed artwork/fonts.

---

## 5. Passing All 6 Open-Source Release Audit Gates

Before opening a pull request or cutting a release, run the automated release packager and compliance auditor:

```bash
npm run export:github
```

`scripts/export-github.mjs` builds a clean standalone distribution into `dist/github-release/` and enforces **6 Mandatory Audit Gates** (exiting non-zero if any gate fails):

| Gate | Automated Verification |
| :---: | --- |
| **Gate 1** | **Exclusion Report:** Confirms local databases (`*.db*`), `.env` secrets, private scripts, and non-redistributable local artifacts are cleanly excluded. |
| **Gate 2** | **Open-Source Contract Files:** Verifies standalone web bridge generation and required open-source files (`LICENSE`, `ORC_NOTICE.md`, `CONTRIBUTING.md`, `README.md`, `package.json`, `.env.example`). |
| **Gate 3** | **Forbidden Artifact Absence:** Verifies zero proprietary font binaries, local runtime caches, or private infrastructure configs exist anywhere in the release tree. |
| **Gate 4** | **ORC License Compliance Scan:** Scans every text and source file to guarantee **0** occurrences of Paizo Reserved Material / Product Identity terms. |
| **Gate 5** | **Secrets & Infrastructure Leak Scan:** Scans for API keys, OAuth tokens, PEM private keys, hardcoded credentials, local workstation paths, and private host/embed references — requiring **0** findings. |
| **Gate 6** | **Original Branding & Third-Party VTT Cleanliness Scan:** Confirms **0** occurrences of unrelated third-party VTT brand names across all shipped code, UI copy, and documentation. |

---

## 6. Pull Request Workflow

1. Branch off `main`: `git checkout -b feat/your-feature-name`.
2. Keep all source code, comments, UI copy, and documentation in **clean English**.
3. Add or update deterministic `node:test` coverage under `tests/`.
4. Verify **`npm test`** passes 100% and **`npm run export:github`** passes all **6/6 Gates**.
5. Open a Pull Request describing **what** changed, **why**, and **how to test it** (including `F3` verification steps for visual/geometry changes).

---

## Related Pages

- [[Architecture Overview|Architecture-Overview]] — Directory layout, isomorphic `shared/` law, and `vttmmorpg.v2` protocol.
- [[Product Roadmap|Roadmap]] — Upcoming `v2.3–v3.0` areas open for community collaboration.
- [[AI Story-Director Hook|AI-Story-Director-Hook]] — Building pluggable narrative/LLM extensions.
