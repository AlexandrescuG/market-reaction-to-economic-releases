# Market reaction to economic releases

How much gold, currencies, stock indices, oil and bitcoin move after economic data comes out: NFP, CPI, Fed and Bank of England decisions, PPI, GDP, PCE, retail sales, jobless claims and EIA crude inventories.

Updated: 2026-12-23. License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Source: [SBF Consult](https://sbfconsult.com/en/reaction/).

## Files

| File | Rows | What is inside |
|---|---|---|
| `data/reaction_30min.csv` | 176 | Median move in the 30 minutes after a release divided by the typical move of the same half-hour on ordinary days, by event and instrument |
| `data/nfp_cpi_releases.csv` | 70 | Every NFP and CPI release of 2026: actual, forecast, previous and the absolute move of EUR/USD, gold and the S&P 500 after 5, 30 and 60 minutes |
| `data/daily_range.csv` | 39 | Average daily range (high minus low, % of the previous close) over 250 and 20 trading days, most active weekday and hour |

## How the ratio is calculated

1. Take the 30-minute candle that starts at the release and measure `|close - open|`.
2. Divide it by the median of the same half-hour of the day within 90 days before and after the event.
3. `median_ratio` is the median of that ratio over all releases. 1.0 means an ordinary half-hour, 2.0 means twice as active.

Cells with fewer than 6 observations are left out.

## Limits

- The release calendar starts in late December 2025, so monthly events have about a dozen observations. Always read `releases` next to the ratio.
- Instruments have different history lengths, so `releases` differs between rows of the same event.
- Direction is not published: with this number of observations it is indistinguishable from a coin toss.
- ECB decisions are missing because they are announced in the middle of a half-hour candle.
- Several indicators come out at the same minute (for example, NFP with the unemployment rate). Their effects cannot be separated.

This is not investment advice. Past moves do not determine future ones.

## Live versions

- [Reaction by event](https://sbfconsult.com/en/reaction/)
- [NFP and CPI, release by release](https://sbfconsult.com/intel/nfp-cpi/?lang=en)
- [Daily range by instrument, for example gold](https://sbfconsult.com/intel/i/gold/?lang=en)

## Citation

> SBF Consult (2026). Market reaction to economic releases. https://sbfconsult.com/en/reaction/
