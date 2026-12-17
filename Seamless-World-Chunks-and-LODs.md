# Seamless World Chunks & 5-Level Globe LODs

**Primary Modules:** `shared/world/world-chunks.js`, `shared/world/lod-system.js`, `shared/world/world-generator.js`, `shared/world/tavern-map.js`  
**Verification Suites:** `tests/world-lod-gridless.test.js`, `tests/tavern-fow-boundaries.test.js`, `tests/server-mmo-integration.test.js`

VTTMMORPG eliminates isolated single-scene tabletop bottlenecks by unifying two complementary scales: a **standardized `120 × 90 ft` seamless battlemap chunk lattice** for continuous on-foot exploration and a **5-stage Globe-to-Battlemap LOD pyramid (`LOD 0 → LOD 4`)** for planetary travel and `WorldPack v1` custom campaigns.

---

## 1. Standardized `120 × 90 ft` Battlemap Chunks & `(cx, cy)` Addressing

Every playable battlemap chunk — handcrafted or procedurally generated — conforms to one immutable spatial envelope defined in `shared/world/world-chunks.js`:

| Constant / Helper | Value / Behavior | Purpose |
| --- | --- | --- |
| `CHUNK_WIDTH_FT` | `120` | Horizontal span in continuous Euclidean Feet (`x ∈ [0, 120]`) |
| `CHUNK_HEIGHT_FT` | `90` | Vertical span in continuous Euclidean Feet (`y ∈ [0, 90]`) |
| `EDGE_TRIGGER_MARGIN_FT` | `2.4` | Outer edge trigger margin (`triggerMargin = 2.4 + radiusFt`) |
| `EDGE_SPAWN_INSET_FT` | `5.5` | Arrival inset inside destination chunk (`spawnInset = 5.5 + radiusFt`) |
| `chunkKeyFromCoords(cx, cy)` | `(0, 0)` → `'tavern_unterwegs'`, others → `'chunk_<cx>_<cy>'` | Canonical bijective scene ID for any integer grid coordinate |
| `parseChunkCoordsFromSceneId(id)` | Returns `{ cx, cy }` or `null` | Inverse coordinate resolver shared by server & client |

Global coordinates relate linearly to chunk coordinates:

$$\text{worldX} = cx \cdot 120 + x_{\text{local}}, \qquad \text{worldY} = cy \cdot 90 + y_{\text{local}}$$

At `120 × 90 ft`, every chunk fits natural tabletop engagement distances (standard `60 ft` vision radii, `30–60 ft` ranged sightlines, and 4–5 full Strides end-to-end) while keeping preloaded painted bitmaps lightweight in browser memory.

---

## 2. The 5 Handcrafted Cohesive Battlemaps + Infinite Procedural Frontier

The world lattice is anchored on **`(0, 0)` The Wayfarer Tavern**, surrounded by **4 handcrafted, top-down cohesive cardinal neighbor battlemaps** whose artwork and trails align seamlessly across shared borders — plus an **infinite deterministic procedural frontier** for every coordinate outside the core cross.

```text
                            (0, -2) Procedural Frontier
                                        │
                      (-1, -1)   (0, -1) North Pine Ridge     (+1, -1)
                      Frontier ── & Ruined Watchtower (N) ── Frontier
                                        │
  (-2, 0) ── (-1, 0) West Forest ── (0, 0) The Wayfarer ── (+1, 0) East Woodland ── (+2, 0)
  Frontier   Brook & Bridge (W)      Tavern & Yard          Glade & Campfire (E)    Frontier
                                        │
                      (-1, +1)   (0, +1) South Forest Road    (+1, +1)
                      Frontier ── & Crossroads (S)         ── Frontier
                                        │
                            (0, +2) Procedural Frontier
```

### Core 5 Handcrafted Chunks (`HANDCRAFTED_CHUNKS_META`)

| Coord `(cx, cy)` | Scene ID | Name | Artwork Asset | Signature Landmarks, Seats & Inhabitants |
| :---: | --- | --- | --- | --- |
| **`(0, 0)`** | `tavern_unterwegs` | **The Wayfarer Tavern & Moonlit Courtyard** | `client/assets/maps/tavern_battlemap.png` | Main Hall, Back Study, 3 glass windows, 2 interactive doors, 17 solid furniture/courtyard obstacles, **22 sittable chairs/stools/bench**, 5 dynamic lights, Bram the Innkeeper, Lyra the Merchant (Settlement L4), Minka the Cat, Courtyard Goblin/Orc & Back Study Crypt Skeleton |
| **`(0, +1)`** | `chunk_0_1` | **South Forest Road & Crossroads** | `client/assets/maps/chunk_south_road.png` | Lantern-lit four-way woodland junction, Crossroads Signpost, Roadside Stone Lantern, mossy boulders, 2 sittable resting logs, Tarin the Road Warden, Roadside Goblin |
| **`(+1, 0)`** | `chunk_1_0` | **East Woodland Glade & Campfire** | `client/assets/maps/chunk_east_glade.png` | Mossy clearing with central Stone-Ringed Campfire, 3 carved runestones, **4 sittable campfire logs**, crackling firelight, Sera the Trail Singer, Glade Orc Raider |
| **`(-1, 0)`** | `chunk_-1_0` | **West Forest Brook & Stone Bridge** | `client/assets/maps/chunk_west_brook.png` | Arched cobblestone bridge with stone parapets, transparent water pools (`blocksMovement: true, blocksSight: false`), brass post lantern, 2 resting perches, Pebble the Whiskered (Peaceful Bridge Cat), Brookside Raider |
| **`(0, -1)`** | `chunk_0_-1` | **North Pine Ridge & Ruined Watchtower** | `client/assets/maps/chunk_north_ridge.png` | **7 sight-blocking stone ruin walls** forming an octagonal watchtower with an open `8 ft` south archway (`x: 56..64, y: 59`), glowing iron brazier, 2 stone perches, Kaelen the Ridge Watcher, Watchtower Skeleton |

### Infinite Deterministic Procedural Frontier (`generateProceduralChunkScene`)

Any coordinate outside the 5 handcrafted core chunks (e.g., `(2, 0)`, `(1, 1)`, `(-3, 4)`) is synthesized on demand by `generateProceduralChunkScene(cx, cy, worldSeed = 424242)`:

- **Deterministic Seeding:** Uses `hashChunkSeed(cx, cy, worldSeed)` and a Mulberry32 PRNG (`createDeterministicRng`) so server and client always derive the exact same chunk geometry, light positions, seats, and creatures for a given `(cx, cy)`.
- **Biome Themes & Naming:** Selects from cohesive woodland terrain sets and generates region names (`Whispering Pines`, `Mossglen Crossing`, `Mistwood Hollow`, `Old Stone Trail`, `Highland Clearing`) annotated with `(cx, cy)`.
- **Guaranteed Corridor Clearance:** Corner pines and interior boulders are strictly positioned away from all four cardinal arrival bands and `safeSpawn (60, 45)`. Each frontier chunk includes a warm flickering camp lantern or brazier, 2 sittable resting perches, a hostile frontier encounter (`Frontier Goblin Scout`, `Wildwood Orc Raider`, or `Ruinbone Sentry`), and a probabilistic wandering traveler or woodland cat.

---

## 3. Automatic N/S/E/W Edge Transitions & Crossfade

Walking to any edge of a `120 × 90 ft` chunk seamlessly transitions the adventurer into the neighboring chunk without loading modals or lost combat state:

1. **Edge Detection (`getNeighborChunkTransition`):** When an actor's position crosses within `triggerMargin = EDGE_TRIGGER_MARGIN_FT + radiusFt` (`4.9 ft` for standard `2.5 ft` Medium tokens) of a North, South, West, or East border:
   - **North (`y <= triggerMargin`):** Transitions to `(cx, cy - 1)` at `spawnY = 90 - 5.5 - r` (`82.0 ft`).
   - **South (`y >= 90 - triggerMargin`):** Transitions to `(cx, cy + 1)` at `spawnY = 5.5 + r` (`8.0 ft`).
   - **West (`x <= triggerMargin`):** Transitions to `(cx - 1, cy)` at `spawnX = 120 - 5.5 - r` (`112.0 ft`).
   - **East (`x >= 120 - triggerMargin`):** Transitions to `(cx + 1, cy)` at `spawnX = 5.5 + r` (`8.0 ft`).
2. **Lateral Safety Clamping & Anti-Bounce:** Lateral arrival coordinates are clamped to `x ∈ [22, 98]` and `y ∈ [18, 72]`, ensuring arrivals land inside open road/trail corridors well beyond the `4.9 ft` trigger margin so residual movement never bounces a token back across the seam.
3. **Authoritative Shard Handoff:** `ShardManager` instantiates the destination chunk shard on demand if not yet resident, moves the player entity cleanly (clearing any seated posture while preserving HP, Action Pips, MAP, and conditions), sends a `SCENE_SNAPSHOT` for the new chunk, and notifies neighbors via `WORLD_DELTA`.
4. **Smooth Visual Crossfade & Preloading:** `client/js/canvas-engine.js` preloads all 5 core battlemap artworks on boot and triggers `triggerChunkCrossfade(label)` (`_chunkFadeAlpha = 0.85` smooth decay) with a subtle biome/coordinate toast. You can also jump straight to any chunk `(cx, cy)` using the **Seamless Chunk World Navigator** in the **`F3` → World & FoW** tab.

---

## 4. 5-Level Globe-to-Battlemap LOD Pyramid (`LOD 0 → LOD 4`)

Beyond local chunk streaming, `shared/world/lod-system.js` and `shared/world/world-generator.js` power a deterministic planetary World Globe backed by the equirectangular world atlas (`client/assets/maps/world_globe_albedo.png`) and 3D fBm terrain sampling (`sampleWorldAtUV`) across **12 biomes** and **4 world scale presets** (`compact` 400 mi, `standard` 1200 mi, `epic` 2400 mi, `titan` 4000 mi).

| LOD Level | ID | Display Name | Zoom Range | Spatial Unit Scale |
| :---: | --- | --- | :---: | --- |
| **`LOD 0`** | `globe` | **3D World Globe** | `0.10 – 0.65` | Planetary Globe (Miles) |
| **`LOD 1`** | `continent` | **Continent Atlas** | `0.65 – 2.00` | Continent (`100 mi`) |
| **`LOD 2`** | `region` | **Region & Trade** | `2.00 – 5.50` | Region (`25 mi`) |
| **`LOD 3`** | `local` | **Local Terrain** | `5.50 – 12.0` | Local (`5 mi`) |
| **`LOD 4`** | `battle` | **Gridless Tactical Map** | `12.0 – 40.0` | Tactical Battlemap (Feet) |

- **1:1 Continent Continuity:** Battlemap anchors sit at exact `(u, v)` coordinates on the globe texture (with the primary **Wayfarer Tavern** anchored at `(0.742, 0.365)` in the Silvercrest Woodlands on the Eastern Continent, alongside expandable anchors in Frostcrater Ruins, Sundune Oasis, Ashen Bastion, and Silvercrest Trail).
- **Portal Zoom Detection:** Zooming deep from `LOD 3` into `LOD 4` calls `findNearestBattleMapAnchor(world, u, v, maxDistUV = 0.05)` to drop straight into the anchored `120 × 90 ft` tactical battlemap.
- **Custom `WorldPack v1` Support:** Passing a `custom-image` WorldPack to `generateWorld(...)` (or activating one via `/api/world/packs/:id/activate`) replaces the entire planetary atlas, settlements, roads, pins, and battlemap anchors without restarting the server.

---

## Related Pages

- [[Day/Night Atmospheric Filter|Day-Night-Atmospheric-Filter]] — How every chunk's light sources interact with the 24-hour sky color grade.
- [[Fog of War & Collision Boxes|Fog-of-War-and-Collision-Boxes]] — Per-object collision geometry and seats across chunks.
- [[Contributing & Modding|Contributing-and-Modding]] — Step-by-step guide to creating new `120 × 90 ft` chunks and `WorldPack v1` worlds.
