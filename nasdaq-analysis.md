# Nasdaq-100 Analysis

**Historical analysis as of 2026-12-03T04:14:51Z.** This covers the supplied cash Nasdaq-100 (^NDX / NAS100), not the Nasdaq Composite, futures, QQQ, or a CFD.

**NAS100-C01 — AGENT_ANALYSIS, MEDIUM confidence.** The 2 December close of 27,367.55 left a divided structure: D1 price was above EMA20 but below falling EMA50/EMA200; H1 remained above rising EMA20/50; M15 and M5 weakened into the close. This is time-frame disagreement, not a unified signal. Evidence: `/market/instruments/NAS100/timeframes/D1/values`; `/market/instruments/NAS100/timeframes/H1/values`; `/market/instruments/NAS100/timeframes/M15/values`; `/market/instruments/NAS100/timeframes/M5/values`. Sources: [D1](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=1d&range=2y&includePrePost=false&events=div%2Csplits), [H1](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits), [M15](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits), [M5](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=5m&range=5d&includePrePost=false&events=div%2Csplits).

**NAS100-C02 — AGENT_ANALYSIS, MEDIUM confidence.** Supportive evidence was the H1 close above rising EMA20/EMA50 and the prior D1 close of 27,523.77 following a 27,203.94 open. Opposing evidence was the 2 December D1 close below EMA50/EMA200, with final M5 RSI14 28.90 and -DI14 39.34 versus +DI14 14.02. These are correlated price-derived indicators, not independent confirmations. Evidence: `/market/instruments/NAS100/timeframes/D1/recent_closed_bars/6`; `/market/instruments/NAS100/timeframes/D1/values`; `/market/instruments/NAS100/timeframes/H1/values`; `/market/instruments/NAS100/timeframes/M5/values`.

## Evidence coverage and status

| Family | Records inspected / usable evidence | Window | Effect / constraint |
|---|---|---|---|
| Factual news | 40 assessed articles; 14 ADMITTED events | 2026-12-01T04:14:51Z–2026-12-03T04:14:51Z | No ADMITTED NAS100-specific factual event. |
| Published analysis | 48 assessed claims; ADMITTED NAS100 and technology-watch-list opinions inspected | Same | FxPro bullish view, KuCoin neutral/unspecified view, and an EXCLUDED NAS100 claim retained as a gap. |
| WIIM | No WIIM dataset in either branch | Same | NO_RELEVANT_EVIDENCE; no driver inferred from absence. |
| NewsQuantified | 150 SUPPORTED analysis-branch records | Provider timestamps in window | Single-provider company observations only. |
| Economic/corporate calendars | Economics: FETCHED, 51 records, 34 SUPPORTED/17 EXCLUDED; company: FETCHED, 8 EXCLUDED; earnings/guidance: EMPTY; dividends: FETCHED, 1 EXCLUDED; events: PARTIAL, 0 records | Same | Only supported economics records are usable in this family; company/fundamental-calendar inference is unavailable. |
| Ratings/fundamentals | One SUPPORTED AMZN analyst-insight record; ratings actions and consensus ratings EMPTY | Same | No point-in-time NAS100 valuation or contribution calculation. |
| Other structured observations | Supported options, government, insider/activity records inspected | Same | Instrument-level context, not breadth or causality. |
| Candles/indicators | D1/H1/M15/M5 closed ^NDX series | Through 2026-12-02 cash close | Principal evidence for index structure. |
| Data quality | Market COMPLETE; news/analysis PARTIAL | Bundle cutoff | Historical only; content time conflicts constrain attribution. |

Evidence: `/news/provider_data/datasets/economics`; `/news/provider_data/datasets/company`; `/news/provider_data/datasets/earnings`; `/news/provider_data/datasets/guidance`; `/news/provider_data/datasets/dividends`; `/news/provider_data/datasets/events`; `/analysis/provider_data/datasets/ratings`; `/analysis/provider_data/datasets/consensus_ratings`; `/market/quality_checks`.

**NAS100-C15 — AGENT_ANALYSIS, HIGH confidence.** All required ^NDX market series were closed and indicator-ready, with verified daily close; content evidence was partial, making the overall report status PARTIAL. H1 contains one reconstructed historical candle from complete M15 components, but no unresolved H1 gap. Evidence: `/market/coverage`; `/market/quality_checks`; `/market/index_close_cross_checks/NAS100`; `/market/instruments/NAS100/timeframes/H1/warnings/0`; `/news/status`; `/analysis/status`.

## Multi-timeframe price and indicator evidence

| Frame | Latest closed bar and indicators | Reading / source |
|---|---|---|
| D1 | 2026-12-02T14:30Z, 27,367.55. EMA20/50/200 27,302.66 / 28,200.65 / 27,955.48; slopes +6.83 / -34.00. RSI 48.43. MACD -517.98 / -665.42 / +147.44. ATR 776.83 (2.84%). ADX/+DI/-DI 29.87 / 25.02 / 34.51. | 309.11-point bar; 20-bar range 24,910.48–28,829.66. `/market/instruments/NAS100/timeframes/D1/values`; `/market/instruments/NAS100/timeframes/D1/source_url`; [source](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=1d&range=2y&includePrePost=false&events=div%2Csplits). |
| H1 | 2026-12-02T20:30Z, 27,367.31. EMA20/50/200 27,218.94 / 26,948.35 / 27,658.09; slopes +15.62 / +17.10. RSI 59.62. MACD 229.52 / 256.05 / -26.53. ATR 175.57 (0.64%). ADX/+DI/-DI 24.42 / 28.45 / 20.69. | Constructive EMA/DI placement but MACD below signal. 117.24-point final bar; 20-bar range 26,855.48–27,570.37. `/market/instruments/NAS100/timeframes/H1/values`; `/market/instruments/NAS100/timeframes/H1/warnings/0`; `/market/instruments/NAS100/timeframes/H1/source_url`; [source](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits). |
| M15 | 2026-12-02T20:45Z, 27,367.31. EMA20/50/200 27,427.73 / 27,334.05 / 26,928.18; slopes -6.36 / +1.36. RSI 44.52. MACD 17.66 / 23.32 / -5.66. ATR 58.69 (0.21%). ADX/+DI/-DI 18.96 / 22.55 / 26.71. | Below EMA20, above EMA50/200; weaker momentum and DI. `/market/instruments/NAS100/timeframes/M15/values`; `/market/instruments/NAS100/timeframes/M15/source_url`; [source](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits). |
| M5 | 2026-12-02T20:55Z, 27,367.31. EMA20/50/200 27,446.68 / 27,436.37 / 27,190.27; slopes -8.35 / -2.82. RSI 28.90. MACD -3.98 / 6.53 / -10.51. ATR 24.75 (0.09%). ADX/+DI/-DI 15.53 / 14.02 / 39.34. | Short-term pressure but low trend strength. `/market/instruments/NAS100/timeframes/M5/values`; `/market/instruments/NAS100/timeframes/M5/source_url`; [source](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=5m&range=5d&includePrePost=false&events=div%2Csplits). |

**NAS100-C03 — AGENT_ANALYSIS, MEDIUM confidence.** The D1 change was -156.21 points/-0.57% close-to-close from 27,523.77 on 1 December to 27,367.55 on 2 December. The 2 December candle body was only -6.75 points, approximately -0.02%, from 27,374.31 open to 27,367.55 close. Evidence: `/market/instruments/NAS100/timeframes/D1/values`; `/market/instruments/NAS100/timeframes/D1/recent_closed_bars/6`; `/market/instruments/NAS100/timeframes/D1/recent_closed_bars/7`; [source](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=1d&range=2y&includePrePost=false&events=div%2Csplits).

**NAS100-C04 — AGENT_ANALYSIS, MEDIUM confidence.** H1 retained constructive EMA/DI positioning, but its MACD was below signal. The final H1 bar fell from 27,480.70 to 27,367.31, so it does not negate the closing weakness. Evidence: `/market/instruments/NAS100/timeframes/H1/recent_closed_bars/11`; `/market/instruments/NAS100/timeframes/H1/values`; [source](https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits).

**NAS100-C05 — AGENT_ANALYSIS, MEDIUM confidence.** M15 and M5 agreed on late-session downside: final M15 fell 27,452.41 to 27,367.31, and final M5 fell 27,409.27 to 27,367.31, reaching its 20-bar low. Low ADX limits this to short-horizon pressure rather than a high-strength trend. Evidence: `/market/instruments/NAS100/timeframes/M15/recent_closed_bars/15`; `/market/instruments/NAS100/timeframes/M15/values`; `/market/instruments/NAS100/timeframes/M5/recent_closed_bars/23`; `/market/instruments/NAS100/timeframes/M5/values`.

**NAS100-C14 — AGENT_ANALYSIS, HIGH confidence.** The 2 December session reference was 27,403.86 at open and 21:00Z at close; preceding-session H1 high/low were 27,570.37/27,106.45. Cash-index VWAP is NOT_APPLICABLE on all index frames because supplied volume is not tradable index volume. Evidence: `/market/instruments/NAS100/timeframes/H1/charting/session_levels`; `/market/instruments/NAS100/timeframes/H1/charting/series`; `/market/instruments/NAS100/timeframes/H1/vwap_methodology`.

## News, structured evidence, and published views

**NAS100-C06 — FACT.** Google announced a $17bn Georgia data-centre campus before the 2 December cash close. Evidence: `/news/news_events/24`, published 2026-12-02T16:00:00Z, [Google source](https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/columbia-county-georgia/).

**NAS100-C16 — AGENT_ANALYSIS, LOW confidence.** The C06 issuer announcement is technology-infrastructure context only; supplied evidence does not quantify or establish its causal effect on ^NDX. Evidence: `/news/news_events/24`; `/market/instruments/NAS100/timeframes/D1/values`.

**NAS100-C07 — PROVIDER_REPORTED_DATA and AGENT_ANALYSIS, LOW confidence.** ADP Nonfarm Employment Change was 76,000 against 80,000 consensus, released at 08:15 on 2 December; provider update was 2026-12-02T13:16:06Z. It is pre-session macro context, not demonstrated cause of the ^NDX outcome. Evidence: `/news/provider_data/datasets/economics/records/32`, [Benzinga calendar source](https://api.benzinga.com/api/v2.1/calendar/economics?pagesize=100&page=0&parameters%5Bdate_from%5D=2026-12-01&parameters%5Bdate_to%5D=2026-12-03&country=USA).

**NAS100-C08 — OPINION_ANALYSIS and AGENT_ANALYSIS, LOW confidence.** FxPro published a bullish NAS100 technical opinion after an asserted 27,250 break, naming 28,500 resistance. Separately, supported Benzinga provider data records RBC Capital reiterating AMZN Outperform with a $330 target at 2026-12-02T14:00:13Z. Neither opinion establishes an index outcome; M15/M5 closing weakness is counterevidence to the FxPro view. Evidence: `/analysis/analysis_claims/37`, published 2026-12-02T01:17:20Z, [FxPro view](https://www.actionforex.com/contributors/technical-analysis/662708-nasdaq-100-breaks-27250-resistance/); `/analysis/provider_data/datasets/analyst_insights/records/0`, [Benzinga analyst-insights source](https://api.benzinga.com/api/v1/analyst/insights?pageSize=100&page=0&symbols=AAPL%2CAMZN%2CAVGO%2CGOOGL%2CMETA%2CMSFT%2CNVDA%2CTSLA&date_from=2026-12-01&date_to=2026-12-03); `/market/instruments/NAS100/timeframes/M15/values`; `/market/instruments/NAS100/timeframes/M5/values`.

**NAS100-C09 — OPINION_ANALYSIS and AGENT_ANALYSIS, LOW confidence.** An ADMITTED KuCoin NAS100 claim was neutral/unspecified and discussed possible Nebius/CoreWeave selection implications. Published 2026-12-03T02:05:23Z, it is subsequent context, not explanation of the prior cash close. The bundle does not validate membership, ranking, methodology outcome, or ^NDX impact. An earlier TradingNEWS NAS100 claim was EXCLUDED for `NO_ENTITY_OUTLOOK_EVIDENCE`; it remains a gap. Evidence: `/analysis/analysis_claims/4`, [KuCoin claim](https://www.kucoin.com/blog/nebius-may-retain-nasdaq-100-spot-as-coreweave-faces-potential-removal); excluded `/analysis/analysis_claims/23`, [TradingNEWS source](https://www.tradingnews.com/news/qqq-slips-to-66834-as-nvidia-drags-the-nasdaq-100-700-usd-upside-target-hinges-on-671).

**NAS100-C10 — PROVIDER_ANALYTICS and AGENT_ANALYSIS, LOW confidence.** A supported NewsQuantified NVDA observation associated a 2 December after-hours headline with -0.50% reported reaction and -0.54% at 60 minutes. It is single-provider and company-specific, not ^NDX causality or a forecast. Evidence: `/analysis/provider_data/datasets/newsquantified_data/records/0`, provider update 2026-12-03T01:20:57Z, [Benzinga NewsQuantified source](https://api.benzinga.com/api/v2/newsquantified?pagesize=100&page=0&symbols=AAPL%2CAMZN%2CAVGO%2CGOOGL%2CMETA%2CMSFT%2CNVDA%2CTSLA&date_from=2026-12-01&date_to=2026-12-03).

## Configured technology/growth watch-list context

**NAS100-C12 — AGENT_ANALYSIS, LOW confidence.** The configured eight-stock sample was mixed at matched D1 bars. It is not Nasdaq-100 breadth, constituent membership, index weighting, or contribution.

| Symbol | D1 bar open / close UTC | Close | Change % | Exact evidence and source |
|---|---|---:|---:|---|
| NVDA | 2026-12-02T14:30:00Z / cash close | 151.72 | -3.159505% | `/market/instruments/NVDA/timeframes/D1/latest_closed_bar`; `/market/instruments/NVDA/timeframes/D1/values/price_change_percent`; [source](https://query1.finance.yahoo.com/v8/finance/chart/NVDA?interval=1d&range=2y&includePrePost=false&events=div%2Csplits) |
| AAPL | 2026-12-02T14:30:00Z / cash close | 350.95 | -0.068336% | `/market/instruments/AAPL/timeframes/D1/latest_closed_bar`; `/market/instruments/AAPL/timeframes/D1/values/price_change_percent`; [source](https://query1.finance.yahoo.com/v8/finance/chart/AAPL?interval=1d&range=2y&includePrePost=false&events=div%2Csplits) |
| MSFT | 2026-12-02T14:30:00Z / cash close | 476.54 | +0.227152% | `/market/instruments/MSFT/timeframes/D1/latest_closed_bar`; `/market/instruments/MSFT/timeframes/D1/values/price_change_percent`; [source](https://query1.finance.yahoo.com/v8/finance/chart/MSFT?interval=1d&range=2y&includePrePost=false&events=div%2Csplits) |
| AMZN | 2026-12-02T14:30:00Z / cash close | 262.47 | -0.003814% | `/market/instruments/AMZN/timeframes/D1/latest_closed_bar`; `/market/instruments/AMZN/timeframes/D1/values/price_change_percent`; [source](https://query1.finance.yahoo.com/v8/finance/chart/AMZN?interval=1d&range=2y&includePrePost=false&events=div%2Csplits) |
| META | 2026-12-02T14:30:00Z / cash close | 646.30 | -0.257725% | `/market/instruments/META/timeframes/D1/latest_closed_bar`; `/market/instruments/META/timeframes/D1/values/price_change_percent`; [source](https://query1.finance.yahoo.com/v8/finance/chart/META?interval=1d&range=2y&includePrePost=false&events=div%2Csplits) |
| AVGO | 2026-12-02T14:30:00Z / cash close | 340.36 | -0.438776% | `/market/instruments/AVGO/timeframes/D1/latest_closed_bar`; `/market/instruments/AVGO/timeframes/D1/values/price_change_percent`; [source](https://query1.finance.yahoo.com/v8/finance/chart/AVGO?interval=1d&range=2y&includePrePost=false&events=div%2Csplits) |
| GOOGL | 2026-12-02T14:30:00Z / cash close | 291.63 | -2.783521% | `/market/instruments/GOOGL/timeframes/D1/latest_closed_bar`; `/market/instruments/GOOGL/timeframes/D1/values/price_change_percent`; [source](https://query1.finance.yahoo.com/v8/finance/chart/GOOGL?interval=1d&range=2y&includePrePost=false&events=div%2Csplits) |
| TSLA | 2026-12-02T14:30:00Z / cash close | 424.59 | +0.030628% | `/market/instruments/TSLA/timeframes/D1/latest_closed_bar`; `/market/instruments/TSLA/timeframes/D1/values/price_change_percent`; [source](https://query1.finance.yahoo.com/v8/finance/chart/TSLA?interval=1d&range=2y&includePrePost=false&events=div%2Csplits) |

**NAS100-C13 — PROVIDER_REPORTED_DATA and AGENT_ANALYSIS, LOW confidence.** A supported MSFT options alert was provider-labelled bearish and below bid, but it was one record expiring 4 December and cannot establish market-wide positioning. Evidence: `/news/provider_data/datasets/unusual_options_activity/records/0`, event 2026-12-02T21:05:19Z, [Benzinga options source](https://api.benzinga.com/api/v1/signal/option_activity?pageSize=100&page=0&parameters%5Btickers%5D=AAPL%2CAMZN%2CAVGO%2CGOOGL%2CMETA%2CMSFT%2CNVDA%2CTSLA&date_from=2026-12-01&date_to=2026-12-03).

## Counterevidence and limitations

The strongest supportive technical evidence is H1 price above rising EMA20/50 and positive H1 DI balance. The strongest opposing evidence is D1 below EMA50/EMA200 with -DI above +DI, plus M15/M5 closing weakness. The evidence does not establish a single causal catalyst.

Post-21:00Z TSLA and NVDA reports are subsequent context, not explanations for the preceding cash close: `/news/news_events/1`; `/news/news_events/2`. No admitted point-in-time index weights, constituent list, valuation, sector exposure, or contribution data is supplied. This historical analysis contains no trading decision, recommendation, entry, stop, sizing, or forecast.

## Revision 2 to revision 3 claim-ID mapping

- C02 restored to its original support-versus-opposition interpretation; bundle-completeness moved to new C15.
- C07 restored to the original ADP calendar interpretation.
- C08 restored to the original published-opinion integration, including the supported RBC record.
- The Google analytical inference moved from C07 to new C16.
- The former C09 FxPro-only discussion is incorporated into restored C08; C09 is the required KuCoin/subsequent-context discussion.
