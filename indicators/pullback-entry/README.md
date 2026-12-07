# Pullback Entry: Double Top / Bottom

A TradingView indicator that marks **pullback setups in the direction of market structure**: in a bullish structure it looks for a
**double bottom** in the **support zone**, then a **bullish signal candle**. In a bearish structure it does the mirror: a **double top** in the
**resistance zone**, then a **bearish signal candle**.

It **marks setups only**. It does not place trades, and a signal is not a promise of any result.

![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-2962FF?logo=tradingview&logoColor=white)
![Status: beta](https://img.shields.io/badge/status-beta-orange)

**Source:** [`pullback-entry-double-top-bottom.pine`](pullback-entry-double-top-bottom.pine) · **Install:** see the [main README](../../README.md#-add-an-indicator-to-your-chart)
· **Use with:** [Market Structure: BOS + MSS](../market-structure/)

---

## 1. Trend

The trend comes from the **same engine as [Market Structure: BOS + MSS](../market-structure/) v13**, copied into this script without changes:
bullish after a candle **closes** above the major high, bearish after a candle **closes** below the major low.
Keep **Closes needed to confirm a peak / bottom** the same in both indicators so the trends match.

> The engine is a copy. If the structure rules change in the BOS + MSS indicator, this copy has to be updated too.

## 2. Swing points

| Method | Swing low (bottom) | Swing high (peak) | Delay |
|---|---|---|---|
| **Closes** (default) | Lowest-low candle after the last peak. Confirmed when **2 candles close above its high** | Highest-high candle after the last bottom. Confirmed when **2 candles close below its low** | At least 2 candles, can be more |
| **Pivot** | A low with **3 higher lows before** it and **2 after** it | The mirror | Exactly 2 candles |

**Closes** is your structure rule applied to the smaller swings inside a pullback. Bottoms and peaks alternate. Swing points use **wick** highs and lows, whatever the candle color.

## 3. Double bottom / double top

A **double bottom** is **complete** on the candle that confirms its second swing low, when all of these hold:

| Rule | Default |
|---|---|
| Two confirmed swing lows | Section 2 |
| Difference between the two lows | ≤ **0.25 × ATR(14)** (or a % of price) |
| Candles from swing 1 to swing 2 | **5 to 50** |
| No lower low between the two swings | Always |
| Neckline = **highest high between** the two swings | Always |
| Neckline height above the higher of the two lows | ≥ **0.5 × ATR** |

A **double top** is the mirror. If only the first swing has formed, nothing is drawn and no signal can fire.

## 4. Setup

A complete pattern is a **setup** only if:

1. Structure is **bullish** for a double bottom, **bearish** for a double top.
2. **Swing 1 formed after the last BOS / MSS**, so the pattern belongs to the current pullback. You can turn this off.
3. The swing 1 or swing 2 candle **overlaps the zone** (section 5). You can turn this off.
4. No candle has **closed** beyond both swings.

## 5. Zone and rejection

| Zone | Bullish (support) | Bearish (resistance) |
|---|---|---|
| **Discount / Premium** (default) | From the **major low** up to the **50% retracement** of the range major low → major high | From the 50% level up to the **major high** |
| **Broken level** | The last major high broken upward **± 0.5 × ATR** | The last major low broken downward ± 0.5 × ATR |
| **Either** | A candle in either zone counts | |
| **Off** | No zone rules | |

While the major high is not confirmed yet (just after a bullish break), the range runs to the **highest high since the break**.
The zone that counts for a candle is the one that was on the chart **while that candle was forming**, so it was computed at the previous close.

**Rejection**: at least one candle from **swing 2 up to the signal candle** traded into the zone **and closed in the top 50% of its own range**
(bullish: `(close − low) / (high − low) ≥ 50%`, bearish: `(high − close) / (high − low) ≥ 50%`).

A wick below the zone or the major low is a **sweep** and is allowed. A **close** below the major low is an MSS, and that cancels the setup.

## 6. Signal candle

| Type | Bullish | Bearish | Default thresholds |
|---|---|---|---|
| **Strong** | Green candle | Red candle | Body ≥ 60% of range, range ≥ 1.0 × ATR |
| **Hammer / shooting star** | Lower wick ≥ 60%, upper wick ≤ 20% of range | Upper wick ≥ 60%, lower wick ≤ 20% | Range ≥ 0.5 × ATR, any color |
| **Engulfing** | Green body covers the previous red body | Red body covers the previous green body | Range ≥ 0.5 × ATR |

ATR is the ATR **before** the candle, so a big candle does not lower its own bar. A candle of the right type is **not enough on its own**:
the trend, the setup, the zone rejection and the entry timing below must all hold.

## 7. Early entry vs neckline break

| Entry | Label | When |
|---|---|---|
| **Early** | `Long E` / `Short E` | First signal candle from the **completion candle** until the candle that **closes beyond the neckline** |
| **Neckline break** | `Long NL` / `Short NL` | First signal candle from the **neckline-break candle** to **3 candles after it** |
| **Both (compare)** (default) | Both labels | If one candle is both, the label reads `E+NL` |

The neckline must break within **20 candles** of completion, otherwise the pattern expires. There is at most one E and one NL signal per pattern.

## 8. Current and past patterns

- **Current**: one pattern at most, the newest setup that is still open. Drawn bright and thick.
- **Past**: finished patterns, drawn faded. The **15** most recent stay on the chart.
- A pattern finishes when a newer setup replaces it, a candle closes beyond both swings (`✕`), an MSS cancels it,
  the neckline does not break in time, or its entry window is over. Hover the `DB` / `DT` label to see why.

## What you see on the chart

| Mark | Meaning |
|---|---|
| Two lines in a **W** (or **M**) with dots on the swing points | A complete double bottom (or top) |
| **Dotted** neckline, label `DB` / `DT` | Two swings complete, neckline **not** broken |
| **Solid** neckline, label `DB ✓` / `DT ✓` | A candle has **closed** beyond the neckline |
| `✕` on the label | Failed: a candle closed beyond both swings |
| Bright / faded | Current pattern / past pattern |
| Green `Long …` below a candle, red `Short …` above | Entry signal candle. Hover it for the candle type, pattern, zone and rejection |
| Shaded box `Discount` / `Premium` / `Broken level` | The zone in effect now |
| Box, bottom right | Trend, whether price is in the zone, the current setup, and the version |

## Repainting and delays

- Every rule runs on **closed candles only**. The live candle never creates a pattern, a signal or an alert.
- There is no `request.security` and no lookahead. A signal on a past candle is one that would have appeared when that candle closed.
- **Swing 2 needs later candles.** The pattern appears when the confirming candle closes (Closes: 2+ candles later. Pivot: exactly 2 candles later).
  It is then drawn back at the swing points. In Bar Replay you will see it appear on the confirming candle, not on swing 2.
- **The signal label is always on the candle where it became known**, never on swing 2. A hammer at swing 2 itself can count as
  the zone rejection, but it cannot be the signal candle, because the pattern was not complete when it closed.
- **What changes after the fact, by design:** the pattern label gains `✓` or `✕`, current patterns fade when they finish, the neckline
  grows until it breaks or the pattern ends, the zone box follows structure, and drawings beyond the history limits are deleted.
  Signals never move or disappear, except when they fall beyond **Past signal labels to keep**.
- Structure depends on where the chart's history starts. The first few breaks on the far left can differ if TradingView loads a
  different amount of history. Recent signals are not affected.

## Settings

| Group | Setting | Default |
|---|---|:---:|
| Structure | Closes needed to confirm a peak / bottom (same as BOS + MSS) | `2` |
| | Swing 1 must form after the last BOS / MSS | On |
| Swing points | Swing detection | `Closes` |
| | Closes: candles needed to confirm a swing | `2` |
| | Pivot: candles on the left / right | `3` / `2` |
| Double top / bottom | Max difference between the 2 swings, in | `ATR` |
| | Max difference (× ATR) / (% of price) | `0.25` / `0.1` |
| | Min neckline height (× ATR) | `0.5` |
| | Min / max candles from swing 1 to swing 2 | `5` / `50` |
| | Neckline must break within (candles after completion) | `20` |
| | ATR length | `14` |
| Zone | Zone | `Discount / Premium` |
| | Discount / Premium starts at (% retracement) | `50` |
| | Broken level: half-width (× ATR) | `0.5` |
| | Pattern must touch the zone | On |
| | Require zone rejection | On |
| | Rejection: close at least this far from the wick end (% of range) | `50` |
| Entry signal | Entry | `Both (compare)` |
| | Neckline entry: candles after the break to wait for a signal candle | `3` |
| | Strong candle / Hammer, shooting star / Engulfing | On / On / On |
| | Strong: min body (% of range) / min range (× ATR) | `60` / `1.0` |
| | Hammer / star: min long wick / max opposite wick (% of range) | `60` / `20` |
| | Hammer / star / engulfing: min range (× ATR) | `0.5` |
| | Engulfing must cover the previous candle's | `Body` |
| Display | Pattern lines and swing points / Neckline / Pattern labels / Entry signal labels | On |
| | Patterns to draw | `Setups only` (`All` adds the rest in gray) |
| | Past patterns to keep / Past signal labels to keep | `15` / `100` |
| | Zone | `Current` (`History` shows the zone on every candle) |
| | Status box | On |
| Alerts | Also send alert() messages | On |

## Alerts

Two alert conditions are built in: **Bullish entry signal** and **Bearish entry signal**. They fire for every signal the
**Entry** setting shows, so pick `Early` or `Neckline break` if you only want one kind.

Open **Alerts → Create alert**, pick this indicator, choose the condition, and set the trigger to **Once per bar close**.
For one alert that covers both directions, with the details in the message, choose **Any alert() function call** instead.

## How to test it

1. **Install** it next to Market Structure: BOS + MSS, with the same structure setting. The box at the bottom right should show `v1`.
2. **History.** Scroll back. For each `Long` / `Short` label, check that the BOS + MSS trend matched, the `W` / `M` sits in the zone,
   and the candle type in the tooltip is right. Set **Zone** to `History` to see the zone each candle was judged against.
   Set **Patterns to draw** to `All` to see the patterns the rules rejected, and why.
3. **Bar Replay.** Start a few hundred candles back and step one candle at a time. A pattern should appear only when the
   confirming candle closes, and a label only when the signal candle closes. Note the signals, exit replay, and check that the same
   signals are on the normal chart. If they match, nothing repainted.
4. **Live.** On a 1m or 5m chart, watch a few candles close. Nothing should appear while a candle is still forming.
   Create the alerts with **Once per bar close** and compare each alert time with the candle the label is on.
5. **Compare entries.** With **Entry** on `Both (compare)`, compare how far price went after `E` labels and after `NL` labels.

## Version history

| Version | Notes |
|---|---|
| `v1` | First version: double top / bottom setups in the structure zone, early and neckline entries, signal candles, alerts |

## Credits

The structure engine is the one from [Market Structure: BOS + MSS](../market-structure/), built on the original fractal BOS/MSS script
by **hasibnadim0** (Mozilla Public License 2.0).
