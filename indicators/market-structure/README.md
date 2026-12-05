# Market Structure: BOS + MSS

A TradingView indicator that keeps one **major high** and one **major low** on the chart, confirmed by a strict
**candle-close rule**, and draws **Break of Structure (BOS)** and **Market Structure Shift (MSS)** when price closes through them.
A small box in the top-right corner shows whether structure is **bullish or bearish on 3 timeframes**.

![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-2962FF?logo=tradingview&logoColor=white)
![Status: beta](https://img.shields.io/badge/status-beta-orange)

**Source:** [`market-structure-bos-mss.pine`](market-structure-bos-mss.pine) · **Install:** see the [main README](../../README.md#-add-an-indicator-to-your-chart)

---

## 1. How a peak or bottom is confirmed

| | Candle | Confirmed when |
|---|---|---|
| **Peak** | The candle with the **highest high**, any color | **2 candles close below that candle's low** |
| **Bottom** | The candle with the **lowest low**, any color | **2 candles close above that candle's high** |

- The 2 closes **do not have to be back to back**.
- If a **new higher high** (or lower low) prints before confirmation, that candle becomes the new candidate and the count starts again.

## 2. Major high and major low

The two solid lines that run to the right edge of the chart are the **major high** (green) and the **major low** (red).
They only change when a candle **closes** beyond one of them. This follows standard SMC market structure.

| Event | What happens |
|---|---|
| **Candle closes below the major low** | Break. The major high moves to the **highest high between the broken low candle and the breaking candle** (the box). The next major low is the next lower low after the break, drawn once 2 closes confirm it. |
| **Candle closes above the major high** | The mirror: the major low moves to the **lowest low between the broken high candle and the breaking candle**, and the next major high is the next confirmed peak after the break. |
| **Wick beyond a major line, no close** | A **liquidity sweep**. It is ignored and the line stays where it is. |

So in a downtrend you get one confirmed lower low after each BOS. When a candle closes below that lower low, that is the next BOS.

## 3. BOS and MSS

| Event | When it fires | Drawn as |
|---|---|---|
| **BOS** (Break of Structure) | A candle closes through the major line **in the trend direction** | Solid line from the major candle to the breaking candle, labelled `BOS` |
| **MSS** (Market Structure Shift) | A candle closes through the major line **against the trend** | Dashed line from the major candle to the breaking candle, labelled `MSS` |

All decisions are made on **closed candles only**.

## 4. Trend box

The box in the top-right corner runs the same structure rules on 3 timeframes and shows the direction of the last break on each:
**Bullish ▲** (last break was up), **Bearish ▼** (last break was down) or **—** (no break yet).

| Mode | Timeframes shown |
|---|---|
| **Auto** (default) | One timeframe above the chart, the chart, and one below, from 1m · 5m · 15m · 30m · 1H · 4H · 1D · 1W · 1M. On 1H: **4H, 1H, 30m**. On 4H: **1D, 4H, 1H** |
| **Fixed** | The 3 timeframes you pick in the settings |

The chart's own row is marked `(chart)`. Each timeframe uses closed candles only, so a live candle never flips the box.

## What you see on the chart

| Mark | Meaning |
|---|---|
| Solid **green** line to the right edge | Major high |
| Solid **red** line to the right edge | Major low |
| Solid line + `BOS` | Break of Structure |
| Dashed line + `MSS` | Market Structure Shift |
| Box, top right | Structure trend on 3 timeframes, and the version that is loaded |

## Settings

| Setting | Default | What it does |
|---|:---:|---|
| Closes needed to confirm a peak / bottom | `2` | How many candles must close beyond the candle's opposite wick |
| Show major high / low lines | On | The two lines to the right edge |
| Bullish color / Bearish color | Green / Red | Colors of lines, labels and the trend box |
| Timeframes | `Auto` | `Auto` = one above, the chart, one below. `Fixed` = the 3 timeframes below |
| Fixed timeframe 1 / 2 / 3 | `1D` / `4H` / `1H` | Used when Timeframes is `Fixed` |

## Alerts

Four alert conditions are built in: **Bullish BOS**, **Bearish BOS**, **Bullish MSS** and **Bearish MSS**.

Open **Alerts → Create alert**, pick this indicator as the condition, then choose the event.
Set the trigger to **Once per bar close** so it matches the closed-candle logic.

## Version history

Each change is its own commit, so any earlier version can be restored from the [commit history](https://github.com/Pritom-sarker/tradingview-indicators/commits/main/indicators/market-structure/market-structure-bos-mss.pine).
Versions confirmed working on the chart are also saved as [releases](https://github.com/Pritom-sarker/tradingview-indicators/releases):

| Release | Notes |
|---|---|
| [`v12`](https://github.com/Pritom-sarker/tradingview-indicators/blob/v12/indicators/market-structure/market-structure-bos-mss.pine) | Structure confirmed working: close-only breaks, sweeps ignored, box rule. Still has the H / L, h / l and 1, 2 debug marks |

## Credits

Built on the original fractal BOS/MSS script by **hasibnadim0** (Mozilla Public License 2.0).
The swing detection and structure logic have been rewritten around the candle-close rule above.
