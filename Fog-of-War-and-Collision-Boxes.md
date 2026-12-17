# Fog of War, Windows, Collision Boxes & Sittable Props

**Primary Modules:** `shared/world/fog-of-war.js`, `shared/world/tavern-map.js`, `shared/world/world-chunks.js`, `client/js/debug-hud.js`  
**Verification Suite:** `tests/tavern-fow-boundaries.test.js`

VTTMMORPG implements exact Euclidean **2D visibility raycasting**, **3-state Standard Fog of War**, **oblique glass window viewing frustums**, **per-object collision hitboxes**, **interactive sittable furniture**, and a live **`F3` Collision & FoW Diagnostic Hover Inspector** — all executing from the same isomorphic geometry engine on both server and browser.

---

## 1. 3-State Standard Fog of War (`FOG_STATE`)

Every battlemap tracks exploration per cell using three canonical tiers exported by `shared/world/fog-of-war.js`:

| State Constant | Value | Visual Behavior | Token Visibility |
| --- | :---: | --- | --- |
| `FOG_STATE.UNEXPLORED` | `0` | Solid opaque dark shroud — areas the character has never seen | All tokens hidden |
| `FOG_STATE.EXPLORED` | `1` | Dimmed memory shroud — previously visited rooms and corridors remain recognizable | Dynamic enemy tokens concealed until LoS is re-established |
| `FOG_STATE.VISIBLE` | `2` | Full crisp visibility inside the live endpoint-raycast visibility polygon | All tokens, combat telegraphs & interactive objects visible |

### Razor-Sharp Endpoint Raycasting (`computeAccurateVisibilityPolygon`)

Rather than casting coarse fixed-angle rays that jitter along wall corners, `computeAccurateVisibilityPolygon(originX, originY, maxRangeFt, walls)` casts precision triplets `(angle - 0.0005, angle, angle + 0.0005)` toward **every wall, closed door, and window endpoint**, plus analytical segment-vs-vision-circle intersection points (`segmentCircleIntersections`), sorted strictly in `[0, 2π)` angular order.

### Canonical Boundary Occlusion Channels (`BOUNDARY_TYPES`)

| Boundary Type | `blocksMovement` | `blocksSight` | `blocksLight` | `blocksLoE` | Notes |
| --- | :---: | :---: | :---: | :---: | --- |
| **`wall`** | Yes | Yes | Yes | Yes | Solid masonry/timber walls (e.g., Tavern outer walls, North Ridge octagonal ruin walls) |
| **`door`** | Dynamic | Dynamic | Dynamic | Dynamic | Blocks movement & sight when `open: false`; clickable or toggled via `DOOR_TOGGLE` |
| **`window`** | **Yes** | **No** | **No** | Yes | Solid glass pane — blocks movement while permitting exact oblique sightlines |
| **`furniture`** | **Yes** | **No** | **No** | No | Tables, bar counters, crates, hearth — smooth collision sliding without blocking vision |
| **`pillar`** | Yes | Yes | Yes | Yes | Full-height structural columns blocking both movement and sight |
| **`hazard`** | No | No | No | No | Non-blocking floor triggers |

---

## 2. Accurate Oblique Glass Window Viewing Frustums

Because glass windows set `blocksMovement: true` and `blocksSight: false` while the flanking masonry wall segments on either side remain sight-blocking (`blocksSight: true`), endpoint raycasting naturally generates **physically accurate oblique viewing cones** through every window opening:

- **Wayfarer Tavern Windows (`shared/world/tavern-map.js`):**
  - `win-tav-south-west` (`x: 21.8..30.8, y: 61.2`) — overlooks the Goblin Marauder patrolling outside the southwest courtyard.
  - `win-tav-south-east` (`x: 67.8..76.8, y: 61.2`) — overlooks the southeast moonlit yard.
  - `win-tav-east` (`x: 88.8, y: 18.0..26.8`) — looks out from the Back Study toward the Orc Raider on the east woodland path.
- **Angle-Dependent Sightlines:** Standing directly inside a window yields a wide outdoor viewing fan; stepping obliquely to the side narrows the visible exterior wedge strictly along the wall jamb edges, hiding tokens outside the geometric frustum until the player repositions or opens a door.
- **Closed Doors Block Everything:** Meanwhile, the closed `door-tav-office` (`Back Study Door`) completely conceals the Crypt Skeleton inside until a player clicks the door badge to open it.

---

## 3. Per-Object Collision Box Schema

Every physical prop across all chunks carries an explicit, inspectable collision descriptor returned by `getSceneCollisionBoxes(scene)` and hit-tested via `hitTestCollisionBox(scene, xFt, yFt)`:

```js
{
  id: 'obs-table-sw',
  label: 'Southwest Oak Table',
  kind: 'table',
  category: 'table',               // 'counter' | 'table' | 'hearth' | 'prop' | 'tree' | 'rock' | 'water' | 'chair' | 'bench'
  shape: 'circle',                 // 'rect' | 'circle'
  x: 29.2,
  y: 50.8,
  r: 4.4,
  radiusFt: 4.4,
  sittable: false,
  blocksMovement: true,
  blocksSight: false,
  collisionBox: { shape: 'circle', x: 29.2, y: 50.8, r: 4.4 }
}
```

### Sub-Stepped Anti-Tunneling Movement (`resolveBoundaryCollision`)

Both client prediction (`client/js/canvas-engine.js`) and authoritative server movement (`server/mmo/shard-manager.js`) run the exact same `resolveBoundaryCollision` solver:

- Breaks long movement vectors into sub-steps so fast tokens (`34 ft/s`) can never tunnel through thin walls, closed doors, or window panes.
- Resolves circle-vs-segment and circle-vs-AABB/circle collisions iteratively with smooth tangent sliding around oak tables, bar counters, bridge parapets, trees, and boulders.
- Enforces scene boundaries and supports `/unstuck` recovery via `findSafeUnstuckPosition` if an admin or test intentionally forces a token inside geometry.

---

## 4. 22 Sittable Tavern Seats + World Campfire Logs & Perches

Characters can take a seat throughout the world using the unified seat schema (`sittable: true`, `seatPos: { x, y }`, `seatFacingRad`, `blocksMovement: false`, `blocksSight: false`):

### Wayfarer Tavern Seating Inventory (`TAVERN_SEATS` — 22 Seats Total)

| Group | Count | IDs & Layout | Facing Behavior |
| --- | :---: | --- | --- |
| **Bar Stools** | **6** | `seat-stool-1` .. `seat-stool-4` (front bar) + `seat-stool-5`, `seat-stool-6` (east side bar) | Faces North (`-1.57 rad`) or West (`3.14 rad`) toward Innkeeper Bram |
| **Main Hall Table Chairs** | **13** | SW Table (3), Center-West Table (3), Center-East Table (3), SE Table (4) | Each chair aligns directly toward its oak table center |
| **Back Study Desk Chairs** | **2** | `seat-study-n`, `seat-study-s` | Faces North/South across the Writing Desk |
| **Oak Hall Bench** | **1** | `seat-hall-bench` (`rect` `9.6 × 3.6 ft` at `(76.2, 34.4)`) | Faces South into the Main Hall |

### Additional World Chunk Seats

- **East Woodland Glade (`chunk_1_0`):** **4 sittable campfire logs** (`seat-eg-log-ne-1/2`, `seat-eg-log-sw-1/2`) angled directly around the crackling central Stone-Ringed Campfire.
- **South Forest Road (`chunk_0_1`):** **2 mossy resting logs** (`seat-sr-log-nw`, `seat-sr-log-sw`).
- **West Forest Brook (`chunk_-1_0`):** **2 bank resting perches** (`seat-wb-bank-ne`, `seat-wb-bank-sw`).
- **North Pine Ridge (`chunk_0_-1`):** **2 watchtower stone perches** (`seat-nr-stone-w`, `seat-nr-stone-e`).
- **Procedural Frontier Chunks:** **2 camp perches** (resting log + stone perch) generated beside every frontier campfire/lantern.

### Sit & Stand Interaction Flow

1. Hovering near any seat (`findNearestSeat` within `2.4 ft` of cursor) highlights the seat and shows a compact **`🪑 Sit`** prompt chip.
2. Clicking the seat sends `MSG.SIT_CHAIR { seatId }` over WebSocket.
3. The server validates availability, snaps the player token onto `seatPos`, aligns facing to `seatFacingRad`, tags `seatedOn` / `seatedLabel`, and broadcasts an incremental `WORLD_DELTA` (`partial: true`) so every player sees the seated character immediately without flicker.
4. Issuing any movement input (`WASD` or click-to-move) or triggering a combat skill stands the character back up automatically.

---

## 5. Interactive `F3` Collision Hitbox & FoW Diagnostic Hover Inspector

Press **`F3`** and open the **🌍 World & FoW** tab to toggle live visual overlays directly on the 60-FPS battlemap canvas:

| Checkbox Toggle | Overlay Key | Visual Diagnostic Output |
| --- | --- | --- |
| **🎯 Interactive Hitbox & Collision Inspector** | `showCollisionInspector` | Draws every wall, window, door, solid obstacle, and sittable prop with color-coded geometry; **hovering any object** highlights it in glowing gold and pops a live floating tooltip displaying its `id`, `label`, `category`, exact `rect`/`circle` coordinates in Feet, `blocksMovement`, `blocksSight`, and `sittable` status! |
| **🌫️ Fog of War 3-State Diagnostic Layer** | `showFogDiagnostic` | Overlays the raw `FOG_STATE` exploration grid cells (`0 = Unexplored`, `1 = Explored`, `2 = Active Visible`) |
| **🧱 Basic Wall & Furniture Outlines** | `showBoundaries` | Renders clean boundary outlines for walls, closed/open doors, windows, and obstacles |
| **📏 10-ft Reference Lines** | `showFeetGrid` | Draws crisp `10 ft` spatial measurement guides across the `120 × 90 ft` chunk |
| **⚔️ 5-ft Melee Reach Rings** | `showReachRings` | Displays tactical `5 ft` melee reach bands around tokens |
| **🔦 2D Visibility Rays** | `showVisibilityRays` | Visualizes the live endpoint-raycast fan radiating from the active character through doors and windows |

---

## Related Pages

- [[Day/Night Atmospheric Filter|Day-Night-Atmospheric-Filter]] — Atmospheric lightmap pass rendered directly beneath Fog of War.
- [[Seamless World Chunks & LODs|Seamless-World-Chunks-and-LODs]] — How walls, obstacles, and seats are structured across all 5 core chunks and the procedural frontier.
- [[Real-Time Combat System|Realtime-Combat-System]] — How LoS and closed doors govern melee swings and Monster AI aggro.
