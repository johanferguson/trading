# Nasdaq-100 Sentiment After the Opening Range

## Scope and timing

- **Instrument:** NAS100 / ^NDX cash index.
- **US cash session:** 2026-12-04.
- **Opening range:** 2026-12-04T14:30:00Z to 2026-12-04T15:00:00Z (09:30 to 10:00 New York time), six closed five-minute bars.
- **Morning evidence cutoff:** 2026-12-04T13:40:00Z. All news, published views and provider records end here.
- **After-open price cutoff:** 2026-12-04T15:00:00Z. Prices only.
- **Analysis mode:** HISTORICAL. This is written from frozen evidence; regenerating it does not make that evidence current.
- **Timing basis:** closed bars only, in UTC. The opinion covers 15:00:00Z to the cash close at 21:00:00Z.
- **Label:** Analysis. This is my own opinion, not a reviewed synthesis. It contains no trade, setup, entry, stop or target; every price is an observation.

## Opinion

**BEARISH for the rest of the cash session, with low-to-moderate confidence.** I expect NAS100 to close below the window close of 27,047.70 ([1]). A return towards the window low of 26,964.54 ([2]) looks more likely than a recovery of the window high of 27,267.09 ([3]).

The window being down is not the reason. The reasons are where the window sits against earlier sessions, how the first rally failed, how many megacaps took part, and where the untested futures levels lie.

## Method

I read the day in four steps and then set the result against the strongest opposite reading.

1. **Location.** Where the open and the window sit against the cash sessions before it.
2. **Quality of the window.** The order of highs and lows, where the window closed in its range, and whether rallies held.
3. **Participation.** Each configured stock against its own session VWAP and its place in its range, and NAS100 against US500 and US30 over the same bars.
4. **Futures sessions.** The Asian, London and New York sessions of NQ, read through the power of three as the owner asks, with the measured record beside it.

Two rules for handling disagreement:

- EMA, RSI, MACD, ADX and DI are calculated from the same closes. I treat them as one description of the move, not several confirmations.
- Where an oscillator says "stretched" and price behaviour at a prior high or low says "still failing", I give more weight to the price behaviour. I name the oscillator reading as contrary evidence.

On relationships: the cross-index and cross-stock comparisons below are **observed co-movement** over six bars. I calculated no correlation coefficient. Any link between the futures drop before the open and the stock gaps is an **untested relationship**.

## What was observed

### 1. Location: three sessions of recovery are gone

- The previous cash close was 27,610.99 ([4]). The open at 27,129.19 was 1.745% lower ([3]).
- That open was below the 3 December low of 27,260.34 ([4]) and the 2 December low of 27,202.12 ([5]).
- The window high of 27,267.09 stayed under the daily EMA20 of 27,332.03 ([4]).
- The window low of 26,964.54 was below the 1 December low of 27,103.38 ([6]). It stayed above the 30 November low of 26,853.86 ([7]).
- The window close of 27,047.70 is below the 30 November close of 27,065.43 ([7]). My calculation: 100 × (27,047.70 / 27,610.99 − 1) = −2.04% on the day.

The Nasdaq expert's accepted claim NAS100-C01 described "a rebound within a still-unresolved daily downtrend", with price below the daily EMA50 and EMA200 and −DI above +DI. The open resolved that conflict downward for now: the rebound's last three daily gains have been given back.

### 2. Quality of the window: a failed rally and a lower low

| Bar (UTC) | High | Low | Close | Source |
|---|---:|---:|---:|---|
| 14:30 | 27,267.09 | 27,119.38 | 27,253.80 | [3] |
| 14:35 | 27,254.71 | 27,130.61 | 27,130.83 | [8] |
| 14:40 | 27,211.48 | 27,131.62 | 27,147.31 | [9] |
| 14:45 | 27,140.47 | 26,976.53 | 26,980.36 | [10] |
| 14:50 | 27,113.67 | 26,964.54 | 27,066.30 | [2] |
| 14:55 | 27,158.52 | 27,042.16 | 27,047.70 | [1] |

- The first bar rallied 0.46% from the open. Every later bar through 14:50 made a lower high.
- The 14:45 and 14:50 bars made lower lows.
- The last bar made a higher high (27,158.52) but closed near its low.
- The window closed at 27.5% of its range, 0.30% below the open.
- At the last bar the five-minute ADX had risen from 21.5 to 36.2, with −DI 42.5 against +DI 9.8 ([3], [1]). This describes the same move as the price sequence; I do not count it separately.

### 3. Participation: broad among the megacaps, concentrated in technology

| Stock | Gap % | Window % | Position | Close vs session VWAP | From previous close (my calculation) | Last bar |
|---|---:|---:|---:|---|---:|---|
| NVDA | −7.289 | −0.104 | 39.3 | 139.45 below 139.94 | −7.39% | [11] |
| AVGO | −4.666 | −2.341 | 12.3 | 320.35 below 322.40 | −6.90% | [12] |
| MSFT | −1.961 | −0.362 | 51.8 | 456.29 above 455.98 | −2.32% | [13] |
| TSLA | −1.092 | −1.611 | 9.9 | 413.35 below 418.63 | −2.69% | [14] |
| AMZN | −1.175 | −0.297 | 11.6 | 254.98 below 257.13 | −1.47% | [15] |
| GOOGL | −0.744 | −0.477 | 5.7 | 288.16 below 291.33 | −1.22% | [16] |
| AAPL | +0.816 | −0.200 | 31.2 | 348.98 below 349.53 | +0.61% | [17] |
| META | +0.583 | +0.995 | 31.8 | 637.45 below 642.66 | +1.58% | [18] |

- Seven of eight stocks fell from their opens, and seven of eight closed the window below session VWAP.
- Four (AVGO, TSLA, AMZN, GOOGL) closed in the bottom eighth of their ranges.
- META was the one gainer, but it gave back most of its first bar: 650.85 at 14:35 to 637.45 at 15:00 ([19], [18]).
- The selling inside the window came mostly from stocks that had not gapped much. NVDA and MSFT, the first and third largest gaps, roughly held their opening levels.
- This is a configured watchlist of eight. It is not Nasdaq-100 breadth, and no index weights are supplied.

Across the indices at 15:00 UTC (my calculations from previous closes):

- NAS100: −2.04% ([1]).
- US500: −0.96% ([20]).
- US30: +0.08% ([21]).

The weakness is specific to technology and is not a general market fall. The Dow's five-minute readings were neutral (+DI 27.2, −DI 24.5, ADX 15.7), so it is neither dragging nor leading.

### 4. Futures sessions and the power of three

All figures here are NQ futures prices, not cash-index prices.

**Accumulation: absent.**
- Asia ran from a high of 27,737.00 ([22]) to a low of 26,931.25 ([23]).
- That is 805.75 points, or 2.91%, against a usual 1.52%. The high came at 01:05 UTC and the low at 05:55 UTC.
- This was a one-way decline, not a range being built. Asia also took the previous day's low of 27,012.00 ([24]).

**Manipulation: absent in London.**
- London is now complete. Its range of 26,953.25 ([25]) to 27,333.00 ([26]) stayed inside Asia's range on both sides.
- It went below the previous day's low again at 08:00 UTC, by 0.22%, and came back.
- It ended 0.14% above the previous week's high of 27,137.00 ([27]).

**Distribution: New York so far.**
- The cash-open bar reached 27,306.75 ([28]) and stopped under London's high of 27,333.00.
- Price then fell to 26,988.00 ([29]). That took the previous day's low by 0.09% ([30]) but did not reach London's or Asia's low.
- The last close is 27,081.75 ([31]), back under the previous week's high.
- If any bar plays the "manipulation" part today, it is the failed push at the cash open, not London. I hold that reading loosely: it comes from a single bar.

**What stands and what has been taken.**
- Standing above: London high 27,333.00 (0.92% away), Asia high 27,737.00 and previous-day high 27,792.75 ([32]), both about 2.4% to 2.6% away.
- Standing below: London low 26,953.25 (0.48% away) and Asia low 26,931.25 (0.56% away). The previous week's low of 25,027.50 is remote.
- Taken today: the previous day's low (three times) and the previous week's high (crossed both ways).
- The nearest untested levels are below.

**The measured record.**
- On the NAS100 CFD, 2020-11-12 to 2026-12-03, there were 126 days when London stayed inside Asia's range. New York rose on 54.8% of them (range 46.1% to 63.2%).
- Across all 1,431 days, New York rose on 53.6% (51.0% to 56.2%).
- The "inside" case is not distinguishable from an ordinary day. It leans slightly up, as every day does.
- It also measures New York as a whole, not the part after 15:00 UTC. I give it little weight, and what weight it has counts mildly against my opinion.

**Other futures.**
- ES was also "inside". On 96 such days New York rose 47.9% of the time (38.2% to 57.8%). ES held just above London's low: 7,326.25 against 7,325.50 ([33], [34]).
- YM was "broke_high". On 382 such days New York rose 54.2% of the time (49.2% to 59.1%). In New York, YM fell back to Asia's high: last 51,243 against 51,241 ([35], [36]).

**The path into the open.** NQ made two attempts at the 27,300 area and both failed:
- at 13:30 UTC, the provider time of the employment figures ([26]);
- at 14:30 UTC, the cash open ([28]).

Each was followed by a lower low: 27,046.00 ([37]), then 26,988.00.

## Where the open confirmed or contradicted the morning picture

Upstream verdicts are preserved as given: all four pairs are pass with limitations. What follows is my own comparison against the after-open bars.

**Confirmed**
- **Nasdaq (NAS100-C03).** The adverse pre-open context was NQ −1.63%, QQQ −1.57% and VIX +8.2% ([38], [39], [40]). The cash gap of −1.745% matched it.
- **Stocks (CLM-MSFT-001).** MSFT had the weakest aligned structure and gapped −1.96%.
- **Stocks (CLM-NVDA-001).** NVDA's weak daily and hourly structure was confirmed, and more than the pre-market showed. Extended-hours NVDA was −4.34% at 13:30 UTC ([41]); the cash open was −7.29% ([42]).
- **Dow (DOW-C02, DOW-C04).** The Dow's relative resilience held in cash terms: +0.10% in the window.

**Contradicted**
- **Nasdaq (NAS100-C02).** The constructive H1, M15 and M5 structure at Thursday's close no longer describes the index. The window closed under the H1 EMA50 of 27,106.04 as it stood at that close ([43]).
- **Stocks (CLM-AVGO-001).** AVGO, Thursday's relative-strength outlier, is now 6.9% below its close and was the weakest stock in the window.
- **Stocks (CLM-TSLA-001).** TSLA had the strongest higher-timeframe configuration. It lost 1.6% in the window and closed near its low.
- **Stocks (CLM-META-001).** META was Thursday's weakest and is today's strongest. This is a contradiction in the other direction.
- **Dow (DOW-C04).** The YM break-and-hold above Asia's high and the previous day's high did not hold in New York. YM is back at Asia's high and under the previous day's high of 51,261 ([44]).

**Unchanged**
- **News and published views.** The admitted direct Nasdaq-100 news is Anthropic's planned index inclusion ([45], [46], [47]). It does not explain today's fall.
- The bullish published views on NVDA and AVGO ([48], [49]) are long-horizon opinions. Today's prices disagree with them for the day; that says nothing about their own horizons.

## What I was not given

- **News after 13:40 UTC.** No admitted record explains why NQ fell 2.9% in Asia, or why NVDA's gap widened from −4.3% to −7.3% in the last hour before the open. The cause is a GAP. I can't judge whether it is fully priced.
- **Calendar.** The supported entries dated 2026-12-04 that I found are the employment figures at provider time 08:30. They were released before the morning cutoff: nonfarm payrolls −6,000 ([50], matching [51]) and average hourly earnings +0.2% month on month ([52]).
- I found no supported entry scheduled between the two cutoffs. Forty calendar records were excluded from the dataset, so this absence is not proof that nothing was released. Any such result is a GAP.
- **Other markets after the open.** VIX, yields, the dollar and the semiconductor index have no bars after the morning cutoff. The semiconductor index had no bar since Thursday's close even then ([53]).
- **Index internals.** No weights or breadth are supplied. Cash-index VWAP is not applicable.

## The table of earlier opening ranges

I used the twenty sessions for two narrow checks.

**Does a weak window tend to persist? No.**
- Window and rest-of-session had the same sign in 9 of 20 sessions.
- Of the 8 sessions with a negative window, the rest was down in 4 and up in 4.
- Of the 5 sessions that gapped down 1.3% or more, the rest was down in 3 and up in 2.
  - Down: 16, 20 and 24 November ([54], [55], [56]).
  - Up: 12 and 25 November ([57], [58]).
- Only 16 November combined a gap that large with a negative window. Its rest of session was −0.89% ([59], [60]). One session shows nothing.

**How often is the rest of the session flat? Rarely, in this stretch.**
- The median absolute rest-of-session move was about 0.65%.
- The rest ended within ±0.25% in 5 of 20 sessions.

Twenty sessions from one unusually volatile month can't give probabilities. They show that the table does not support my direction, and I do not lean on it for direction. They also show that a quiet remainder has been the minority outcome.

## Why not SIDEWAYS, and why not BULLISH

**SIDEWAYS** would need a positive case for the index to end near 27,047.70. I can't find one:
- the daily ATR is 2.74% ([4]);
- the window alone spanned 1.1%;
- the index sits between a failed high and overnight lows that have been tested three times;
- the earlier sessions were seldom flat after the window.

Uncertainty about direction is not evidence of a flat afternoon.

**BULLISH** is the stronger alternative, and I take it seriously:

- **Stretch.** The window low was 646 points below Thursday's close, about 85% of the daily ATR of 756. The five-minute RSI reached 18.5 ([10]) and NVDA's was near 14 ([61]).
- **Support held.** The previous day's futures low of 27,012 was probed by 0.30% in Asia, 0.22% in London and 0.09% in New York, and each time price came back above it. The Asia and London lows were not broken. Shallower probes can mean sellers are running out.
- **The leaders of the fall stabilised.** NVDA lost 0.1% in the window and made higher lows in its last two bars ([62], [11]). MSFT closed above its VWAP.
- **This month has reversed violently.** On 25 November the index gapped down 3.4% and gained 2.6% after the window ([58], [63]).
- **Base rate.** The measured record leans slightly up on any day.

I still come down bearish, for these reasons:

- The support argument and the "nearest untested levels" argument describe the same lows. A level that has been approached three times in nine hours, with each rebound stopping at a lower high (27,333, then 27,306.75, then 27,200.75), is more often being worn down than defended. That is a judgement, not a measured rule.
- The stabilising of NVDA and MSFT was offset by fresh selling in AVGO, TSLA, GOOGL and AMZN. I read that as the weakness spreading, not ending.
- The stretch argument relies on oscillators that were just as stretched at 14:50 UTC. The bounce they produced lasted one bar and closed weak.

## Confidence

**Low to moderate.**

It rests on:
- price structure and megacap participation observed directly in closed bars;
- agreement between the cash index and the futures sessions on the failed high.

It is limited by:
- only six five-minute bars after the open;
- no knowledge of what caused the chip-stock fall;
- a table of earlier sessions that gives no support to persistence;
- a real exhaustion case;
- a volatile regime in which large intraday reversals have happened.

The direction is my best reading. A confident forecast would claim more than the evidence supports.

## Evidence that would change the opinion

These are research observations, not levels to act on.

**Against the bearish view**
- The cash index holding above the window high of 27,267.09, or NQ futures trading above London's high of 27,333.00. Either would end the sequence of lower highs.
- A majority of the eight stocks back above session VWAP, with NVDA and AVGO among them.
- A fourth hold of the 26,931.25 to 26,953.25 futures lows, followed by the cash index regaining the 1 December low of 27,103.38 and the 30 November close of 27,065.43 with rising lows.

**For it**
- An NQ trade below the Asia low of 26,931.25.
- A cash trade below the window low of 26,964.54 that is not quickly reversed.
- The Dow and S&P 500 losing their relative firmness, starting with ES below its London low of 7,325.50.

**Outside the evidence**
- Any news after 13:40 UTC that explains the semiconductor move. It could cut either way.

## Sources

[1] Nasdaq-100, five-minute bar closing 2026-12-04 15:00 UTC: close 27,047.699.
[2] Nasdaq-100, five-minute bar closing 2026-12-04 14:55 UTC: close 27,066.301.
[3] Nasdaq-100, five-minute bar closing 2026-12-04 14:35 UTC: close 27,253.801.
[4] Nasdaq-100, daily bar closing 2026-12-03 21:00 UTC: close 27,610.99.
[5] Nasdaq-100, daily bar closing 2026-12-02 21:00 UTC: close 27,367.561.
[6] Nasdaq-100, daily bar closing 2026-12-01 21:00 UTC: close 27,523.77.
[7] Nasdaq-100, daily bar closing 2026-11-30 21:00 UTC: close 27,065.43.
[8] Nasdaq-100, five-minute bar closing 2026-12-04 14:40 UTC: close 27,130.832.
[9] Nasdaq-100, five-minute bar closing 2026-12-04 14:45 UTC: close 27,147.314.
[10] Nasdaq-100, five-minute bar closing 2026-12-04 14:50 UTC: close 26,980.359.
[11] NVDA, five-minute bar closing 2026-12-04 15:00 UTC: close 139.451.
[12] AVGO, five-minute bar closing 2026-12-04 15:00 UTC: close 320.345.
[13] MSFT, five-minute bar closing 2026-12-04 15:00 UTC: close 456.291.
[14] TSLA, five-minute bar closing 2026-12-04 15:00 UTC: close 413.35.
[15] AMZN, five-minute bar closing 2026-12-04 15:00 UTC: close 254.98.
[16] GOOGL, five-minute bar closing 2026-12-04 15:00 UTC: close 288.16.
[17] AAPL, five-minute bar closing 2026-12-04 15:00 UTC: close 348.98.
[18] META, five-minute bar closing 2026-12-04 15:00 UTC: close 637.45.
[19] META, five-minute bar closing 2026-12-04 14:35 UTC: close 650.85.
[20] S&P 500, five-minute bar closing 2026-12-04 15:00 UTC: close 7,335.1.
[21] Dow Jones, five-minute bar closing 2026-12-04 15:00 UTC: close 51,196.352.
[22] Nasdaq-100 futures, five-minute bar closing 2026-12-04 01:10 UTC: close 27,730.25.
[23] Nasdaq-100 futures, five-minute bar closing 2026-12-04 06:00 UTC: close 26,943.75.
[24] Nasdaq-100 futures, five-minute bar closing 2026-12-04 05:35 UTC: close 26,991.5.
[25] Nasdaq-100 futures, five-minute bar closing 2026-12-04 08:05 UTC: close 26,989.75.
[26] Nasdaq-100 futures, five-minute bar closing 2026-12-04 13:35 UTC: close 27,274.75.
[27] Nasdaq-100 futures, hourly bar closing 2026-11-23 15:00 UTC: close 26,760.
[28] Nasdaq-100 futures, five-minute bar closing 2026-12-04 14:35 UTC: close 27,282.25.
[29] Nasdaq-100 futures, five-minute bar closing 2026-12-04 14:55 UTC: close 27,112.5.
[30] Nasdaq-100 futures, five-minute bar closing 2026-12-04 14:50 UTC: close 27,004.5.
[31] Nasdaq-100 futures, five-minute bar closing 2026-12-04 15:00 UTC: close 27,081.75.
[32] Nasdaq-100 futures, five-minute bar closing 2026-12-03 17:55 UTC: close 27,759.
[33] S&P 500 futures, five-minute bar closing 2026-12-04 14:55 UTC: close 7,350.75.
[34] S&P 500 futures, five-minute bar closing 2026-12-04 08:05 UTC: close 7,331.
[35] Dow Jones futures, five-minute bar closing 2026-12-04 15:00 UTC: close 51,243.
[36] Dow Jones futures, five-minute bar closing 2026-12-03 23:05 UTC: close 51,235.
[37] Nasdaq-100 futures, five-minute bar closing 2026-12-04 14:05 UTC: close 27,176.
[38] Nasdaq-100 E-mini futures: last closed bar 2026-12-04 13:30 UTC, close 27,202, -1.63% since the cash close.
[39] QQQ outside the cash session: last closed bar 2026-12-04 13:30 UTC, close 661.54, -1.57% since the cash close.
[40] Cboe Volatility Index: last closed bar 2026-12-04 13:30 UTC, close 19.92, +8.20% since the cash close.
[41] NVDA outside the cash session: last closed bar 2026-12-04 13:30 UTC, close 143.94, -4.34% since the cash close.
[42] NVDA, five-minute bar closing 2026-12-04 14:35 UTC: close 140.94.
[43] Nasdaq-100, hourly bar closing 2026-12-03 21:00 UTC: close 27,621.5.
[44] Dow Jones futures, five-minute bar closing 2026-12-03 21:30 UTC: close 51,255.
[45] finance.yahoo.com, 2026-12-04: Anthropic Stock Joins Nasdaq 100 As Encryption Warning Draws Attention. https://finance.yahoo.com/markets/stocks/articles/anthropic-stock-joins-nasdaq-100-131021413.html
[46] 247wallst.com, 2026-12-04: Anthropic Stock Hits a Record as It Gets Fast-Tracked Into the Nasdaq-100. https://247wallst.com/investing/2026/12/04/anthropic-stock-hits-a-record-as-it-gets-fast-tracked-into-the-nasdaq-100/
[47] unite.ai, 2026-12-04: Anthropic Set for December Nasdaq-100 Debut Under Accelerated Rules. https://www.unite.ai/anthropic-set-for-december-nasdaq-100-debut-under-accelerated-rules/
[48] benzinga.com, 2026-12-04: ‘At Least 50% Below Where It Should Be’: Futurum CEO Sees Nvidia Stock Soaring Past $300 if It Can Leave China Chaos Behind. https://www.benzinga.com/markets/tech/26/12/63862215/daniel-newman-nvidia-china
[49] Bank of America, 2026-12-02: Bank of America resets Broadcom price target ahead of earnings. https://www.thestreet.com/investing/stocks/bank-of-america-cuts-broadcom-price-target-ahead-of-earnings
[50] Nonfarm Payrolls, 2026-12-04 (consensus 90,000, prior 144,000). Economic calendar, Benzinga.
[51] bls.gov, 2026-12-04: Employment Situation News Release - 2026 M11 Results. https://www.bls.gov/news.release/archives/empsit_12042026.htm
[52] Average Hourly Earnings (MoM), 2026-12-04 (consensus 0.3, prior 0.4). Economic calendar, Benzinga.
[53] PHLX Semiconductor Index: last closed bar 2026-12-03 21:00 UTC, close 10,008.323, +0.00% since the cash close.
[54] Nasdaq-100, 15-minute bar closing 2026-11-16 14:45 UTC: close 27,609.055.
[55] Nasdaq-100, 15-minute bar closing 2026-11-20 14:45 UTC: close 26,095.275.
[56] Nasdaq-100, 15-minute bar closing 2026-11-24 14:45 UTC: close 26,290.227.
[57] Nasdaq-100, 15-minute bar closing 2026-11-12 14:45 UTC: close 28,210.691.
[58] Nasdaq-100, 15-minute bar closing 2026-11-25 14:45 UTC: close 25,006.646.
[59] Nasdaq-100, 15-minute bar closing 2026-11-16 15:00 UTC: close 27,448.26.
[60] Nasdaq-100, 15-minute bar closing 2026-11-16 21:00 UTC: close 27,204.773.
[61] NVDA, five-minute bar closing 2026-12-04 14:50 UTC: close 138.56.
[62] NVDA, five-minute bar closing 2026-12-04 14:55 UTC: close 139.6.
[63] Nasdaq-100, 15-minute bar closing 2026-11-25 21:00 UTC: close 26,050.146.
