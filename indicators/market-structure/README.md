# Market Structure: BOS + MSS

A TradingView indicator that keeps one **major high** and one **major low** on the chart, confirmed by a strict
**candle-close rule**, and draws **Break of Structure (BOS)** and **Market Structure Shift (MSS)** when price closes through them.
Everything that happens between the two lines is marked as **minor** structure.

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

## 4. Minor highs and lows

Peaks and bottoms that form **between** the major lines follow the same 2-close rule but do not move the major lines.
They are marked with a small `h` or `l`. Old `H` / `L` tags stay on the chart as history after their line moves.

## What you see on the chart

| Mark | Meaning |
|---|---|
| Solid **green** line to the right edge | Major high |
| Solid **red** line to the right edge | Major low |
| `H` / `L` tag | Major peak / bottom candle. Hover it to see its high and low |
| Small `h` / `l` | Minor peak / bottom |
| Solid line + `BOS` | Break of Structure |
| Dashed line + `MSS` | Market Structure Shift |
| `1`, `2` + dotted line | The closes that confirmed a major peak / bottom, and the price they had to close beyond. A line set by the box rule has no `1`, `2` |
| Grey `H? 1/2` / `L? 0/2` | Next major candidate after a break, not confirmed yet, with its close count |
| Blue badge, top right | Version of the script that is loaded |

## Settings

| Setting | Default | What it does |
|---|:---:|---|
| Closes needed to confirm a peak / bottom | `2` | How many candles must close beyond the candle's opposite wick |
| Show major high / low lines | On | The two lines to the right edge |
| Mark minor highs / lows | On | Small `h` / `l` |
| Debug: closes that confirmed each major peak / bottom | On | `1`, `2`, the dotted line and the grey candidate tag |
| Bullish color / Bearish color | Green / Red | Colors of lines and labels |

## Alerts

Four alert conditions are built in: **Bullish BOS**, **Bearish BOS**, **Bullish MSS** and **Bearish MSS**.

Open **Alerts → Create alert**, pick this indicator as the condition, then choose the event.
Set the trigger to **Once per bar close** so it matches the closed-candle logic.

## Version history

Each change is its own commit, so any earlier version can be restored from the [commit history](https://github.com/Pritom-sarker/tradingview-indicators/commits/main/indicators/market-structure/market-structure-bos-mss.pine).

## Credits

Built on the original fractal BOS/MSS script by **hasibnadim0** (Mozilla Public License 2.0).
The swing detection and structure logic have been rewritten around the candle-close rule above.
