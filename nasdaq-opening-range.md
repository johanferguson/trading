# Nasdaq-100 Opening Range Sentiment

## Identity and timing

- **Requested U.S. cash session:** 2026-12-11.
- **Window:** the first 30 minutes of that session, 2026-12-11T14:30:00Z to 2026-12-11T15:00:00Z (09:30 to 10:00 New York time).
- **Acquisition cutoff:** 2026-12-11T06:26:03Z.
- **Analysis mode:** HISTORICAL, on frozen evidence, written before the open. No bar of the window exists in the evidence.
- **Timing basis:** closed bars only.
  - NAS100 cash bars end at 2026-12-10T21:00:00Z.
  - Index futures end with the bar closed at 2026-12-11T06:15:00Z.
  - Extended-hours stock bars end near 2026-12-11T01:15Z.
  - VIX ends at 2026-12-10T21:30Z, and the 10-year yield at 2026-12-10T20:05Z with no bar since the cash close.
- **Not in the evidence (GAP):** the last 100 minutes of Asia, all of London, the U.S. pre-market and any news after the cutoff.
- **Label:** Analysis. This is one opinion and is not an independently reviewed synthesis.

## Opinion

**BULLISH for the window, at low confidence.** The evidence points to an open below the 10 December close. From that open, the call is that NAS100 is more likely to be higher than lower at 10:00 New York time.

The gap and the window are separate statements. The gap is expected to be down; the move inside the window is expected to be up. The opinion covers 30 minutes and makes no statement about the rest of the session.

## Method

Three questions were answered separately and then combined.

1. **Where does the window start?** Overnight futures, after-hours stock bars and context series were read as separate instruments, to judge the sign and rough size of the gap.
2. **What has the window done from similar starts?** The supplied table of 21 opening ranges was split by the sign and size of the gap. The month was also divided into its three parts: gap, window, and rest of session.
3. **Is this open different?** Trend, momentum, volatility, relative weakness across indices, the news, published views, provider observations and the schedule were checked for reasons the table might not apply.

Weighting followed from what each kind of evidence is about:

- Trend and news evidence describe the session before and the night. They bear on the gap and on the day.
- The table is the only evidence about the 30 minutes after the open, so it carries the call.
- Its weight is limited by its size, which is why confidence is low.

Where evidence disagreed, the disagreement was kept and assigned to the question it answers; nothing was averaged.

## Observed last session (cash index, 10 December)

- NAS100 closed at 25,980.12, down 3.249% from 26,852.44, after a daily range of 1,048.36 points [1] [2].
- The session closed near its low: 25,946.64 on the day against the 25,980.12 close [2].
- The last 15-minute bar fell 0.43%, made the 20-bar low at 25,949.25 and closed at 25,979.29 [3].
- The 10 December window itself rose. It opened at 26,619.66, never traded below the open, reached 26,991.48 and ended at 26,900.56, a gain of 1.055% [4] [5].
- From the end of that window to the close the index fell 3.425% [5] [3].
- Structure is bearish on every closed timeframe. The close is below EMA20, EMA50 and EMA200 on D1, H1, M15 and M5, with -DI above +DI on each [2] [6] [3] [7].
- Short-term momentum is stretched:
  - H1 RSI14 is 32.09 [6].
  - M15 RSI14 is 30.37, and the M15 MACD histogram is still positive at 3.80, down from 6.38 [8] [3].
  - D1 RSI14 is 39.95, which is weak but not extreme [2].
- Daily ATR14 is 729.69 points, 2.81% of the close [2].

## Observed overnight trade and what it shows about the gap

These are separate instruments on other clocks. None of the prices below is a NAS100 cash price.

**Nasdaq-100 futures**

- At the cash close the future stood at 26,003.0, which was 22.88 points (0.088%) above the cash index [9].
- At the last closed bar (06:15Z) it was 25,772.0, down 231.0 points or 0.888% [10].
- The path was one-sided [10]:
  - a high of 26,012.25 in the first five minutes of Asia;
  - a low of 25,724.75 in the bar that opened at 01:45Z;
  - a bounce that stopped at 25,918.25 in the bar that opened at 03:30Z;
  - a drift back to 25,772.0, with the final bar's low at 25,759.75.
- The last price sits 47.25 points above the Asian low and 240.25 below the Asian high.
- Futures H1 RSI14 is 33.32 [11].
- The futures M15 MACD histogram is positive at 12.82, down from 16.22 [12].
- M5 ADX14 is 11.92, a weak short-term trend reading at the cutoff [13].

**Relative weakness**

- S&P 500 futures were down 0.433% and Dow futures 0.299% over the same span [14] [15].
- Nasdaq futures have therefore led the overnight decline. This is observed co-movement over one night, not a calculated correlation.

**Extended-hours stock bars** (thin, ending near 01:15Z, five hours before the cutoff)

| Stock | Move since cash close | Source |
|---|---:|---|
| META | -1.03% | [16] |
| AVGO | -0.85% | [17] |
| GOOGL | -0.71% | [18] |
| TSLA | -0.44% | [19] |
| NVDA | -0.29% | [20] |
| MSFT | -0.29% | [21] |
| AMZN | -0.18% | [22] |
| AAPL | 0.00% | [23] |
| QQQ | -0.36% | [24] |

- The eight configured stocks were 36.87% of the index at the 9 December close [25] [26] [27] [28].
- A rough calculation with those weights, which are one session old, puts their combined after-hours moves near -0.13 percentage points of index. That is less than the fund's -0.36%, so the weakness was not confined to these eight names.
- The parent's own since-close split is not available; the figure above is an approximation only.

**Other context**

- VIX last closed at 26.23 [29].
- The 10-year yield last printed 4.929% and has no bar since the cash close [30].
- The dollar index eased 0.147% [31].
- The semiconductor index has one bar since the close [32].
- None of these shows a new overnight shock, and none shows relief.

**Reading for the gap.** If futures stay near their level at the cutoff, the cash session opens below the previous close by an amount of the order of the futures' 0.89% decline. That would sit in the middle of the 12 gap-down opens in the table, which run from -0.09% to -3.42%. More than eight hours of trade remain before the open, so the size of the gap, and even its sign, are not settled.

## The sessions read through the power of three

All figures are futures prices from the parent's session arithmetic.

**Accumulation (Asia, in progress through 06:15Z)**

- Asia has built a range, but not a quiet one.
- High 26,012.25 at 23:05Z [33].
- Low 25,724.75 at 01:50Z [34].
- The range is 287.5 points, 1.11%. That is about 1.65 times the hourly ATR14 of 173.95 [11].
- The range was built downward: the high came in the first five minutes, then lower highs followed, and the last price is in the lower sixth of the range.
- This reads as a continuation of 10 December's decline rather than a balanced accumulation.
- Whether the range is tight against its own recent history is not supplied.

**Manipulation (London)**

- London is not started at the cutoff.
- Whether it sweeps one side of Asia's range and returns, breaks and holds, or stays inside cannot be observed. This phase is absent from the evidence.

**Distribution (New York)**

- Nothing can be assigned to New York from an unobserved London.
- Levels taken:
  - The previous day's low of 25,881.5, set by [35], was taken at 23:00Z [36]. Price came back above it by up to 0.51%, then fell beyond it again and stands 0.42% below.
  - The previous week's low of 26,782.75 [37] is 3.77% above the last price.
- Levels still standing:
  - The previous day's high of 27,058.0 [38], 4.75% away.
  - The previous week's high of 27,792.75 [39], 7.27% away.
  - Both are out of reach for a 30-minute window.
- The downside levels are already taken, so the nearest untested reference below is Asia's own low.
- In the idea's terms, a London sweep of that low that returns inside would leave New York the upside, and a London break that holds would leave continuation. Neither has been observed.

**Measured record**

- No power-of-three record stands beside the NQ sessions in this evidence, because the day's case is undetermined before London.
- There are therefore no days or dates to weigh the idea by.

**Weight.** The reading was considered and adds little to this call. One of its three phases is in progress, one is absent and one is unknown. It does not contradict the opinion and it does not support it.

## The window: what earlier opening ranges show

The supplied table holds 21 sessions, from 11 November to 10 December. The calculations below are simple counts and arithmetic means of its percentage columns. Sums are sums of percentages, not compounded returns.

**All 21 windows**

- 12 rose and 9 fell, with a mean of +0.12%.
- The mean absolute move was 0.46%.

**The 12 gap-down opens**

| Session | Gap % | Window % | Window bars |
|---|---:|---:|---|
| 2026-11-12 | -1.445 | +1.085 | [40] [41] |
| 2026-11-13 | -0.085 | -0.952 | [42] [43] |
| 2026-11-16 | -1.446 | -0.309 | [44] [45] |
| 2026-11-20 | -1.300 | +0.690 | [46] [47] |
| 2026-11-24 | -1.729 | +0.397 | [48] [49] |
| 2026-11-25 | -3.415 | +0.310 | [50] [51] |
| 2026-12-02 | -0.424 | -0.034 | [52] [53] |
| 2026-12-03 | -0.170 | +0.464 | [54] [55] |
| 2026-12-04 | -1.782 | -0.300 | [56] [57] |
| 2026-12-07 | -1.350 | -0.121 | [58] [59] |
| 2026-12-09 | -0.408 | +0.969 | [60] [61] |
| 2026-12-10 | -0.866 | +1.055 | [4] [5] |

- 7 rose and 5 fell, with a mean of +0.27% and a median of +0.35%.
- The seven gains averaged 0.71%; the five losses averaged 0.34%.
- With gaps of -0.8% or worse, 5 of 8 rose, with a mean of +0.35%.
- After a session that had itself fallen from open to close, 4 of 6 gap-down windows rose.

**The 8 gap-up opens**

- 5 rose and 3 fell, with a mean of -0.07%.
- The two largest gap-ups, 23 and 27 November, both fell in the window [62] [63] [64] [65].
- The lean in the table therefore belongs to gap-down opens, not to opens in general.

**Where the month's decline happened**

- From the first open to the last close the index fell about 8%, from 28,246.21 to 25,979.29 [66] [3].
- Split into parts, the 20 gaps sum to -1.9%, the 21 windows to +2.5% and the 21 rest-of-session moves to -8.2%.
- In this collected record the selling has come overnight and after 10:00 New York time. The first half hour has, on balance, been bought.
- Three sessions account for most of the rest-of-session figure:
  - 19 November, -3.9% [67] [68];
  - 20 November, -4.9% [47] [69];
  - 10 December, -3.4% [5] [3].

**The closest earlier case**

- 20 November followed a 3.9% fall after the window on 19 November.
- It opened 1.30% lower, dipped below the open first, and ended the window up 0.69% [46] [47].
- The session then fell 4.9%. This is one observation.

**What a handful of sessions can and cannot show**

- Twelve gap-down opens from one month and one market regime describe what happened. They do not establish what will happen.
- If each window were an even bet, 7 or more rises in 12 would still occur about 39% of the time (1,586 of 4,096 equally likely outcomes).
- The sessions are not independent, and no causal mechanism is tested.
- The idea that overnight sellers are met by buyers at the cash open is an untested relationship, not a finding.
- How the index's first print at 09:30 is formed is not described in the evidence.
- The table supports a lean, not a rule.

## News, published views and provider observations

**Factual news**

- The Fed raised its target range on 9 December (fact primary) [70].
- November CPI fell 0.1% on the month and rose 3.7% on the year (fact primary) [71].
- A single-source report says the Nasdaq-100 fell more than 3% after the rate increase [72].
- Another single-source report says index futures fell on Thursday evening on worries over a slowing AI trade and rising rates [73].
- Reports tie Nvidia's fall to AI data-centre financing fears and governance scrutiny [74] [75] [76].
- Broadcom's results and guidance were strong, and corroborated [77] [78].
- These explain the mood into the gap. They are not independent of the price evidence they describe, and none speaks to a 30-minute window.

**Published views (published opinion)**

- The index-level views are long-horizon and disagree:
  - a cyclical bull thesis into 2027 [79];
  - a warning that a multi-year buying wave is losing momentum [80].
- Neither has a horizon near the window, so neither carries weight in the call.
- They show only that published opinion was not uniformly negative at the cutoff.

**Provider observations**

- NewsQuantified records negative short-horizon reactions around Nvidia headlines (provider data, not causal proof) [81] [82].
- Analyst insights keep positive ratings on AVGO and NVDA [83] [84] [85].
- The Broadcom call summary reports record revenue [86].
- Unusual-options coverage is partial, limited to AAPL and MSFT, and shows activity without intent [87] [88].
- No WIIM dataset is supplied. Several fundamental and activity datasets failed or have unresolved source time. These are gaps.
- None of the provider evidence addresses the first half hour of trade. It was inspected and found not to alter the call.

## Scheduled events

- **Fed's Goolsbee speaks**, provider time 09:40 on 11 December [89].
  - The record does not state its time zone.
  - If the time is New York time, the entry falls **inside the window**, ten minutes after the open.
  - Its content is unknown.
  - The record was last updated on 7 December, before the collection window.
- **Fed's Waller speaks** (14:00) and **Governor Cook testifies** (14:15) [90] [91]. On the same basis both fall **after the window**. Results are unknown.
- The projection shows no data release rated 3 or higher on 11 December. The next ones are on 15 December and fall after the window.
- On this evidence the gap will be set by trade, not by a scheduled figure.

## Upstream reports and verdicts

All four pairs were read. Their verdicts are preserved as given.

| Report | Verdict | Minor finding retained |
|---|---|---|
| nasdaq-analysis.md, revision 2 | Pass with limitations | Citation completeness on NAS100-C03 |
| sp500-analysis.md, revision 1 | Pass with limitations | None |
| dow-analysis.md, revision 1 | Pass with limitations | Wording of "broad risk-off" in US30-C01 |
| stocks-analysis.md, revision 1 | Pass with limitations | AAPL's derived quarter and the labelling of the AMZN satellite item |

- No upstream claim was rejected, and none is repaired here.
- The four reports agree on a bearish completed session across the three indices and on stretched short-term momentum that is not a reversal signal.
- Their common limits apply here too: single-source index news, partial structured data, and a watchlist that is not index breadth.
- The three index declines and the seven falling stocks share constituents and news. They are one observation of a broad fall, not several independent confirmations.
- The opening-range calculations above are new analysis from the original bars.

## Strongest contrary case

The strongest alternative is BEARISH: continuation lower inside the window.

- Nothing in the closed bars shows stabilisation. The cash index closed on its low with M15 ADX14 at 37.58 and -DI at 35.17 against +DI at 14.40 [3].
- Futures made lower highs through Asia and stand below the previous day's low [36].
- Nasdaq futures are weaker than S&P and Dow futures, and the configured stocks were flat to lower after hours.
- Buyers of the 10 December open saw a 1.06% gain turn into a 3.4% fall. That experience could thin the bid at this open.
- A Fed speaker is listed inside the window, two days after a rate increase.
- Five of the 12 gap-down windows fell, one by 0.95% [42] [43].

This case is not dismissed. It is judged somewhat less likely than a bounce for the window only. The same evidence that makes it strong (trend, close on the low, overnight weakness) was present before most of the gap-down opens in the table, and those opens rose more often than they fell.

## Why not SIDEWAYS

- A window that ends close to where it starts would need a quiet open. The evidence describes the opposite:
  - VIX is at 26.23;
  - the daily ATR is 2.81%;
  - the window's range averaged 1.04% across the 21 sessions and was never below 0.49% [92] [93].
- Only 4 of the 21 windows moved less than 0.1% net.
- Among the eight opens with a gap of -0.8% or worse, the smallest net move was 0.12%.
- Uncertainty about direction is not evidence of a flat window. SIDEWAYS was considered and rejected on the positive evidence.

## Confidence

Confidence is **low**, and it is kept separate from the opinion.

It rests on:

- a consistent but small lean in the one data set that describes the window;
- the observation that this month's selling has not taken place in the first half hour;
- stretched short-term readings.

It is limited by:

- the size and single-regime nature of the sample;
- the eight hours of unobserved trade before the open;
- the bearish trend on every closed timeframe;
- a central-bank speaker listed inside the window;
- the absence of later news;
- an unresolved power-of-three reading with no measured record.

The opinion is best understood as a modest lean, not a strong expectation.

## What would change the opinion

These are research observations, not levels to act on.

- **A flat or higher open.** The gap-up opens in the collected record show no upward lean in the window, and the largest ones fell.
- **Acceleration in London.** London trading below the Asian futures low of 25,724.75 [34] and holding there into the open on widening ranges would describe acceleration rather than exhaustion.
- **News after the cutoff.** A change in the rates or AI-financing picture, a new company-specific shock in a heavyweight, or remarks by the Fed speaker inside the window would each matter.
- **A longer record.** If more opens showed the gap-down lean to be chance, or showed that it fails after sessions that close on their low, the basis of the call would go.

## Gaps and limits

- No bar of the window, of London or of the pre-market exists in the evidence. No news after the cutoff is included.
- The futures series has holes in trading hours on the 15-minute timeframe, and three 15-minute bars between 04:15Z and 05:00Z are absent from the rows since the cash close [10]. The five-minute series used for the sessions reports no holes.
- Index weights are for the 9 December close. The parent's since-close split is not available, and no sector breadth is supplied.
- The time zone of the schedule entries is not stated in the records.
- No calculated correlation is used anywhere in this report. Cross-index and cross-stock statements are observed co-movement. The mechanism suggested for the gap-down lean is untested.
- No trade, setup, entry, stop or target is given or implied. Price levels are cited as observations only.

## Sources

[1] Nasdaq-100, daily bar closing 2026-12-09 21:00 UTC: close 26,852.439.
[2] Nasdaq-100, daily bar closing 2026-12-10 21:00 UTC: close 25,980.119.
[3] Nasdaq-100, 15-minute bar closing 2026-12-10 21:00 UTC: close 25,979.295.
[4] Nasdaq-100, 15-minute bar closing 2026-12-10 14:45 UTC: close 26,906.662.
[5] Nasdaq-100, 15-minute bar closing 2026-12-10 15:00 UTC: close 26,900.564.
[6] Nasdaq-100, hourly bar closing 2026-12-10 21:00 UTC: close 25,979.295.
[7] Nasdaq-100, five-minute bar closing 2026-12-10 21:00 UTC: close 25,979.295.
[8] Nasdaq-100, 15-minute bar closing 2026-12-10 20:45 UTC: close 26,092.348.
[9] Nasdaq-100 futures, five-minute bar closing 2026-12-10 21:00 UTC: close 26,003.
[10] Nasdaq-100 E-mini futures: last closed bar 2026-12-11 06:15 UTC, close 25,772, -0.89% since the cash close.
[11] Nasdaq-100 futures, hourly bar closing 2026-12-11 06:00 UTC: close 25,808.25.
[12] Nasdaq-100 futures, 15-minute bar closing 2026-12-11 06:15 UTC: close 25,772.
[13] Nasdaq-100 futures, five-minute bar closing 2026-12-11 06:15 UTC: close 25,772.
[14] S&P 500 E-mini futures: last closed bar 2026-12-11 06:15 UTC, close 7,020.5, -0.43% since the cash close.
[15] Dow Jones E-mini futures: last closed bar 2026-12-11 06:15 UTC, close 49,025, -0.30% since the cash close.
[16] META outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 642.53, -1.03% since the cash close.
[17] AVGO outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 319.5, -0.85% since the cash close.
[18] GOOGL outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 269.87, -0.71% since the cash close.
[19] TSLA outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 346.25, -0.44% since the cash close.
[20] NVDA outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 125.15, -0.29% since the cash close.
[21] MSFT outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 440.02, -0.29% since the cash close.
[22] AMZN outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 249.45, -0.18% since the cash close.
[23] AAPL outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 341.4, +0.00% since the cash close.
[24] QQQ outside the cash session: last closed bar 2026-12-11 01:14 UTC, close 630.147, -0.36% since the cash close.
[25] Market, index weights, holdings, AAPL.
[26] Market, index weights, holdings, MSFT.
[27] Market, index weights, holdings, NVDA.
[28] Market, index weights, holdings, AMZN.
[29] Cboe Volatility Index: last closed bar 2026-12-10 21:30 UTC, close 26.23, -0.19% since the cash close.
[30] US 10-year Treasury yield: last closed bar 2026-12-10 20:05 UTC, close 4.929, +0.00% since the cash close.
[31] US Dollar Index: last closed bar 2026-12-11 06:15 UTC, close 105.606, -0.15% since the cash close.
[32] PHLX Semiconductor Index: last closed bar 2026-12-10 21:15 UTC, close 8,794.945, -0.02% since the cash close.
[33] Nasdaq-100 futures, five-minute bar closing 2026-12-10 23:10 UTC: close 25,981.25.
[34] Nasdaq-100 futures, five-minute bar closing 2026-12-11 01:55 UTC: close 25,746.5.
[35] Nasdaq-100 futures, five-minute bar closing 2026-12-10 21:45 UTC: close 25,911.
[36] Nasdaq-100 futures, five-minute bar closing 2026-12-10 23:05 UTC: close 25,974.75.
[37] Nasdaq-100 futures, hourly bar closing 2026-11-30 00:00 UTC: close 26,985.75.
[38] Nasdaq-100 futures, five-minute bar closing 2026-12-09 23:05 UTC: close 27,032.5.
[39] Nasdaq-100 futures, hourly bar closing 2026-12-03 18:00 UTC: close 27,720.75.
[40] Nasdaq-100, 15-minute bar closing 2026-11-12 14:45 UTC: close 28,210.691.
[41] Nasdaq-100, 15-minute bar closing 2026-11-12 15:00 UTC: close 28,267.49.
[42] Nasdaq-100, 15-minute bar closing 2026-11-13 14:45 UTC: close 28,109.814.
[43] Nasdaq-100, 15-minute bar closing 2026-11-13 15:00 UTC: close 27,993.689.
[44] Nasdaq-100, 15-minute bar closing 2026-11-16 14:45 UTC: close 27,609.055.
[45] Nasdaq-100, 15-minute bar closing 2026-11-16 15:00 UTC: close 27,448.26.
[46] Nasdaq-100, 15-minute bar closing 2026-11-20 14:45 UTC: close 26,095.275.
[47] Nasdaq-100, 15-minute bar closing 2026-11-20 15:00 UTC: close 26,359.312.
[48] Nasdaq-100, 15-minute bar closing 2026-11-24 14:45 UTC: close 26,290.227.
[49] Nasdaq-100, 15-minute bar closing 2026-11-24 15:00 UTC: close 26,387.574.
[50] Nasdaq-100, 15-minute bar closing 2026-11-25 14:45 UTC: close 25,006.646.
[51] Nasdaq-100, 15-minute bar closing 2026-11-25 15:00 UTC: close 25,399.969.
[52] Nasdaq-100, 15-minute bar closing 2026-12-02 14:45 UTC: close 27,324.498.
[53] Nasdaq-100, 15-minute bar closing 2026-12-02 15:00 UTC: close 27,394.602.
[54] Nasdaq-100, 15-minute bar closing 2026-12-03 14:45 UTC: close 27,404.684.
[55] Nasdaq-100, 15-minute bar closing 2026-12-03 15:00 UTC: close 27,447.412.
[56] Nasdaq-100, 15-minute bar closing 2026-12-04 14:45 UTC: close 27,147.314.
[57] Nasdaq-100, 15-minute bar closing 2026-12-04 15:00 UTC: close 27,047.699.
[58] Nasdaq-100, 15-minute bar closing 2026-12-07 14:45 UTC: close 26,497.396.
[59] Nasdaq-100, 15-minute bar closing 2026-12-07 15:00 UTC: close 26,500.572.
[60] Nasdaq-100, 15-minute bar closing 2026-12-09 14:45 UTC: close 26,776.541.
[61] Nasdaq-100, 15-minute bar closing 2026-12-09 15:00 UTC: close 26,842.436.
[62] Nasdaq-100, 15-minute bar closing 2026-11-23 14:45 UTC: close 26,536.998.
[63] Nasdaq-100, 15-minute bar closing 2026-11-23 15:00 UTC: close 26,688.367.
[64] Nasdaq-100, 15-minute bar closing 2026-11-27 14:45 UTC: close 26,285.361.
[65] Nasdaq-100, 15-minute bar closing 2026-11-27 15:00 UTC: close 26,203.279.
[66] Nasdaq-100, 15-minute bar closing 2026-11-11 14:45 UTC: close 28,183.715.
[67] Nasdaq-100, 15-minute bar closing 2026-11-19 15:00 UTC: close 27,601.516.
[68] Nasdaq-100, 15-minute bar closing 2026-11-19 21:00 UTC: close 26,523.439.
[69] Nasdaq-100, 15-minute bar closing 2026-11-20 21:00 UTC: close 25,065.402.
[70] federalreserve.gov, 2026-12-09: Federal Reserve issues FOMC statement. https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
[71] bls.gov, 2026-12-10: Consumer Price Index News Release - 2026 M11 Results. https://www.bls.gov/news.release/archives/cpi_12102026.htm
[72] finance.yahoo.com, 2026-12-11: Jim Cramer Warns Being Aggressive ‘Will Crush You’ After Kevin Warsh Hikes Rates: ‘Fooling Around on Margin’ Need ‘a Real Good Reason’. https://finance.yahoo.com/markets/stocks/articles/jim-cramer-warns-being-aggressive-043333181.html
[73] finance.yahoo.com, 2026-12-11: U.S. stock futures dip as AI, rate jitters persist. https://finance.yahoo.com/markets/stocks/articles/u-stock-futures-dip-ai-013650054.html
[74] finance.yahoo.com, 2026-12-10: Nvidia Slides as AI Data Center Financing Fears Spark Broad Market Selloff | Closing Bell. https://finance.yahoo.com/video/nvidia-slides-ai-data-center-213455950.html
[75] cnbc.com, 2026-12-10: Nvidia's late quarterly filing removes 'worst-case outcomes.' But Huang's troubles remain. https://www.cnbc.com/2026/12/10/nvidia-10-q-jensen-huang-investigations.html
[76] epaper.dawn.com, 2026-12-10: Dec 11, 2026 | Nvidia slashes CEO Huang’s salary to $1 a year. https://epaper.dawn.com/DetailImage.php?StoryImage=11_12_2026_012_002
[77] briefs.co, 2026-12-11: Broadcom Tops Estimates as AI Chip Sales Surge. https://www.briefs.co/news/broadcom-beats-estimates-as-ai-chip-sales-skyrocket-but-inve/
[78] cnbc.com, 2026-12-09: Broadcom beats on earnings and issues strong guidance as AI chip sales soar 245%. https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html
[79] Morgan Stanley, 2026-12-11: Morgan Stanley’s Mike Wilson Says New ‘Cyclical Bull’ Began in November, Sees S&P 500 Hitting 8,700 as Early as June 2027. https://finance.yahoo.com/markets/stocks/articles/morgan-stanley-mike-wilson-says-043005391.html
[80] Bank of America, 2026-12-11: Bank of America warns a 5-year S&P 500 buying wave is running out of steam. https://www.thestreet.com/investing/stocks/bank-of-america-sp-500-buying-wave-warning
[81] Newsquantified data (NVDA): Jensen Huang Says Nvidia Plans to Rent Rather Than Sell AI Systems to Combat China Smuggling. Benzinga.
[82] Newsquantified data (NVDA): Nvidia Warns Customer Financing Struggles Could Hurt Growth: What Do Prediction Markets Say About the AI Bubble?. Benzinga.
[83] Analyst insights (AVGO). Benzinga.
[84] Analyst insights (NVDA). Benzinga.
[85] Analyst insights (NVDA). Benzinga.
[86] Fetch transcript summaries (AVGO). Benzinga.
[87] Unusual options activity (AAPL): Apple Option Alert: Fri $345 Calls Sweep (3) below Bid!: 698 vs 1508 OI; Earnings 1/28 After Close [est]. Benzinga.
[88] Unusual options activity (MSFT): Microsoft Option Alert: Jan 15 $420 Puts Sweep (11) near the midpoint: 74 vs 8774 OI; Earnings 1/27 After Close [est]. Benzinga.
[89] Fed's Goolsbee Speaks, 2026-12-11 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[90] Fed Waller Speaks, 2026-12-11 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[91] Fed's Governor Cook Testifies, 2026-12-11 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[92] Nasdaq-100, 15-minute bar closing 2026-11-30 14:45 UTC: close 26,974.777.
[93] Nasdaq-100, 15-minute bar closing 2026-11-30 15:00 UTC: close 26,913.428.
