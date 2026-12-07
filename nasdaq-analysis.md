# Nasdaq-100 Analysis

**Historical analysis as of 2026-12-07T13:30:00Z**

## Scope and status

This is analysis of NAS100 / ^NDX using closed cash-index bars through 2026-12-04 21:00 UTC and separately identified futures and extended-hours context through the historical cutoff. Futures and QQQ are not substitutes for NAS100 cash pricing. Cash-index VWAP is not applicable, an index has no volume.

**Claim NDX-001: The last completed cash session was a material risk-off move.** NAS100 fell 2.592%, from 27,610.9902 on 3 December to 26,895.3906 on 4 December, exceeding US500’s -1.471% and US30’s -0.774% matched declines. [1] [2] [3] [4] [5] [6]

## Cash-index technical evidence

| Timeframe | Assessment | Evidence |
|---|---|---|
| D1 | Bearish structure, although downside momentum moderated relative to the prior day. Close was below declining EMA20, EMA50 and EMA200. RSI14 was 45.19; -DI 34.79 exceeded +DI 24.09 with ADX14 27.82. MACD line (-417.67) and signal (-578.60) were both below zero, but the line was above the signal; its positive histogram fell to 160.93 from 186.35. ATR14 was 760.63 points, 2.828% of close. | [2] |
| H1 | Bearish intermediate structure. The 26,895.92 close was below declining EMA20, EMA50 and EMA200; RSI14 was 41.52; -DI 35.43 exceeded +DI 14.76 with ADX14 26.46. The final hourly candle was positive, but MACD was below zero and below its signal; histogram remained negative. One H1 candle was reconstructed from closed M15 bars. | [7] |
| M15 | Bearish trend with a small late-session rebound. Price remained below declining EMA20, EMA50 and EMA200; RSI14 was 38.58; -DI 30.75 exceeded +DI 14.76; ADX14 was 38.05. MACD line and signal remained negative, while the positive histogram rose to 9.20. | [8] |
| M5 | Short-term pressure was less directional than M15. Price remained below declining EMA20, EMA50 and EMA200; RSI14 was 45.77 and -DI 23.32 modestly exceeded +DI 20.43. ADX14 was 21.47. MACD line was above its signal but both were negative, with a slightly positive histogram; this indicates stabilization, not a confirmed reversal. | [9] |

**Claim NDX-002: Timeframes agree on bearish underlying structure but disagree on immediacy.** All D1, H1, M15 and M5 closes were below EMA20/50/200. D1’s still-positive but falling MACD histogram and M15/M5 positive histograms show that selling momentum had eased at points; they do not erase the uniformly below-EMA alignment, negative H1 MACD histogram, or D1/H1 directional evidence. [2] [7] [8] [9]

## Context after the last cash close

**Claim NDX-003: Separate futures and extended-hours context was weaker at the historical cutoff.** NQ futures were 26,641.25 at the 13:30 UTC closed bar, 1.052% below their 4 December cash-close reference; QQQ extended-hours was 1.028% below reference, while VIX was 4.410% higher. These are related instruments on different clocks, not cash-index observations. [10] [11] [12]

NQ futures were below declining H1 and M15 EMA20/50/200 measures, with H1 RSI14 37.42 and M15 RSI14 35.85. This supports soft pre-cash sentiment but cannot establish a cash NAS100 move. [13] [14]

## Power of three: NQ futures-session interpretation

**Accumulation.** Asia formed a 498.5-point, 1.8455% range, from 27,120.0 to 26,621.5, wider than its stated usual 1.5233% range. [15] [16]

**Manipulation.** London remained inside the Asia range through 13:25 UTC: it had not taken the Asia low or high. It did take and remain below the prior-day low of 26,818.75 and prior-week low of 26,782.75. [15] [16] [17] [18]

**Distribution.** New York had not started, so no distribution phase can be established. Asia high 27,120.0 and low 26,621.5 remained the unresolved bounds. Prior-day high 27,737.0 and prior-week high 27,792.75 remained untaken; the corresponding lows had been taken. [15] [16] [19] [20]

The comparable “inside” London record contains 127 NAS100_CFD cases from 2020-11-12 through 2026-12-04, with New York up in 54.3% and an uncertainty range of 45.7%–62.7%. This wide interval gives the pattern limited directional weight and is descriptive context, not a forecast.

## News, provider analytics and published opinions

**Claim NDX-004: Admitted reporting identifies technology/AI concern and scheduled-event risk consistent with weaker futures, without proving causation.** Corroborated reports described lower Nasdaq futures ahead of the Federal Reserve decision week; Reuters-attributed reporting separately identified AI-growth doubts and Tesla’s termination of SpaceX merger discussions. [21] https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-tesla-spacex-end-merger-talks-nvidia/ [22] https://financefeeds.com/dow-jones-50760-monday-futures-flat-as-nasdaq-drops-fed-week-bull-51257-bear-50183/ [23] https://finance.yahoo.com/markets/stocks/articles/p-dow-futures-drift-investors-110354057.html [24] https://stocktwits.com/news-articles/markets/equity/fed-decision-broadcom-earnings-bitcoin-s-losing-streak-3-charts-to-watch-this-week/cN5WL6kR9M7 [25] https://finance.yahoo.com/markets/world-indices/articles/asian-shares-trade-mixed-caution-050217810.html [source](<https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-tesla-spacex-end-merger-talks-nvidia/?src=A00220&yptr=yahoo>)

A separate broad-market report described a busy week featuring chip earnings, the Fed decision and Nvidia attention; it is not evidence for Tesla/SpaceX claims. [26] https://finance.yahoo.com/markets/live/stock-market-today-monday-december-7-dow-sp-500-nasdaq-092820982.html

Single-source reporting attributed technology sensitivity to calls for tighter AI-development controls, cybersecurity concerns, Fed positioning and legal scrutiny around Nvidia; another single-source report described AI-growth concern alongside Nvidia legal-relief context. These are reported explanations, not independently established NAS100 causation. [27] https://finance.yahoo.com/markets/stocks/articles/premarket-movers-tesla-drops-nvidia-130405883.html [28] https://finance.yahoo.com/markets/stocks/articles/u-stock-index-futures-rise-003006114.html

**Provider analytics.** The supported Benzinga NewsQuantified dataset contains 51 dated provider observations across all configured companies, observed 5–7 December and fetched before the cutoff. It shows heterogeneous company-level reactions rather than a uniform watchlist response: its 12:43 UTC TSLA observation recorded a -1.151% result and -1.076% result-versus-index reading after the merger-development headline; its 11:37 UTC NVDA observation recorded -1.502% and -1.127%, respectively, around delayed-filing concern; while the 11:44 UTC META observation recorded +1.588% and +2.072%. These are single-provider, entity-level price-response observations, not causal proof, breadth evidence, or NAS100 constituent contribution. [29] [30] [31]

Scheduled high-importance items include the 9 December Fed decision, projections and press conference, followed by 10 December CPI measures. They are future scheduled events, not outcomes. [32] [33] [34] [35] [36] [37] [source](<https://api.benzinga.com/api/v2.1/calendar/economics?pagesize=100&page=1&parameters%5Bdate_from%5D=2026-12-05&parameters%5Bdate_to%5D=2026-12-17&country=USA>) [source](<https://api.benzinga.com/api/v2.1/calendar/economics?pagesize=100&page=0&parameters%5Bdate_from%5D=2026-12-05&parameters%5Bdate_to%5D=2026-12-17&country=USA>)

## Configured-stock context

The supplied watchlist is not Nasdaq-100 breadth and has no supplied index weights. Across the matched 3–4 December period, NVDA (-7.810%), AVGO (-7.818%), MSFT (-3.663%), TSLA (-3.322%), GOOGL (-2.167%) and AMZN (-1.646%) fell more substantially than AAPL (-0.283%) and META (-0.288%). This supports weak performance in this limited technology/growth sample, not a quantified index contribution. [38] [39] [40] [41]

Extended-hours context diverged: NVDA (-5.469%), AVGO (-2.174%) and TSLA (-8.750%) were weaker against their references, while AAPL, MSFT, AMZN, META and GOOGL were higher. [42] [43] [44]

Published views are published opinion and stock-specific. Available bullish views on AVGO and AMZN conflict with the immediate weak-price context, while other covered items are neutral or unspecified; none establishes an index-level outlook. [45] https://www.tradingview.com/news/tradingview:ee73c2a906b2d:0-weekly-recap-q4-revenue-forecast-and-morgan-stanley-s-top-semiconductor-pick/ [46] https://finance.yahoo.com/markets/stocks/articles/broadcom-2-more-top-value-081057469.html [47] https://www.fool.com/investing/2026/12/06/tech-sell-off-the-1-magnificent-seven-stock-most-likely-to-double-by-2030/

## Evidence coverage and use

| Evidence family | Relevant records inspected and use | Limitation/effect |
|---|---|---|
| Cash NAS100 OHLC and indicators | Closed D1/H1/M15/M5 rows used as primary historical price evidence. | Cash data end 4 December; H1 has one reconstructed candle. |
| Cash-index VWAP | Not applicable, an index has no volume; no substitute used. | No index VWAP conclusion. |
| Futures, QQQ, VIX, DXY, US10Y, SOX | NQ, QQQ and VIX used only as separate-instrument context. | US10Y has no post-close bars; SOX has one post-reference bar. [48] [49] |
| Direct factual news | All eight admitted direct NAS100 records inspected. | Corroboration varies; reported explanations do not prove causality. [21] https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-tesla-spacex-end-merger-talks-nvidia/ [22] https://financefeeds.com/dow-jones-50760-monday-futures-flat-as-nasdaq-drops-fed-week-bull-51257-bear-50183/ [27] https://finance.yahoo.com/markets/stocks/articles/premarket-movers-tesla-drops-nvidia-130405883.html [23] https://finance.yahoo.com/markets/stocks/articles/p-dow-futures-drift-investors-110354057.html [24] https://stocktwits.com/news-articles/markets/equity/fed-decision-broadcom-earnings-bitcoin-s-losing-streak-3-charts-to-watch-this-week/cN5WL6kR9M7 [26] https://finance.yahoo.com/markets/live/stock-market-today-monday-december-7-dow-sp-500-nasdaq-092820982.html [25] https://finance.yahoo.com/markets/world-indices/articles/asian-shares-trade-mixed-caution-050217810.html [28] https://finance.yahoo.com/markets/stocks/articles/u-stock-index-futures-rise-003006114.html [source](<https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-tesla-spacex-end-merger-talks-nvidia/?src=A00220&yptr=yahoo>) |
| NewsQuantified/WIIM | Supported provider observations inspected at record level, including TSLA, NVDA and META. | Single provider and company-specific; not index breadth or causality. |
| Published opinions | Available company-specific views, including bullish AVGO and AMZN opinions, retained as attributed dissent. | No NAS100 target or constituent-weight evidence. |
| Economic calendar | Supported Fed and CPI schedule inspected. | Scheduled events are not realized outcomes. |
| Consensus ratings | Supported only for AAPL and MSFT. | Insufficient for an index-level conclusion. |
| Fundamentals, ratings, insider, events, ERX and activity | Failures, access limitations, reference-only or excluded records inspected in inventory. | No fundamental or activity thesis is drawn. |

## Counterevidence and limitations

**Counterevidence NDX-C01.** Final H1 and M15 cash candles were positive; M15/M5 MACD histograms were positive, consistent with a possible short-lived rebound despite broader bearish structure. [7] [8] [9]

**Counterevidence NDX-C02.** Several configured names were positive in extended hours, so NQ-futures weakness does not demonstrate uniform technology weakness. [50] [51] [52] [53]

**Limitations and confidence.** Confidence is medium in the descriptive bearish cash-structure assessment and low in any catalyst interpretation. Cash ^NDX ends on 4 December; later futures and extended-hours data cannot replace it. No constituent weights, breadth, or contribution data are supplied. Provider analytics are dated, company-specific and single-provider. Fundamental coverage is incomplete, and available published opinions remain stock-specific.

## Sources

[1] Nasdaq-100, daily bar closing 2026-12-03 21:00 UTC: close 27,610.99.
[2] Nasdaq-100, daily bar closing 2026-12-04 21:00 UTC: close 26,895.391.
[3] S&P 500, daily bar closing 2026-12-03 21:00 UTC: close 7,405.98.
[4] S&P 500, daily bar closing 2026-12-04 21:00 UTC: close 7,297.07.
[5] Dow Jones, daily bar closing 2026-12-03 21:00 UTC: close 51,156.871.
[6] Dow Jones, daily bar closing 2026-12-04 21:00 UTC: close 50,760.789.
[7] Nasdaq-100, hourly bar closing 2026-12-04 21:00 UTC: close 26,895.924.
[8] Nasdaq-100, 15-minute bar closing 2026-12-04 21:00 UTC: close 26,895.924.
[9] Nasdaq-100, five-minute bar closing 2026-12-04 21:00 UTC: close 26,895.924.
[10] Nasdaq-100 E-mini futures: last closed bar 2026-12-07 13:30 UTC, close 26,641.25, -1.05% since the cash close.
[11] QQQ outside the cash session: last closed bar 2026-12-07 13:30 UTC, close 647.82, -1.03% since the cash close.
[12] Cboe Volatility Index: last closed bar 2026-12-07 13:15 UTC, close 22.73, +4.41% since the cash close.
[13] Nasdaq-100 futures, hourly bar closing 2026-12-07 13:00 UTC: close 26,662.5.
[14] Nasdaq-100 futures, 15-minute bar closing 2026-12-07 13:30 UTC: close 26,641.25.
[15] Nasdaq-100 futures, five-minute bar closing 2026-12-06 23:55 UTC: close 27,101.25.
[16] Nasdaq-100 futures, five-minute bar closing 2026-12-07 01:10 UTC: close 26,701.5.
[17] Nasdaq-100 futures, five-minute bar closing 2026-12-07 08:05 UTC: close 26,836.5.
[18] Nasdaq-100 futures, five-minute bar closing 2026-12-07 10:40 UTC: close 26,785.75.
[19] Nasdaq-100 futures, five-minute bar closing 2026-12-04 01:10 UTC: close 27,730.25.
[20] Nasdaq-100 futures, 15-minute bar closing 2026-12-03 18:00 UTC: close 27,720.75.
[21] investors.com, 2026-12-07: Stock Market Today: Dow Flat, Nasdaq Falls As Tesla, SpaceX End Merger Talks; Nvidia Plunges (Live Coverage). https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-tesla-spacex-end-merger-talks-nvidia/?src=A00220&yptr=yahoo
[22] financefeeds.com, 2026-12-07: Dow Jones 50,760: Futures Flat as Nasdaq Drops 1% Into Fed. https://financefeeds.com/dow-jones-50760-monday-futures-flat-as-nasdaq-drops-fed-week-bull-51257-bear-50183/
[23] finance.yahoo.com, 2026-12-07: Nasdaq, S&P 500 futures fall on AI concerns before Fed meet; Tesla slides. https://finance.yahoo.com/markets/stocks/articles/p-dow-futures-drift-investors-110354057.html
[24] stocktwits.com, 2026-12-07: Fed Decision, Broadcom Earnings, Bitcoin's Losing Streak: 3 Charts To Watch This Week. https://stocktwits.com/news-articles/markets/equity/fed-decision-broadcom-earnings-bitcoin-s-losing-streak-3-charts-to-watch-this-week/cN5WL6kR9M7
[25] finance.yahoo.com, 2026-12-07: Early markets are mixed, Tesla and SpaceX call off merger talks. https://finance.yahoo.com/markets/world-indices/articles/asian-shares-trade-mixed-caution-050217810.html
[26] finance.yahoo.com, 2026-12-07: Stock market today: Dow, S&P 500, Nasdaq futures trade mixed ahead of busy week, bitcoin stabilizes. https://finance.yahoo.com/markets/live/stock-market-today-monday-december-7-dow-sp-500-nasdaq-092820982.html
[27] finance.yahoo.com, 2026-12-07: Premarket movers: Tesla drops; Nvidia, Anthropic slides. https://finance.yahoo.com/markets/stocks/articles/premarket-movers-tesla-drops-nvidia-130405883.html
[28] finance.yahoo.com, 2026-12-07: Wall St futures slide on Anthropic slowdown call; Fed decision looms. https://finance.yahoo.com/markets/stocks/articles/u-stock-index-futures-rise-003006114.html
[29] Newsquantified data (TSLA): Tesla Stock Plunges 11% As Elon Musk's SpaceX Merger Dream Falls Apart. Benzinga.
[30] Newsquantified data (NVDA): Top Analyst Warns Nvidia Delayed 10-Q and 'Jensen Situation' Could Spook Wall Street: 'Worries Around the Street Will Grow. Benzinga.
[31] Newsquantified data (META): MacRumors Reported Meta's Muse AI Agent App Now Available In The EU. Benzinga.
[32] Fed Interest Rate Decision, 2026-12-09 (consensus 4.25, prior 4). Economic calendar, Benzinga.
[33] FOMC Economic Projections, 2026-12-09 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[34] FOMC Press Conference, 2026-12-09 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[35] CPI (MoM), 2026-12-10 (consensus -0.1, prior 0.4). Economic calendar, Benzinga.
[36] CPI (YoY), 2026-12-10 (consensus 3.7, prior 3.7). Economic calendar, Benzinga.
[37] Core CPI (MoM), 2026-12-10 (consensus 0.2, prior 0.3). Economic calendar, Benzinga.
[38] NVDA, daily bar closing 2026-12-03 21:00 UTC: close 150.57.
[39] NVDA, daily bar closing 2026-12-04 21:00 UTC: close 138.81.
[40] AVGO, daily bar closing 2026-12-03 21:00 UTC: close 344.08.
[41] AVGO, daily bar closing 2026-12-04 21:00 UTC: close 317.18.
[42] NVDA outside the cash session: last closed bar 2026-12-07 13:30 UTC, close 131.048, -5.47% since the cash close.
[43] AVGO outside the cash session: last closed bar 2026-12-07 13:30 UTC, close 310.02, -2.17% since the cash close.
[44] TSLA outside the cash session: last closed bar 2026-12-07 13:30 UTC, close 374.58, -8.75% since the cash close.
[45] Morgan Stanley, 2026-12-07: Weekly Recap: Q4 revenue forecast and Morgan Stanley’s top semiconductor pick. https://www.tradingview.com/news/tradingview:ee73c2a906b2d:0-weekly-recap-q4-revenue-forecast-and-morgan-stanley-s-top-semiconductor-pick/
[46] finance.yahoo.com, 2026-12-07: Broadcom And 2 More Top Value Stocks To Watch. https://finance.yahoo.com/markets/stocks/articles/broadcom-2-more-top-value-081057469.html
[47] fool.com, 2026-12-06: Tech Sell-Off: The 1 "Magnificent Seven" Stock Most Likely to Double by 2030. https://www.fool.com/investing/2026/12/06/tech-sell-off-the-1-magnificent-seven-stock-most-likely-to-double-by-2030/
[48] US 10-year Treasury yield: last closed bar 2026-12-04 20:14 UTC, close 5.022, +0.00% since the cash close.
[49] PHLX Semiconductor Index: last closed bar 2026-12-04 21:15 UTC, close 9,362.482, +0.02% since the cash close.
[50] AAPL outside the cash session: last closed bar 2026-12-07 13:30 UTC, close 347.51, +0.53% since the cash close.
[51] MSFT outside the cash session: last closed bar 2026-12-07 13:30 UTC, close 452.558, +0.56% since the cash close.
[52] META outside the cash session: last closed bar 2026-12-07 13:30 UTC, close 634, +1.34% since the cash close.
[53] GOOGL outside the cash session: last closed bar 2026-12-07 13:30 UTC, close 288.92, +1.27% since the cash close.
