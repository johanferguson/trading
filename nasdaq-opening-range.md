# Nasdaq-100 Opening Range Sentiment

**Opinion for the window: BEARISH, with low confidence.** From the opening price of the cash session of 8 December 2026 to the price at 10:00 New York time, the evidence points to NAS100 ending the window below where it opens, by a modest amount. The evidence separately indicates a gap up of about 0.6% at the open; that gap is where the window starts and is not the opinion.

## Scope, timing and labels

- Requested cash session: 2026-12-08 (Tuesday).
- Window: 2026-12-08T14:30:00Z to 2026-12-08T15:00:00Z (09:30 to 10:00 New York time).
- Acquisition cutoff: 2026-12-08T13:30:00Z. Analysis mode: HISTORICAL, as in the frozen bundle.
- Timing basis: written before the open. No bar of the window exists in the evidence. The last closed cash bar ends 2026-12-07T21:00:00Z ([1]); the last futures bar closes at the cutoff ([2]).
- Observed last session, observed overnight trade and the outlook for the window are kept apart below. Everything about the window is outlook.
- This report is analysis. Futures, VIX, the dollar, the 10-year yield, the semiconductor index and extended-hours bars are separate instruments on other clocks, never NAS100 cash observations.

## Upstream reports and verdicts

| Report | Verdict | Use here |
|---|---|---|
| nasdaq-analysis.md, revision 2 | Pass with limitations | Read in full; its bearish higher-timeframe reading and its separation of futures from cash agree with the original rows checked here. Its minor finding (an AMZN citation gap in NQX-016) does not touch this call. |
| sp500-analysis.md, revision 2 | Pass with limitations | Read for cross-index context only. |
| dow-analysis.md, revision 2 | Pass with limitations | Read for cross-index context only. |
| stocks-analysis.md, revision 3 | REVISE (not accepted) | Not used as accepted evidence. The review found that META-C01 misstates the final 15-minute close against session VWAP. Every stock figure below is taken from the original extended-hours, daily and weight rows, not from that report. The defect has no effect on this call, which does not rest on META's VWAP. |

## Method

The method is qualitative, in four steps that are kept apart.

1. **Where the window starts.** The gap is estimated from the Nasdaq-100 futures at the cutoff less the futures premium over the cash index at the last cash close, then placed against Monday's cash levels and the cash moving averages.
2. **Momentum into the open.** The overnight futures bars are read session by session (the power of three), for lower or higher highs after the overnight peak, together with whether pre-market prices stand at or below their highs since the close.
3. **Trend.** The closed daily, hourly and 15-minute cash bars show whether an opening rise would meet a rising or a falling structure. These indicators are all derived from the same prices and count as one piece of evidence, not several.
4. **Base rate.** The supplied table of 20 earlier opening ranges is split by the sign of the gap.

News, published opinions and provider observations are used for one question: whether the rebound has a fresh driver or is a relief move. No weights or thresholds are used. Steps 2 and 3 carry the most weight because they describe the hour and the structure the window opens into; step 4 is a check on whether the idea has any recent support.

## What the evidence shows about the gap

- Nasdaq-100 futures closed their last bar before the cutoff at 26,650.00, which is 159.25 points (0.601%) above their level at Monday's cash close ([3]).
- At Monday's cash close the future stood 36.57 points above the cash index ([4]). If that premium still held, 26,650 on the future would correspond to roughly 26,613 on the cash index, about 0.6% above the close of 26,454.18 ([5]). This is an indication an hour before the open, not an observed opening price.
- QQQ in extended hours agrees: 647.71, up 0.564% ([6]). It tracks the same stocks, so it is not independent confirmation.
- Reports published before the cutoff describe the same rise: Nasdaq-100 futures up 0.6% and S&P 500 futures up 0.4% ([7]), with futures higher "as chip stocks recover" ([8]).
- A cash level near 26,613 would lie just under Monday's cash session high of 26,635.73 ([5]). It would be above Monday's own opening range, whose high was 26,594.23 ([9], [10]). It would be below the falling 15-minute EMA50 at 26,682.62 ([1]) and the falling hourly EMA20 at 26,798.43 ([11]).

The gap evidence therefore says: a moderate gap up, into the top of Monday's range and beneath falling averages. It says nothing by itself about direction inside the window.

## Sessions through the power of three

All figures in this section are futures prices.

**Accumulation: present.** Asia built a range from 26,411.75 ([12]) to 26,724.00 ([13]). That is 312.25 points or 1.18%, narrower than its usual 1.52%. The range was not flat: the low came in the first hour and the session climbed to its high by 06:15 UTC, so it reads as a rise that then went quiet.

**Manipulation: a sweep of the high and a return inside.**
- London traded above Asia's high from 09:00 UTC ([14]) and reached 26,742.50 at 09:05 UTC ([15]), only 18.5 points (0.07%) beyond.
- It then fell to 26,585.00 at 10:40 UTC ([16]).
- The recovery from that low stopped at 26,719.50 in the 12:00 UTC hour, below Asia's high ([17]).
- The last bar before the cutoff closed at 26,650.00, 0.28% under Asia's high ([2]).
- London was still in progress at the cutoff, with an hour to run.

**Distribution: not started.** What it leaves New York:
- Above: Asia's high and London's high (26,724.00 and 26,742.50), then last week's low at 26,782.75 ([18]). That low was already broken when Asia began ([19]) and has not been regained; the overnight peak stopped 40 points short of it.
- Below: London's low at 26,585.00, Asia's low at 26,411.75 and the previous day's low at 26,373.50 ([20]), which Asia did not reach.
- Far above and untouched: the previous day's high at 27,120.00 ([21]) and the previous week's high at 27,792.75 ([22]).

**The measured record.** The supplied count on the NAS100 CFD covers 1,433 days from 2020-11-12 to 2026-12-07. Of these, 108 days had a tight Asia whose high London swept.

| Outcome on the 108 days | Share | Range of doubt | All 1,433 days |
|---|---:|---:|---:|
| New York rose | 49.1% | 39.8% to 58.4% | 53.5% |
| New York went against the sweep | 50.9% | 41.6% to 60.2% | not compared |
| New York reached the other end of Asia | 73.1% | 64.1% to 80.6% | 61.3% (56.6% to 65.8%) |

- On direction the record shows nothing: the idea that a swept high is followed by a falling New York session has been a coin toss.
- The one figure that stands apart is the reach to the opposite end of Asia, which here is the low at 26,411.75. On such days New York has more often than usual traded down to it at some point.
- The record describes the whole New York session on a CFD, not a 30-minute window, and does not say when the reach happens.

Weight given: small. It agrees with a bearish reading of the window without carrying it. The sweep matters here less as a pattern than as a plain observation: the overnight rise was rejected twice at the same place.

The S&P 500 and Dow futures show the same shape: a tight Asia, a swept high and a return ([23], [24]). Three index futures moving together are one observation, not three. The S&P 500 record for the same case leans the other way (New York rose on 61.5% of 96 days from 2020-11-12 to 2026-12-04, range 51.5% to 70.6%), which is noted under the contrary case.

## Evidence for the window

### Observed overnight momentum (futures)

The 15-minute bars since the cash close ([3]) show the gain was made between 02:00 and 06:15 UTC. After the 09:05 UTC peak the highs of successive recoveries were lower: 26,742.50, then 26,719.50, then 26,693.25 ([25]), then 26,685.25. The final bar fell 33.5 points to a close of 26,650.00 ([2]).

On the 5-minute futures bars the last close is below the 20- and 50-period averages with a negative MACD histogram ([26]). The 15-minute ADX is 13.5, so this is a drift, not a trend. At the cutoff the future was 92.5 points under its overnight high and 65 points above London's low.

### Observed last session (cash)

- Monday closed at 26,454.18, down 1.64%, below the EMA20, EMA50 and EMA200 on the daily bar, with daily ADX 27.5 and -DI above +DI ([5]).
- The hourly bar is the strongest statement of trend: ADX 38.6, -DI 37.1 against +DI 11.3, RSI 34.8, EMA20 and EMA50 falling ([11]).
- The last 5-minute bars showed a small bounce into the close, with ADX 13.3 ([27]).
- The two most recent opening windows, on 4 and 7 December, both ended below their opens ([28], [29], [9], [10]).

An opening rise of 0.6% would not repair any of this. It would bring price up toward averages that are falling.

### Configured stocks and index weights (extended hours)

| Stock | Change since cash close | Source |
|---|---:|---|
| META | +2.43% | [30] |
| NVDA | +1.38% | [31] |
| GOOGL | +0.96% | [32] |
| AMZN | +0.60% | [33] |
| AVGO | +0.44% | [34] |
| MSFT | +0.41% | [35] |
| AAPL | -0.17% | [36] |
| TSLA | -1.34% | [37] |

- By the published weights the eight stocks account for about +50.5 index points since the close, against -108.92 in Monday's session ([38], [39], [40], [41]). The rest of the index has no price before the open, so breadth is a GAP.
- The stocks named in the rebound reports were below their highs since the close: NVDA 132.64 against 134.45, AVGO 311.70 against 316.16, MSFT 460.60 against 462.87, and QQQ 647.71 against 650.28, a high set in the 09:00 UTC bar ([6]). META was the exception, near its high.
- AAPL, the largest weight at 8.89%, and TSLA were lower.
- Extended-hours bars are thinly traded. One QQQ bar shows a low of 643.68 that no neighbouring bar supports, which is a reminder of how loosely these prints should be read.

### News, published opinions and provider observations

- **Factual news.** Reports describe a rebound after a two-day sell-off in AI stocks ([42]), Nvidia "recovering some ground after a steep four-session selloff" while Tesla stayed under pressure ([43], [44]), and investors buying the dip in technology ([45], single source). The same reports place the Federal Reserve meeting ahead ([7], [8]). One report calls the index a deep correction, about 15.3% below its record close ([46], single source). None of the admitted records reports a new development that would explain a lasting change of direction; the pressures reported on Monday remain in place (AI controls and Nvidia scrutiny in [47], an AI-safety warning in [48]).
- **Published opinions.** These are long-horizon and mixed: bullish on AMZN ([49]), NVDA ([50]), AAPL ([51]) and the wider market into 2027 ([52]). One piece is titled "Tech Futures Rise; Market Nears Bearish Signal" ([53], title only, timestamps in conflict). None speaks to a 30-minute window, and they are not used for direction.
- **Provider observations.** A NewsQuantified record logs the pre-market headline "NVIDIA Stock Is Gaining Tuesday: What's Going On?" ([54]). It is a single-provider observation of a headline and a price reaction, not a cause. Consensus ratings cover only AAPL and MSFT, both BUY over twelve months ([55], [56]). Unusual options activity covers the same two stocks, is page-limited and shows activity only ([57]). The SEC figures are quarterly history ([58]). None of these bears on the window.

### Other context instruments

- VIX stood at 22.21, down 4.7% since the cash close, last bar 13:15 UTC ([59]). Falling volatility goes with the rebound and is contrary evidence.
- The dollar index was 0.19% higher ([60]).
- The 10-year yield has no closed bar since the cash close ([61]): GAP.
- The semiconductor index has only one bar after the close ([62]): GAP for the morning.
- Any link between these and the first 30 minutes is untested here.

### Scheduled releases

| Release | Time (New York) | Position | Result |
|---|---|---|---|
| Unit Labor Costs, Nonfarm Productivity ([63], [64]) | 8 December, 08:30 | Before the window, at the cutoff | Unknown; no futures bar after them is in the evidence |
| BEA October trade release ([65]) | 8 December, 08:30 | Before the window | Published: goods deficit wider at $150.3 billion; no reaction bar in the evidence |
| Federal Reserve decision, projections, press conference ([66], [67], [68]) | 9 December, 14:00 and 14:30 | After the window | Unknown |
| CPI ([69]) | 10 December, 08:30 | After the window | Unknown |
| Broadcom results ([70]) | 9 December | After the window | Unknown |

The calendar entries dated 8 December show none timed between 09:30 and 10:00 New York time. The window therefore carries no scheduled release of its own. The opening price may still reflect the 08:30 figures, which this report cannot see.

### Earlier opening ranges

The supplied table holds 20 sessions.

| Group | Sessions | Windows up | Windows down | Mean window move |
|---|---:|---:|---:|---:|
| All | 20 | 11 | 9 | +0.14% |
| Opened above the previous close | 8 | 4 | 4 | -0.12% |
| Opened below the previous close | 11 | 6 | 5 | +0.20% |

- The median absolute window move across all 20 sessions is about 0.35%.
- The eight gap-up sessions are 11, 17, 18, 19, 23, 27 and 30 November and 1 December ([71], [72], [73], [74], [75], [76], [77], [78]).
- In those eight, the falls (-0.98%, -0.66%, -0.20%, -0.01%) were larger than three of the four rises (+0.05%, +0.06%, +0.15%, +0.61%). Five of the eight ended within 0.2% of the open.
- The three sessions with a gap close to the size now indicated gave +0.06% (18 November), -0.01% (30 November) and +0.61% (1 December).

What this can show: in this month gaps have not tended to continue inside the first half hour, and gap-up opens have tended to stall. What it cannot show: eight sessions, several with very large gaps in an unusually volatile month, do not establish a rate, and the spread of outcomes is several times the difference between the group means. It is used only as a check that the fade reading is not contradicted by recent sessions.

## Opinion for the window

The call is BEARISH: the index is expected to end the 30 minutes below its opening price.

The reasoning is a chain of observations, not a score:

1. The rise that produces the gap was made in Asia and has not been added to since 06:15 UTC.
2. Its one attempt to extend, in London, was rejected within 18.5 points of Asia's high and 40 points under last week's broken low; a second attempt failed lower.
3. At the cutoff the future was drifting down and the stocks named as leading the rebound were off their highs.
4. The open is indicated at the top of Monday's range, beneath falling averages, in an hourly downtrend with strong directional readings.
5. No admitted record reports a new driver; the rebound is described as dip-buying ahead of a central-bank decision the next day.
6. Recent gap-up opens did not extend in the first half hour.

The expected size is modest. Gap-up windows in the table mostly ended within 0.2% of the open, and the overnight tape is a drift, not a trend. The call is about direction from the opening price, not about a full reversal of the gap.

## Strongest contrary case

- **Breadth of the rebound.** Six of the eight configured stocks were higher, and META, at its pre-market high, added the most points of the group.
- **Volatility.** VIX fell 4.7%; a falling VIX after a two-day slide fits buyers returning at the open.
- **The futures did not break down.** London's low of 26,585 held above the middle of Asia's range (about 26,568), and the future was still up 0.6% at the cutoff.
- **A like-sized gap extended a week earlier.** On 1 December a gap of +0.59% was followed by +0.61% in the window ([78], [79]).
- **The broad record leans slightly up.** Eleven of 20 tabled windows rose, and the S&P 500 CFD record for the same session case shows New York rising on 61.5% of 96 days.
- **Momentum had eased on higher timeframes.** The daily MACD histogram is positive ([5]) and the last 5-minute cash bars were rising.
- **Unknown data.** The 08:30 releases could have moved the future after the cutoff in either direction.

This case is real, and it is why confidence is low. It does not prevail, because most of it describes why the open is higher and not what happens after it. The parts that do bear on the window (1 December, the 11-of-20 count) are matched by observations pointing the other way.

## Why not SIDEWAYS

A positive case for SIDEWAYS exists: five of eight gap-up windows ended within 0.2% of the open, the futures' 15-minute ADX is 13.5, and a central-bank decision the next day could hold commitment back. It is not adopted, for three reasons.

- The evidence is not balanced; it leans one way, through the twice-rejected high, the fading leaders and the falling structure overhead.
- Every tabled window had a high-to-low range of at least 0.49%, so the first half hour has not been quiet in this period even when it ended near its open.
- The small net moves after gap-ups were more often on the down side when they were not negligible.

## Confidence

Low. It rests on:

- a consistent but shallow set of price observations from the last hours before the cutoff, which another hour of unseen trading can overturn;
- a structural reading (falling averages, hourly downtrend) that is well supported but says more about the day than about 30 minutes;
- a base rate of eight sessions that only fails to contradict the call;
- a measured power-of-three record that shows no edge in direction.

Confidence is limited further by the unknown 08:30 results, the missing hour between cutoff and open, and the absence of breadth, yield and semiconductor-index bars for the morning.

## What would change the opinion

- Futures trading back above 26,742.50 and holding there before the open, or regaining last week's low at 26,782.75: the rejection at Asia's high would no longer stand.
- NVDA, AVGO and QQQ returning to their highs since the close before the open.
- A cash open above the 15-minute EMA50 near 26,683 instead of beneath it.
- A much smaller gap or a gap down: the starting point would differ, and after gap-down opens the tabled windows rose more often than they fell.
- A fall through London's low at 26,585 before the open would agree with the direction but would mean part of the move had already happened outside the window.

These are observations that would prompt reassessment. None is a level to act on.

## Gaps and limits

- No bar after 13:30 UTC; the results of the 08:30 releases are not in the evidence.
- No full-index breadth; the eight configured stocks are 37.4% of the index by weight.
- The 10-year yield has no bar since the cash close; the semiconductor index has one.
- Cash-index VWAP is not applicable; one hourly cash bar is reconstructed from 15-minute bars.
- Ratings, fundamentals, short interest, insider and most activity datasets are empty, failed or time-unresolved and are not used.
- The power-of-three record is the supplied count on a CFD and has no source.
- The stocks report was not accepted; nothing here depends on its claims.

## Sources

[1] Nasdaq-100, 15-minute bar closing 2026-12-07 21:00 UTC: close 26,454.947.
[2] Nasdaq-100 futures, 15-minute bar closing 2026-12-08 13:30 UTC: close 26,650.
[3] Nasdaq-100 E-mini futures: last closed bar 2026-12-08 13:30 UTC, close 26,650, +0.60% since the cash close.
[4] Nasdaq-100 futures, five-minute bar closing 2026-12-07 21:00 UTC: close 26,490.75.
[5] Nasdaq-100, daily bar closing 2026-12-07 21:00 UTC: close 26,454.18.
[6] QQQ outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 647.71, +0.56% since the cash close.
[7] stocktwits.com, 2026-12-08: Stock Futures Rebound As Investors Eye Fed Meeting — NVDA, AVGO, MU, TSLA In Focus. https://stocktwits.com/news-articles/markets/equity/stock-futures-rebound-as-investors-eye-fed-meeting-nvda-avgo-mu-tsla-in-focus/cN50VvZR9H4
[8] finance.yahoo.com, 2026-12-08: Stock market today: Dow, S&P 500, Nasdaq futures creep higher as chip stocks recover, Fed meeting looms. https://finance.yahoo.com/markets/live/stock-market-today-tuesday-dec-8-dow-sp-500-nasdaq-091431911.html
[9] Nasdaq-100, 15-minute bar closing 2026-12-07 14:45 UTC: close 26,497.396.
[10] Nasdaq-100, 15-minute bar closing 2026-12-07 15:00 UTC: close 26,500.572.
[11] Nasdaq-100, hourly bar closing 2026-12-07 21:00 UTC: close 26,454.947.
[12] Nasdaq-100 futures, five-minute bar closing 2026-12-08 00:05 UTC: close 26,434.
[13] Nasdaq-100 futures, five-minute bar closing 2026-12-08 06:20 UTC: close 26,722.25.
[14] Nasdaq-100 futures, five-minute bar closing 2026-12-08 09:05 UTC: close 26,730.
[15] Nasdaq-100 futures, five-minute bar closing 2026-12-08 09:10 UTC: close 26,732.25.
[16] Nasdaq-100 futures, five-minute bar closing 2026-12-08 10:45 UTC: close 26,593.75.
[17] Nasdaq-100 futures, hourly bar closing 2026-12-08 13:00 UTC: close 26,678.75.
[18] Nasdaq-100 futures, hourly bar closing 2026-11-30 00:00 UTC: close 26,985.75.
[19] Nasdaq-100 futures, five-minute bar closing 2026-12-07 23:05 UTC: close 26,539.25.
[20] Nasdaq-100 futures, five-minute bar closing 2026-12-07 18:05 UTC: close 26,409.25.
[21] Nasdaq-100 futures, five-minute bar closing 2026-12-06 23:55 UTC: close 27,101.25.
[22] Nasdaq-100 futures, 15-minute bar closing 2026-12-03 18:00 UTC: close 27,720.75.
[23] S&P 500 futures, five-minute bar closing 2026-12-08 09:10 UTC: close 7,272.25.
[24] Dow Jones futures, five-minute bar closing 2026-12-08 09:10 UTC: close 50,626.
[25] Nasdaq-100 futures, 15-minute bar closing 2026-12-08 13:15 UTC: close 26,683.5.
[26] Nasdaq-100 futures, five-minute bar closing 2026-12-08 13:25 UTC: close 26,650.
[27] Nasdaq-100, five-minute bar closing 2026-12-07 21:00 UTC: close 26,454.947.
[28] Nasdaq-100, 15-minute bar closing 2026-12-04 14:45 UTC: close 27,147.314.
[29] Nasdaq-100, 15-minute bar closing 2026-12-04 15:00 UTC: close 27,047.699.
[30] META outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 666.62, +2.43% since the cash close.
[31] NVDA outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 132.64, +1.38% since the cash close.
[32] GOOGL outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 290.52, +0.96% since the cash close.
[33] AMZN outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 256.86, +0.60% since the cash close.
[34] AVGO outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 311.7, +0.44% since the cash close.
[35] MSFT outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 460.6, +0.41% since the cash close.
[36] AAPL outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 348.858, -0.17% since the cash close.
[37] TSLA outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 363.159, -1.34% since the cash close.
[38] Market, index weights, holdings, NVDA.
[39] Market, index weights, holdings, AAPL.
[40] Market, index weights, holdings, META.
[41] Market, index weights, holdings, TSLA.
[42] finance.yahoo.com, 2026-12-08: Wall Street follows global markets higher early Tuesday after two-day AI sell-off. https://finance.yahoo.com/markets/world-indices/articles/asian-stocks-mixed-nvidia-other-051009080.html
[43] finance.yahoo.com, 2026-12-08: Premarket movers: Nvidia rebounds, Cogent plunges on FDA safety requirements. https://finance.yahoo.com/markets/stocks/articles/premarket-movers-nvidia-rebounds-cogent-124404439.html
[44] finance.yahoo.com, 2026-12-08: Tesla stock slides again as Elon Musk's SpaceX merger dream falls apart. https://finance.yahoo.com/markets/stocks/article/tesla-stock-slides-again-as-elon-musks-spacex-merger-dream-falls-apart-100741499.html
[45] barrons.com, 2026-12-08: Nvidia, AMD, Bloom, SpaceX, GameStop, and More Stocks That Explain Today’s Market. https://www.barrons.com/articles/nvidia-amd-bloom-spacex-gamestop-and-more-stocks-that-explain-todays-market-d7807206?siteid=yhoof2&yptr=yahoo
[46] finance.yahoo.com, 2026-12-07: Nasdaq 100 bear market status: deep correction, not yet confirmed. https://finance.yahoo.com/markets/stocks/articles/nasdaq-100-bear-market-status-173903686.html
[47] finance.yahoo.com, 2026-12-07: Premarket movers: Tesla drops; Nvidia, Anthropic slides. https://finance.yahoo.com/markets/stocks/articles/premarket-movers-tesla-drops-nvidia-130405883.html
[48] cnbc.com, 2026-12-08: Microsoft president says AI is 'slipping beyond our control,' calls for safety regulation. https://www.cnbc.com/2026/12/08/microsoft-president-asks-congress-to-pass-ai-safety-regulation-in-2027.html
[49] investors.com, 2026-12-08: Why Amazon Was Named Top Pick For 2027 Amid AI Debate. https://www.investors.com/news/technology/amazon-stock-top-pick-2027-td-cowen/
[50] investing.com, 2026-12-08: Nvidia: Despite New Risks to Its Growth Story, Its Valuation Is Hard to Ignore | Investing.com. https://www.investing.com/analysis/nvidia-despite-new-risks-to-its-growth-story-its-valuation-is-hard-to-ignore-200693091
[51] Evercore ISI, 2026-12-07: Apple Stock Rises as Evercore Calls It a Rare Safe Haven in Big Tech. https://www.tradingview.com/news/gurufocus:b37a4bb29094b:0-apple-stock-rises-as-evercore-calls-it-a-rare-safe-haven-in-big-tech/
[52] Morgan Stanley, 2026-12-06: Top Morgan Stanley Strategist Says: Buy U.S. Stocks Now. Should You Be Bullish? | The Motley Fool. https://www.fool.com/investing/2026/12/06/top-morgan-stanley-strategist-says-buy-u-s-stocks-now-should-you-be-bullish/
[53] investors.com, 2026-12-07: Tech Futures Rise; Market Nears Bearish Signal. https://www.investors.com/market-trend/stock-market-today/dow-jones-futures-nasdaq-bearish-signal-tesla-nvidia-anthropic-crowdstrike-big-losers/
[54] Newsquantified data (NVDA): NVIDIA Stock Is Gaining Tuesday: What's Going On?. Benzinga.
[55] Consensus ratings (AAPL). Benzinga.
[56] Consensus ratings (MSFT). Benzinga.
[57] Unusual options activity (AAPL): Apple Option Alert: Fri $345 Calls Sweep (14) near the Bid: 105 vs 1419 OI; Earnings 1/28 After Close [est]. Benzinga.
[58] NVIDIA CORP, quarter to 2026-07-26. SEC EDGAR.
[59] Cboe Volatility Index: last closed bar 2026-12-08 13:15 UTC, close 22.21, -4.72% since the cash close.
[60] US Dollar Index: last closed bar 2026-12-08 13:30 UTC, close 104.857, +0.19% since the cash close.
[61] US 10-year Treasury yield: last closed bar 2026-12-07 20:14 UTC, close 5.004, +0.00% since the cash close.
[62] PHLX Semiconductor Index: last closed bar 2026-12-07 21:15 UTC, close 8,991.846, +0.04% since the cash close.
[63] Unit Labor Costs (QoQ), 2026-12-08 (consensus -1.6, prior -0.7). Economic calendar, Benzinga.
[64] Nonfarm Productivity (QoQ), 2026-12-08 (consensus 4.5, prior 3.6). Economic calendar, Benzinga.
[65] bea.gov, 2026-12-08: U.S. International Trade in Goods and Services, October 2026 | U.S. Bureau of Economic Analysis (BEA). https://www.bea.gov/news/2026/us-international-trade-goods-and-services-october-2026
[66] Fed Interest Rate Decision, 2026-12-09 (consensus 4.25, prior 4). Economic calendar, Benzinga.
[67] FOMC Economic Projections, 2026-12-09 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[68] FOMC Press Conference, 2026-12-09 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[69] CPI (MoM), 2026-12-10 (consensus -0.1, prior 0.4). Economic calendar, Benzinga.
[70] admiralmarkets.com, 2026-12-08: Broadcom and Adobe Earnings 9 December 2026: AI Test. https://admiralmarkets.com/analytics/traders-blog/broadcom-adobe-earnings-9-december-2026-ai-test
[71] Nasdaq-100, 15-minute bar closing 2026-11-11 14:45 UTC: close 28,183.715.
[72] Nasdaq-100, 15-minute bar closing 2026-11-17 14:45 UTC: close 27,140.992.
[73] Nasdaq-100, 15-minute bar closing 2026-11-18 14:45 UTC: close 26,927.307.
[74] Nasdaq-100, 15-minute bar closing 2026-11-19 14:45 UTC: close 27,708.406.
[75] Nasdaq-100, 15-minute bar closing 2026-11-23 14:45 UTC: close 26,536.998.
[76] Nasdaq-100, 15-minute bar closing 2026-11-27 14:45 UTC: close 26,285.361.
[77] Nasdaq-100, 15-minute bar closing 2026-11-30 14:45 UTC: close 26,974.777.
[78] Nasdaq-100, 15-minute bar closing 2026-12-01 14:45 UTC: close 27,213.238.
[79] Nasdaq-100, 15-minute bar closing 2026-12-01 15:00 UTC: close 27,375.123.
