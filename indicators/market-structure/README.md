# Market Structure: BOS + MSS

A TradingView indicator that finds swing highs and swing lows with a strict **candle-close confirmation rule**,
then draws **Break of Structure (BOS)** and **Market Structure Shift (MSS)** from those confirmed swings only.

![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-2962FF?logo=tradingview&logoColor=white)
![Status: beta](https://img.shields.io/badge/status-beta-orange)

**Source:** [`market-structure-bos-mss.pine`](market-structure-bos-mss.pine) · **Install:** see the [main README](../../README.md#-add-an-indicator-to-your-chart)

---

## How a swing is confirmed

Price moves in **legs**. A leg only ends when the market proves it with closes, not when a single candle pokes the other way.

| | Swing candle | Confirmed when |
|---|---|---|
| **Peak** (swing high) | The candle with the **highest high** of the up leg, any color | **2 candles close below that candle's low** |
| **Bottom** (swing low) | The candle with the **lowest low** of the down leg, any color | **2 candles close above that candle's high** |

- The 2 closes **do not have to be back to back**.
- If a **new higher high** (or lower low) prints before the swing is confirmed, that candle becomes the new swing candle and the count starts again.
- Until a swing is confirmed, it is still **the same leg**.
- After a peak is confirmed, the indicator looks for the bottom of the next leg, and the other way round, so peaks and bottoms always alternate.

## BOS and MSS

Both use the same confirmed swings and are decided on **closed candles only**.

| Event | When it fires | Drawn as |
|---|---|---|
| **BOS** (Break of Structure) | A candle closes beyond the current high in an uptrend, or beyond the current low in a downtrend: the trend continues | Solid line from the swing candle to the breaking candle, labelled `BOS` |
| **MSS** (Market Structure Shift) | A candle closes beyond the **protected** level against the trend: the trend flips | Dashed line from the swing candle to the breaking candle, labelled `MSS` |

**Protected level:** after a bullish break, the protected low is the latest confirmed bottom that formed after the broken
high. If that bottom is not confirmed yet at the moment of the break, the next confirmed bottom becomes the protected low.
Bearish breaks work the same way in reverse.

With **Only higher highs / lower lows** switched on, smaller peaks inside a pullback do not replace the current high.
A BOS then needs a real higher high. Bottoms work the same way in a downtrend.

## What you see on the chart

| Mark | Meaning |
|---|---|
| Solid **green** line to the right edge | Current high. Removed as soon as a candle closes above it, and drawn again at the next confirmed peak |
| Solid **red** line to the right edge | Current low. Removed as soon as a candle closes below it, and drawn again at the next confirmed bottom |
| Solid line + `BOS` | Break of Structure |
| Dashed line + `MSS` | Market Structure Shift |
| `H` / `L` tag | The confirmed peak or bottom candle. Hover it to see its high and low |
| `1`, `2` | The closes that confirmed that swing. The dotted line marks the price they had to close beyond |
| Grey `H? 1/2` / `L? 0/2` | The current candidate that is not confirmed yet, with its close count so far |
| Blue badge, top right | Version and swing rule of the script that is loaded |

The `H` / `L` and `1`, `2` marks are a debug view for checking the rule candle by candle. Turn them off in the settings for a cleaner chart.

## Settings

| Setting | Default | What it does |
|---|:---:|---|
| Closes needed to confirm a peak / bottom | `2` | How many candles must close beyond the swing candle's opposite wick |
| Only higher highs / lower lows | On | Ignore smaller swings inside a pullback |
| Show current high / low lines | On | The live lines that run to the right edge of the chart |
| Debug: mark peak / bottom candle and its confirming closes | On | `H` / `L`, `1`, `2` and the grey candidate tag |
| Bullish color / Bearish color | Green / Red | Colors of lines and labels |

## Alerts

Four alert conditions are built in: **Bullish BOS**, **Bearish BOS**, **Bullish MSS** and **Bearish MSS**.

To use one, open **Alerts → Create alert**, pick this indicator as the condition, then choose the event.
Set the trigger to **Once per bar close** so it matches the closed-candle logic.

## Credits

Built on the original fractal BOS/MSS script by **hasibnadim0** (Mozilla Public License 2.0).
The swing detection and structure logic have been rewritten around the candle-close rule above.
