# Nasdaq-100 Analysis

**Historical analysis as of 2026-12-10T03:00:00Z**

## Overall assessment

**NAS100-C01: Analysis:** The 9 December cash-session recovery was technically constructive at short horizons but did not repair the daily downtrend. NAS100 rose 0.603% from 26,691.3809 to 26,852.4395, yet the D1 close remained below declining EMA20, EMA50 and EMA200. The H1, M15 and M5 rebound therefore conflicts with the higher-timeframe trend rather than confirms a completed reversal. Evidence: [1] and [2].

**NAS100-C02: Analysis:** The cash close preceded material overnight weakness in the separate NQ futures instrument. NQ futures fell 1.227% from the cash-close reference to 02:45Z, after Asia first exceeded the previous-day high and then fell through the prior-week low. This is adverse context, not a NAS100 cash-index observation or a forecast. Evidence: [3] and [4]; https://query1.finance.yahoo.com/v8/finance/chart/NQ%3DF?interval=5m&range=5d&includePrePost=false.

**Confidence:** Medium for the description of conflicting timeframes; low for causal attribution. The evidence supports a cash-session rebound alongside an unresolved daily decline and event-sensitive overnight context, not a trading conclusion.

## Evidence coverage and use

| Family | Records inspected / usable | Status and effect |
|---|---|---|
| Cash market and charting | NAS100 D1/H1/M15/M5, all READY; all latest bars closed at 2026-12-09 21:00Z | Used. H1 has one reconstructed candle from closed M15 bars; index VWAP is unavailable by design. |
| Factual news | All direct NAS100 records listed in the factual-news table below, plus relevant NVDA, AVGO, Fed and watchlist context | Used as FACT/reported fact only; publication-time conflicts limit timing inference. |
| Published opinions | [5] and watchlist-related claims | Used as published opinion, not fact. The sole direct NAS100 opinion is neutral/unspecified. |
| WIIM | No separately identified qualifying WIIM dataset in the supplied inventory | GAP; no causal explanation inferred from price moves. |
| NewsQuantified | 125 supported watchlist records, including 43 NVDA records | Inspected as provider data. They do not establish index causality; no specific record is relied upon for a material claim here. |
| Economic/corporate calendar | 10 December CPI and jobless-claims records | Used as scheduled-event context only; no result was available at cutoff. |
| Ratings and fundamentals | Supported SEC figures for all eight configured companies; supported MSFT insight/rating; most valuation/fundamental datasets failed or were time-unresolved | PARTIAL. Filed operating data support a generally strong historic earnings backdrop but cannot establish valuation or current breadth. |
| Other structured observations | Supported options activity for AAPL/MSFT, government trades, insider transactions, AVGO transcript; short interest empty | PARTIAL. Inspected; no broad, time-aligned index inference is justified. |
| Data quality | Historical mode; complete cash OHLC histories; provider inventories include failed, partial, reference-only and access-denied datasets | Material limitation. The configured watchlist is not Nasdaq-100 breadth. |

## Market structure by timeframe

| Timeframe | Closed observation | Interpretation |
|---|---|---|
| D1 | Close 26,852.4395, below EMA20 27,131.9132, EMA50 27,962.5850 and EMA200 27,900.5197; EMA20 and EMA50 slopes negative. RSI14 45.77. MACD histogram +98.52 and rising, while MACD line remains negative. ATR14 705.18, 2.626% of close; ADX 26.44 with -DI 33.97 above +DI 23.52. [2] | **NAS100-C03, Analysis:** Daily momentum improved within a still-negative moving-average structure. The positive, rising histogram is consistent with decelerating downside momentum, not by itself a bullish trend change. |
| H1 | Close 26,852.2324 above EMA20 26,701.9012 and EMA50 26,805.6440, but below EMA200 27,426.1470. RSI14 54.12; MACD histogram +28.51 and rising; ADX 22.14 with -DI above +DI. Final bar rose 1.535% from the previous H1 close and spanned 431.13 points. [6] | **NAS100-C04, Analysis:** The late H1 impulse restored short-term momentum, but price remained below the longer H1 average and directional measures were not uniformly positive. |
| M15 | Close 26,852.2324 above EMA20/50/200; EMA20 and EMA50 slopes positive. RSI14 58.08. MACD histogram -2.23 but rising; ADX 19.33. Final 15-minute bar rose 0.878% with a 255.44-point range. [7] | **NAS100-C05, Analysis:** M15 price and moving averages were constructive, while the still-negative MACD histogram and low ADX qualify the strength of that signal. |
| M5 | Close 26,852.2324 above EMA20/50/200; RSI14 66.68; MACD histogram +29.70 and rising; ADX 21.52 with +DI 37.88 above -DI 20.91. [8] | **NAS100-C06, Analysis:** M5 showed the clearest closing recovery, but its elevated RSI is an observation rather than evidence of an imminent reversal or continuation. |

Cash-index VWAP is not applicable, an index has no volume on every timeframe and was not substituted with ETF, futures, or other-instrument VWAP.

## Factual-news integration

| Evidence | Classification and relevance |
|---|---|
| [9], https://www.fool.com/coverage/stock-market-today/2026/12/09/stock-market-today-dec-9-rivian-automotive-falls-after-autonomy-day-showcases-hands-free-driving/ | FACT: a broad index-session update focused on Rivian; it does not establish a NAS100-wide driver. |
| [10], https://www.fxempire.com/forecasts/article/nasdaq-climbs-on-chip-gains-as-sp-500-stalls-ahead-of-fed-decision-1651039 | FACT: reported chip-led Nasdaq strength before the Fed decision. It agrees with the cash-session recovery but is not independent proof of causation. |
| [11], https://www.livemint.com/market/stock-market-news/us-stocks-today-dow-jones-s-p-500-nasdaq-trade-higher-ahead-of-expected-fed-rate-hike-micron-broadcom-shares-ga-11796829261236.html | FACT: described mixed U.S. trading and attention to the expected policy decision. Timing conflicts constrain intraday sequencing. |
| [12], https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-fed-meeting-nvidia-10-q-nvda-stock/ | FACT: described major indexes as narrowly mixed after Fed comments and identified Nvidia’s filing as a focus. |
| [13], https://finance.yahoo.com/markets/stocks/articles/premarket-movers-lululemon-plunges-aerovironment-123635883.html | Reported fact, single source: described weaker futures and attention to Nvidia’s filing and Broadcom earnings. This supports event sensitivity, not a completed cash-index outcome. |
| [14], https://www.hindustantimes.com/world-news/us-news/us-stock-futures-fall-as-dow-s-p-500-and-nasdaq-100-drop-ahead-of-feds-final-2026-rate-decision-101796811217040.html | FACT: reported lower index futures before the Fed decision. Futures are distinct instruments from NAS100 cash. |
| [15], https://investorshub.advfn.com/market-news/article/41505/us-stock-futures-decline-ahead-of-nvidia-filing-deadline-broadcom-earnings-and-federal-reserve-decision-dow-jones-sp-nasdaq-wall-street | FACT: reported lower futures ahead of the Nvidia filing, Broadcom earnings and Fed decision. |
| [16], https://finance.yahoo.com/markets/stocks/articles/nvidia-10-q-filing-deadline-093155871.html | Reported claim: reported lower U.S. futures and attention to the AI trade, Nvidia filing and Fed decision. |
| [17], https://stocktwits.com/news-articles/markets/equity/s-and-p-500-nasdaq-dow-stage-mild-comeback-as-investors-brace-for-fed-decision-nvda-ant-tsla-lulu-in-focus/cN5jWvGR9vT | FACT: reported a mild prior-session U.S. index comeback and falling futures before the decision. |
| [18], https://www.benzinga.com/markets/equities/26/12/63965912/stock-market-today-cybersecurity-rebound-charter-sailpoint-microsoft | Reported fact, single source: reported that the Nasdaq-100 gained 0.4% on 8 December. |

**NAS100-C07: Analysis:** The factual record coherently establishes an event-heavy environment involving the Fed, Nvidia’s delayed filing and Broadcom results, and it documents a chip-related recovery during the cash session. It does not establish a single causal explanation for the precise NAS100 close because several records have feed/page timestamp conflicts and several describe futures rather than the cash index.

The Federal Reserve’s primary-source statement records a unanimous decision to raise the target range; its truncated supplied summary does not provide a usable rate figure. [19], https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm.

## Watchlist and constituent context

The configured sample is eight stocks, not Nasdaq-100 breadth. On the matched 8–9 December cash-session basis, NVDA (+2.279%) and AVGO (+1.388%) rose while AAPL (-0.503%), MSFT (-3.982%), AMZN (-0.725%), META (-1.430%), GOOGL (-0.706%) and TSLA (-4.299%) fell. NAS100 rose 0.603%.

| Symbol | Return | Evidence |
|---|---:|---|
| NAS100 | +0.603% | [1]; [2] |
| NVDA | +2.279% | [20]; [21] [source](<https://query1.finance.yahoo.com/v8/finance/chart/NVDA?interval=1d&range=2y&includePrePost=false&events=div%2Csplits>) |
| AAPL | -0.503% | [22]; [23] [source](<https://query1.finance.yahoo.com/v8/finance/chart/AAPL?interval=1d&range=2y&includePrePost=false&events=div%2Csplits>) |
| MSFT | -3.982% | [24]; [25] [source](<https://query1.finance.yahoo.com/v8/finance/chart/MSFT?interval=1d&range=2y&includePrePost=false&events=div%2Csplits>) |
| AMZN | -0.725% | [26]; [27] [source](<https://query1.finance.yahoo.com/v8/finance/chart/AMZN?interval=1d&range=2y&includePrePost=false&events=div%2Csplits>) |
| META | -1.430% | [28]; [29] [source](<https://query1.finance.yahoo.com/v8/finance/chart/META?interval=1d&range=2y&includePrePost=false&events=div%2Csplits>) |
| AVGO | +1.388% | [30]; [31] [source](<https://query1.finance.yahoo.com/v8/finance/chart/AVGO?interval=1d&range=2y&includePrePost=false&events=div%2Csplits>) |
| GOOGL | -0.706% | [32]; [33] [source](<https://query1.finance.yahoo.com/v8/finance/chart/GOOGL?interval=1d&range=2y&includePrePost=false&events=div%2Csplits>) |
| TSLA | -4.299% | [34]; [35] [source](<https://query1.finance.yahoo.com/v8/finance/chart/TSLA?interval=1d&range=2y&includePrePost=false&events=div%2Csplits>) |

**NAS100-C08: Analysis:** The index gain despite six declining configured stocks indicates that this sample was mixed and insufficient as breadth. The supplied 8 December QQQ holdings weights identify AAPL, MSFT, NVDA, AMZN, META, AVGO, GOOGL and TSLA as 37.464% of the fund’s holdings, but those point-in-time weights cannot be treated as live weights. [36]; [37]; [38]; [39]; [40]; [41]; [42]; [43], https://dng-api.invesco.com/cache/v1/accounts/en_US/shareclasses/QQQ/holdings/fund?idType=ticker&interval=daily&productType=ETF.

Supported SEC records show historic revenue and earnings growth for several AI-exposed firms, including NVDA’s filed quarter ended 25 October with revenue up 103.214% year on year, while Microsoft’s September quarter revenue rose 18.804% year on year. These historic filings are not explanations for the 9 December move. [44], https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/; [45], https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/.

## Published views and structured-provider context

**NAS100-C09: Published opinion:** The only direct NAS100 published claim is neutral/unspecified and lists technical downside risk without an explicit direction, target or horizon. [5], https://finance.yahoo.com/markets/stocks/articles/born2trades-2027-market-outlook-p-130200069.html.

Benzinga’s supported bull-versus-bear records present conflicting attributed cases for every configured company, including AI demand/cyclicality for NVDA and AVGO, cloud/AI execution risk and upside for MSFT, and valuation/operational tensions across the remaining sample. They are source opinions rather than independently verified forecasts. [46]; [47]; [48]; [49]; [50]; [51]; [52]; [53].

A supported Tigress Financial opinion maintained a Buy rating and $710 target on MSFT on 8 December. It is a firm-specific, attributed opinion, and its target is not extended to NAS100. [54].

## Futures sessions and power-of-three reading

**NAS100-C10: Analysis:** Asia, through 02:50Z, was not an accumulation range in the narrow sense: NQ futures covered 734.25 points, or 2.718%, from 27,058.00 to 26,323.75. It traded beyond the 27,049.50 previous-day high immediately and subsequently through the 26,782.75 previous-week low. [55]; [56]; [4].

London and New York had not started at the cutoff, so the requested manipulation and distribution phases cannot be assessed. The prior-day low of 26,310.00 and prior-week high of 27,792.75 remained untaken in the session data then available. No measured power-of-three historical record was supplied beside this day’s case; no frequency inference is made. These are futures-session observations, not cash NAS100 levels.

## Scheduled-event limitations

Five high-importance 10 December U.S. CPI-related releases and initial jobless claims were scheduled after the cutoff, so they are known event risks rather than realised evidence: [57]; [58]; [59]; [60]; [61]. [source](<https://api.benzinga.com/api/v2.1/calendar/economics?pagesize=100&page=1&parameters%5Bdate_from%5D=2026-12-08&parameters%5Bdate_to%5D=2026-12-20&country=USA>)

## Counterevidence and limitations

- The daily cash close stayed below all three cited daily EMAs and daily -DI remained above +DI, opposing the short-horizon recovery.
- The cash session ended with positive M5/H1 momentum, opposing a uniformly bearish reading.
- The subsequent NQ futures selloff is a separate, later-trading instrument and cannot replace the NAS100 cash close.
- News contains timestamp conflicts and a mixture of corroborated, single-source and reported-claim records; it supports event context, not a verified causal narrative.
- Several fundamentals, valuation, balance-sheet and cash-flow datasets failed; price-ratio and ticker-trend records were excluded due to unresolved source time.
- No index VWAP, full Nasdaq breadth, live constituent weights, or independently admitted current valuation comparison is available.
- This assessment is historical as of the stated cutoff and is not current market research, a recommendation, or a trading setup.

## Sources

[1] Nasdaq-100, daily bar closing 2026-12-08 21:00 UTC: close 26,691.381.
[2] Nasdaq-100, daily bar closing 2026-12-09 21:00 UTC: close 26,852.439.
[3] Nasdaq-100 E-mini futures: last closed bar 2026-12-10 02:45 UTC, close 26,555.5, -1.23% since the cash close.
[4] Nasdaq-100 futures, five-minute bar closing 2026-12-10 01:05 UTC: close 26,781.
[5] finance.yahoo.com, 2026-12-09: Born2trade's 2027 market outlook: S&P 500, Nasdaq 100, gold and USD/JPY. https://finance.yahoo.com/markets/stocks/articles/born2trades-2027-market-outlook-p-130200069.html
[6] Nasdaq-100, hourly bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[7] Nasdaq-100, 15-minute bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[8] Nasdaq-100, five-minute bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[9] fool.com, 2026-12-09: Stock Market Today, Dec. 9: Rivian Automotive Falls After Autonomy Day Showcases Hands-Free Driving | The Motley Fool. https://www.fool.com/coverage/stock-market-today/2026/12/09/stock-market-today-dec-9-rivian-automotive-falls-after-autonomy-day-showcases-hands-free-driving/
[10] fxempire.com, 2026-12-09: Nasdaq Climbs on Chip Gains as S&P 500 Stalls Ahead of Fed Decision. https://www.fxempire.com/forecasts/article/nasdaq-climbs-on-chip-gains-as-sp-500-stalls-ahead-of-fed-decision-1651039
[11] livemint.com, 2026-12-09: US stocks today: Dow Jones, Nasdaq trade higher ahead of expected US Fed rate hike; Micron, Broadcom shares gain | Stock Market News. https://www.livemint.com/market/stock-market-news/us-stocks-today-dow-jones-s-p-500-nasdaq-trade-higher-ahead-of-expected-fed-rate-hike-micron-broadcom-shares-ga-11796829261236.html
[12] investors.com, 2026-12-09: Stock Market Today: Nasdaq Reverses Higher As U.S. Shutdown Looms; Nvidia 10-Q On Watch. https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-fed-meeting-nvidia-10-q-nvda-stock/
[13] finance.yahoo.com, 2026-12-09: Premarket movers: Lululemon plunges; AeroVironment, Synopsys jump. https://finance.yahoo.com/markets/stocks/articles/premarket-movers-lululemon-plunges-aerovironment-123635883.html
[14] hindustantimes.com, 2026-12-09: US stock futures fall as Dow, S&P 500 and Nasdaq-100 drop ahead of Fed's final 2026 rate decision. https://www.hindustantimes.com/world-news/us-news/us-stock-futures-fall-as-dow-s-p-500-and-nasdaq-100-drop-ahead-of-feds-final-2026-rate-decision-101796811217040.html
[15] investorshub.advfn.com, 2026-12-09: US Stock Futures Decline Ahead of Nvidia Filing Deadline, Broadcom Earnings and Federal Reserve Decision: Dow Jones, S&P, Nasdaq, Wall Street. https://investorshub.advfn.com/market-news/article/41505/us-stock-futures-decline-ahead-of-nvidia-filing-deadline-broadcom-earnings-and-federal-reserve-decision-dow-jones-sp-nasdaq-wall-street
[16] finance.yahoo.com, 2026-12-09: Nvidia 10-Q filing deadline; Fed decision ahead - what’s moving markets. https://finance.yahoo.com/markets/stocks/articles/nvidia-10-q-filing-deadline-093155871.html
[17] stocktwits.com, 2026-12-09: S&P 500, Nasdaq, Dow Stage Mild Comeback As Investors Brace For Fed Decision — NVDA, ANT, TSLA, LULU In Focus. https://stocktwits.com/news-articles/markets/equity/s-and-p-500-nasdaq-dow-stage-mild-comeback-as-investors-brace-for-fed-decision-nvda-ant-tsla-lulu-in-focus/cN5jWvGR9vT
[18] benzinga.com, 2026-12-08: Cyber Stocks Rebound, Charter Soars 13.1%: Stock Market Today. https://www.benzinga.com/markets/equities/26/12/63965912/stock-market-today-cybersecurity-rebound-charter-sailpoint-microsoft
[19] federalreserve.gov, 2026-12-09: Federal Reserve issues FOMC statement. https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
[20] NVDA, daily bar closing 2026-12-08 21:00 UTC: close 129.86.
[21] NVDA, daily bar closing 2026-12-09 21:00 UTC: close 132.82.
[22] AAPL, daily bar closing 2026-12-08 21:00 UTC: close 354.05.
[23] AAPL, daily bar closing 2026-12-09 21:00 UTC: close 352.27.
[24] MSFT, daily bar closing 2026-12-08 21:00 UTC: close 476.88.
[25] MSFT, daily bar closing 2026-12-09 21:00 UTC: close 457.89.
[26] AMZN, daily bar closing 2026-12-08 21:00 UTC: close 259.43.
[27] AMZN, daily bar closing 2026-12-09 21:00 UTC: close 257.55.
[28] META, daily bar closing 2026-12-08 21:00 UTC: close 660.62.
[29] META, daily bar closing 2026-12-09 21:00 UTC: close 651.17.
[30] AVGO, daily bar closing 2026-12-08 21:00 UTC: close 312.04.
[31] AVGO, daily bar closing 2026-12-09 21:00 UTC: close 316.37.
[32] GOOGL, daily bar closing 2026-12-08 21:00 UTC: close 284.55.
[33] GOOGL, daily bar closing 2026-12-09 21:00 UTC: close 282.54.
[34] TSLA, daily bar closing 2026-12-08 21:00 UTC: close 364.7.
[35] TSLA, daily bar closing 2026-12-09 21:00 UTC: close 349.02.
[36] Market, index weights, holdings, AAPL.
[37] Market, index weights, holdings, MSFT.
[38] Market, index weights, holdings, NVDA.
[39] Market, index weights, holdings, AMZN.
[40] Market, index weights, holdings, META.
[41] Market, index weights, holdings, AVGO.
[42] Market, index weights, holdings, GOOGL.
[43] Market, index weights, holdings, TSLA.
[44] NVIDIA CORP, quarter to 2026-10-25. SEC EDGAR.
[45] MICROSOFT CORP, quarter to 2026-09-30. SEC EDGAR.
[46] Bulls vs bears (AAPL). Benzinga.
[47] Bulls vs bears (AVGO). Benzinga.
[48] Bulls vs bears (AMZN). Benzinga.
[49] Bulls vs bears (NVDA). Benzinga.
[50] Bulls vs bears (TSLA). Benzinga.
[51] Bulls vs bears (GOOGL). Benzinga.
[52] Bulls vs bears (MSFT). Benzinga.
[53] Bulls vs bears (META). Benzinga.
[54] Analyst insights (MSFT). Benzinga.
[55] Nasdaq-100 futures, five-minute bar closing 2026-12-09 23:05 UTC: close 27,032.5.
[56] Nasdaq-100 futures, five-minute bar closing 2026-12-10 01:50 UTC: close 26,380.75.
[57] Initial Jobless Claims, 2026-12-10 (consensus 191,000, prior 181,000). Economic calendar, Benzinga.
[58] CPI (MoM), 2026-12-10 (consensus -0.1, prior 0.4). Economic calendar, Benzinga.
[59] CPI (YoY), 2026-12-10 (consensus 3.7, prior 3.7). Economic calendar, Benzinga.
[60] Core CPI (YoY), 2026-12-10 (consensus 2.9, prior 2.6). Economic calendar, Benzinga.
[61] Core CPI (MoM), 2026-12-10 (consensus 0.2, prior 0.3). Economic calendar, Benzinga.
