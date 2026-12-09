# ProjectX — MTF Trend Dashboard

A free, open-source **TradingView indicator** (Pine Script v6) that shows the trend of the current symbol on **five timeframes at once** in a compact table, so you can check timeframe alignment without switching charts.

## Features

- **5 configurable timeframes** (default: 15m, 1H, 4H, 1D, 1W)
- **Trend score per timeframe** built from 4 simple votes:
  - fast EMA above/below slow EMA
  - close above/below slow EMA
  - RSI above/below 50
  - MACD above/below its signal line
  - Score ≥ +2 → **Bullish**, ≤ −2 → **Bearish**, otherwise **Neutral**
- **RSI value** per timeframe (highlighted when overbought ≥ 70 / oversold ≤ 30)
- **Overall row**: how many timeframes are bullish vs bearish
- **Alerts** when all 5 timeframes turn bullish or bearish together
- Optional fast/slow EMAs plotted on the chart
- English / Français interface, adjustable position, size and colors

## Installation

1. Open a chart on [TradingView](https://www.tradingview.com/).
2. Open the **Pine Editor** at the bottom of the screen.
3. Paste the content of [`src/projectx_mtf_dashboard.pine`](src/projectx_mtf_dashboard.pine).
4. Click **Save**, then **Add to chart**.

## Settings

| Group | Setting | Default |
|---|---|---|
| Timeframes | Timeframe 1–5 | 15, 60, 240, D, W |
| Signals | Fast / Slow EMA | 20 / 50 |
| Signals | RSI length | 14 |
| Signals | MACD fast / slow / signal | 12 / 26 / 9 |
| Table | Language | English |
| Table | Position / Text size | Top Right / Small |

## Alerts

Create an alert on the indicator and choose:
- **All timeframes bullish**
- **All timeframes bearish**

## Disclaimer

This indicator is a visual aid, not financial advice. Past signals do not guarantee future results.

## Contributing

Issues and pull requests are welcome: ideas for new signals, more timeframes, translations, or bug reports.

## License

[MIT](LICENSE)
