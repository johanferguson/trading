# Dow Jones Industrial Average Analysis

**Historical analysis as of 2026-12-03T04:14:51Z.** This assesses only supplied closed ^DJI cash-index evidence; it is not current research or a trading recommendation.

## Overall research assessment

**DJI-C01 — Medium confidence.** The Dow was relatively resilient on the matched 2 December session: ^DJI closed 51,257.32, up 0.632%, while ^NDX fell 0.568% and ^GSPC was nearly unchanged (-0.040%). The daily close was above rising EMA20 and EMA200 and MACD remained above its signal, but below a falling EMA50 with -DI above +DI. That supports a daily recovery within unresolved medium-term resistance, not a unified uptrend.  
Evidence: `AGENT_ANALYSIS` from `/market/instruments/US30/timeframes/D1/charting/series/499` and `/market/instruments/US30/timeframes/D1/charting/series/500`; comparators `/market/instruments/NAS100/timeframes/D1/charting/series/499`, `/market/instruments/NAS100/timeframes/D1/charting/series/500`, `/market/instruments/US500/timeframes/D1/charting/series/499`, and `/market/instruments/US500/timeframes/D1/charting/series/500`; row 499 is the 2026-12-01 close and row 500 is the 2026-12-02T21:00:00Z close; matched return formula: `100 * (row500 close / row499 close - 1)`. Sources: [^DJI](https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=1d&range=2y&includePrePost=false&events=div%2Csplits), [^NDX](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=1d&range=2y&includePrePost=false&events=div%2Csplits), [^GSPC](https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?interval=1d&range=2y&includePrePost=false&events=div%2Csplits).

**DJI-C02 — Medium confidence.** The evidence does not establish a causal explanation for the 2 December Dow gain. A supported economic-calendar observation recorded ADP private employment at 76,000 versus 80,000 consensus, updated 2026-12-02T13:16:06Z before the cash session; the Dow subsequently gained, but single-provider macro data and correlated price indicators do not demonstrate causality.  
Evidence: `PROVIDER_ANALYTICS` `/news/provider_data/datasets/economics/records/32`, [source](https://api.benzinga.com/api/v2.1/calendar/economics?pagesize=100&page=0&parameters%5Bdate_from%5D=2026-12-01&parameters%5Bdate_to%5D=2026-12-03&country=USA); `AGENT_ANALYSIS` `/market/instruments/US30/timeframes/D1/charting/series/500`.

**DJI-C03 — Low confidence.** The sole admitted Dow-specific published thesis was directionally neutral: FXEmpire attributed support to healthcare and financial demand and described 51,500–51,600 as resistance. This `OPINION_ANALYSIS` agrees with the supplied close approaching but not reaching 51,500, while conflicting with the closing intraday loss of momentum; it is not verified index attribution.  
Evidence: `OPINION_ANALYSIS` `/analysis/analysis_claims/15`, published 2026-12-02T19:32:58Z, [source](https://www.fxempire.com/forecasts/article/nasdaq-index-sp500-dow-jones-forecasts-nasdaq-retreats-as-nvidia-pulls-back-1649347); closing evidence `/market/instruments/US30/timeframes/H1/charting/series/437`, `/market/instruments/US30/timeframes/M15/charting/series/533`, and `/market/instruments/US30/timeframes/M5/charting/series/353`.

**DJI-C04 — Low confidence.** An admitted primary BEA release, published 2026-12-02T13:30:00Z, reported that 2025 real GDP increased in 2,131 counties, decreased in 947 and was unchanged in 37. It is legitimate US30 macro context because its `context_entities` includes US30, but the release’s event time is not stated and it cannot be assigned as the driver of the same-day Dow move.  
Evidence: `FACT_PRIMARY` `/news/news_events/27`, [BEA primary source](https://www.bea.gov/news/2026/gdp-county-and-personal-income-county-2025).

## Evidence coverage and use

| Evidence family | Records inspected and exact location | Usable evidence used | Excluded/unavailable distinction | Effect |
|---|---|---|---|---|
| Factual news | `/news/news_events/3`, `/news/news_events/7`, `/news/news_events/15`, `/news/news_events/27`, `/news/news_events/35` | Event 27 `ADMITTED` primary macro context | `/news/news_events/3`, `/news/news_events/7`, `/news/news_events/15`, `/news/news_events/35` are `EXCLUDED` for `UNCORROBORATED`; they cannot support a thesis. Event 27 is context, not causation. | No admitted factual index-session catalyst |
| Published analysis | `/analysis/analysis_claims/15` | One `ADMITTED` neutral US30 thesis | Single source; original horizon unstated | Attributed resistance/context only |
| WIIM | `/news/provider_data/datasets` and `/analysis/provider_data/datasets` | None | `NO_RELEVANT_EVIDENCE`: neither branch contains a WIIM dataset/US30 record | No driver inferred |
| NewsQuantified | `/analysis/provider_data/datasets/newsquantified_data` | None | 150 supported records, but no US30 record; stock observations cannot establish Dow attribution | No index reaction thesis |
| Economic/corporate calendar | `/news/provider_data/datasets/economics/records/32` | ADP observation | `/news/provider_data/datasets/earnings` and `/news/provider_data/datasets/guidance` are `EMPTY`; no Dow corporate-calendar observation | Macro context only |
| Ratings/fundamentals | `/news/provider_data/datasets/ratings_analysts`, `/news/provider_data/datasets/ratings_firms`; `/analysis/provider_data/datasets/ratings`, `/analysis/provider_data/datasets/consensus_ratings` | None | Feeds are partial or empty and stock-scoped; no constituent membership, weight, or index valuation | No contribution/breadth claim |
| Other activity data | `/news/provider_data/datasets/unusual_options_activity`, `/news/provider_data/datasets/short_interest`, `/news/provider_data/datasets/movers`; `/analysis/provider_data/datasets/ticker_trend_data`, `/analysis/provider_data/datasets/ticker_trend_list_data` | None | Stock-scoped, partial/truncated, empty, or failed; no US30-specific supported observation | No activity attribution |
| Market/charting | `/market/instruments/US30/timeframes/D1`, `/market/instruments/US30/timeframes/H1`, `/market/instruments/US30/timeframes/M15`, `/market/instruments/US30/timeframes/M5` | All four closed ^DJI timeframes | H1 contains one historical reconstructed bar; see DJI-C10 | Primary evidence layer |

Collection window for news and analysis: 2026-12-01T04:14:51Z–2026-12-03T04:14:51Z. Market evidence ends at the closed 2026-12-02 cash session.

## Multi-timeframe evidence

**DJI-C05 — Medium confidence.** D1 closed 2026-12-02T21:00:00Z at 51,257.32: EMA20/50/200 50,922.18/51,447.75/50,739.00; EMA20/50 slopes +35.28/-7.77; RSI 51.32; MACD line/signal/histogram -356.22/-443.33/+87.12; ATR14 797.72 (1.556%); ADX/+DI/-DI 22.38/21.40/30.39. The bullish 50,952.09-to-51,257.32 candle ranged 477.24 within the 20-bar 47,998.86–53,710.61 range.  
Evidence: `/market/instruments/US30/timeframes/D1/charting/series/500`, [source](https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=1d&range=2y&includePrePost=false&events=div%2Csplits).

**DJI-C06 — Medium confidence.** H1 closed 2026-12-02T21:00:00Z at 51,266.32: EMA20/50/200 51,023.25/50,695.62/51,180.47; slopes +25.59/+23.29; RSI 65.72; MACD 260.81/267.87/-7.06; ATR14 189.18 (0.369%); ADX/+DI/-DI 28.95/29.56/14.60. The final candle body declined 91.91 points (open 51,358.23 to close 51,266.32), with a 106.39 high-low range. Thus, H1 structure remained above all EMAs with +DI dominant, but MACD had turned below signal.  
Evidence: `/market/instruments/US30/timeframes/H1/charting/series/437`, [source](https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits).

**DJI-C07 — Medium confidence.** M15 closed 2026-12-02T21:00:00Z at 51,266.32: EMA20/50/200 51,297.64/51,155.07/50,682.38; slopes -3.30/+4.54; RSI 49.79; MACD 48.62/64.77/-16.14; ATR14 60.79 (0.119%); ADX/+DI/-DI 30.31/27.12/22.81. The final candle body declined 74.46 points (open 51,340.78 to close 51,266.32), with an 88.63 high-low range. Price was below EMA20 but above EMA50/200: a short-horizon pullback inside the H1 structure.  
Evidence: `/market/instruments/US30/timeframes/M15/charting/series/533`, [source](https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits).

**DJI-C08 — Medium confidence.** M5 closed 2026-12-02T21:00:00Z at 51,266.32: EMA20/50/200 51,331.79/51,312.48/51,039.65; slopes -6.89/-1.88; RSI 33.50; MACD -3.68/5.99/-9.67; ATR14 28.34 (0.055%); ADX/+DI/-DI 15.91/15.18/32.57. The final candle body declined 28.92 points (open 51,295.24 to close 51,266.32), with a 61.10 high-low range. Price was below EMA20 and EMA50 but **above EMA200**; bearish closing momentum and -DI dominance are tempered by low ADX.  
Evidence: `/market/instruments/US30/timeframes/M5/charting/series/353`, [source](https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=5m&range=5d&includePrePost=false&events=div%2Csplits).

**DJI-C09 — Medium confidence.** The session opened 50,952.09, exceeded the 15-minute opening-range high of 51,254.20, reached/matched the 30-minute opening-range high and session high of 51,429.33, and closed 51,266.32. It closed above the prior session high of 51,070.89. Index VWAP is `NOT_APPLICABLE_INDEX_VOLUME` and was not substituted.  
Evidence: `/market/instruments/US30/timeframes/M5/charting/session_levels` and `/market/instruments/US30/timeframes/M5/charting/series/353`, [M5 source](https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=5m&range=5d&includePrePost=false&events=div%2Csplits).

## Data quality and combined interpretation

**DJI-C10 — Medium confidence.** Closed market readiness is otherwise complete: every evaluated timeframe reports ready history with zero current missing bars. H1 nevertheless contains one historical reconstruction at 2026-11-27T17:30:00Z, assembled from M15 components, with `candle_origin: AGGREGATED_M15` and `volume_status: AGGREGATED`. This does not affect the 2 December final candle but constrains historical H1 precision.  
Evidence: `/market/instruments/US30/timeframes/H1/history_before_reconstruction` and `/market/instruments/US30/timeframes/H1/reconstructed_bars/0`; H1 source [URL](https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits).

The daily gain and relative performance agree with the H1 EMA structure and positive hourly directional measures. They conflict with the weaker M15/M5 close, daily position below EMA50, and daily -DI advantage. These technical measures derive from the same prices and are not independent confirmations.

No admitted factual US30 session catalyst, constituent membership, index weight, divisor, or constituent point contribution was supplied. The configured stock watchlist and its provider records cannot establish Dow breadth.

## Claim traceability and limitations

| Claim IDs | Evidence status | Limitation |
|---|---|---|
| DJI-C01, C05–C09 | AGENT_ANALYSIS | Deterministic closed OHLC indicators; EMA200 slope unavailable |
| DJI-C02 | PROVIDER_ANALYTICS interpreted as AGENT_ANALYSIS | Single-provider macro observation; no causality |
| DJI-C03 | OPINION_ANALYSIS interpreted as AGENT_ANALYSIS | One publisher, neutral stance, no stated horizon |
| DJI-C04 | FACT_PRIMARY interpreted as AGENT_ANALYSIS | Contextual macro release; event time unstated |
| DJI-C10 | AGENT_ANALYSIS | One H1 historical bar reconstructed from M15 |

Overall data status remains **PARTIAL**: market coverage is complete, but factual-news and structured-provider evidence do not provide an admitted Dow-specific catalyst or index-level constituent evidence.
