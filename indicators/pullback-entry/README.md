# Pullback Entry: Double Top / Bottom

A TradingView indicator that marks **double-bottom setups in pullbacks of a bullish structure** and **double-top setups in
pullbacks of a bearish structure**, in three steps: a **temporary bottom (top) and its box**, a **second tap** of that box,
then an **entry candle**.

It **marks setups only**. It does not place trades, and a signal is not a promise of any result.

![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-2962FF?logo=tradingview&logoColor=white)
![Status: beta](https://img.shields.io/badge/status-beta-orange)

**Source:** [`pullback-entry-double-top-bottom.pine`](pullback-entry-double-top-bottom.pine) · **Install:** see the [main README](../../README.md#-add-an-indicator-to-your-chart)
· **Use with:** [Market Structure: BOS + MSS](../market-structure/)

---

## 1. Trend

The trend comes from the **same engine as [Market Structure: BOS + MSS](../market-structure/) v13**, copied into this script without changes.

| | Bullish structure | Bearish structure |
|---|---|---|
| Patterns **marked** | Double bottoms only | Double tops only |
| **Entry signals** | `Long` only | `Short` only |

A tapped pattern against the trend never gives an entry. If a qualifying candle came anyway, its tooltip says so.
An MSS drops everything on the old side. The setting **Mark double tops and bottoms in both trends** (off) marks both sides in any trend; entries still need the trend, and the waiting box shown is the newest one on the trend side.
Keep **Closes needed to confirm a peak / bottom** the same in both indicators. If the structure rules change, this copy has to be updated too.

## 2. Bullish setup, step by step

Bearish is the mirror: swap low ↔ high, above ↔ below, and the box is the top candle's **upper wick**: from its upper body edge, `max(open, close)`, up to its **high**.

| Step | Rule (defaults) | On the chart |
|---|---|---|
| **Candidate** | A candle's **wick low** is below the lows of the **2 candles before it**. Every candidate is tracked on its own. It is dropped if a candle **closes below its low**, or if it is not confirmed within 20 candles | Nothing yet |
| **Temporary bottom (TB)** | The **2 candles right after** the candidate (the setting, the candidate itself not counted) each **close above the B1 candle's close** and **do not touch the box, wick included** (top: each closes below the T1 candle's close and stays below its box). If a candle touches the box before that, the candidate is **invalid** (not reset) and can never give a signal | Dashed box over the candle's **lower wick**: from its lower body edge, `min(open, close)` (top), down to its **low** (bottom), labelled `TB` |
| **Tap = double-bottom setup** | From the candle **after** confirmation, a candle's **low reaches the box top, or comes within 0.1 × ATR of it** (tap tolerance) and it does **not** close below the box bottom. TB becomes **B1** and the tap candle becomes **B2** | Solid box `DB setup`, labels `B1` and `B2` |
| **Entry** | The **tap candle or one of the next 3 candles** is a strong bullish candle, hammer or bullish engulfing, and structure is still bullish | Green `Long` label under that candle, box `DB ✓` |

**How boxes and setups end:**

| Event | Result |
|---|---|
| A candle **closes below the box bottom** before a valid tap, including the would-be tap candle itself | The temporary box is removed |
| A candle **closes below the box bottom** after the tap, before an entry | Setup **invalidated**: gray box `DB ✕` |
| No entry candle in the window | Setup **expired**: gray box `DB expired` |
| Structure flips (MSS) | Temporary boxes removed, tapped setups **cancelled**: gray box `DB MSS` |
| No tap within 100 candles | The temporary box is removed |
| More than 3 temporary boxes on one side | The oldest untapped box is removed |

A **wick** below the box never invalidates anything. Only a **close** does.

## 3. Entry candles

| Type | Bullish | Bearish | Defaults |
|---|---|---|---|
| **Strong** | Green candle | Red candle | Body ≥ 60% of range, range ≥ 1.0 × ATR(14) |
| **Hammer / shooting star** | Lower wick ≥ 60%, upper wick ≤ 20% of range | Upper wick ≥ 60%, lower wick ≤ 20% | Range ≥ 0.5 × ATR, any color |
| **Engulfing** | Green body covers the previous red body | Red body covers the previous green body | Range ≥ 0.5 × ATR |

ATR is the ATR **before** the candle. A green or red candle alone does not qualify: it has to meet these rules, and it only counts inside the
entry window of a tapped setup. Optional: **Entry candle must close outside the box** (above the top for bullish, below the bottom for bearish).

## 4. Delays and repainting

- Every rule runs on **closed candles only**. The candle that is still forming never creates a box, a tap, a signal or an alert.
- **Candidate:** known when the candle closes, because it compares the candle with the candles **before** it only.
- **Temporary bottom:** needs at least **2 more candles**. The box appears when the 2nd confirming candle closes and is then drawn from the
  bottom candle. Before that moment the box is not on the chart, including in Bar Replay.
- **Tap / B2:** known when the tap candle closes. **Entry:** known when the entry candle closes. The label is always on that candle.
- **What changes after the fact, by design:** a box grows to the right while it is open, its text and color change with its state, removed temporary
  boxes disappear, and drawings beyond the history limits are deleted. An entry label never moves.
- Structure depends on where the chart's history starts, so the first breaks on the far left can differ if TradingView loads more history.

## What you see on the chart

| Mark | Meaning |
|---|---|
| Dashed box `TB` / `TT` | The **newest** temporary bottom / top still waiting for price to move away and come back. Older waiting ones are still tracked but not drawn |
| Small `DB` / `DT` text, no box | A past temporary bottom / top that ended **without a tap** (closed through, too old, replaced or MSS). Hover it for the reason |
| Solid box `DB setup` / `DT setup`, labels `B1` `B2` / `T1` `T2` | Tapped, waiting for an entry candle |
| Box `DB ✓` / `DT ✓` + green `Long` / red `Short` | Entry signal on that candle |
| Gray box `✕` / `expired` / `MSS` | Tapped setup that was invalidated, expired or cancelled. Every tapped setup keeps its box |
| History | Every finished setup keeps its box, up to TradingView's limit of 500 boxes. The newest ~190 also keep their `B1` / `B2` labels (500-label limit) |
| Small `1` `2` … (and `✕`) under / over candles | Debug: this candle's confirmation count for each open candidate; `✕` = it touched the box of a candidate that had started counting, so that candidate was dropped |
| Box, bottom right | Trend, number of waiting boxes, the tapped setup (candle x of 4), and the version |

Hover `B1` / `B2` and the `Long` / `Short` labels to see prices, timing, the entry candle type and the status.

## Settings

| Group | Setting | Default |
|---|---|:---:|
| Structure | Closes needed to confirm a peak / bottom (same as BOS + MSS) | `2` |
| Temporary bottom / top | Candidate: wick beyond the previous N candles | `2` |
| | Candles in a row to confirm | `2` |
| | Drop a candidate not confirmed within (candles) | `20` |
| | Temporary box expires without a tap after (candles) | `100` |
| | Mark double tops and bottoms in both trends | Off |
| | Tap tolerance (× ATR) | `0.1` |
| | Max temporary boxes waiting at once (per side) | `3` |
| Entry candle | Entry window: tap candle + this many candles | `3` |
| | Entry candle must close outside the box | Off |
| | Strong / Hammer, shooting star / Engulfing | On / On / On |
| | Strong: min body (% of range) / min range (× ATR) | `60` / `1.0` |
| | Hammer / star: min long wick / max opposite wick (% of range) | `60` / `20` |
| | Hammer / star / engulfing: min range (× ATR) | `0.5` |
| | Engulfing must cover the previous candle's | `Body` |
| | ATR length | `14` |
| Zone filter | Box must overlap | `Off` (or discount / premium, broken level, either) |
| Display | Temporary boxes / B1 B2 labels / Entry labels / Status box | On |
| | Small DB / DT text on temporary points never tapped / how many to keep | On / `100` |
| | Past setups to keep / Past entry labels to keep | `500` (all) / `100` |

## Alerts

**Bullish entry signal** and **Bearish entry signal** fire only when an entry candle closes. Set the trigger to **Once per bar close**.
For one alert with the details in the message, use **Any alert() function call** instead. There are no alerts for boxes or taps.

## How to test it

1. **Install** it next to Market Structure: BOS + MSS with the same structure setting. The box at the bottom right should show `v8`.
2. **History.** For each `Long` / `Short`, check the trend, the `B1` box (lower wick of the B1 candle), the move away, the `B2` tap and the entry candle.
3. **Bar Replay.** Step one candle at a time. A `TB` box should appear only when the 2nd confirming candle closes, `B2` when the tap candle closes,
   and `Long` when the entry candle closes. Exit replay and check that the same signals are on the normal chart.
4. **Live.** On a 1m or 5m chart, nothing should appear while a candle is still forming.

## Version history

| Version | Notes |
|---|---|
| `v8` | Confirmation level fixed: the N candles after T1 must close below **T1's close** (B1: above B1's close), not just beyond the box. They still must not touch the box |
| `v7` | Back to trend side only by default (bottoms in an uptrend, tops in a downtrend); the waiting box shown is the newest on the trend side. Tap tolerance 0.1 × ATR so a wick a few ticks short of a thin B1 box still counts |
| `v6` | Double tops / bottoms marked in both trends (entries still need the trend). Debug numbers 1, 2 … under / over each candle that counts toward a confirmation, ✕ where a candidate was dropped |
| `v5` | Confirmation fixed: the N candles right after the candidate must each close beyond the box without touching it (wick included); a touch before N invalidates the candidate. The tap can come from the next candle on |
| `v4` | Display only: just the newest waiting temporary box is drawn; temporary points that end without a tap leave a small `DB` / `DT` text instead of a box. Detection unchanged |
| `v3` | Box = the wick only (DB: low to `min(open, close)`, DT: `max(open, close)` to high). All finished setups stay on the chart up to TradingView's 500-box limit |
| `v2` | New logic: temporary bottom / top box (close to wick), confirmation by 2 closes beyond the open, move away, tap = B2, entry candle within the tap candle + 3. Several boxes tracked at once |
| `v1` | Double top / bottom from confirmed zigzag swings with tolerance, neckline and early / neckline entries |

## Credits

The structure engine is the one from [Market Structure: BOS + MSS](../market-structure/), built on the original fractal BOS/MSS script
by **hasibnadim0** (Mozilla Public License 2.0).
