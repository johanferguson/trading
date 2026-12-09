# Nasdaq-100 Sentiment After the Opening Range

## Scope, window and cutoffs

- **Instrument:** NAS100 / ^NDX cash index.
- **Requested U.S. cash-session date:** 2026-12-09.
- **Opening range (window):** 2026-12-09T14:30:00Z to 2026-12-09T15:00:00Z (09:30 to 10:00 New York time), 30 minutes.
- **Period the opinion covers:** from the end of the window (15:00:00Z) to the cash close at 2026-12-09T21:00:00Z.
- **Morning evidence cutoff:** 2026-12-09T02:56:26Z. News, published views and provider records end here.
- **Cutoff of the bars collected after the open:** 2026-12-09T15:00:20Z. Prices only: closed five-minute bars.
- **Analysis mode:** HISTORICAL, on frozen evidence at fixed cutoffs. The after-open collection marks the futures provider's delay as not measured at a historical cutoff.
- **Timing basis:** bar times in UTC; New York time is UTC-5; only closed bars are used. Futures are separate instruments and are never reported as cash-index prices.
- **Label:** Analysis, an opinion of this role. It is not an independently reviewed synthesis.

## Opinion

**BULLISH, with low confidence.** The evidence points to a NAS100 close at 21:00Z above the window's end at 26,842.44 ([1]), more likely than not.

The opinion is about the net move over the rest of the session. It allows for a pullback into the opening range before the Federal Reserve decision at 19:00Z ([2]).

What happened inside the window is observed evidence. The outlook is a judgement made from prices alone. The result of every release after the morning cutoff is a GAP and is neither stated nor inferred.

## Method

The method is qualitative. It asks four questions and weighs the answers without scores or thresholds.

1. **Acceptance.** Where did the window leave price against levels fixed before it? The levels are the previous cash close and high, the range's own high, low and midpoint, and the hourly and 15-minute averages calculated at the previous close.
2. **Carriers.** Which stocks carried the move? Each configured stock's move is multiplied by its published index weight and compared with the index's own move. What is left over is what the other stocks did together.
3. **Path.** Does the futures path from the morning cutoff to the open agree with the cash window? This is read through the Asian, London and New York sessions (power of three), as the owner asks, and weighed by the measured record.
4. **Unknowns.** What is scheduled inside the rest of the session that prices cannot yet show?

Disagreement between the answers is handled by lowering confidence. It is not treated as evidence of a flat market.

The table of earlier opening ranges was examined and given no weight, for the reasons stated in its section below.

## What the opening range showed (observed)

### NAS100

- **Gap:** the index opened at 26,584.76, 0.399% below the previous close of 26,691.38 ([3], [4]).
- **Low:** 26,574.00, set in the first bar and not revisited ([3]).
- **Bar closes:** 26,724.94, 26,757.28, 26,776.54, 26,802.65, 26,843.61 and 26,842.44 ([3] to [1]). Five closed higher; the last slipped 1.17 points.
- **Bar ranges:** they narrowed from 153.6 points in the first bar to 38.4 in the last.
- **Window result:** +0.969% from the open, a range of 280.00 points (1.053%), and a close at 95.9% of that range. The high of 26,854.00 came in the last bar ([1]).
- **Against prior levels:** the window's end is 151.06 points (+0.566%) above the previous close. It is also above the previous day's cash high of 26,785.72 ([4]).
- **Five-minute indicators at the window's end:**
  - RSI14 is 80.72 and the MACD histogram is +13.09 and rising.
  - +DI is 25.89 against -DI 17.61, with ADX14 at 16.38.
  - The close is above the five-minute EMA20, EMA50 and EMA200 (26,737.80, 26,681.41 and 26,756.38) ([1]).
- **Size in context:** the range equals about 39% of the daily ATR14 of 716.19 points ([4]).

### The other indices

- **US500:** gap -0.244%, window +0.590%, close at 93.6% of its range ([5], [6]). Its window close of 7,282.09 is 0.345% above the previous close of 7,257.08.
- **US30:** gap -0.206%, window +0.575%, close at 86.6% of its range ([7], [8]). Its window close of 50,925.40 is 0.368% above the previous close of 50,738.80.
- **Relative strength:** NAS100 led both in the window, as it did between the closes of 7 and 8 December ([9], [4]).

### The configured stocks

| Stock | Weight % (close of 7 Dec) | Gap % | Window % | From previous close % | Approx. share of the index move since the previous close (pp) | Window position | Bars |
|---|---:|---:|---:|---:|---:|---:|---|
| NVDA | 5.508 | +0.085 | +1.554 | +1.640 | +0.09 | 48.7 | [10], [11] |
| AAPL | 8.890 | -0.138 | -0.187 | -0.325 | -0.03 | 64.8 | [12], [13] |
| MSFT | 5.948 | -2.334 | +0.174 | -2.164 | -0.13 | 43.4 | [14], [15] |
| AMZN | 4.799 | +0.173 | -0.031 | +0.143 | +0.01 | 49.5 | [16], [17] |
| META | 3.372 | +0.201 | -0.272 | -0.071 | -0.00 | 80.3 | [18], [19] |
| AVGO | 2.573 | -0.282 | +1.502 | +1.215 | +0.03 | 68.5 | [20], [21] |
| GOOGL | 2.945 | +0.053 | -0.112 | -0.060 | -0.00 | 54.3 | [22], [23] |
| TSLA | 3.371 | -1.405 | -0.641 | -2.037 | -0.07 | 8.6 | [24], [25] |

The weights are at [26], [27], [28], [29], [30], [31], [32] and [33].

**Calculation (analysis).** Each contribution is weight % × move % / 100, in percentage points of the index.

- The weights are those published for the close of 7 December. They are not adjusted for the price moves of 8 December, which shift each weight by at most about two tenths of a point.
- The collection supplied no such split for today because the weights are not for the last close. The figures are approximate, to within a few percent of themselves.

**Results.**

- **Previous close to the window's end:** the eight stocks sum to about -0.10 percentage points, roughly -27 index points, against an index move of +0.566% (+151 points). The other stocks, about 62% of the index, therefore account for roughly +178 points, an average rise near 1.1%.
- **Inside the window alone:** the eight sum to about +0.08 of the index's +0.97 percentage points. Nearly all of that is NVDA (+0.09) and AVGO (+0.04), offset by TSLA, AAPL and META. The other stocks rose roughly 1.4% together.

**Reading.** The window's rise was broad and did not depend on the largest names.

No breadth or sector record exists in the evidence to say which stocks did it. That is a GAP, and the remainder figure is an arithmetic inference only.

**Stock detail.**

- **MSFT.** The gap was -2.334% after a +3.993% session on 8 December. The stock made its window low at 463.25 and ended at 466.56. Five-minute RSI14 is 28.83, and -DI is 39.54 against +DI 12.69 ([34], [15]).
- **MSFT cause.** Extended-hours bars at the morning cutoff already showed it 1.13% lower ([35]). The reason for the gap is a GAP.
- **NVDA.** The first bar traded 59.5 million shares. The stock reached 134.39 in the second bar and ended at 131.99, giving back more than half of the rise from its open. It stayed above its session VWAP of 131.62 ([10], [36], [11]).
- **TSLA.** It set its window low of 356.90 in the last bar and ended at 357.27, below its session VWAP of 359.39 ([25]).
- **GOOGL.** It stayed weak on trend measures, with ADX14 at 45.79 and -DI 19.08 against +DI 4.71 ([23]).
- **META.** It traded down to 650.00 in one bar and recovered to 660.15 ([37], [19]).

## The futures path and the sessions (power of three)

All figures here are NQ futures prices. They are not cash-index prices.

The future stood 24.37 points above the cash index at the previous cash close ([38]). At 15:00Z it stood about 27.6 points above the cash window close.

**Accumulation: present.**

- Asia opened at its high of 26,692.75 ([39]).
- It fell to a low of 26,385.75 at 05:20Z ([40]).
- It spent the rest of the session between roughly 26,390 and 26,530.
- The range was 307 points, or 1.15%, narrower than the 1.48% median of its twenty days before. It is a tight Asia.
- Asia also dipped 0.10% under the previous day's low of 26,411.75 and closed back above it ([41], [42]).

**Manipulation: absent as defined.**

- London traded between 26,409.25 and 26,665.25 ([43], [44]).
- That is inside Asia's range on both sides. There was no London move beyond Asia's range that came back.
- The nearest thing to a false move is the pair of marginal dips under the previous day's low, in Asia and again at London's low. Neither extended.
- Within London, the 12:35Z bar rose from 26,462.75 to a high of 26,609.75 on 3,256 contracts, several times the volume of the bars around it ([45]). No scheduled release in the evidence falls at that time, so its cause is a GAP.

**Distribution so far.**

- New York's first cash-session bar took the London high and the Asian (overnight) high ([46]).
- The second bar took the previous day's high of 26,821.5 ([47], [48]).
- The last closed bar stands at 26,870.00 after a high of 26,891.75 ([49]). That is 0.18% above the previous day's high and 1.06% above the New York open.
- The future is back above the previous week's low of 26,782.75, under which Asia had opened ([50]).

**Levels still standing.**

- Below: the Asian low, the London low and the previous day's low, about 1.7% to 1.8% under the last price.
- Above: the previous week's high of 27,792.75, 3.3% away ([51]).
- No untaken high lies near overhead. The lows are the nearer untouched levels.

**What the measured record shows.**

- For NQ's case (London inside), the supplied count on the broker's Nasdaq-100 CFD covers 127 days between 2020-11-12 and 2026-12-08. New York rose on 54.3% of them, with a range of doubt of 45.7% to 62.7%.
- On all 1,434 days New York rose on 53.6%. The inside case is indistinguishable from any day.
- The record measures the whole New York session, not the part after a strong first half hour.
- For the S&P 500 future, London swept Asia's high by 0.07% and closed back inside, with a tight Asia ([52]). On the 96 such days of the broker's S&P 500 CFD from 2020-11-12 to 2026-12-07, New York rose on 61.5% (51.5% to 70.6%). It went against the sweep on only 38.5%.
- The Dow future's inside case covers 66 days, with New York up on 56.1% (44.1% to 67.4%).

**Weight given: little.** The phases are incomplete on NQ because no London manipulation occurred. The record for the day's case shows no edge. The one case with a measurable lean, the S&P 500's, leans against the reversal idea and belongs to another index.

The reading that matters comes from the levels themselves. New York expanded upward out of a tight overnight range and has held above it. The alternative reading, that New York's own opening thrust is the false move, is carried into the contrary case and into the conditions for change.

## The morning picture against the open

**Confirmed.**

- **Lower open.** The experts recorded NQ futures 0.88% under their cash-close reference at the morning cutoff, as context against the rebound of 8 December ([53]). The cash index did open lower.
- **TSLA and GOOGL.** The stocks analysis found both weak on every timeframe. Both stayed weak ([25], [23]).
- **Higher-timeframe trend not repaired.** The window's high of 26,854.00 sits at the 15-minute EMA200 of 26,852.05 and the hourly EMA50 of 26,841.35, as those stood at the previous close ([54], [55]). The daily EMA20 of 27,161.33 is 1.2% higher ([4]). The accepted finding of a rebound inside a weakened daily and hourly structure is not yet contradicted.
- **Averages are not recalculated.** They are values at the previous close, cited as observations.

**Contradicted.**

- **Overnight weakness.** It did not carry into the session. The future recovered from 26,480.75 at the cutoff ([56]) to about 0.48% under its reference by the cash open, and the gap was erased within half an hour.
- **MSFT.** It was the strongest configured stock on 8 December and had a 15-minute recovery in the morning bundle. It is now the largest drag.
- **NVDA.** It was the weakest structure in the bundle, below every average after five straight declines ([57]). It is the largest positive contributor, though it faded from its high.
- **Narrow leadership.** On 8 December fewer than half of S&P 500 stocks were reported rising behind a technology-led gain ([58]). Today's arithmetic points the other way, to a rise carried by stocks outside the largest names. This is an untested inference without breadth data.

**Neither.** AAPL, AMZN and META were flat in the window. The positive daily structures the stocks analysis found for them were neither confirmed nor broken.

## Earlier opening ranges

The supplied table holds 21 earlier sessions. What it shows:

- **Direction match.** The window's direction matched the direction of the rest of the session in 11 and differed in 10.
- **Windows closing in the upper 15% of their range.** There were eight. Five were followed by a higher close and three by a lower one.
- **Lower open followed by a rising window.** There were six. Three ended higher and three lower.
  - 10 November fell 0.62% ([59], [60], [61]).
  - 20 November fell 4.91% ([62], [63]).
  - 24 November fell 0.65% ([64], [65]).
  - 25 November rose 2.56% ([66], [67]).
- **Today in context.** The range of 1.05% is ordinary for this collected record, whose median is 1.09%. The rise of 0.97% is the third largest.

**What the table can show.** In this period the rest of the session has usually moved materially: the median absolute move is about 0.6%. The first half hour has not reliably pointed the way.

**What it cannot show.** A tendency. Counts of 11 against 10, 5 against 3 and 3 against 3 are what chance produces, and the sample has no session with this day's event schedule marked.

It is used only to keep confidence low and to note that a flat finish has been the less common outcome.

## What is not known

- **No news after the morning cutoff.** No news, published view or provider record later than 2026-12-09T02:56:26Z is in the evidence. The causes of the 12:35Z futures impulse, the MSFT gap and the NVDA volume are GAPs.
- **Scheduled inside the remaining session, results all GAPs:**
  - Existing Home Sales at 10:00 New York time, the moment the window closed ([68]).
  - Crude Oil Inventories at 10:30 ([69]).
  - The Fed Interest Rate Decision at 14:00, which is 19:00Z. The schedule entry lists consensus 4.25 and prior 4, and the provider record was last updated before the window ([2]).
  - The projections and the policy report, also at 14:00 ([70], [71]).
  - The press conference at 14:30, which is 19:30Z ([72]).
- **Scheduled today in the morning reports, outcomes GAPs:** Nvidia's quarterly-filing deadline ([73]) and Broadcom's fiscal fourth-quarter results ([74]).
- **Other markets.** VIX, the 10-year yield, the dollar index and the semiconductor index have no bars after the morning cutoff in this collection ([75], [76]). Their state during the window is a GAP.
- **Breadth.** No constituent breadth, sector data or weights for the close of 8 December are supplied.

## Strongest contrary case

The bearish case is substantial.

- **Price is at the first trend measures.** The window stopped at the hourly and 15-minute averages that mark the first test of a still-negative higher-timeframe trend. Every accepted upstream analysis describes the move of 8 December as a rebound inside damaged structure. A second day of rebound reaching those averages is where such rebounds often end.
- **Short-term stretch.** Five-minute RSI near 81 and narrowing bars show an extended, slowing thrust.
- **The largest stocks did not participate.** The eight configured names are about 37% of the index. MSFT and TSLA are each about 2% lower from the previous close, and NVDA's early spike was sold. If the unidentified rest of the index stalls, nothing visible in the evidence replaces it.
- **Precedent.** Three earlier sessions that opened lower and rallied in the window closed lower, one of them by 4.9%.
- **The Fed.** The decision is in the last two hours, and the schedule entry's consensus is above the prior rate.
- **Power-of-three reading against.** With no London false move, New York's own opening break of the overnight and previous-day highs may be the false move.

**Why the call is still bullish.**

- **Acceptance.** The break was not rejected in the bars available. The last two bars held within 12 points of the high on cash, and the future made a new high in its final bar.
- **Breadth.** The rise is implied to come from most of the index, not a few names.
- **Agreement.** Both other indices and all three futures agree.
- **Nearest untaken levels.** They are well below, not just above.
- **No evidence about the Fed.** Its effect is treated as widening the outcomes both ways, with no lean to the downside.

A SIDEWAYS call was considered and rejected. Its positive case is a quiet wait for the Fed at a cluster of averages. But the collected record's sessions have rarely finished flat, and a scheduled decision in the last two hours argues against a small net move.

## Relationships: calculated, observed, untested

- **Calculated.** Returns, range positions and the weight-times-move contributions. The latter are approximate and use weights one session old. No correlation coefficient was calculated.
- **Observed co-movement.** NAS100, US500, US30 and the three futures rose together in the window. They share constituents and one tape, so this is a single observation of a market-wide bid.
- **Untested.**
  - That a strong first half hour tends to continue.
  - That sessions behave in a particular way before a Fed decision.
  - That today's move is a rotation from software toward semiconductors (only MSFT, NVDA and AVGO are visible).
  - That the averages named above act as resistance.
- **Causation.** None of these is claimed.

## Upstream verdicts

All four pairs are accepted as pass with limitations and are preserved as given:

- nasdaq-analysis.md revision 2
- sp500-analysis.md revision 2
- dow-analysis.md revision 1
- stocks-analysis.md revision 3

Their retained findings do not bear on this opinion:

- a malformed source URL in the S&P 500 report;
- an imprecise citation of [77] in the Dow report;
- the wording of the direct-news count in the stocks report.

No rejected claim is used.

Their limitations carry over: no breadth data, the configured stocks are not the index, published weights are one session old, and futures are separate instruments.

Everything stated about 9 December after the morning cutoff is new analysis from the opening-range bars cited here.

## Confidence basis

Confidence is low and is kept separate from the direction.

**It rests on:**

- six closed five-minute bars of the cash index;
- the agreement of the other indices and the futures, which is one observation;
- an arithmetic breadth inference from weights one session old.

**It is limited by:**

- the complete absence of news after 02:56:26Z;
- a top-importance scheduled decision inside the period;
- the weakness of the largest stocks;
- a collected record in which the first half hour has not predicted the rest;
- a session record that shows no edge for the day's case.

Stated as a judgement, not a calculation: a higher close is modestly more likely than a lower one, and a wide range of outcomes after 19:00Z is expected either way.

## Evidence that would change the opinion

These are research observations, not levels to act on.

**The opinion would weaken if:**

- NAS100's five-minute closes return below the midpoint of the opening range (26,714.00) or the previous cash close (26,691.38) before the Fed decision. The reversal of the gap would then not have been accepted ([3], [1], [4]).
- The NQ future trades back inside its overnight range, below the Asian high of 26,692.75. The power-of-three reading would then turn to a failed New York break, with the untouched overnight lows as the standing levels ([39], [40]).
- The drag from the largest stocks widens: MSFT under its window low of 463.25, TSLA under 356.90 and NVDA back under its open of 129.97 ([34], [25], [10]).
- US500 and US30 lose their own window gains while NAS100 holds. That would remove the market-wide character of the move.

**The opinion would strengthen if:**

- The index holds above the previous day's cash high (26,785.72) and the window high (26,854.00) into 19:00Z.
- The largest stocks begin to add to the move and stop subtracting from it.

**After 19:00Z** the result of the Fed decision and the press conference outweighs every observation above. That result is a GAP in this evidence. A view of the final two hours would need bars and records this report does not have.

## Sources

[1] Nasdaq-100, five-minute bar closing 2026-12-09 15:00 UTC: close 26,842.436.
[2] Fed Interest Rate Decision, 2026-12-09 (consensus 4.25, prior 4). Economic calendar, Benzinga.
[3] Nasdaq-100, five-minute bar closing 2026-12-09 14:35 UTC: close 26,724.939.
[4] Nasdaq-100, daily bar closing 2026-12-08 21:00 UTC: close 26,691.377.
[5] S&P 500, five-minute bar closing 2026-12-09 14:35 UTC: close 7,253.4.
[6] S&P 500, five-minute bar closing 2026-12-09 15:00 UTC: close 7,282.09.
[7] Dow Jones, five-minute bar closing 2026-12-09 14:35 UTC: close 50,697.82.
[8] Dow Jones, five-minute bar closing 2026-12-09 15:00 UTC: close 50,925.398.
[9] Nasdaq-100, daily bar closing 2026-12-07 21:00 UTC: close 26,454.18.
[10] NVDA, five-minute bar closing 2026-12-09 14:35 UTC: close 131.6.
[11] NVDA, five-minute bar closing 2026-12-09 15:00 UTC: close 131.99.
[12] AAPL, five-minute bar closing 2026-12-09 14:35 UTC: close 352.14.
[13] AAPL, five-minute bar closing 2026-12-09 15:00 UTC: close 352.9.
[14] MSFT, five-minute bar closing 2026-12-09 14:35 UTC: close 466.87.
[15] MSFT, five-minute bar closing 2026-12-09 15:00 UTC: close 466.56.
[16] AMZN, five-minute bar closing 2026-12-09 14:35 UTC: close 260.44.
[17] AMZN, five-minute bar closing 2026-12-09 15:00 UTC: close 259.8.
[18] META, five-minute bar closing 2026-12-09 14:35 UTC: close 659.43.
[19] META, five-minute bar closing 2026-12-09 15:00 UTC: close 660.15.
[20] AVGO, five-minute bar closing 2026-12-09 14:35 UTC: close 316.86.
[21] AVGO, five-minute bar closing 2026-12-09 15:00 UTC: close 315.835.
[22] GOOGL, five-minute bar closing 2026-12-09 14:35 UTC: close 284.725.
[23] GOOGL, five-minute bar closing 2026-12-09 15:00 UTC: close 284.381.
[24] TSLA, five-minute bar closing 2026-12-09 14:35 UTC: close 360.185.
[25] TSLA, five-minute bar closing 2026-12-09 15:00 UTC: close 357.27.
[26] Market, index weights, holdings, NVDA.
[27] Market, index weights, holdings, AAPL.
[28] Market, index weights, holdings, MSFT.
[29] Market, index weights, holdings, AMZN.
[30] Market, index weights, holdings, META.
[31] Market, index weights, holdings, AVGO.
[32] Market, index weights, holdings, GOOGL.
[33] Market, index weights, holdings, TSLA.
[34] MSFT, five-minute bar closing 2026-12-09 14:45 UTC: close 464.21.
[35] MSFT outside the cash session: last closed bar 2026-12-09 01:14 UTC, close 471.447, -1.13% since the cash close.
[36] NVDA, five-minute bar closing 2026-12-09 14:40 UTC: close 133.85.
[37] META, five-minute bar closing 2026-12-09 14:50 UTC: close 658.45.
[38] Nasdaq-100 futures, five-minute bar closing 2026-12-08 21:00 UTC: close 26,715.75.
[39] Nasdaq-100 futures, five-minute bar closing 2026-12-08 23:05 UTC: close 26,665.75.
[40] Nasdaq-100 futures, five-minute bar closing 2026-12-09 05:25 UTC: close 26,407.
[41] Nasdaq-100 futures, five-minute bar closing 2026-12-08 00:05 UTC: close 26,434.
[42] Nasdaq-100 futures, five-minute bar closing 2026-12-09 04:20 UTC: close 26,415.
[43] Nasdaq-100 futures, five-minute bar closing 2026-12-09 09:30 UTC: close 26,425.5.
[44] Nasdaq-100 futures, five-minute bar closing 2026-12-09 14:20 UTC: close 26,656.75.
[45] Nasdaq-100 futures, five-minute bar closing 2026-12-09 12:40 UTC: close 26,573.
[46] Nasdaq-100 futures, five-minute bar closing 2026-12-09 14:35 UTC: close 26,767.5.
[47] Nasdaq-100 futures, five-minute bar closing 2026-12-08 14:55 UTC: close 26,781.
[48] Nasdaq-100 futures, five-minute bar closing 2026-12-09 14:40 UTC: close 26,803.5.
[49] Nasdaq-100 futures, five-minute bar closing 2026-12-09 15:00 UTC: close 26,870.
[50] Nasdaq-100 futures, hourly bar closing 2026-11-30 00:00 UTC: close 26,985.75.
[51] Nasdaq-100 futures, 15-minute bar closing 2026-12-03 18:00 UTC: close 27,720.75.
[52] S&P 500 futures, five-minute bar closing 2026-12-09 14:15 UTC: close 7,257.
[53] Nasdaq-100 E-mini futures: last closed bar 2026-12-09 02:45 UTC, close 26,480.75, -0.88% since the cash close.
[54] Nasdaq-100, 15-minute bar closing 2026-12-08 21:00 UTC: close 26,693.754.
[55] Nasdaq-100, hourly bar closing 2026-12-08 21:00 UTC: close 26,693.754.
[56] Nasdaq-100 futures, five-minute bar closing 2026-12-09 02:45 UTC: close 26,480.75.
[57] kucoin.com, 2026-12-09: U.S. Markets Rebound on Dec 9: Microsoft Rises 4%, Cybersecurity Stocks Surge, Nvidia Falls for Fifth Consecutive Day | KuCoin. https://www.kucoin.com/news/flash/us-markets-rebound-on-dec-9-microsoft-rises-4-cybersecurity-stocks-rally-nvidia-falls-for-fifth-day
[58] barrons.com, 2026-12-08: A Tech Stock Rally Is Boosting the Market. https://www.barrons.com/livecoverage/stock-market-news-today-120826/card/a-tech-stock-rally-is-boosting-the-market-Tlz7gBrzsZOhA2mLrEaf?siteid=yhoof2&yptr=yahoo
[59] Nasdaq-100, 15-minute bar closing 2026-11-10 14:45 UTC: close 27,757.766.
[60] Nasdaq-100, 15-minute bar closing 2026-11-10 15:00 UTC: close 27,910.176.
[61] Nasdaq-100, 15-minute bar closing 2026-11-10 21:00 UTC: close 27,736.533.
[62] Nasdaq-100, 15-minute bar closing 2026-11-20 15:00 UTC: close 26,359.312.
[63] Nasdaq-100, 15-minute bar closing 2026-11-20 21:00 UTC: close 25,065.402.
[64] Nasdaq-100, 15-minute bar closing 2026-11-24 15:00 UTC: close 26,387.574.
[65] Nasdaq-100, 15-minute bar closing 2026-11-24 21:00 UTC: close 26,216.637.
[66] Nasdaq-100, 15-minute bar closing 2026-11-25 15:00 UTC: close 25,399.969.
[67] Nasdaq-100, 15-minute bar closing 2026-11-25 21:00 UTC: close 26,050.146.
[68] Existing Home Sales (MoM), 2026-12-09 (consensus n/a, prior -5.5). Economic calendar, Benzinga.
[69] Crude Oil Inventories, 2026-12-09 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[70] FOMC Economic Projections, 2026-12-09 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[71] Fed Monetary Policy Report, 2026-12-09 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[72] FOMC Press Conference, 2026-12-09 (consensus n/a, prior n/a). Economic calendar, Benzinga.
[73] finance.yahoo.com, 2026-12-08: Update: US Equity Indexes Rise as Tech Shares Jump Ahead of Nvidia's Quarterly Filing Deadline. https://finance.yahoo.com/markets/stocks/articles/us-equity-indexes-rise-tech-220543141.html
[74] finance.yahoo.com, 2026-12-08: Broadcom Stocks Fall 2.19% Two Days Before a $21.7 Billion AI Revenue Test. https://finance.yahoo.com/markets/stocks/articles/broadcom-stocks-fall-2-19-184401759.html
[75] Cboe Volatility Index: last closed bar 2026-12-08 21:30 UTC, close 21.83, +0.83% since the cash close.
[76] US 10-year Treasury yield: last closed bar 2026-12-08 20:05 UTC, close 5.004, +0.00% since the cash close.
[77] finance.yahoo.com, 2026-12-07: Premarket movers: Tesla drops; Nvidia, Anthropic slides. https://finance.yahoo.com/markets/stocks/articles/premarket-movers-tesla-drops-nvidia-130405883.html
