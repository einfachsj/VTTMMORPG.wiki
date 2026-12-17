# Economy, Dual-Lock Escrow & Trading

**Primary Modules:** `shared/pf2e/economy-engine.js`, `shared/pf2e/equipment.js`, `server/mmo/trade-market.js`, `client/js/trade-economy-ui.js`  
**Verification Suite:** `tests/pf2e-economy-trade.test.js`

VTTMMORPG implements an authentic, exploit-proof **Pathfinder 2E (Remaster) MMO economy** combining strict integer copper-piece accounting, Bulk & Encumbrance rules, Settlement Level availability, Dual-Lock Anti-Dupe P2P Escrow, a Regional Auction House with live OHLC/VWAP price charts, Earn Income, and Remaster Crafting.

---

## 1. Integer Copper-Piece (`cp`) Currency & Bulk / Encumbrance

To guarantee zero floating-point rounding drift across thousands of market orders and trades, all coin balances and item prices are computed strictly in **integer copper pieces (`cp`)**:

| Coin Denomination | Canonical Value (`COIN_VALUES_CP`) | Helper Functions (`shared/pf2e/economy-engine.js`) |
| :---: | :---: | --- |
| `1 cp` | `1 cp` | `coinsToCp({ pp, gp, sp, cp })` — converts coin object into total integer `cp` |
| `1 sp` | `10 cp` | `cpToCoins(totalCp)` — normalizes integer `cp` back into `{ pp, gp, sp, cp }` |
| `1 gp` | `100 cp` | `formatCp(totalCp)` — formats readable coin strings (e.g., `"15 gp 5 sp"`) |
| `1 pp` | `1000 cp` | All SQLite price & trade columns store exact integer `cp` |

### Integer Bulk & Encumbrance (`shared/pf2e/equipment.js`)

Inventory weight is tracked in integer **Bulk Units** (`calculateBulk`):
- **Negligible (`-`):** `0` bulk units
- **Light (`L`):** `1` bulk unit (`10 L = 1 Bulk`, fractional light items floor properly per PF2e rules)
- **Standard Bulk (`1`):** `10` bulk units
- **Encumbered Threshold:** `5 + STR modifier` Bulk (applies the `Clumsy 1` and `-10 ft` Speed Encumbered condition)
- **Maximum Carry Limit:** `10 + STR modifier` Bulk

---

## 2. Settlement Levels & Zero-Arbitrage NPC Quotes (50% vs. 100%)

Every town or traveling merchant carries a **PF2e Settlement Level (1–20)** (for example, Lyra the Merchant in the Wayfarer Tavern operates at **Settlement Level 4**):

- **Availability Cap (`evaluateMarketAvailability`):** Items whose item level exceeds the local `settlementLevel` cannot be purchased from standard NPC merchants (`item.level > settlementLevel`).
- **50% Standard vs. 100% Trade-Good Rule (`calculateNpcQuote`):**
  - **NPC Buy Price:** `basePriceCp × clamp(settlementFactor, 0.85, 1.15)` based on regional biome supply factors (`0.95` in fertile plains up to `1.15` in volcanic/alpine frontier zones).
  - **NPC Sell Price:** Standard gear and adventuring equipment sell at **`50%`** of base value (`baseSellRatio = 0.5`), while raw **Trade Goods** (`item.tradeGood === true`) sell at **`100%`** (`baseSellRatio = 1.0`), softly attenuated by local overstock (`saturationDecay = max(0.65, 1 - overstockCount × 0.03)`).
  - **Strict Zero-Arbitrage Invariant:** `sellPriceCp = Math.min(buyPriceCp, Math.max(1, rawSell))` — ensuring an NPC can **never** pay more to buy an item back than they charge to sell it, blocking infinite gold loops mathematically.

---

## 3. Dual-Lock Anti-Dupe P2P Escrow (`server/mmo/trade-market.js`)

Direct player-to-player trades execute through a strict **two-phase Dual-Lock Escrow state machine** backed by deterministic offer fingerprinting and atomic SQLite transactions:

```mermaid
stateDiagram-v2
    [*] --> Open: openP2PTrade(charA, charB)
    Open --> Open: updateP2POffer() resets BOTH locks & recomputes offerHash
    Open --> DualLocked: Both parties call lockP2POffer()
    DualLocked --> Open: Either party edits offer (auto-unlocks BOTH sides!)
    DualLocked --> Committed: Both parties confirm with matching offerHash → SQLite BEGIN IMMEDIATE
    Open --> Cancelled: cancelP2PTrade()
    DualLocked --> Cancelled: cancelP2PTrade() or balance/ownership check fails → ROLLBACK
```

### Three Exploit Protections Built Into Every P2P Trade

1. **Anti-Bait-and-Switch Auto-Unlock:** Calling `updateP2POffer` on either side immediately sets `locked = false` and `confirmed = false` for **both** Party A and Party B and recalculates `offerHash = computeTradeOfferFingerprint(partyA, partyB)`. Neither player can secretly swap an item or coin amount right before the other clicks confirm.
2. **Cryptographic Offer-Hash Verification:** `confirmP2PTrade(tradeId, charId, expectedHash)` rejects confirmation if `expectedHash !== trade.offerHash` or if both sides have not explicitly locked their offers.
3. **Atomic `BEGIN IMMEDIATE` Commit & `trade_ledger` Audit:** Once both parties confirm, `TradeMarketService` acquires an exclusive SQLite write lock (`BEGIN IMMEDIATE`), re-verifies live coin balances and inventory item quantities from disk, applies the exact inventory/coin swap to both characters, appends an immutable record to `trade_ledger`, and commits — or executes a full `ROLLBACK` on any discrepancy, making item/coin duplication impossible.

---

## 4. Regional Auction House & OHLC Price Statistics

The Regional Auction House (`POST /api/economy/orders`, `POST /api/economy/orders/:id/buyout`, `GET /api/economy/market`) operates a persistent order book backed by `market_orders` and `price_history`:

- **Escrowed Orders & Anti-Inflation Gold Sinks:**
  - **Sell Orders** immediately move listed items out of the seller's inventory into order escrow and deduct a **`2%` listing fee**.
  - **Buy Orders** immediately escrow the full `unitPriceCp × qty` coin deposit.
  - **Completed Sales** apply a configurable regional market tax (`taxRatePct`, default `5%`).
- **Live Market Analytics (`computeMarketPriceStats`):** Every tracked item aggregates completed trades and open orders into full market telemetry rendered inside the in-game Economy UI:
  - **OHLC Candles (`candles`):** Up to 16 recent buckets containing `{ ts, open, high, low, close, volume }`.
  - **Volume-Weighted Average Price (`vwapCp`)**, **`medianCp`**, **`minCp`**, **`maxCp`**, and **`lastCp`**.
  - **Order Book Depth:** `bestAskCp`, `bestBidCp`, `spreadCp`, `supplyQty`, `demandQty`, `demandSupplyRatio`, and **`vsBasePct`** (percentage deviation from canonical PF2e base item price).
- **Live Sandbox Testing:** Open **`F3` → Economy Lab** (or call `POST /api/economy/simulate`) to inject simulated market trades and inspect live OHLC candlestick updates immediately.

---

## 5. PF2e Earn Income & Remaster Crafting

Both core PF2e downtime engines are implemented directly in `shared/pf2e/economy-engine.js` and exposed via REST (`/api/economy/earn-income`, `/api/economy/craft`):

### Earn Income (`resolveEarnIncome`)
- Caps task level to `min(taskLevel, settlementLevel)` (Levels `0–20`) and computes the exact PF2e level-based DC (`getLevelBasedDC`).
- Evaluates the skill check through `performCheck` (4 Degrees of Success) against `EARN_INCOME_TABLE_CP` across `Trained`, `Expert`, `Master`, and `Legendary` ranks:
  - **Critical Success:** Pays at `min(20, taskLevel + 1)` daily rate.
  - **Success:** Pays at `taskLevel` daily rate.
  - **Failure:** Pays the `fail` fallback copper rate.
  - **Critical Failure:** `0 cp`.

### Remaster Crafting (`resolveRemasterCraft`)
- Enforces Remaster proficiency gates strictly:
  - Requires at least **Trained** in Crafting and `itemLevel <= crafterLevel`.
  - **Level 9+ items** require **Master** in Crafting.
  - **Level 17+ items** require **Legendary** in Crafting.
- **Remaster Setup Time:** **`1 day` with formula**, **`2 days` without formula**; consumes **`50%` upfront raw materials** (supporting 4× batch crafting for consumables when `batchConsumable: true`).
- **Extra Work Days Discount:** On Success (or Critical Success at `crafterLevel + 1`), additional downtime days reduce the remaining 50% cost using the Earn Income daily table. On Failure, raw materials remain intact; on Critical Failure, 10% of upfront materials are lost.

---

## Related Pages

- [[Character Creation & ORC Rules|Character-Creation-and-ORC-Rules]] — Starting Level-1 wealth validation (`15 gp`) and Rune etching rules.
- [[Architecture Overview|Architecture-Overview]] — SQLite WAL tables (`market_orders`, `price_history`, `trade_ledger`).
- [[Seamless World Chunks & LODs|Seamless-World-Chunks-and-LODs]] — Regional biome price factors across the planetary atlas.
