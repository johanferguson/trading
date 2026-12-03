# Comprehensive Stock Analysis

## Historical analysis as of 2026-12-03T04:14:51Z

This is historical analysis. Final bars close `2026-12-02T21:00:00Z`. Matched M15 return is `100 × (close at series/533 ÷ close at series/0 − 1)`; series/0 closes `2026-11-03T14:45:00Z`. One historical H1 candle per symbol was reconstructed from M15; final H1 bars remain provider supplied.

**STOCKS-C01 — AGENT_ANALYSIS, MEDIUM confidence.** AMZN, META, and TSLA retained positive higher-timeframe structures; NVDA and MSFT remained weak daily; AAPL, AVGO, and GOOGL were mixed. Indicators are correlated price observations, not independent confirmation.

| Ticker | M15 return | D1/H1/M15 structure | M15 VWAP |
|---|---:|---|---|
| NVDA | -27.27% | D1/H1/M15 below major averages | Above |
| AAPL | +5.60% | D1 above EMA20/50/200; H1/M15 weak | Below |
| MSFT | -6.86% | D1/H1 weak; M15 recovery | Above |
| AMZN | +6.16% | Above EMA20/50/200 across frames | Below |
| META | +5.84% | Above EMA20/50/200 across frames | Above |
| AVGO | +1.36% | D1 above EMA20/50, below EMA200; M15 weak | Below |
| GOOGL | +4.49% | D1 above EMA20, below EMA50/200; M15 weak | Below |
| TSLA | +5.73% | D1/H1 above all averages; M15 below EMA20, above EMA50/200 | Above |

Exact return evidence: `/market/instruments/NVDA/timeframes/M15/charting/series/0` and `/market/instruments/NVDA/timeframes/M15/charting/series/533`; `/market/instruments/AAPL/timeframes/M15/charting/series/0` and `/market/instruments/AAPL/timeframes/M15/charting/series/533`; `/market/instruments/MSFT/timeframes/M15/charting/series/0` and `/market/instruments/MSFT/timeframes/M15/charting/series/533`; `/market/instruments/AMZN/timeframes/M15/charting/series/0` and `/market/instruments/AMZN/timeframes/M15/charting/series/533`; `/market/instruments/META/timeframes/M15/charting/series/0` and `/market/instruments/META/timeframes/M15/charting/series/533`; `/market/instruments/AVGO/timeframes/M15/charting/series/0` and `/market/instruments/AVGO/timeframes/M15/charting/series/533`; `/market/instruments/GOOGL/timeframes/M15/charting/series/0` and `/market/instruments/GOOGL/timeframes/M15/charting/series/533`; `/market/instruments/TSLA/timeframes/M15/charting/series/0` and `/market/instruments/TSLA/timeframes/M15/charting/series/533`.

## Required corrections to revision 2

- MSFT D1 ATR14 is 15.57.
- AMZN D1 ATR14 is 10.04.
- META M15 ATR14 is 2.68.
- TSLA D1 EMA50 is 382.37; TSLA M15 EMA200 is 401.66.
- AVGO D1 340.36 is above EMA20 328.44 and EMA50 338.05, but below EMA200 353.20.
- META final H1 bar is green: open 645.89, close 646.52.
- TSLA final M15 close 424.49 is below EMA20 424.93 and above EMA50 421.19 and EMA200 401.66.

## Session references

All are `READY` in `/market/instruments/<symbol>/timeframes/M15/charting/session_levels`, based on source `https://query1.finance.yahoo.com/v8/finance/chart/<symbol>?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits`, and the 15-minute opening range is available `2026-12-02T14:45:00Z`.

| Symbol | Session open | Prior-session high/low | 15m opening range | Final M15 candle |
|---|---:|---:|---:|---|
| NVDA | 152.92 | 159.98/155.57 | 153.27/150.31 | Red |
| AAPL | 350.09 | 351.72/348.45 | 352.30/349.46 | Red |
| MSFT | 475.95 | 484.80/471.96 | 476.18/468.07 | Green |
| AMZN | 264.83 | 262.96/251.15 | 267.00/263.19 | Green |
| META | 651.38 | 652.55/631.79 | 655.75/645.69 | Green |
| AVGO | 340.26 | 346.06/330.00 | 341.70/336.95 | Red |
| GOOGL | 298.42 | 301.68/294.55 | 299.93/294.27 | Green |
| TSLA | 419.89 | 425.66/413.13 | 422.00/415.48 | Red |

## Integrated company evidence

**NVDA-C01 — AGENT_ANALYSIS, MEDIUM confidence.** D1 close 151.72 was below EMA20/50/200 164.14/185.71/197.24; RSI 39.70 and -DI 38.82 exceeded +DI 19.71. Primary announcements at `2026-12-01T10:00:00Z` addressed Space Computing, models, infrastructure, and Cerebras; policy scrutiny was reported later at `2026-12-03T03:11:14Z`, so cannot explain the 2 December close. Evidence: `/market/instruments/NVDA/timeframes/D1/charting/series/500`; `/news/news_events/2`, `/news/news_events/36`, `/news/news_events/37`, `/news/news_events/38`, `/news/news_events/39`; `/analysis/provider_data/datasets/bulls_vs_bears/records/6`, updated `2026-12-02T02:33:08Z`, whose bull case is AI/data-centre demand and bear case is cyclicality/spending risk.

**AAPL-C01 — AGENT_ANALYSIS, MEDIUM confidence.** D1 close 350.95 remained above EMA20/50/200, while M15 close 351.04 was below EMA20/50/200 and VWAP. Bernstein’s attributed $380 target conflicts with TradingKey’s $360 resistance view. Provider bull/bear material contrasts durable ecosystem earnings with margin, valuation, and cost-pressure risk. Evidence: `/market/instruments/AAPL/timeframes/D1/charting/series/500`; `/analysis/analysis_claims/34`; `/analysis/analysis_claims/40`; `/analysis/provider_data/datasets/bulls_vs_bears/records/0`, updated `2026-12-03T00:41:47Z`.

**MSFT-C01 — AGENT_ANALYSIS, MEDIUM confidence.** D1 close 476.54 was below EMA20/50, RSI 34.88, and -DI exceeded +DI; M15 recovery was opposing evidence. Provider bull/bear cases contrast cloud/AI scale with Azure-growth deceleration and cloud-maturity risk. Evidence: `/market/instruments/MSFT/timeframes/D1/charting/series/500`; `/analysis/provider_data/datasets/bulls_vs_bears/records/5`, updated `2026-12-02T02:33:08Z`; `/news/provider_data/datasets/insider_transaction/records/21`; `/news/provider_data/datasets/government_trades/records/2`.

**AMZN-C01 — AGENT_ANALYSIS, MEDIUM confidence.** All final closes were above EMA20/50/200, but M15 was below VWAP. Provider bull/bear material contrasts AWS/retail scale with softer advertising. Layoff and AWS-model articles are admitted single-source facts. Evidence: `/market/instruments/AMZN/timeframes/D1/charting/series/500`; `/news/news_events/19`; `/news/news_events/29`; `/analysis/provider_data/datasets/bulls_vs_bears/records/1`; `/news/provider_data/datasets/government_trades/records/1`.

**META-C01 — AGENT_ANALYSIS, MEDIUM confidence.** Final closes were above averages across frames; H1 ADX 34.55 and +DI exceeded -DI, but H1 MACD histogram was negative. Provider bull/bear material contrasts advertising/AI opportunity with expense and free-cash-flow pressure. Evidence: `/market/instruments/META/timeframes/H1/charting/series/437`; `/analysis/provider_data/datasets/bulls_vs_bears/records/4`; `/news/provider_data/datasets/insider_transaction/records/17`.

**AVGO-C01 — AGENT_ANALYSIS, MEDIUM confidence.** Daily recovery was mixed and final M15 was below EMA20/VWAP. Mizuho and Bank of America retained positive stances while lowering targets. Provider bull/bear content contrasts AI/networking exposure with cycle and customer-concentration risk. Evidence: `/market/instruments/AVGO/timeframes/M15/charting/series/533`; `/analysis/analysis_claims/5`; `/analysis/analysis_claims/18`; `/analysis/provider_data/datasets/bulls_vs_bears/records/2`.

**GOOGL-C01 — AGENT_ANALYSIS, MEDIUM confidence.** Daily price was above EMA20 but below EMA50/200; final M15 RSI was 37.73. The primary Georgia campus fact contrasts with provider bull/bear material on Cloud/AI growth versus Search/spending risk. Evidence: `/news/news_events/24`; `/analysis/provider_data/datasets/bulls_vs_bears/records/3`; `/news/provider_data/datasets/insider_transaction/records/12`; `/news/provider_data/datasets/government_trades/records/0`.

**TSLA-C01 — AGENT_ANALYSIS, MEDIUM confidence.** D1 close 424.59 was above all averages with RSI 62.66, while M15 slipped below EMA20. Post-close AI4.5 reporting cannot explain earlier price action. Provider bull/bear material contrasts AI/robotics optionality with valuation and operating-risk concerns. Evidence: `/market/instruments/TSLA/timeframes/D1/charting/series/500`; `/news/news_events/1`; `/news/news_events/6`; `/analysis/provider_data/datasets/bulls_vs_bears/records/7`.

## Limitations

All NewsQuantified, options, insider, government, and bulls-versus-bears records are provider observations, not causal proof or forecasts. Empty, excluded, and post-cutoff records are not thesis support. No conclusion is a trading recommendation, decision, order, entry, stop, or sizing instruction.
