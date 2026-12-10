# Nasdaq-100 Opening Range Sentiment

## Call and scope

- **Requested U.S. cash session:** 2026-12-10.
- **Window:** the first 30 minutes of that session, 2026-12-10T14:30:00Z to 2026-12-10T15:00:00Z (09:30 to 10:00 New York time).
- **Acquisition cutoff:** 2026-12-10T03:00:00Z.
- **Analysis mode:** HISTORICAL frozen bundle; the call is made before the open.
- **Timing basis:** closed bars only. Cash-index bars end at 2026-12-09T21:00:00Z, the last closed futures bar ends at 02:50Z, and extended-hours share bars end near 01:15Z. No bar of the window exists in the evidence.
- **Opinion (analysis):** **BULLISH** for the window. NAS100 is expected to end the window above its opening price, starting from an open below the previous close.
- **Confidence:** low, and conditional on that lower open.

The gap and the window are kept apart throughout. The gap is evidence about where the window starts; the opinion is about the path from the open to 15:00Z.

## Method

The method is this report's own and is qualitative, with simple counts.

1. **Where the window starts.** The overnight index future is read as evidence about the gap. It is a separate instrument and is never treated as a cash price.
2. **What happens inside the window.** The only direct evidence is the supplied table of 21 earlier opening windows. It is split here by the sign of the gap and used as a set of observations, not a rule.
3. **State of the overnight trade.** The futures are checked for whether selling was still extending or had been met near earlier turning points.
4. **Background.** Daily trend, news, published opinions, provider observations and the power-of-three reading are weighed, but none speaks directly to a 30-minute window.
5. **Scheduled releases.** Each is placed before, inside or after the window; a result is unknown unless the evidence holds it.

Relationships are labelled as follows. The table counts are calculated on 21 sessions. The link between overnight futures and the cash open is observed co-movement of related instruments. The idea that a lower open tends to be followed by an early rebound is an untested relationship beyond those few sessions. No coefficient or causal claim is made.

## Observed: the last cash session (not the outlook)

- NAS100 closed 9 December at 26,852.44, up 0.603% on the day. The close was below EMA20 (27,131.91), EMA50 (27,962.59) and EMA200 (27,900.52), with -DI 33.97 above +DI 23.52 and ATR14 at 2.626% of the close: [1].
- The session low was 26,352.27 and the recovery came late. The final hour rose 1.535% over a 431-point range ([2]), and the final 15-minute bar rose 0.878% ([3]).
- The 9 December opening window ran from 26,584.76 to 26,842.44, a gain of 0.969% after a gap of -0.408%: [4], [5].
- The 8 December cash low was 26,456.17: [6]. The M15 session levels give 26,457.49: [7].

## Observed: overnight trade in separate instruments (not NAS100 cash)

- **Premium at the close.** The future closed the cash session at 26,885.50, 33.06 points (0.123%) above the cash index: [8].
- **Post-close spike.** One five-minute bar at 21:40Z traded from 26,310.00 to 27,049.50 and closed at 27,018.25. It set both the previous day's high and low: [9].
- **Asia.** The session opened at 27,016.00 and reached 27,058.00 at 23:00Z ([10]). It held roughly 26,915 to 27,058 until 00:45Z, then fell to 26,323.75 at 01:45Z ([11]).
- **Volume.** The decline came on 15-minute volume of about 5,100 to 10,000 contracts, against roughly 1,800 to 3,800 earlier in Asia: [12].
- **Recovery.** The future recovered to 26,555.50 by 02:45Z and stood at 26,534.50 at 02:50Z: [13], [14].
- **Net change.** At 02:45Z the future was 330 points (1.227%) below its cash-close reference: [12].
- **Futures indicators.** On M15 the future was below EMA20, EMA50 and EMA200, with ADX 37.24 and -DI 39.86 against +DI 14.92 ([13]). On M5 the MACD histogram had turned positive at +20.82 ([14]).
- **Other index futures.** ES was down 0.657% and YM 0.508% over the same span: [15], [16]. The three share one macro driver and are not independent confirmations.
- **Extended-hours shares, ending near 01:15Z.**

| Symbol | Change since cash close | Source |
|---|---:|---|
| QQQ | -0.29% | [17] |
| AVGO | +2.72% | [18] |
| NVDA | +1.08% | [19] |
| AAPL | -0.99% | [20] |
| MSFT | -0.47% | [21] |

- The QQQ figure matches the future's -0.29% at 01:00Z. The further decline in the future came after extended-hours trade had ended, so how the shares stood at the futures low is a GAP.
- **Stale context.** VIX (20.73, last bar 21:30Z), the 10-year yield (4.937%, no bar since the close) and the semiconductor index have no bars covering the overnight decline: [22], [23], [24]. The dollar index was up 0.10%: [25]. None of these adds usable evidence about the window.
- **Index weights.** No split of the move since the cash close by weight is available; the block reports not available. The published weights stand at [26] and [27].

## The gap: evidence about the start

If nothing changed after the cutoff and the future kept its 33-point premium, the level equivalent to the cash index would be roughly 26,500 to 26,520. That is about 1.2% to 1.3% below the close of 26,852.44. This is arithmetic on a separate instrument, not a cash price and not a forecast of the opening print.

Eleven and a half hours, the whole London session and the 08:30 New York inflation release lie between the cutoff and the open. The evidence therefore supports "a lower open is more likely than not at the cutoff" and nothing firmer.

A start of that order would sit just above the cash lows of 8 and 9 December (26,456.17 and 26,352.27). Both of those sessions recovered from their lows: [6], [1].

## Inside the window: what the earlier sessions show

All figures below are calculated from the supplied table of 21 sessions (10 November to 9 December).

**All windows**

- 12 ended above the open and 9 below; the mean was about +0.11%.
- The median range was 1.05% of the open.
- The median distance from open to end was 0.31%; 13 of 21 ended 0.30% or more from the open.
- Only 4 ended within 0.07% of the open: 17, 18 and 30 November and 2 December. Bars for two of them: [28], [29], [30], [31].

**By sign of the gap**

| Group | Sessions | Ended higher | Ended lower | Mean window move |
|---|---:|---:|---:|---:|
| Open below previous close | 11 | 6 | 5 | +0.20% (median +0.31%) |
| Open more than 1% below | 7 | 4 | 3 | +0.25% |
| Open above previous close | 9 | 5 | 4 | -0.08% |

**Sessions that opened more than 1% below the previous close**

| Session | Gap % | Window % | First bar | Last bar |
|---|---:|---:|---|---|
| 2026-11-12 | -1.445 | +1.085 | [32] | [33] |
| 2026-11-16 | -1.446 | -0.309 | [34] | [35] |
| 2026-11-20 | -1.300 | +0.690 | [36] | [37] |
| 2026-11-24 | -1.729 | +0.397 | [38] | [39] |
| 2026-11-25 | -3.415 | +0.310 | [40] | [41] |
| 2026-12-04 | -1.782 | -0.300 | [42] | [43] |
| 2026-12-07 | -1.350 | -0.121 | [44] | [45] |

**Where the period's losses came from.** Across the table, the simple sum of window moves is about +2.4 percentage points, while the sum of the moves from the end of the window to the close is about -5.4. In this falling period the weakness arrived through gaps and later in the day, not in the first half hour.

**What these sessions can and cannot show.** They show that a lower open has not, in this period, been followed by further falls in the first 30 minutes more often than by a rebound, and that windows have been wide and directional. They cannot establish a dependable tendency:

- Six of eleven is indistinguishable from an even split.
- The positive mean rests on two sessions (12 November and 9 December); without them the remaining nine average about +0.02%.
- The two most recent large lower opens (4 and 7 December) both saw the window fall.
- None of the sessions is known to share today's setup of a major release one hour before the open.

## Why the call is BULLISH for the window

1. **The direct evidence leans mildly up after lower opens.** Six of eleven windows rose, the mean and median are both positive, and the period's losses came outside the first half hour. The lean is weak but it is the only evidence that addresses the window itself.
2. **Overnight selling met a response twice in the same area of the futures.** The 26,310.00 spike low was rejected within one five-minute bar. Asia's low at 26,323.75 came 13.75 points above it and was followed by a recovery of about 230 points within an hour: [9], [11].
3. **The implied start sits just above recent cash lows.** The last two cash sessions recovered from 26,456 and 26,352, and the 9 December window itself rose 0.969% after a lower open.
4. **A flat window is not the base case.** With daily ATR at 2.63% and a median window range of about 1.05%, a directional outcome is far more usual here. Between the two directions, the points above favour a rise from a lower open.

SIDEWAYS was considered and rejected on that positive ground, not adopted as a refuge from the uncertainty.

## Sessions read through the power of three

All figures are futures prices.

- **Accumulation (Asia).** Asia was in progress through 02:50Z and did not build a tight range. It ran from 27,058.00 to 26,323.75, a span of 734.25 points or 2.72%: [10], [11]. A narrow shelf held for the first hour and three quarters, then the session trended lower. Accumulation in the narrow sense is absent.
- **A possible reading inside Asia.** The marginal trade above the previous day's high (27,049.50, exceeded by 0.03%) followed by the decline can be read as a sweep and reversal completed within Asia itself. That reading is unclear and unconfirmed.
- **Manipulation (London).** London had not started at the cutoff. Whether it sweeps one side of Asia's range and returns, breaks and holds, or stays inside cannot be assessed. This is a GAP.
- **Distribution (New York).** New York had not started. The levels stand as follows.

| Level | Price | Status at cutoff | Bars |
|---|---:|---|---|
| Previous day's high | 27,049.50 | Taken at 23:00Z; last price 1.90% back below it | [10] |
| Previous week's low | 26,782.75 | Taken at 01:00Z; last price 0.93% beyond it | set [46], taken [47] |
| Previous day's low | 26,310.00 | Stands, 13.75 points below Asia's low | set [9] |
| Previous week's high | 27,792.75 | Stands, about 4.5% above | set [48] |

- **What that leaves.** The nearest untaken level is the previous day's low just beneath Asia's low. Under this idea, a London trade through 26,310 that returns inside would favour a New York rise, and one that holds below would favour continuation. Neither has happened yet.
- **Measured record.** No power_of_three record stands beside the NQ_FUT sessions in this bundle. The idea cannot be weighed by its past days and dates here, and no frequency is claimed.
- **Weight.** Low. With one phase unclear and two not begun, the reading is consistent with both the rebound and the continuation case. It does not decide the call.

## Scheduled releases

All five items are dated 2026-12-10 at 08:30 provider time, read as New York time (13:30Z). That is **before the window**, one hour ahead of the open. No result is in the evidence.

| Release | Consensus | Prior | Source |
|---|---:|---:|---|
| Initial Jobless Claims | 191,000 | 181,000 | [49] |
| CPI (MoM) | -0.1 | 0.4 | [50] |
| CPI (YoY) | 3.7 | 3.7 | [51] |
| Core CPI (YoY) | 2.9 | 2.6 | [52] |
| Core CPI (MoM) | 0.2 | 0.3 | [53] |

- The four CPI records carry the caveat provider record last updated before window.
- **Inside the window:** no item of provider importance 3 or more is listed for 10 December.
- **After the window:** the next listed items fall on 11 December (for example [54]) and are outside this question.

The inflation release will be reflected in the opening price. It can change the size and even the sign of the gap, and with it the basis of this call.

## News, published opinions and provider observations

**Factual news**

- The Federal Reserve raised its target range on 9 December by a 12-0 vote (fact primary): [55].
- Nvidia's delayed 10-Q disclosed investigations by the SEC, the Department of Justice and the Commerce Department (reported fact, corroborated; feed and page times conflict): [56].
- A report titled "Futures Tumble After Nvidia 10-Q, Broadcom Earnings" carries a page time of 21:30Z and a feed time of 00:41Z: [57]. The 21:40Z futures spike coincides in time with the filing reports. This is an observed coincidence; causation is not established.
- Broadcom reported fourth-quarter results above estimates, raised its dividend and announced a buyback of up to $20 billion: [58], [59]. Coverage also drew attention to "$50B Compute Lease Guarantees": [60]. The underlying figure is a reported claim: [61].
- A single-source report said the results landed "as AI buildout concerns continue to spark an extended selloff": [62].
- No admitted record explains the futures decline between 00:45Z and 02:00Z. Its cause is a GAP and none is inferred.

**Published opinions (published opinion)**

- The one direct NAS100 opinion has no stated direction or horizon and lists technical downside risk: [63].
- The company opinions run to horizons of months or years and say nothing about a 30-minute window. An example is the Tigress view on Microsoft: [64]. They carry no weight in this call.

**Provider analytics (provider data, single provider)**

- Broadcom's results headline shows a result of +1.75% and +1.44% at 60 minutes: [65]. The estimate comparison is at [66].
- Nvidia's 10-Q headline shows a result of -1.16%, with +0.55% at 60 minutes: [67].
- These describe the shares' reactions around publication and agree with the extended-hours bars. They do not establish index direction.

Other structured data (options activity for Apple and Microsoft, insider and congressional disclosures, SEC-reported figures) was reviewed through the upstream reports. It is dated, company-specific and has no bearing on the window.

## Upstream reports and verdicts

All four pairs are pass with limitations and are preserved as given: Nasdaq-100, S&P 500, Dow and the configured stocks.

- **Shared finding.** A daily downtrend with a late intraday recovery on 9 December, followed by overnight futures weakness kept separate from the cash indices.
- **Minor findings.** The reviewers' minor findings (the reconstructed H1 candle, uncited watchlist returns in the S&P report, an uncited YM last price in the Dow report) do not touch the evidence used here.
- **Stocks.** The stocks report's separation of Broadcom's cash-session gain from its post-close results is followed.
- **Breadth.** The configured stocks are 37.46% of the index by the 8 December weights and are not breadth: [68], [69].
- **Independence.** The three index reports rest on overlapping news and correlated indicators, so their agreement is one observation, not three.

## Strongest contrary case

The case for BEARISH is continuation.

- The daily structure is down and the futures erased the whole late rally of 9 December. Participants who drove the final-hour rise are now offside.
- The previous week's low was broken and not regained at the cutoff: [47].
- The M15 futures trend measures were firmly negative: [13].
- The area near 26,310 has been approached twice. A third approach in London or before the open could break it, and the previous day's low would then stand as a taken level with nothing nearby beneath.
- In the collected record, the two most recent opens more than 1% lower (4 and 7 December) both saw the window fall.
- Nvidia's disclosed investigations and a rate rise with the 10-year yield near 4.94% are substantive pressures.

This case is not dismissed; it is why confidence is low. It is judged slightly weaker for the window specifically, for two reasons. Its strongest elements describe the level of the open and the trend of the day, not the first half hour. And in this period weakness has shown up in gaps and later in the session far more than in the opening window.

## Confidence basis

Confidence is low and is kept separate from the direction of the opinion. It rests on:

- a small-sample lean (6 of 11, with the mean dependent on two sessions);
- one overnight observation of responsive trade near 26,310 to 26,325 in a separate instrument;
- two recent cash sessions that recovered from nearby lows.

It is reduced by:

- the unknown inflation result one hour before the open;
- the London session not yet traded;
- the unexplained cause of the Asian decline;
- the absence of a measured power-of-three record;
- share prices that end before the futures low.

The opinion is conditional on a lower open. It is a lean on the window's path, not a statement about the day.

## Evidence that would change the opinion

These are research observations, not levels to act on.

- **The gap closes or turns positive by the open.** The collected record shows no lean after higher opens (5 of 9 up, mean -0.08%), so the basis for the call would fall away.
- **The futures trade and hold below 26,310.00 before the open, or the cash index opens below the 9 December low of 26,352.27.** The rebound case would then rest on a level already lost and continuation would be the better reading.
- **London trades beyond Asia's range and holds there.** A hold below Asia's low would support continuation. A sweep below that returns inside would strengthen the present call.
- **News after the cutoff.** The inflation and claims results and any further company or policy news are a GAP for this report.

## Gaps and limits

- No bar of the window, no London session and no release result exists in the evidence.
- Cash-index VWAP is not applicable.
- No breadth is supplied, and no weighted split of the move since the cash close.
- No power-of-three record is supplied.
- Extended-hours bars are thin and end near 01:15Z.
- Several news records carry feed and page time conflicts.
- This opinion is analysis and is not independently reviewed.
- Nothing here is a trade, a setup or a level to act on.

## Sources

[1] Nasdaq-100, daily bar closing 2026-12-09 21:00 UTC: close 26,852.439.
[2] Nasdaq-100, hourly bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[3] Nasdaq-100, 15-minute bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[4] Nasdaq-100, 15-minute bar closing 2026-12-09 14:45 UTC: close 26,776.541.
[5] Nasdaq-100, 15-minute bar closing 2026-12-09 15:00 UTC: close 26,842.436.
[6] Nasdaq-100, daily bar closing 2026-12-08 21:00 UTC: close 26,691.381.
[7] M15 (no company). Provider data.
[8] Nasdaq-100 futures, five-minute bar closing 2026-12-09 21:00 UTC: close 26,885.5.
[9] Nasdaq-100 futures, five-minute bar closing 2026-12-09 21:45 UTC: close 27,018.25.
[10] Nasdaq-100 futures, five-minute bar closing 2026-12-09 23:05 UTC: close 27,032.5.
[11] Nasdaq-100 futures, five-minute bar closing 2026-12-10 01:50 UTC: close 26,380.75.
[12] Nasdaq-100 E-mini futures: last closed bar 2026-12-10 02:45 UTC, close 26,555.5, -1.23% since the cash close.
[13] Nasdaq-100 futures, 15-minute bar closing 2026-12-10 02:45 UTC: close 26,555.5.
[14] Nasdaq-100 futures, five-minute bar closing 2026-12-10 02:50 UTC: close 26,534.5.
[15] S&P 500 E-mini futures: last closed bar 2026-12-10 02:45 UTC, close 7,216.75, -0.66% since the cash close.
[16] Dow Jones E-mini futures: last closed bar 2026-12-10 02:45 UTC, close 50,532, -0.51% since the cash close.
[17] QQQ outside the cash session: last closed bar 2026-12-10 01:14 UTC, close 651.9, -0.29% since the cash close.
[18] AVGO outside the cash session: last closed bar 2026-12-10 01:14 UTC, close 325.022, +2.72% since the cash close.
[19] NVDA outside the cash session: last closed bar 2026-12-10 01:14 UTC, close 134.392, +1.08% since the cash close.
[20] AAPL outside the cash session: last closed bar 2026-12-10 01:14 UTC, close 348.9, -0.99% since the cash close.
[21] MSFT outside the cash session: last closed bar 2026-12-10 01:14 UTC, close 455.692, -0.47% since the cash close.
[22] Cboe Volatility Index: last closed bar 2026-12-09 21:30 UTC, close 20.73, -0.86% since the cash close.
[23] US 10-year Treasury yield: last closed bar 2026-12-09 20:05 UTC, close 4.937, +0.00% since the cash close.
[24] PHLX Semiconductor Index: last closed bar 2026-12-09 21:15 UTC, close 9,228.145, -0.02% since the cash close.
[25] US Dollar Index: last closed bar 2026-12-10 02:45 UTC, close 104.69, +0.10% since the cash close.
[26] Market, index weights, holdings, NVDA.
[27] Market, index weights, holdings, AVGO.
[28] Nasdaq-100, 15-minute bar closing 2026-11-17 14:45 UTC: close 27,140.992.
[29] Nasdaq-100, 15-minute bar closing 2026-11-17 15:00 UTC: close 27,224.318.
[30] Nasdaq-100, 15-minute bar closing 2026-11-30 14:45 UTC: close 26,974.777.
[31] Nasdaq-100, 15-minute bar closing 2026-11-30 15:00 UTC: close 26,913.428.
[32] Nasdaq-100, 15-minute bar closing 2026-11-12 14:45 UTC: close 28,210.691.
[33] Nasdaq-100, 15-minute bar closing 2026-11-12 15:00 UTC: close 28,267.49.
[34] Nasdaq-100, 15-minute bar closing 2026-11-16 14:45 UTC: close 27,609.055.
[35] Nasdaq-100, 15-minute bar closing 2026-11-16 15:00 UTC: close 27,448.26.
[36] Nasdaq-100, 15-minute bar closing 2026-11-20 14:45 UTC: close 26,095.275.
[37] Nasdaq-100, 15-minute bar closing 2026-11-20 15:00 UTC: close 26,359.312.
[38] Nasdaq-100, 15-minute bar closing 2026-11-24 14:45 UTC: close 26,290.227.
[39] Nasdaq-100, 15-minute bar closing 2026-11-24 15:00 UTC: close 26,387.574.
[40] Nasdaq-100, 15-minute bar closing 2026-11-25 14:45 UTC: close 25,006.646.
[41] Nasdaq-100, 15-minute bar closing 2026-11-25 15:00 UTC: close 25,399.969.
[42] Nasdaq-100, 15-minute bar closing 2026-12-04 14:45 UTC: close 27,147.314.
[43] Nasdaq-100, 15-minute bar closing 2026-12-04 15:00 UTC: close 27,047.699.
[44] Nasdaq-100, 15-minute bar closing 2026-12-07 14:45 UTC: close 26,497.396.
[45] Nasdaq-100, 15-minute bar closing 2026-12-07 15:00 UTC: close 26,500.572.
[46] Nasdaq-100 futures, hourly bar closing 2026-11-30 00:00 UTC: close 26,985.75.
[47] Nasdaq-100 futures, five-minute bar closing 2026-12-10 01:05 UTC: close 26,781.
[48] Nasdaq-100 futures, 15-minute bar closing 2026-12-03 18:00 UTC: close 27,720.75.
[49] Initial Jobless Claims, 2026-12-10 (consensus 191,000, prior 181,000). Economic calendar, Benzinga.
[50] CPI (MoM), 2026-12-10 (consensus -0.1, prior 0.4). Economic calendar, Benzinga.
[51] CPI (YoY), 2026-12-10 (consensus 3.7, prior 3.7). Economic calendar, Benzinga.
[52] Core CPI (YoY), 2026-12-10 (consensus 2.9, prior 2.6). Economic calendar, Benzinga.
[53] Core CPI (MoM), 2026-12-10 (consensus 0.2, prior 0.3). Economic calendar, Benzinga.
[54] Fed's Goolsbee Speaks, 2026-12-11 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[55] federalreserve.gov, 2026-12-09: Federal Reserve issues FOMC statement. https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
[56] cnbc.com, 2026-12-09: Nvidia says in delayed 10-Q that SEC, DOJ and Commerce are investigating matters related to Megaspeed and others. https://www.cnbc.com/2026/12/09/nvidia-files-delayed-10-q-after-jensen-huang-return.html
[57] investors.com, 2026-12-09: Futures Tumble After Nvidia 10-Q, Broadcom Earnings. https://www.investors.com/market-trend/stock-market-today/dow-jones-futures-nvidia-10-q-filing-broadcom-earnings-fed-rate-hikes/
[58] cryptobriefing.com, 2026-12-09: Broadcom beats estimates with $3.91 EPS and $35.4 billion in revenue. https://cryptobriefing.com/broadcom-beats-estimates-q4-fiscal-2026/
[59] briefs.co, 2026-12-09: Broadcom Q4 Beats, Raises Q1 Guide. https://www.briefs.co/news/broadcom-beats-q4-estimates-and-sets-a-higher-bar-for-q1/
[60] stocktwits.com, 2026-12-10: ‘Absolutely Crushes It’: Analysts Laud Broadcom’s Beat And Raise Quarter, $50B Compute Lease Guarantees Draw Attention. https://stocktwits.com/news-articles/markets/equity/absolutely-crushes-it-analysts-laud-broadcom-s-beat-and-raise-quarter-50-b-compute-lease-guarantees-draw-attention/cN5ZnoeR9DL
[61] finance.biggo.com, 2026-12-10: [Broadcom Q4 2026 Earnings Call] Broadcom Raises FY2027 AI Revenue Guidance to $125B as Q4 Revenue Nearly Doubles to $35.4B — BigGo Finance. https://finance.biggo.com/news/US_AVGO_2026-12-09
[62] cnbc.com, 2026-12-09: Broadcom beats on earnings and issues strong guidance as AI chip sales soar 245%. https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html
[63] finance.yahoo.com, 2026-12-09: Born2trade's 2027 market outlook: S&P 500, Nasdaq 100, gold and USD/JPY. https://finance.yahoo.com/markets/stocks/articles/born2trades-2027-market-outlook-p-130200069.html
[64] Analyst insights (MSFT). Benzinga.
[65] Newsquantified data (AVGO): Broadcom Posts Q4 Double Beat, Strong Outlook as AI Revenue Soars. Benzinga.
[66] Newsquantified data (AVGO): Broadcom Q4 Adj. EPS $3.91 Beats $3.81 Estimate, Sales $35.442B Beat $34.878B Estimate. Benzinga.
[67] Newsquantified data (NVDA): Nvidia's Delayed 10-Q Is In: Control Lapses, Eight Lawsuits, $1 CEO Salary and More. Benzinga.
[68] Market, index weights, holdings, AAPL.
[69] Market, index weights, holdings, MSFT.
