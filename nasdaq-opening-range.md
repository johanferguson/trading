# Nasdaq-100 Opening Range Sentiment

## Call

**BULLISH for the opening range, with low confidence.** NAS100 is expected to finish the window above its opening price. The call concerns only the move from the cash open to the end of the window. It is not a call on the gap, on the rest of the session or on the day. This is analysis and contains no trade, setup, entry, stop or target; price levels are cited as observations only.

## Scope and timing basis

| Item | Value |
|---|---|
| Requested U.S. cash session | 2026-12-10 |
| Window | 2026-12-10T14:30:00Z to 2026-12-10T15:00:00Z (09:30 to 10:00 New York time) |
| Acquisition cutoff | 2026-12-10T13:39:01Z |
| Analysis mode | HISTORICAL frozen bundle (as the four upstream reports state), used for a call made before the open |
| Last cash NAS100 bar | closed 2026-12-09T21:00:00Z, [1] |
| Last index-future bar | closed 2026-12-10T13:25:00Z, [2] |
| Last extended-hours bar | closed 2026-12-10T13:30:00Z, [3] |

No bar of the window exists in the evidence, and about 65 minutes between the last futures bar and the open are unobserved. Three things are kept apart below:

- **Observed last session:** the cash session of 9 December.
- **Observed overnight trade:** futures and extended-hours bars, which are separate instruments and never cash NAS100 prices.
- **Outlook:** the expectation for the window.

## Method

The gap and the window are treated as two separate questions. The gap is described from the future and QQQ against their own reference bars at the last cash close. For the window, the evidence is ranked by how close it sits to the window in time and horizon:

1. **Path into the open.** Slope and position of the NQ future on closed 5-, 15- and 60-minute bars since the Asian low.
2. **Scheduled releases.** Whether each falls before, inside or after the window, and its result where the evidence holds one.
3. **Earlier opening ranges.** The supplied table of 21 sessions, split by the sign of the gap. It is used as a description of recent behaviour, not as a rule.
4. **Tests of that reading.** Daily and hourly cash structure, the configured stocks with their published index weights, volatility, the dollar, news, published views and provider observations. None is timed to a 30-minute window, so they test the reading and do not set it.
5. **Sessions.** The power of three, weighed by the measured record.

No score, weight or threshold is calculated. Indicators built on one price series are treated as one piece of evidence. NQ, ES and YM share most of their overnight shape and are not counted as three confirmations. The link from pre-open futures slope to the first 30 minutes of cash is an untested relationship in this bundle, not a calculated correlation.

## The gap (evidence about where the window starts)

- **NQ future.** It closed at 26,707.75 at 13:15Z, 177.75 points (0.661%) below its bar at the last cash close (26,885.50). The last 5-minute bar closed at 26,715.00 at 13:25Z, 0.634% below that reference. [FACT; [4]; [2]; [5]]
- **QQQ extended hours.** It closed at 650.11 at 13:30Z, 0.566% below its reference bar. These bars are thin. [FACT; [3]]
- **Basis.** At the cash close the future stood 33.06 points (0.123%) above the cash index, so a futures price is not a cash price. [FACT; [5]; [6]]
- **Indication (analysis arithmetic).** Applying the two percentage changes to the cash close of 26,852.44 gives roughly 26,680 to 26,700, a gap of about -0.55% to -0.65%. This is not an observation of the cash index and holds only if nothing changes in the unobserved 65 minutes.
- **What the gap would undo.** The cash index gained 1.535% in its final half-hour H1 bar on 9 December (to 26,852.23). The indicated gap would return about two fifths of that bar. It would place the start of the window near the cash 15-minute EMA20 and EMA50 (26,682.99 and 26,689.02) and the hourly EMA20 (26,701.90). [analysis; [7]; [8]]

The gap is evidence, not the opinion. A lower open is indicated; the opinion below is about what follows it.

## Inside the window: supporting evidence

### 1. The overnight path has been recovering since 01:45Z

The fall was front-loaded. The future dropped from 27,058.00 (23:00Z) to 26,323.75 (01:45Z) and has not revisited that low. [FACT; [9]; [10]]

London made its low at 26,486.75 (08:50Z) and its high at 26,768.75 (11:20Z). The 15-minute closes then stepped up from 26,539.00 (09:00Z) to 26,707.75 (13:15Z). [FACT; [11]; [12]; [4]]

At 13:25Z the future had recovered 391.25 points, 53% of Asia's range, and stood in the upper fifth of London's range (analysis arithmetic on the cited bars).

| Futures timeframe | Last closed bar | Reading | Source |
|---|---|---|---|
| M5 | 26,715.00 at 13:25Z | Above EMA20/50/200 (26,669.50 / 26,645.68 / 26,642.68); +DI 31.83 against -DI 10.66; RSI 61.66 | [2] |
| M15 | 26,707.75 at 13:15Z | Above all three EMAs; MACD histogram positive and rising; ADX only 12.19 | [13] |
| H1 | 26,666.25 at 13:00Z | Flat; at EMA20/50, below EMA200 (26,831.57); -DI 24.22 above +DI 17.56 | [14] |

The short horizons point up and the hourly horizon is neutral to weak. For a 30-minute window the short horizons are the closer evidence, but the low ADX on M15 says the rise is a drift, not a strong trend.

A report at 09:02Z put Nasdaq-100 futures 1.24% lower near 26,540, which matches the bars at that hour. The decline has since roughly halved; the report's reference price is not stated. [reported fact; [15]]

### 2. Scheduled releases: the main one is behind the window and matched forecasts

| Release | Provider time (New York) | Position | Result in evidence | Source |
|---|---|---|---|---|
| CPI (MoM), Nov | 08:30 | Before | -0.1% against consensus -0.1%; prior 0.4% | [16] |
| CPI (YoY), Nov | 08:30 | Before | 3.7% against consensus 3.7%; prior 3.7% | [17] |
| Core CPI (MoM), Nov | 08:30 | Before | 0.2% against consensus 0.2%; prior 0.3% | [18] |
| Core CPI (YoY), Nov | 08:30 | Before | 2.9% against consensus 2.9%; prior 2.6% | [19] |
| Initial jobless claims | 08:30 | Before | 193,000 against consensus 191,000; prior 181,000 | [20] |
| 30-year bond auction | 13:00 | After | Unknown | [21] |
| Federal budget balance | 14:00 | After | Unknown | [22] |

No release of provider importance 3 or more falls inside the window. The official release confirms the headline figures. [fact primary; [23]]

**Source disagreement on the release minute.** The BLS feed record is stamped 13:00:44Z. The provider calendar gives 08:30 New York time (13:30Z), and its records were updated at 13:30:08Z to 13:30:11Z. This is not resolved here, and it changes what the bars show:

- On the feed's time, the future rose 48.75 points in the following 25 minutes (26,666.25 to 26,715.00).
- On the provider's time, the last futures bar predates the figures and only the QQQ bar ending 13:30Z touches them.

Either way no adverse reaction is in evidence. On the second reading, no reaction at all is in evidence.

**Reading (analysis).** Several reports framed the futures weakness as caution ahead of CPI after the Federal Reserve raised rates. [reported fact; [24]; [25]; [26]; fact primary [27]] A print in line with consensus removes that unknown without a hawkish surprise, which is mildly supportive for the first minutes of cash trade. The rise in core inflation on the year from 2.6% to 2.9% was expected, but it is not a dovish figure, so the support is limited.

### 3. Earlier opening ranges

From the supplied table, 11 sessions opened below the previous close:

| Session | Gap % | Window % | First bar | Last bar |
|---|---:|---:|---|---|
| 2026-11-12 | -1.445 | +1.085 | [28] | [29] |
| 2026-11-13 | -0.085 | -0.952 | [30] | [31] |
| 2026-11-16 | -1.446 | -0.309 | [32] | [33] |
| 2026-11-20 | -1.300 | +0.690 | [34] | [35] |
| 2026-11-24 | -1.729 | +0.397 | [36] | [37] |
| 2026-11-25 | -3.415 | +0.310 | [38] | [39] |
| 2026-12-02 | -0.424 | -0.034 | [40] | [41] |
| 2026-12-03 | -0.170 | +0.464 | [42] | [43] |
| 2026-12-04 | -1.782 | -0.300 | [44] | [45] |
| 2026-12-07 | -1.350 | -0.121 | [46] | [47] |
| 2026-12-09 | -0.408 | +0.969 | [48] | [49] |

Calculations on the table (analysis; simple counts and arithmetic means of the Window % column):

- **Lower opens:** the window rose in 6 and fell in 5; mean +0.20%.
- **Higher opens (9 sessions):** rose in 5, fell in 4; mean -0.08%.
- **All 21 sessions:** rose in 12, fell in 9; mean +0.11%.
- **Size of the net move:** mean 0.45%, median 0.31%.
- **High-to-low range:** from 0.489% (30 November, [50], [51]) to 1.763% (23 November, [52], [53]).

**What this can show.** Over a month in which the index fell and many opens gapped lower, the first half hour was not usually a continuation of the gap, and the window rarely ended flat. Only 5 of 21 net moves were smaller than 0.13%.

**What it cannot show.** Eleven sessions cannot separate 6-to-5 from an even chance. The sessions share one volatile regime and are not independent. Two of the last three lower opens (4 and 7 December) fell in the window. The table is used as a check that the lean is not contradicted by recent behaviour, and as the reason a flat outcome is not expected. It is not used as a forecast.

### 4. Configured stocks and index weights

Since the cash close, the parent's arithmetic on published weights puts the eight configured stocks at +9.96 index points net:

| Stock | Extended-hours move | Index points | Sources |
|---|---:|---:|---|
| AVGO | +2.715% | +18.85 | [54]; [55] |
| META | +1.712% | +15.29 | [56]; [57] |
| TSLA | +1.054% | +8.91 | [58]; [59] |
| NVDA | +0.257% | +3.81 | [60]; [61] |
| GOOGL | -0.315% | -2.41 | [62]; [63] |
| MSFT | -0.489% | -7.69 | [64]; [65] |
| AMZN | -0.885% | -11.34 | [66]; [67] |
| AAPL | -0.652% | -15.46 | [68]; [69] |

QQQ's -0.566% would correspond to roughly -152 points on the cash close (analysis arithmetic on a separate, thinly traded instrument, not a cash figure). If so, the overnight weakness sits mostly outside the eight names. Reports point to neocloud and AI-infrastructure shares and to Adobe. [reported fact; [70]; [71]]

No breadth data is supplied, so this cannot be tested. It cuts both ways: the eight largest configured weights are not dragging the open, but the part of the index that added +261.47 points on 9 December (upstream NAS100-C05, supported in review) is the part now giving ground.

### 5. Cross-market context

- **VIX:** 21.08 at 13:15Z, 0.81% above its reference, after an overnight high of 22.16. It is elevated but below that high. [FACT; [72]]
- **Dollar index:** 104.90, 0.30% higher. [FACT; [73]]
- **10-year yield:** no closed bar since the cash close. The rates reaction to the Federal Reserve and to CPI is a GAP. [74]
- **Semiconductor index:** no pre-open information. [75]

ES and YM futures show the same overnight shape as NQ (observed co-movement, not independent evidence). YM was the weakest at -0.709%. [FACT; [76]; [77]]

### 6. News, published views and provider observations

**Reported drivers of the overnight fall.** These are attributed reports, not demonstrated causes:

- Nscale pausing a data-centre project over financing. [reported fact; [78]; [70]]
- Nvidia's delayed filing and governance questions. [reported fact; [25]; [79]]
- A Federal Reserve that raised rates and, by one report, projected two more increases in 2027. [reported fact; [24]; fact primary [27]]

**Offsetting company news.**

- Broadcom's results and guidance. [reported fact; [80]; [81]; provider data [82]]
- Reports that Nvidia's filing removed "worst-case outcomes". [reported fact; [83]; [84]]

**Company-specific negatives.**

- Microsoft monetisation concerns, single-source. [reported fact; [85]; provider data [86]]
- Meta's loss at the EU court. [reported fact; [87]]
- A closed-door congressional hearing for Nvidia's chief executive is reported for the day. Its time is not in evidence, so whether it falls before, inside or after the window is a GAP. [reported fact; [88]]

**Published views.** The two direct NAS100 views carry no direction. One is short-term and names AI infrastructure, financing, rates and technical downside risk. [published opinion; [89]; [90]] Analyst actions kept positive ratings on Broadcom, Nvidia and Microsoft while cutting some targets. [published opinion; [91]; [92]; [93]; [94]; [95]; [96]]

**Provider observations.** Options observations are partial, cover two symbols and conflict; they receive no weight. [provider data; [97]] Filed figures describe past quarters, not this morning. [provider data; [98]]

None of these is timed to a 30-minute window. Together they explain why the open is lower and why the picture is mixed. They neither support nor overturn the lean.

## Sessions: power of three (NQ futures, not cash)

**Accumulation.** Asia built a range, but a wide one: 27,058.00 to 26,323.75, 734.25 points or 2.72% against a usual 1.48%. This was a directional fall followed by a partial rebound, not a tight base. [FACT; [9]; [10]]

**Manipulation.** Through 13:25Z London stayed inside Asia's range (26,486.75 to 26,768.75). There was no sweep-and-return and no break-and-hold in London, and London was still in progress. [FACT; [11]; [12]]

The one sweep of the night happened in Asia. Its first bar traded 0.03% above the previous day's high of 27,049.50 and price then reversed 2.68% lower, taking the previous week's low of 26,782.75 at 01:00Z. [FACT; [99]; [9]; [100]; [101]]

A caution on those levels: the previous day's high and low (27,049.50 and 26,310.00) were both set by one 5-minute bar at 21:40Z, after the cash close. They mark a single spike, not a traded range. [FACT; [99]]

**Distribution.** New York has not started. Levels as observations:

| Level | Price | State | Source |
|---|---:|---|---|
| Previous day's high | 27,049.50 | Taken in Asia | [99] |
| Previous week's low | 26,782.75 | Taken; future still 0.25% below it at the last bar | [101]; [102] |
| Previous day's low | 26,310.00 | Stands; Asia's low stopped 13.75 points above it | [99] |
| Previous week's high | 27,792.75 | Stands | [103] |
| Asia's high and low | 27,058.00 / 26,323.75 | Both stand | [9]; [10] |

The future sits just above the midpoint of Asia's range (about 26,691), with room on both sides. The idea therefore names no side for New York.

**Measured record.** On the 128 "inside" days of the broker's NAS100 CFD between 2020-11-12 and 2026-12-09, New York rose on 54.7%, with a range of doubt of 46.1% to 63.0%. On all 1,435 days it rose on 53.6% (51.0% to 56.2%). The case is indistinguishable from the base rate, and the record measures the whole New York session, not the first 30 minutes.

**Weight.** Small. The reading is consistent with the lean in two ways: the sell-off exhausted itself in Asia, and the nearest untaken low survived. It does not establish the lean.

## Upstream reports

All four pairs are accepted with limitations and are preserved as given: analyst pass with limitations, analyst pass with limitations, analyst pass with limitations, analyst pass with limitations.

- All three index reports describe the same picture: a late recovery on 9 December inside a weaker daily structure, and a risk-averse pre-open.
- The Nasdaq report rates near-term directional confidence as low. This report agrees with that caution and adds a horizon-specific reading.
- The stocks report's dispersion (NVDA and AVGO against MSFT and TSLA) matches section 4.
- The Dow report dates the CPI release at 13:00:44Z from the BLS feed record. The provider calendar's 13:30Z stamp, noted in section 2, is new analysis here and does not alter that report's verdict.
- The S&P 500 "inside" record (46.9% on 98 days) and the Dow's (56.7% on 67 days) straddle the Nasdaq figure. That underlines how little the case says.

## Strongest contrary case

**BEARISH: the gap extends.**

- The daily cash index is below falling 20-, 50- and 200-day averages, with -DI 33.97 above +DI 23.52 and ADX 26.44. [6]
- The future is below the previous week's low and its hourly EMA200, with hourly -DI above +DI. [14]
- The reported drivers (AI-infrastructure financing, a tightening Federal Reserve, Nvidia's legal exposure) were not answered by an in-line CPI.
- Core inflation rose on the year.
- The weakness sits in the unobservable remainder of the index.
- The two lower opens before 9 December both fell in the window.
- A pre-open drift on thin volume can reverse when cash liquidity arrives.

This case is not adopted because its evidence is mostly daily and hourly, while the evidence nearest the window (the overnight low holding for 11 hours, London's higher lows, the cleared event) points the other way. It is the reason confidence is low.

**SIDEWAYS** was also considered. Its positive case is that the future sits at the midpoint of the overnight range, with CPI in line and stock moves offsetting. It is not adopted because every one of the 21 earlier windows ranged at least 0.49% and most ended with a net move, so a flat window would need a positive reason that the evidence does not give.

## Confidence basis

Low. The opinion rests on three modest supports that are not independent of the same overnight recovery:

1. The futures path since 01:45Z.
2. An in-line CPI, whose reaction is barely observed and whose release minute is disputed between two sources.
3. A small sample of earlier opens that leans the same way without statistical force.

Against it stand a bearish daily structure, an unobserved final 65 minutes, no breadth data, no rates data since the close, and an untested link between pre-open futures drift and the first 30 minutes of cash trade. The direction is a lean; the expectation that the window will not be flat is held with more confidence than the direction.

## What would change the opinion

- **Futures losing the London recovery before the open**, in particular trading under the London low of 26,486.75. This would remove the main support. [11]
- **The gap closing before the open.** A future already back near 26,885.50 would leave little rebound to expect, with the previous week's low and the hourly EMA200 behind it rather than ahead. [5]
- **Evidence that the CPI figures were sold** once fully traded, or a rise in the VIX beyond its overnight high of 22.16. [72]
- **New adverse headlines after the cutoff**, including from the reported congressional hearing. These cannot be seen here.
- **A yield series** showing a sharp rise after the Federal Reserve decision and CPI. This is currently a GAP and would strengthen the contrary case.

These are research observations, not levels to act on.

## Gaps and limits

- No bar of the window, and no bar after 13:25Z (futures) or 13:30Z (extended hours).
- CPI release minute disputed between the BLS feed record and the provider calendar; unresolved.
- No 10-year yield or semiconductor-index bars since the cash close.
- No index breadth; the configured eight are 36.865% of the index by published weights at the 9 December close.
- Options, ratings and several fundamental datasets are partial, failed or time-unresolved and carry no weight here.
- Extended-hours bars are thin. Futures carry a basis to cash and a quarterly expiry on 2026-12-18.
- The opening-range table covers 21 sessions of one volatile month.
- This opinion is analysis. It has not been independently reviewed, although its inputs have reviews.

## Sources

[1] Nasdaq-100, five-minute bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[2] Nasdaq-100 futures, five-minute bar closing 2026-12-10 13:25 UTC: close 26,715.
[3] QQQ outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 650.11, -0.57% since the cash close.
[4] Nasdaq-100 E-mini futures: last closed bar 2026-12-10 13:15 UTC, close 26,707.75, -0.66% since the cash close.
[5] Nasdaq-100 futures, five-minute bar closing 2026-12-09 21:00 UTC: close 26,885.5.
[6] Nasdaq-100, daily bar closing 2026-12-09 21:00 UTC: close 26,852.439.
[7] Nasdaq-100, hourly bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[8] Nasdaq-100, 15-minute bar closing 2026-12-09 21:00 UTC: close 26,852.232.
[9] Nasdaq-100 futures, five-minute bar closing 2026-12-09 23:05 UTC: close 27,032.5.
[10] Nasdaq-100 futures, five-minute bar closing 2026-12-10 01:50 UTC: close 26,380.75.
[11] Nasdaq-100 futures, five-minute bar closing 2026-12-10 08:55 UTC: close 26,507.
[12] Nasdaq-100 futures, five-minute bar closing 2026-12-10 11:25 UTC: close 26,723.
[13] Nasdaq-100 futures, 15-minute bar closing 2026-12-10 13:15 UTC: close 26,707.75.
[14] Nasdaq-100 futures, hourly bar closing 2026-12-10 13:00 UTC: close 26,666.25.
[15] twaslnews1.twaslnews.com, 2026-12-10: Dow Jones futures dip ahead of US CPI report | FXStreet. https://twaslnews1.twaslnews.com/9256271/
[16] CPI (MoM), 2026-12-10 (consensus -0.1, prior 0.4). Economic calendar, Benzinga.
[17] CPI (YoY), 2026-12-10 (consensus 3.7, prior 3.7). Economic calendar, Benzinga.
[18] Core CPI (MoM), 2026-12-10 (consensus 0.2, prior 0.3). Economic calendar, Benzinga.
[19] Core CPI (YoY), 2026-12-10 (consensus 2.9, prior 2.6). Economic calendar, Benzinga.
[20] Initial Jobless Claims, 2026-12-10 (consensus 191,000, prior 181,000). Economic calendar, Benzinga.
[21] 30-Year Bond Auction, 2026-12-10 (consensus n/a, prior 5.441). Economic calendar, Benzinga.
[22] Federal Budget Balance, 2026-12-10 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[23] bls.gov, 2026-12-10: Consumer Price Index News Release - 2026 M11 Results. https://www.bls.gov/news.release/archives/cpi_12102026.htm
[24] fxempire.com, 2026-12-10: S&P 500 and Nasdaq Futures Fall as CPI Tests Post-Fed Recovery. https://www.fxempire.com/forecasts/article/sp-500-and-nasdaq-futures-fall-as-cpi-tests-post-fed-recovery-1651205
[25] finance.yahoo.com, 2026-12-10: Wall St futures slip as Nvidia warning, hawkish Fed sap sentiment. https://finance.yahoo.com/markets/stocks/articles/wall-st-futures-slip-nvidia-121628923.html
[26] tradingview.com, 2026-12-10: Stock Market Today: Dow Jones, S&P 500 Futures Fall Ahead of CPI Report — AVGO, ADBE, MTN Resorts in Focus. https://www.tradingview.com/news/benzinga:80d9eeb7a094b:0-stock-market-today-dow-jones-s-p-500-futures-fall-ahead-of-cpi-report-avgo-adbe-mtn-resorts-in-focus/
[27] federalreserve.gov, 2026-12-09: Federal Reserve issues FOMC statement. https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
[28] Nasdaq-100, 15-minute bar closing 2026-11-12 14:45 UTC: close 28,210.691.
[29] Nasdaq-100, 15-minute bar closing 2026-11-12 15:00 UTC: close 28,267.49.
[30] Nasdaq-100, 15-minute bar closing 2026-11-13 14:45 UTC: close 28,109.814.
[31] Nasdaq-100, 15-minute bar closing 2026-11-13 15:00 UTC: close 27,993.689.
[32] Nasdaq-100, 15-minute bar closing 2026-11-16 14:45 UTC: close 27,609.055.
[33] Nasdaq-100, 15-minute bar closing 2026-11-16 15:00 UTC: close 27,448.26.
[34] Nasdaq-100, 15-minute bar closing 2026-11-20 14:45 UTC: close 26,095.275.
[35] Nasdaq-100, 15-minute bar closing 2026-11-20 15:00 UTC: close 26,359.312.
[36] Nasdaq-100, 15-minute bar closing 2026-11-24 14:45 UTC: close 26,290.227.
[37] Nasdaq-100, 15-minute bar closing 2026-11-24 15:00 UTC: close 26,387.574.
[38] Nasdaq-100, 15-minute bar closing 2026-11-25 14:45 UTC: close 25,006.646.
[39] Nasdaq-100, 15-minute bar closing 2026-11-25 15:00 UTC: close 25,399.969.
[40] Nasdaq-100, 15-minute bar closing 2026-12-02 14:45 UTC: close 27,324.498.
[41] Nasdaq-100, 15-minute bar closing 2026-12-02 15:00 UTC: close 27,394.602.
[42] Nasdaq-100, 15-minute bar closing 2026-12-03 14:45 UTC: close 27,404.684.
[43] Nasdaq-100, 15-minute bar closing 2026-12-03 15:00 UTC: close 27,447.412.
[44] Nasdaq-100, 15-minute bar closing 2026-12-04 14:45 UTC: close 27,147.314.
[45] Nasdaq-100, 15-minute bar closing 2026-12-04 15:00 UTC: close 27,047.699.
[46] Nasdaq-100, 15-minute bar closing 2026-12-07 14:45 UTC: close 26,497.396.
[47] Nasdaq-100, 15-minute bar closing 2026-12-07 15:00 UTC: close 26,500.572.
[48] Nasdaq-100, 15-minute bar closing 2026-12-09 14:45 UTC: close 26,776.541.
[49] Nasdaq-100, 15-minute bar closing 2026-12-09 15:00 UTC: close 26,842.436.
[50] Nasdaq-100, 15-minute bar closing 2026-11-30 14:45 UTC: close 26,974.777.
[51] Nasdaq-100, 15-minute bar closing 2026-11-30 15:00 UTC: close 26,913.428.
[52] Nasdaq-100, 15-minute bar closing 2026-11-23 14:45 UTC: close 26,536.998.
[53] Nasdaq-100, 15-minute bar closing 2026-11-23 15:00 UTC: close 26,688.367.
[54] AVGO outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 325, +2.71% since the cash close.
[55] Market, index weights, holdings, AVGO.
[56] META outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 662.413, +1.71% since the cash close.
[57] Market, index weights, holdings, META.
[58] TSLA outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 352.7, +1.05% since the cash close.
[59] Market, index weights, holdings, TSLA.
[60] NVDA outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 133.302, +0.26% since the cash close.
[61] Market, index weights, holdings, NVDA.
[62] GOOGL outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 281.75, -0.31% since the cash close.
[63] Market, index weights, holdings, GOOGL.
[64] MSFT outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 455.61, -0.49% since the cash close.
[65] Market, index weights, holdings, MSFT.
[66] AMZN outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 255.39, -0.88% since the cash close.
[67] Market, index weights, holdings, AMZN.
[68] AAPL outside the cash session: last closed bar 2026-12-10 13:30 UTC, close 350.103, -0.65% since the cash close.
[69] Market, index weights, holdings, AAPL.
[70] finance.yahoo.com, 2026-12-10: Premarket movers: Birkenstock, Oxford Industries sink; Neocloud stocks slide. https://finance.yahoo.com/markets/stocks/articles/premarket-movers-birkenstock-oxford-industries-130453191.html
[71] stocktwits.com, 2026-12-10: Stock Futures Fall After Fed Decision — AAPL, ADBE, AVGO In Focus. https://stocktwits.com/news-articles/markets/equity/stock-futures-fall-after-fed-decision-apple-adobe-broadcom-in-focus/cN5ZCoTR9xE
[72] Cboe Volatility Index: last closed bar 2026-12-10 13:15 UTC, close 21.08, +0.81% since the cash close.
[73] US Dollar Index: last closed bar 2026-12-10 13:15 UTC, close 104.9, +0.30% since the cash close.
[74] US 10-year Treasury yield: last closed bar 2026-12-09 20:05 UTC, close 4.937, +0.00% since the cash close.
[75] PHLX Semiconductor Index: last closed bar 2026-12-09 21:15 UTC, close 9,228.145, -0.02% since the cash close.
[76] S&P 500 E-mini futures: last closed bar 2026-12-10 13:15 UTC, close 7,231.25, -0.46% since the cash close.
[77] Dow Jones E-mini futures: last closed bar 2026-12-10 13:15 UTC, close 50,430, -0.71% since the cash close.
[78] finance.yahoo.com, 2026-12-10: Nasdaq 100 Futures Fall as Nscale’s Cash Crunch Hits Sentiment. https://finance.yahoo.com/markets/stocks/articles/nasdaq-100-futures-fall-nscale-080657122.html
[79] staradvertiser.com, 2026-12-10: Nvidia cuts Huang’s salary to $1 as legal woes mount | Honolulu Star-Advertiser. https://www.staradvertiser.com/2026/12/10/breaking-news/nvidia-cuts-huangs-salary-to-1-as-legal-woes-mount/
[80] investorshub.advfn.com, 2026-12-10: Broadcom Shares Rise as Quarterly Revenue Increases 97% and AI Chip Demand Supports Above-Consensus Guidance. https://investorshub.advfn.com/market-news/article/41610/broadcom-shares-rise-as-quarterly-revenue-increases-97-and-ai-chip-demand-supports-above-consensus-guidance
[81] finance.yahoo.com, 2026-12-10: Broadcom Doubles Revenue and Expects to Do It Again. https://finance.yahoo.com/technology/ai/articles/broadcom-doubles-revenue-expects-again-112710076.html
[82] Fetch transcript summaries (AVGO). Benzinga.
[83] cnbc.com, 2026-12-10: Nvidia's late quarterly filing removes 'worst-case outcomes.' But Huang's troubles remain. https://www.cnbc.com/2026/12/10/nvidia-10-q-jensen-huang-investigations.html
[84] barrons.com, 2026-12-10: Nvidia, Broadcom, Sandisk, Adobe, and More Stocks That Explain Today’s Market. https://www.barrons.com/articles/stock-movers-61955ff2?siteid=yhoof2&yptr=yahoo
[85] finance.yahoo.com, 2026-12-10: Microsoft Shares Fall as Copilot, Azure and Microsoft 365 Concerns Mount. https://finance.yahoo.com/technology/articles/microsoft-shares-fall-copilot-azure-111840528.html
[86] Newsquantified data (MSFT): Microsoft shares are trading lower amid a broader selloff of cybersecurity software companies ahead of today’s Fed meeting. The company may be facing pressure f. Benzinga.
[87] investorshub.advfn.com, 2026-12-10: EU Court Rejects Meta’s Challenge to Information Requests in Two Antitrust Investigations. https://investorshub.advfn.com/market-news/article/41614/eu-court-rejects-metas-challenge-to-information-requests-in-two-antitrust-investigations
[88] finance.yahoo.com, 2026-12-10: Stock market today: Dow, S&P 500, Nasdaq futures slide ahead of CPI report, Jensen Huang's congressional hearing. https://finance.yahoo.com/markets/live/stock-market-today-dow-sp-500-nasdaq-futures-slide-ahead-of-cpi-report-jensen-huangs-congressional-hearing-124534215.html
[89] investing.com, 2026-12-10: Nasdaq 100 Forecast: Could CPI Ignite a Santa Claus Rally? | Investing.com. https://www.investing.com/analysis/nasdaq-100-forecast-could-cpi-ignite-a-santa-claus-rally-200693303
[90] finance.yahoo.com, 2026-12-09: Born2trade's 2027 market outlook: S&P 500, Nasdaq 100, gold and USD/JPY. https://finance.yahoo.com/markets/stocks/articles/born2trades-2027-market-outlook-p-130200069.html
[91] tradingview.com, 2026-12-10: Keybanc maintains Broadcom at Overweight, lowers price target to $490 from $575. https://www.tradingview.com/news/tradingview:c2e7c9ec58a83:0-keybanc-maintains-broadcom-at-overweight-lowers-price-target-to-490-from-575/
[92] tradingview.com, 2026-12-10: Rosenblatt maintains NVIDIA at Buy, lowers price target to $250 from $300. https://www.tradingview.com/news/tradingview:376055895bafc:0-rosenblatt-maintains-nvidia-at-buy-lowers-price-target-to-250-from-300/
[93] tradingview.com, 2026-12-10: Rosenblatt maintains Broadcom at Buy, lowers price target to $550 from $600. https://www.tradingview.com/news/tradingview:0eba4d01589a3:0-rosenblatt-maintains-broadcom-at-buy-lowers-price-target-to-550-from-600/
[94] Analyst insights (AVGO). Benzinga.
[95] Analyst insights (NVDA). Benzinga.
[96] Analyst insights (MSFT). Benzinga.
[97] Unusual options activity (MSFT): Microsoft Option Alert: Mar 19 $540 Calls Sweep (5) near the Ask: 140 vs 5743 OI; Earnings 1/27 After Close [est]. Benzinga.
[98] NVIDIA CORP, quarter to 2026-10-25. SEC EDGAR.
[99] Nasdaq-100 futures, five-minute bar closing 2026-12-09 21:45 UTC: close 27,018.25.
[100] Nasdaq-100 futures, five-minute bar closing 2026-12-10 01:05 UTC: close 26,781.
[101] Nasdaq-100 futures, hourly bar closing 2026-11-30 00:00 UTC: close 26,985.75.
[102] Nasdaq-100 futures, five-minute bar closing 2026-12-10 08:05 UTC: close 26,609.
[103] Nasdaq-100 futures, hourly bar closing 2026-12-03 18:00 UTC: close 27,720.75.
