<div align="center">

# 📈 TradingView Indicators

**Pine Script indicators for TradingView, built around price action and Smart Money Concepts (SMC).**

[![Pine Script v6](https://img.shields.io/badge/Pine%20Script-v6-2962FF?logo=tradingview&logoColor=white)](https://www.tradingview.com/pine-script-docs/)
[![TradingView](https://img.shields.io/badge/Platform-TradingView-131722?logo=tradingview&logoColor=white)](https://www.tradingview.com/)
[![License: MPL 2.0](https://img.shields.io/badge/License-MPL%202.0-brightgreen.svg)](LICENSE)

</div>

---

Each indicator lives in its own folder with the Pine Script source and a short guide that explains
the exact rules it uses, so you always know *why* something is drawn on the chart.

## 🧰 Indicators

| Indicator | What it shows | Pine | Source |
|---|---|:---:|---|
| **[Market Structure: BOS + MSS](indicators/market-structure/)** | Major high / low confirmed by candle closes, Break of Structure (BOS) and Market Structure Shift (MSS) lines, and a 3-timeframe trend box | v6 | [`market-structure-bos-mss.pine`](indicators/market-structure/market-structure-bos-mss.pine) |
| **[Pullback Entry: Double Top / Bottom](indicators/pullback-entry/)** | Pullback setups in the structure trend: a double bottom (top) in the discount (premium) zone, then a signal candle, with early and neckline-break entries and alerts | v6 | [`pullback-entry-double-top-bottom.pine`](indicators/pullback-entry/pullback-entry-double-top-bottom.pine) |

*More indicators will be added here.*

## 🚀 Add an indicator to your chart

1. Open the indicator's `.pine` file above and copy all of it. On GitHub, use the **Copy raw file** button at the top right of the code.
2. In TradingView, open the **Pine Editor** at the bottom of the chart.
3. Open the script menu and choose **Create new → Indicator**.
4. Select everything in the editor, delete it, and paste the code.
5. Click **Save**, then **Add to chart**.

> **Updating to a newer version:** paste the new code into the same script and save. If the chart still looks
> the same, remove the indicator from the chart and add it again, because TradingView can keep old settings.

## 🗂️ Repository layout

```
tradingview-indicators/
├── README.md                          ← you are here
├── LICENSE                            ← Mozilla Public License 2.0
└── indicators/
    ├── market-structure/
    │   ├── README.md                  ← rules, settings and alerts
    │   └── market-structure-bos-mss.pine
    └── pullback-entry/
        ├── README.md                  ← rules, repainting, settings, alerts and how to test
        └── pullback-entry-double-top-bottom.pine
```

New indicators follow the same pattern: `indicators/<name>/` with the `.pine` source and a `README.md`,
plus a row in the table above.

## ⚠️ Disclaimer

These indicators are tools for studying price action. They are **not financial advice** and do not
guarantee any result. Test them on your own charts and use your own judgement before trading.

## 📄 License

Released under the [Mozilla Public License 2.0](LICENSE). Each script keeps its own copyright header.
