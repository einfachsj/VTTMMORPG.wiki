# Character Creation & ORC-Licensed PF2e Rules

**Primary Modules:** `shared/pf2e/*` (16 isomorphic modules), `client/js/character-creator.js`, `client/js/character-sheet.js`, `client/js/token-renderer.js`  
**Verification Suites:** `tests/pf2e-math-conditions.test.js`, `tests/pf2e-validator.test.js`, `tests/pf2e-combat-sim.test.js`

VTTMMORPG implements faithful **Pathfinder 2E (Remaster) open game mechanics** strictly under the **Open RPG Creative (ORC) License v1.0** (`ORC_NOTICE.md`), combining a fullscreen modular Character Creator with a proactive **Strict Rule Coach** and mandatory server-side validation that guarantees **zero illegal rule overlaps**.

---

## 1. Fullscreen Modular Character Creator & Studio Tokens

The fullscreen Character Creator (`client/js/character-creator.js`) guides players cleanly through authentic **ABC+D** character construction from **Level 1 to Level 20** with real-time derived stat previews and live studio token compositing:

| Rules Catalog | Module | Live Content Count | Details |
| --- | --- | :---: | --- |
| **Ancestries & Heritages** | `shared/pf2e/ancestries.js` | **16 Ancestries** | Human, Elf, Dwarf, Orc, Tengu, Goblin, Halfling, Gnome, Leshy, Catfolk, Kobold, Lizardfolk, Hobgoblin, Ratfolk, Fetchling, Kitsune — each with Heritages, Size, Speed, Vision (`Normal`, `Low-Light`, `Darkvision`), and Ancestry Attribute Boosts/Flaws |
| **Backgrounds** | `shared/pf2e/backgrounds.js` | **32 Backgrounds** | Dual attribute boost choices, trained skill, Lore skill, and starting background skill feat |
| **Classes** | `shared/pf2e/classes.js` | **23 Classes** | Full Remaster Level 1–20 progressions (Martial, Hybrid, Full Caster, Alchemist, Kineticist) with Key Attributes, Subclasses, Proficiencies, and Spellcasting Traditions |
| **Core Skills & Actions** | `shared/pf2e/skills.js` | **16 Core Skills + Lore** | Acrobatics through Thievery + custom Lore skills, with 15 automated Skill Actions |
| **Feats & Prerequisite AST** | `shared/pf2e/feats.js` | **88 Feats** | Ancestry, Class, Skill, General, and Archetype Dedication feats with structured prerequisite validation and 2-feat Dedication locks |
| **Spells (4 Traditions)** | `shared/pf2e/spells.js` | **41 Spells** | Strictly partitioned across `Arcane`, `Divine`, `Occult`, and `Primal` traditions with ranks, saves, and heightening |
| **Equipment, Runes & Bulk** | `shared/pf2e/equipment.js` | **55 Items** | Weapons, Armor, Shields, Consumables, Gear, and Fundamental/Property Runes with etching validation |
| **Conditions Catalog** | `shared/pf2e/conditions.js` | **49 Conditions** | Automated condition DAG (`Off-Guard`, `Frightened`, `Clumsy`, `Enfeebled`, `Drained`, `Stupefied`, `Slowed`, `Quickened`, `Stunned`, `Prone`, `Grabbed`, `Restrained`, `Sickened`, `Dazzled`, `Concealed`, `Hidden`, `Undetected`, `Unconscious`, `Dying`, `Wounded`, `Doomed`, `Persistent Damage`, etc.) |
| **Bestiary** | `shared/pf2e/bestiary.js` | **20 Stat Blocks** | Open fantasy adversaries and encounter presets |

### Live Modular Paper-Doll & 3D-Bezel Token Rendering (`client/js/token-renderer.js`)

As players customize their character in the Creator, the live preview composites:
- **Ancestry Body Silhouette & Portrait** scaled by ancestry stature (`shoulders`, `heightScale`) over a unified studio backdrop (`token_backdrop_base.png`).
- **Modular Appearance Parts:** 6 Cloak colors, 5 Outfit/Armor trims, 5 Headgear options, 5 Weapon emblems, and 4 optional Auras.
- **3D-Rendered Token Bezels:** Standard (`frame_normal.png`) and Premium animated shimmer (`frame_premium.png`) frames, paired with unified disposition color rings (`Player`, `NPC`, `Hostile`, `Peaceful`).

---

## 2. Core PF2e-ORC Math: Four Degrees of Success & Non-Stacking Modifiers

Implemented purely and deterministically in `shared/pf2e/math.js` and `shared/pf2e/constants.js`:

### Four Degrees of Success (`evaluateDegreeOfSuccess`)

Every d20 check (`Attack`, `Saving Throw`, `Skill Check`, `Perception`) evaluates against a target DC:

1. **Base Degree from Total vs. DC:**
   - `total >= DC + 10` → **Critical Success** (`3`)
   - `total >= DC` → **Success** (`2`)
   - `total <= DC - 10` → **Critical Failure** (`0`)
   - Otherwise → **Failure** (`1`)
2. **Natural 20 / Natural 1 Shift:**
   - Rolling a **Natural 20** upgrades the degree by **one step** (e.g., a Failure becomes a Success — *not* an automatic Critical Success if the total was still below DC!).
   - Rolling a **Natural 1** downgrades the degree by **one step**.

### Typed Modifier Non-Stacking (`resolveModifiers`)

Bonuses and penalties carry one of four canonical types (`circumstance`, `item`, `status`, `untyped`):

- **Typed Bonuses (`circumstance`, `item`, `status`):** Only the **highest** bonus of each type applies; smaller same-type bonuses are automatically marked `suppressed` in the breakdown audit trail (e.g., `+1` status and `+2` status yield `+2` total, with 1 suppressed).
- **Typed Penalties (`circumstance`, `item`, `status`):** Only the **worst (most negative)** penalty of each type applies.
- **`untyped` Penalties:** Always stack (for example, Multiple Attack Penalty stacks freely with typed penalties like Frightened's `status` penalty).

### Conditions Dependency Graph (`shared/pf2e/conditions.js`)

The 49-condition catalog models nested condition implications and modifier projections automatically:
- **Value-Based Conditions** (`Frightened N`, `Clumsy N`, `Enfeebled N`, `Drained N`, `Stupefied N`) apply exact typed status penalties across checks, saves, AC, and DCs without double-counting against other status penalties.
- **Implied Conditions** (such as `Grabbed` / `Prone` / `Restrained` / `Unconscious` imposing `Off-Guard` or action restrictions) resolve cleanly inside `computeCharacterStats` (`shared/pf2e/character-engine.js`).

---

## 3. Proactive Rule Coach & Mandatory `HTTP 422` Server Validation

`shared/pf2e/validator.js` runs **identically in the browser and on the server**, enforcing zero rule overlaps at both layers:

- **Proactive UI Rule Coach:** Greys out or flags illegal selections in real time inside the Character Creator, explaining *why* an option is disallowed and offering one-click auto-fixes.
- **Authoritative Server Guard (`POST /api/characters` & `POST /api/characters/validate`):** Every character save passes through `validateCharacter(char)` on the server. Any invalid payload is rejected with **`HTTP 422 Unprocessable Entity`** and structured violation details — preventing tampered client requests from creating illegal builds.

### 12-Case Rule Coach Torture Suite (`runRuleCoachTortureSuite`)

Runnable live inside **`F3` → Rule Coach**, via `GET /api/characters/debug/torture-suite`, and in `npm test` (`tests/pf2e-validator.test.js`):

| Case ID | Scenario Verified | Expected Result |
| :---: | --- | --- |
| `TC-01` | Valid Level-1 Human Fighter baseline build | **PASS** (0 errors) |
| `TC-02` | Fighter attempts to select an Arcane Wizard spell (`Fireball`) | **BLOCKED** |
| `TC-03` | Fighter attempts to take a Rogue-exclusive feat (`Twin Feint`) | **BLOCKED** |
| `TC-04` | Hobgoblin attempts to select a Goblin-exclusive heritage (`Charhide Goblin`) | **BLOCKED** |
| `TC-05` | Duplicate attribute boost in Step D (`STR + STR`) | **BLOCKED** |
| `TC-06` | Illegal Key Attribute (`Fighter` with `INT`) | **BLOCKED** |
| `TC-07` | Wizard attempts to learn a Primal spell (`Heal`) — Tradition Lock | **BLOCKED** |
| `TC-08` | Level-1 character attempts to take a Level-4 feat (`Slam Down`) | **BLOCKED** |
| `TC-09` | 2-Feat Dedication Lock violation (`Medic` + `Sentinel` without 2 Medic feats) | **BLOCKED** |
| `TC-10` | Starting wealth budget exceeded (`> 15 gp` at Level 1) | **BLOCKED** |
| `TC-11` | Property rune etched without a required Potency rune | **BLOCKED** |
| `TC-12` | Missing mandatory subclass for Barbarian | **BLOCKED** |

---

## 4. 100% ORC License Compliance

VTTMMORPG maintains strict legal separation documented in [`ORC_NOTICE.md`](https://github.com/einfachsj/VTTMMORPG/blob/main/ORC_NOTICE.md):

- **Software Code:** Licensed under the **MIT License** (`LICENSE`).
- **Open Tabletop Rules (`shared/pf2e/`):** Setting-neutral Pathfinder 2E Remaster mechanics derived from *Pathfinder Player Core*, *Player Core 2*, *GM Core*, and *Monster Core* under the **ORC License v1.0**.
- **Zero Third-Party Product Identity / Reserved Material:** Zero proprietary campaign setting lore, zero proprietary deities or geography, zero official third-party iconic hero presets, and zero third-party artwork or verbatim adventure text. Every automated release run (`npm run export:github`) scans the entire codebase to verify 0 violations.

---

## Related Pages

- [[Real-Time Combat System|Realtime-Combat-System]] — How derived character stats drive 20 Hz real-time combat.
- [[Economy, Escrow & Trading|Economy-Escrow-and-Trading]] — Equipment pricing, Bulk & Encumbrance, and starting wealth rules.
- [[Contributing & Modding|Contributing-and-Modding]] — Adding new ORC-compliant ancestries, classes, feats, and spells.
