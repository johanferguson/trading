# Nasdaq-100 Review

## Verdict

**Pass with limitations.** Revision 2 resolves both prior MAJOR findings: NAS100-C03 now cites admitted Broadcom earnings-related records and the exact AVGO extended-hours bars; the report also materially integrates the available supported structured-data families with record-level citations and stated limits. All material conclusions are appropriately constrained to descriptive research, not trading advice.

Reviewed artifact: `nasdaq-analysis.md`, revision 2.

## Independent assessment

The closed cash-index record supports multi-timeframe disagreement: D1 closed below EMA20/50/200 with -DI exceeding +DI, while the D1 histogram was positive and rising and the final H1/M15/M5 bars showed progressively stronger short-horizon recovery. H1 contains one reconstructed candle, disclosed by the report. All four final cash-index bars are closed, histories are ready, and cash-index VWAP is correctly treated as not applicable, an index has no volume. [FACT; [1]; https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=1d&range=2y&includePrePost=false&events=div%2Csplits] [FACT; [2]; https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits] [FACT; [3]; https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits] [FACT; [4]; https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=5m&range=5d&includePrePost=false&events=div%2Csplits]

NQ futures and QQQ extended-hours data were below their respective reference cash-close bars, but are separate instruments and do not establish a NAS100 cash-index observation. [FACT; [5]; https://query1.finance.yahoo.com/v8/finance/chart/NQ%3DF?interval=15m&range=5d&includePrePost=false] [FACT; [6]; https://query1.finance.yahoo.com/v8/finance/chart/QQQ?interval=15m&range=5d&includePrePost=true]

The session evidence supports the report’s power-of-three description. Asia built a 734.25-point NQ-futures range, took the previous-day high and previous-week low, and London remained inside Asia’s range through 13:25Z. New York had not begun. The 128 analogous NAS100-CFD inside cases show a 54.7% New-York-up share with a 46.1%–63.0% range; it is imprecise contextual evidence rather than an index forecast. [FACT; [7]; https://query1.finance.yahoo.com/v8/finance/chart/NQ%3DF?interval=5m&range=5d&includePrePost=false] [FACT; [8]; https://query1.finance.yahoo.com/v8/finance/chart/NQ%3DF?interval=5m&range=5d&includePrePost=false] [FACT; [9]; https://query1.finance.yahoo.com/v8/finance/chart/NQ%3DF?interval=5m&range=5d&includePrePost=false] [FACT; [10]; https://query1.finance.yahoo.com/v8/finance/chart/NQ%3DF?interval=60m&range=3mo&includePrePost=false]

Admitted reports support attributed, not proven-causal, pre-open concerns around AI-infrastructure financing, Nvidia uncertainty, Fed policy framing, and CPI sensitivity. Broadcom’s reported earnings strength and its AVGO extended-hours move are valid company-specific counterevidence, not an index-direction conclusion. [FACT; [11]; https://finance.yahoo.com/markets/stocks/articles/premarket-movers-birkenstock-oxford-industries-130453191.html] [FACT; [12]; https://finance.yahoo.com/markets/stocks/articles/wall-st-futures-slip-nvidia-121628923.html] [FACT; [13]; https://finance.yahoo.com/markets/stocks/articles/nasdaq-100-futures-fall-nscale-080657122.html] [FACT; [14]; https://finance.yahoo.com/technology/ai/articles/broadcom-doubles-revenue-expects-again-112710076.html] [FACT; [15]; https://investorshub.advfn.com/market-news/article/41610/broadcom-shares-rise-as-quarterly-revenue-increases-97-and-ai-chip-demand-supports-above-consensus-guidance] [FACT; [16]; https://query1.finance.yahoo.com/v8/finance/chart/AVGO?interval=15m&range=5d&includePrePost=true] [FACT; [16]; https://query1.finance.yahoo.com/v8/finance/chart/AVGO?interval=15m&range=5d&includePrePost=true]

## Claim audit

| Checked claim | Result | Audit result |
|---|---|---|
| NAS100-C01 | Supported | D1/H1/M15/M5 values, directions, closed timestamps, D1 daily-return arithmetic, and reconstructed-H1 disclosure agree with the supplied market evidence. |
| NAS100-C02 | Supported | NQ futures and QQQ percentage changes agree with separate context series and are not represented as cash-index values. |
| NAS100-C03 | Supported | Broadcom earnings-related evidence and AVGO extended-hours bars now support the specified company-level counterweight; index-level limits remain explicit. |
| NAS100-C04 | Supported | Asia/London/New York state, referenced levels, and measured-record qualification agree with the session evidence. |
| NAS100-C05 | Supported | The 161.06 NAS100-point move, -100.41 configured-stock arithmetic, +261.47 remainder, and individual stated returns agree with supplied values; the report does not call this breadth. |
| NAS100-C06 | Supported | Direct-news coverage is factual and appropriately distinguishes published attributions from demonstrated causality. |
| NAS100-C07 | Supported | Direct NAS100 opinions, company opinions, SEC figures, transcript, bulls-versus-bears, consensus, ratings, options, insider, and government-trade records are appropriately separated from an index thesis. |
| Evidence-family coverage | Supported with limitation | Required evidence families are covered with usable records, gaps, and restrictions. Partial/failed/unsuitable datasets are not converted into support. |

Audit counts: 8 material areas checked; 7 supported, 1 supported with limitations. Findings: 0 CRITICAL, 0 MAJOR, 1 MINOR.

## Findings

| Severity | Claim / location | Problem | Evidence | Required correction |
|---|---|---|---|---|
| MINOR | Technology/growth watchlist context, aggregate 36.865% configured weight statement | The aggregate-weight statement cites only three individual holding sources. The aggregate is supplied in the context block and does not affect the later arithmetic, which is correctly described as supplied. | [17]; https://dng-api.invesco.com/cache/v1/accounts/en_US/shareclasses/QQQ/holdings/fund?idType=ticker&interval=daily&productType=ETF | In a future revision, cite all eight configured holding sources or explicitly cite the supplied configured-total field. This is not material to the conclusion. |

## Evidence-family coverage verification

| Family | Review result |
|---|---|
| Market and charting | D1/H1/M15/M5 cash NAS100 coverage is complete and closed; H1’s reconstructed candle is disclosed; VWAP is correctly unavailable. |
| Factual news | All required admitted direct records are addressed below. Current pre-open reports support attributed caution; historical and timestamp-conflicted records are constrained. |
| Published analysis | Direct NAS100 claims 27 and 69 remain neutral/unspecified; company opinions are not converted into index direction. |
| WIIM | No relevant evidence in the supplied provider inventory. |
| NewsQuantified | Supported cross-company coverage exists, but provider observations are not treated as causal proof or index breadth. |
| Economic and corporate calendars | Supported records are scheduled future events and/or carry stated timing caveats; no realized outcome is inferred. |
| Ratings and fundamentals | Supported SEC figures, analyst insights, ratings, consensus, and bulls-versus-bears records are now substantively and cautiously integrated. |
| Other structured observations | The AVGO transcript plus limited options, insider, and government-trade observations are cited and given no unsupported index-direction weight. |
| Data quality | Options and ratings are partial; several conventional fundamentals failed or have unresolved source time; these gaps support `PARTIAL` status. |

## Required direct-news coverage

| Record | Review treatment |
|---|---|
| [18] | Historical November reference, single-source and immaterial to the 10 December pre-open condition. [FACT; [18]; https://finance.yahoo.com/markets/stocks/articles/coca-cola-ko-brand-based-131040557.html] |
| [11] | Supports attributed Nscale-financing concern and technology pressure, not Broadcom strength. [FACT; [11]; https://finance.yahoo.com/markets/stocks/articles/premarket-movers-birkenstock-oxford-industries-130453191.html] |
| [19] | Supports reported attention to Nvidia, Fed outlook, and inflation data; it remains single-source. [FACT; [19]; https://finance.yahoo.com/markets/live/stock-market-today-dow-sp-500-nasdaq-futures-slide-ahead-of-cpi-report-jensen-huangs-congressional-hearing-124534215.html] |
| [20] | Supports attributed futures weakness before CPI, subject to its feed/page timestamp conflict. [FACT; [20]; https://www.fxempire.com/forecasts/article/sp-500-and-nasdaq-futures-fall-as-cpi-tests-post-fed-recovery-1651205] |
| [12] | Corroborated report concerning futures, Nvidia’s filing timing, Fed signals, and CPI. [FACT; [12]; https://finance.yahoo.com/markets/stocks/articles/wall-st-futures-slip-nvidia-121628923.html] |
| [21] | Corroborated report of early futures weakness after the Fed; not independent causal proof. [FACT; [21]; https://stocktwits.com/news-articles/markets/equity/stock-futures-fall-after-fed-decision-apple-adobe-broadcom-in-focus/cN5ZCoTR9xE] |
| [22] | Corroborated report of futures weakness before CPI. [FACT; [22]; https://www.tradingview.com/news/benzinga:80d9eeb7a094b:0-stock-market-today-dow-jones-s-p-500-futures-fall-ahead-of-cpi-report-avgo-adbe-mtn-resorts-in-focus/] |
| [23] | Corroborated futures report with limited publisher provenance. [FACT; [23]; https://twaslnews1.twaslnews.com/9256271/] |
| [13] | Corroborated Nscale/Nvidia/rates report, retained as attributed reporting. [FACT; [13]; https://finance.yahoo.com/markets/stocks/articles/nasdaq-100-futures-fall-nscale-080657122.html] |
| [24] | Historical prior-cash-session context, not confirmation of the current pre-open state. [FACT; [24]; https://www.fool.com/coverage/stock-market-today/2026/12/09/stock-market-today-dec-9-rivian-automotive-falls-after-autonomy-day-showcases-hands-free-driving/] |
| [25] | Historical pre-Fed context only; feed/page timestamp conflict materially limits timing use. [FACT; [25]; https://www.livemint.com/market/stock-market-news/us-stocks-today-dow-jones-s-p-500-nasdaq-trade-higher-ahead-of-expected-fed-rate-hike-micron-broadcom-shares-ga-11796829261236.html] |

## Prior-review finding verification

| Prior finding | Status in revision 2 |
|---|---|
| NAS100-C03 lacked valid Broadcom evidence | Resolved. The report cites admitted Broadcom records 19 and 23 plus the AVGO reference and last-closed extended-hours bars, while preserving company-versus-index limits. |
| Supported structured families were represented as inspected without traceable integration | Resolved. The report now cites and qualifies SEC figures, analyst insights, ratings, bulls-versus-bears, consensus, transcript, options, insider, government-trade, and NewsQuantified-related coverage. |

## Remaining limitations

Cash NAS100 ends at the 9 December close. Pre-open observations are limited to separate futures and extended-hours instruments. Options and ratings coverage is partial; some conventional fundamentals and trend products are unavailable or unsuitable because of failure, source-time uncertainty, or incomplete coverage. The configured stock group and its weighted remainder are not full-index breadth, sector rotation, constituent attribution, or live exposure.

## Sources

[1] Nasdaq-100, daily bar closing 2026-12-09 21:00 UTC: close 26,852.439.
[2] Nasdaq-100, hourly bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[3] Nasdaq-100, 15-minute bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[4] Nasdaq-100, five-minute bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[5] Nasdaq-100 E-mini futures: last closed bar 2026-12-10 13:15 UTC, close 26,707.75, -0.66% since the cash close.
[6] QQQ outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 650.11, -0.57% since the cash close.
[7] Nasdaq-100 futures, five-minute bar closing 2026-12-09 23:05 UTC: close 27,032.5.
[8] Nasdaq-100 futures, five-minute bar closing 2026-12-10 01:50 UTC: close 26,380.75.
[9] Nasdaq-100 futures, five-minute bar closing 2026-12-09 21:45 UTC: close 27,018.25.
[10] Nasdaq-100 futures, hourly bar closing 2026-11-30 00:00 UTC: close 26,985.75.
[11] finance.yahoo.com, 2026-12-10: Premarket movers: Birkenstock, Oxford Industries sink; Neocloud stocks slide. https://finance.yahoo.com/markets/stocks/articles/premarket-movers-birkenstock-oxford-industries-130453191.html
[12] finance.yahoo.com, 2026-12-10: Wall St futures slip as Nvidia warning, hawkish Fed sap sentiment. https://finance.yahoo.com/markets/stocks/articles/wall-st-futures-slip-nvidia-121628923.html
[13] finance.yahoo.com, 2026-12-10: Nasdaq 100 Futures Fall as Nscale’s Cash Crunch Hits Sentiment. https://finance.yahoo.com/markets/stocks/articles/nasdaq-100-futures-fall-nscale-080657122.html
[14] finance.yahoo.com, 2026-12-10: Broadcom Doubles Revenue and Expects to Do It Again. https://finance.yahoo.com/technology/ai/articles/broadcom-doubles-revenue-expects-again-112710076.html
[15] investorshub.advfn.com, 2026-12-10: Broadcom Shares Rise as Quarterly Revenue Increases 97% and AI Chip Demand Supports Above-Consensus Guidance. https://investorshub.advfn.com/market-news/article/41610/broadcom-shares-rise-as-quarterly-revenue-increases-97-and-ai-chip-demand-supports-above-consensus-guidance
[16] AVGO outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 325, +2.71% since the cash close.
[17] Market, index weights, holdings, NVDA.
[18] finance.yahoo.com, 2026-12-10: Coca-Cola (KO): A Brand-Based Moat, Even as the African Bottling Sale Shrinks Revenue. https://finance.yahoo.com/markets/stocks/articles/coca-cola-ko-brand-based-131040557.html
[19] finance.yahoo.com, 2026-12-10: Stock market today: Dow, S&P 500, Nasdaq futures slide ahead of CPI report, Jensen Huang's congressional hearing. https://finance.yahoo.com/markets/live/stock-market-today-dow-sp-500-nasdaq-futures-slide-ahead-of-cpi-report-jensen-huangs-congressional-hearing-124534215.html
[20] fxempire.com, 2026-12-10: S&P 500 and Nasdaq Futures Fall as CPI Tests Post-Fed Recovery. https://www.fxempire.com/forecasts/article/sp-500-and-nasdaq-futures-fall-as-cpi-tests-post-fed-recovery-1651205
[21] stocktwits.com, 2026-12-10: Stock Futures Fall After Fed Decision — AAPL, ADBE, AVGO In Focus. https://stocktwits.com/news-articles/markets/equity/stock-futures-fall-after-fed-decision-apple-adobe-broadcom-in-focus/cN5ZCoTR9xE
[22] tradingview.com, 2026-12-10: Stock Market Today: Dow Jones, S&P 500 Futures Fall Ahead of CPI Report — AVGO, ADBE, MTN Resorts in Focus. https://www.tradingview.com/news/benzinga:80d9eeb7a094b:0-stock-market-today-dow-jones-s-p-500-futures-fall-ahead-of-cpi-report-avgo-adbe-mtn-resorts-in-focus/
[23] twaslnews1.twaslnews.com, 2026-12-10: Dow Jones futures dip ahead of US CPI report | FXStreet. https://twaslnews1.twaslnews.com/9256271/
[24] fool.com, 2026-12-09: Stock Market Today, Dec. 9: Rivian Automotive Falls After Autonomy Day Showcases Hands-Free Driving | The Motley Fool. https://www.fool.com/coverage/stock-market-today/2026/12/09/stock-market-today-dec-9-rivian-automotive-falls-after-autonomy-day-showcases-hands-free-driving/
[25] livemint.com, 2026-12-09: US stocks today: Dow Jones, Nasdaq trade higher ahead of expected US Fed rate hike; Micron, Broadcom shares gain | Stock Market News. https://www.livemint.com/market/stock-market-news/us-stocks-today-dow-jones-s-p-500-nasdaq-trade-higher-ahead-of-expected-fed-rate-hike-micron-broadcom-shares-ga-11796829261236.html
