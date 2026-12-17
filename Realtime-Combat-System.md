# Real-Time Combat System

**Primary Module:** `shared/pf2e/realtime-combat.js`  
**Verification Suite:** `tests/realtime-combat.test.js`  
**Rules Foundation:** 100% Open Pathfinder 2E (Remaster) Mechanics (ORC Licensed Material)

Traditional turn-based initiative locks an entire battlemap while one participant decides their actions — which breaks down immediately in shared MMO shards with dozens or hundreds of concurrent adventurers. **VTTMMORPG** preserves PF2e's tactical depth (**3-Action Economy**, **Multiple Attack Penalty**, **Four Degrees of Success**, **Flanking**, **Raise Shield + Shield Block**, and **Frightened**) inside a **simultaneous 20 Hz real-time simulation (`dtSec = 0.05`)** operating in continuous Euclidean Feet.

---

## 1. Regenerating 3-Action Pip Economy

Instead of discrete 6-second turn locks, every combatant maintains a continuous **3-Pip Action Pool** governed by `RT_CONFIG`:

| Constant | Value | Tactical Role |
| --- | --- | --- |
| `maxPips` | `3` | Mirrors the iconic PF2e 3-Action budget |
| `pipRegenSec` | `1.6 s` | Refills `1` Action Pip every `1.6 s` (`4.8 s` empty-to-full) |
| `gcdSec` | `0.20 – 0.35 s` | Short global animation lock preventing single-frame macro bursts |
| `reactionCooldownSec` | `5.0 s` | Governs automatic defensive reactions (`Shield Block`) |
| `playerSpeedFtPerSec` | `34 ft/s` | Responsive gridless movement for dodging ground telegraphs |
| `monsterSpeedFtPerSec` | `15 ft/s` | Collision-safe pursuit speed for hostile creatures |

### Real-Time Action Kit (`RT_SKILLS`)

| Hotkey | Skill ID | Display Name | Cost | Range / Arc | Attack (MAP)? | Mechanical Effect |
| :---: | --- | --- | :---: | --- | :---: | --- |
| `1` | `strike` | **Strike** | 1 Pip | `8.5 ft` / `115°` | **Yes** | Fast frontal melee arc strike (`1×` weapon damage, `2×` on Critical Success). |
| `2` | `cleave` | **Power Cleave** | 2 Pips | `10.5 ft` / `170°` | **Yes** | Wide sweeping arc adding `+1` weapon damage die to every foe hit inside the arc. |
| `3` | `shield` | **Raise Shield** | 1 Pip | Self (`4.5 s`) | No | `+2` circumstance bonus to AC; auto-triggers **Shield Block** (`-Hardness`, default `5`) on hit when reaction is ready. |
| `4` | `demoralize` | **Demoralize** | 1 Pip | `30 ft` LoS (`6.0 s`) | No | Intimidation vs. Will DC: inflicts **Frightened 1** (Success) or **Frightened 2** (Critical Success). |
| `5` | `surge` | **Battle Surge** | 2 Pips | `15 ft` AoE LoS | No | Heals the caster and all visible allies within `15 ft` for `1d8+4` HP. |

Because non-attack skills (`Raise Shield`, `Demoralize`, `Battle Surge`) do **not** increment MAP, weaving defense, debuffs, and positioning between Strikes mirrors authentic tabletop PF2e action economy.

---

## 2. Rolling 4.5-Second PF2e MAP Window

In turnless real-time combat, Multiple Attack Penalty operates on a **rolling `4.5 s` decay window (`RT_CONFIG.mapWindowSec`)**:

1. Every attack skill (`skill.isAttack === true`) reads the live penalty via `getMapPenalty(rt.mapCount, rt.agile)` (backed by `computeMAP` in `shared/pf2e/math.js`):
   - **Standard Weapons:** `0` (1st attack) → `-5` (2nd attack) → `-10` (3rd+ attack)
   - **Agile Weapons:** `0` (1st attack) → `-4` (2nd attack) → `-8` (3rd+ attack)
2. Executing an attack increments `rt.mapCount` and refreshes `rt.mapDecaySec = 4.5`.
3. Every 20 Hz tick decrements `rt.mapDecaySec` by `0.05 s`. Once `rt.mapDecaySec` reaches `0`, `rt.mapCount` resets cleanly to `0`.

Players can choose between rapid burst combos at escalating penalties (`0 → -5 → -10`) or disciplined tempo (`Strike` → `Raise Shield` / `Demoralize` → sidestep → `Power Cleave` after MAP resets).

---

## 3. Exact PF2e-ORC Math, Flanking & Shield Block

Every player and monster attack resolves through exact PF2e Remaster arithmetic:

$$\text{Attack Total} = \text{d20} + \text{attackBonus} + \text{MAP} - \text{attackerFrightened}$$

$$\text{Effective AC} = \text{baseAC} + \text{shieldBonus}\ (+2\text{ if raised}) - \text{flankingPenalty}\ (-2\text{ if Off-Guard}) - \text{targetFrightened}$$

- **Continuous Gridless Arc Hit Detection (`isPointInAttackArc`):** Performs exact circle-vs-circular-sector intersection against the target's physical `radiusFt` (default `2.5 ft`), checking reach distance, arc half-angle, and closest distance to both sector edge rays.
- **Line of Sight Enforcement (`isPointVisible`):** Solid walls and closed doors block melee swings, `Demoralize`, `Battle Surge` healing, and monster aggro.
- **Geometric Flanking (`-2` Off-Guard):** Whenever an alive ally stands within `10 ft` of the target on the opposite side ($\cos\theta \le -0.5$, i.e., $\ge 120^\circ$ angular separation around the defender), the defender automatically receives the `-2` Off-Guard penalty to AC.
- **Four Degrees of Success (`evaluateDegreeOfSuccess`):**
  - **Critical Success** (`total >= AC + 10`, or upgraded by Natural 20): `2×` rolled damage.
  - **Success** (`total >= AC`): `1×` rolled damage.
  - **Failure / Critical Failure:** `0` damage (`MISS` / `CRIT MISS`).
- **Automatic Shield Block Reaction:** If a struck defender has `shieldUpSec > 0` and `reactionCd <= 0`, incoming damage is immediately reduced by `shieldHardness` (default `5`), emitting `SHIELD BLOCK -5` floating text and starting the `5.0 s` reaction cooldown while keeping the `+2` AC circumstance bonus active for the rest of `shieldUpSec`.

---

## 4. Crimson Ground Telegraphs & Autonomous 20 Hz Monster AI

Hostile tokens (`disposition === 'hostile'`) execute a server-authoritative state machine inside `stepRealtimeShard(scene, entitiesList, dtSec, nowMs, rng)`:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Chase: Alive player within 36 ft & clear LoS
    Chase --> Windup: Distance <= 7.5 ft & pips >= 1
    Chase --> Return: Target lost or blocked by wall/door
    Chase --> Leash: Distance from home > 52 ft
    Windup --> Engaged: 0.85 s elapsed → Resolve strike or DODGED!
    Engaged --> Windup: Target in melee & pips >= 1
    Engaged --> Chase: Target moves > 7.2 ft away
    Return --> Idle: Within 2 ft of home anchor
    Leash --> Idle: Within 3 ft of home anchor
    Idle --> Dead: HP reaches 0
    Chase --> Dead: HP reaches 0
    Windup --> Dead: HP reaches 0 (telegraph cancelled)
    Dead --> Idle: 18 s respawn timer completes at home anchor
```

### Tactical Guarantees & Counterplay

1. **Zero Wallhack Aggro:** Monsters detect the nearest alive player within `36 ft` strictly through `isPointVisible(m.x, m.y, p.x, p.y, 36, scene.walls)`. For example, the Crypt Skeleton inside the Wayfarer Tavern's Back Study remains completely `Idle` until a player opens the Back Study Door.
2. **Readable Crimson Ground Telegraphs:** Entering melee range (`<= 7.5 ft`) with `>= 1` pip locks the monster's facing direction and initiates a **`0.85 s` windup** (`rangeFt: 8.5`, `arcDeg: 110`). Clients receive live telegraph progress payloads `{ id, entityId, x, y, angleRad, rangeFt, arcDeg, progress, color }` and render a smoothly filling crimson cone on the ground.
3. **Active Skill-Based Counterplay:** During the `0.85 s` windup, players can:
   - **Sidestep or kite** out of the crimson cone → the strike whiffs and pops **`DODGED!`** floating text.
   - **Press `3` (`Raise Shield`)** → gain `+2` AC and trigger `Hardness 5` Shield Block mitigation.
   - **Interrupt by defeating the monster** → immediately cancels the active telegraph.
4. **Leashing, Respawns & Out-of-Combat Recovery:**
   - Monsters kited beyond `52 ft` from their spawn anchor leash cleanly back home.
   - Defeated monsters respawn at `(homeX, homeY)` after `18 s`.
   - Defeated players auto-revive at `scene.safeSpawn` after `6 s`.
   - Alive players idle out of combat (`>= 5 s`) regenerate `2 HP/s` passively.

---

## 5. Performance Benchmark & Combat Lab

`stepRealtimeShard` uses a single-pass $O(N)$ timer/partition loop and squared-distance pre-culling before LoS ray tests. On the full `120 × 90 ft` Wayfarer Tavern scene (17 wall/door/window segments + 17 furniture/terrain obstacles), **100 concurrent players + 20 active monsters** tick in **~0.18 ms/tick** — under 1% of the 50 ms 20 Hz budget.

In addition to live 20 Hz combat, the **`F3` → Combat Lab** tab exposes a deterministic PF2e Combat Simulator (`shared/pf2e/combat-engine.js`) with 5 presets (`tavern-skirmish`, `goblin-ambush`, `duel-1v1`, `crypt-undead`, `boss-owlbear`), forced Natural 20 / Natural 1 overrides, and **100× Monte-Carlo balance runs**.

---

## Related Pages

- [[Fog of War & Collision Boxes|Fog-of-War-and-Collision-Boxes]] — Line-of-Sight raycasting, closed doors, and obstacle collision physics.
- [[Character Creation & ORC Rules|Character-Creation-and-ORC-Rules]] — Derived AC, attack bonuses, conditions, and Degrees of Success math.
- [[Architecture Overview|Architecture-Overview]] — 20 Hz server tick loop and `RT_VFX` / `WORLD_DELTA` WebSocket packets.
