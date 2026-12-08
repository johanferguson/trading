# Nasdaq-100 Sentiment After the Opening Range

## 1. Scope, timing and inputs

- **Session:** New York cash session of 2026-12-08, Nasdaq-100 (NAS100 / ^NDX).
- **Window (opening range):** 2026-12-08T14:30:00Z to 2026-12-08T15:00:00Z (09:30 to 10:00 New York time), six closed five-minute bars.
- **Morning evidence cutoff:** 2026-12-08T13:30:00Z. News, published views and provider records end here.
- **After-open price cutoff:** 2026-12-08T15:00:20Z. Prices only.
- **Analysis mode:** HISTORICAL, as fixed in the frozen bundle, extended by the after-open price collection. A regenerated report does not make this evidence current.
- **Timing basis:** closed bars by their UTC close times. The opinion covers 15:00:00Z to the cash close at 21:00:00Z.
- **Label:** Analysis. It is an opinion of its own and has not been independently reviewed.
- **Upstream verdicts, preserved as given:** Nasdaq-100 pass with limitations, S&P 500 pass with limitations, Dow pass with limitations, stocks REVISE. The stocks report stays unaccepted and none of its claims is used as accepted evidence. Stock observations below are re-established from the original bars, weights and records.

## 2. Opinion

**BEARISH for the rest of the cash session, with low to moderate confidence.**

The expectation is that NAS100 trades lower from the window close of 26,609.93 into 21:00Z ([1]). The opening rally tested the declining hourly structure from below and was rejected in a single broad bar. The leadership behind the rally was narrow, and the pre-open chip recovery did not survive the first half hour.

## 3. Method

The method is qualitative with simple arithmetic. It asks five questions and sets each answer against the morning evidence.

1. **Trend context.** What did the closed D1 and H1 cash bars say before the open, and did the accepted upstream work agree?
2. **Location.** Where did the range high and the window close form relative to reference prices that existed before the open?
3. **Bar character.** How large was each five-minute bar, in which direction, and how does the last bar compare with the advance before it?
4. **Participation.** Using the published weights, which stocks carried the move, and what did the rest of the index do?
5. **Cross-instrument confirmation.** Did the S&P 500, the Dow and the eight configured stocks confirm the move, and did the open match what the morning news described?

A move beyond the range high or low is treated as information only if price is accepted there, meaning it holds for more than a bar. A brief excursion that reverses counts as a rejection.

Two calculations are used:

- **Retracement of the advance:** (close of bar 4 minus close of bar 5) divided by (close of bar 4 minus the open).
- **Index points per stock:** the parent's formula, weight / 100 x index previous close x stock price change / stock previous close, applied here to the last bar's close-to-close changes.

Shared constituents, overlapping news and indicators derived from the same prices are not counted as independent confirmation. Co-movement across the three indices in one bar is observed co-movement, not a calculated correlation. No coefficient is claimed.

## 4. What the window showed

### 4.1 NAS100 cash

| Bar (UTC) | Close | Change | Bar range | Source |
|---|---:|---:|---:|---|
| 14:30 | 26,608.92 | +154.0 from the previous close | 98.19 | [2] |
| 14:35 | 26,666.06 | +57.13 | 80.20 | [3] |
| 14:40 | 26,692.17 | +26.11 | 75.95 | [4] |
| 14:45 | 26,735.52 | +43.35 | 53.80 | [5] |
| 14:50 | 26,751.17 | +15.65 | 47.17 | [6] |
| 14:55 | 26,609.93 | -141.24 | 162.60 | [1] |

- **Gap and window.** The index opened at 26,546.51, 0.349% above the previous close of 26,454.18. It closed the window at 26,609.93, up 0.239% from the open and 0.589% from the previous close.
- **Deceleration, then expansion.** Bar ranges shrank on every bar of the advance (98, 80, 76, 54, 47 points). The one down bar was the widest of the window at 162.60 points and closed 9 points above its low of 26,600.80.
- **Retracement.** The advance from the open to the 14:55Z close was 204.66 points. The last bar returned 141.24 of them, or 69%. The window closed at 32.9% of its range, almost exactly at the close of the first bar.
- **Location of the high.** The range high of 26,785.01 formed 13.4 points under the H1 EMA20 of 26,798.43 ([7]) and under the M5 EMA200 of 26,802.83 carried on the same bar ([6]). Both averages sat above price throughout Monday's decline.
- **Monday's high.** The index traded above Monday's cash high of 26,635.73 from 14:35Z to 14:55Z and closed the window 25.80 points back below it ([8]).
- **Short-term indicators.** M5 RSI fell from 81.80 to 60.05 in the last bar, +DI from 51.2 to 40.4, and -DI rose from 7.7 to 23.9. Price stayed above the M5 EMA20 (26,535.08) and EMA50 (26,493.11). These are all derived from the same closes and are one observation, not several.

### 4.2 S&P 500 and Dow

- **US500** opened 0.177% higher, reached 7,270.10 and closed the window at 7,240.83, up 0.077% from its open, at 22.8% of its range. Its last bar fell 0.356% ([9], [10]).
- **US30** opened 0.056% higher and closed the window at 50,527.44, up 0.156%, at 39.7% of its range. Its last bar fell 0.178% ([11], [12]).
- All three indices made their highs in the 14:50Z bar and fell together in the 14:55Z bar. NAS100 gained the most on the way up and lost the most on the way down.

### 4.3 Configured stocks and the rest of the index

| Stock | Window close vs previous close | Position in range | Against session VWAP | Last bar | Source |
|---|---:|---:|---|---:|---|
| MSFT | +2.97% | 80.1 | above | -0.33% | [13] |
| META | +1.63% | 42.7 | below | -0.63% | [14] |
| AMZN | +0.98% | 35.8 | below | -0.74% | [15] |
| AAPL | +0.65% | 68.6 | above | -0.29% | [16] |
| GOOGL | -0.03% | 7.8 | below | -0.48% | [17] |
| NVDA | -0.08% | 22.3 | below | -0.80% | [18] |
| AVGO | -0.08% | 6.9 | below | -1.05% | [19] |
| TSLA | -3.13% | 44.6 | below | -1.09% | [20] |

- **Window contribution.** By the parent's arithmetic, Microsoft accounts for +34.42 of the window's +63.42 index points ([21]). The other seven configured stocks together subtract 3.44. The rest of the index adds 32.44.
- **Since the previous close.** Adding gap and window, the configured eight account for +59.38 points and the rest of the index for +96.37 of the +155.75. The rest of the index therefore rose roughly in line with the index itself. This is a weighted remainder, not a breadth count.
- **Last bar, calculated here.** Applying the same formula to the 14:55Z bar gives about -59.96 points from the configured eight (NVDA -11.75, AMZN -9.60, TSLA -9.50, AVGO -7.22, AAPL -6.95, META -5.73, MSFT -5.42, GOOGL -3.79). The index fell 141.24, so about 81.28 points came from the other stocks. The fall was spread across the index roughly in proportion to weight. Weights: [22], [23], [21], [24], [25], [26], [27], [28].
- **Semiconductors.** NVDA and AVGO closed the window near the bottom of their ranges and below Monday's closes. AVGO lost its entire opening advance in the last bar (313.25 to 309.96).

### 4.4 Futures between the morning cutoff and the open

These are futures prices, not cash-index prices.

- NQ stood at 26,650.00 at the morning cutoff ([29]). The 13:30Z bar opened at 26,634.50 and closed at 26,606.25 ([30]).
- NQ drifted to 26,567.75 at 14:00Z ([31]) and closed the last bar before the cash open at 26,573.25 ([32]). About 77 points of the overnight gain were given back before the open.
- Unit Labor Costs and Nonfarm Productivity were scheduled for 08:30 New York time ([33], [34]). Their results are a GAP. Only the price path above is known.
- The futures collection ends with the bar that closed at 14:55Z (26,803.75, [35]). The futures bar matching the cash fall of 14:55Z to 15:00Z is not in the collection and is a GAP.

## 5. Sessions through the power of three

All figures in this section are NQ futures prices unless stated.

### Accumulation: Asia

Asia built a range from 26,411.75 ([36]) to 26,724.00 ([37]). That is 312.25 points or 1.18%, narrower than its usual 1.52%, so the collection marks it tight.

It was not a balanced range. Asia opened at 26,535.75, made its low in the first hour and finished at 26,701.00 near its high. It reads more as a recovery leg than as quiet accumulation. Asia opened already below the previous week's low of 26,782.75 ([38], taken at [39]).

### Manipulation: London

London traded above Asia's high at 09:00Z ([40]) and reached 26,742.50 at 09:05Z ([41]), only 0.07% beyond it. It then came back inside and finished at 26,573.25, 0.56% below Asia's high, with its low of 26,567.75 at 14:00Z. Asia's low was not approached.

This is the clear case of trading beyond one side and returning: a sweep of the high.

### Distribution: New York so far

The textbook reading of a high-side sweep leaves New York to move lower, toward Asia's low of 26,411.75 and the previous day's low of 26,373.50 ([42]). Through the last futures bar New York did the opposite:

- The first bar dipped to 26,543.25, 0.09% under London's low, and reversed ([43]).
- Asia's high was taken at 14:40Z ([44]) and the London and overnight high at 14:45Z ([45]).
- The high so far is 26,821.50, with the last close at 26,803.75, 0.23% above the overnight high and 0.08% back above the previous week's low ([35]).

Levels still standing: the previous day's high of 27,120.00 ([46]), the previous day's low of 26,373.50, the previous week's high of 27,792.75 ([47]) and Asia's low. The previous week's low was lost in Asia and regained only marginally and briefly.

Two readings are open. In one, New York's dip under London's low was the day's low-side sweep and the run above the overnight high is distribution upward. In the other, the run above the overnight high to 26,821.50 was a second, larger sweep of highs, and distribution lower follows once price returns inside the overnight range. The cash index's 141-point fall in the 14:55Z bar favours the second reading, but the futures bar that would show whether price came back under 26,742.50 is not in the collection. The distribution phase is therefore unclear on the futures evidence alone.

### What the measured record shows

On the 108 days of the same case (London swept the high, tight Asia) on the NAS100 CFD between 2020-11-12 and 2026-12-07:

- New York rose on 49.1% of days (range 39.8% to 58.4%).
- New York went against the sweep on 50.9% (41.6% to 60.2%).
- New York reached the other end of Asia on 73.1% (64.1% to 80.6%), against 61.3% on all 1,433 days.

The directional claim of the idea, that New York goes against London's sweep, has been a coin flip. The higher reach figure is partly mechanical, since a narrower Asian range is easier to cross, and it is not conditioned on New York having already rallied 1% off its low.

For the other indices the same case shows New York rising on 61.5% of 96 days for the US500 CFD and 52.6% of 76 days for the US30 CFD, over the same dates. ES and YM traced the same shape today: Asia high swept in London ([48], [49]), then the overnight high taken in New York's first bars ([50], [51]).

**Weight given:** small. The session levels are used as a map of where the rally failed, in particular the previous week's low at 26,782.75 sitting beside the cash range high. They are not used as a forecast.

## 6. The open against the morning picture

### Where the open confirmed it

- **Order of the indices.** Pre-open futures had NQ +0.601%, ES +0.342% and YM +0.139% from the cash-close reference ([29], [52], [53]). The cash gaps kept that order at +0.349%, +0.177% and +0.056%, though each was smaller.
- **An unconfirmed recovery inside a downtrend.** The accepted Nasdaq-100 analysis (NQX-001, NQX-020) called the recovery counterevidence to, not a reversal of, the bearish D1 and H1 structure. The cash rally stopped under the H1 EMA20 and reversed, which fits that description.
- **Tesla's weakness.** Extended hours showed -1.34% ([54]). The stock gapped 2.33% lower and lost a further 0.82% in the window.
- **Microsoft's relative strength.** It was firmer than the index on Monday (+1.904% against -1.640%, [55]) and led the window by a wide margin.

### Where the open contradicted it

- **The chip recovery.** Reports before the open described chip stocks recovering and Nvidia rebounding ([56], [57], [58], [59]). NVDA was +1.383% in extended hours at 13:30Z ([60]) and AVGO +0.445% ([61]). Both ended the window below Monday's close.
- **Alphabet.** +0.959% in extended hours ([62]), then a window close below Monday's close.
- **Apple, on the upside.** -0.172% in extended hours ([63]), then a 0.335% gap up that held.
- **Meta.** +2.432% in extended hours ([64]) shrank to a 1.38% gap, and the stock closed the window below its session VWAP.

### Status of the upstream reports

The three index pairs passed with limitations, and their technical descriptions of the closed bars are used as accepted context. Their limitations carry over: no full-index breadth, one reconstructed H1 candle, no cash-index VWAP, and US10Y without a bar after the cash close.

The stocks report was returned for revision because it stated that Meta's final M15 close was above session VWAP when the row shows it slightly below. That report remains unaccepted. Nothing here depends on it.

## 7. News, published views and provider data at the morning cutoff

Nothing in this section is later than 13:30Z.

- **Reported facts.** Coverage described a two-day technology sell-off followed by a futures rebound ahead of the Federal Reserve meeting ([59], [56]). One single-source report put the index about 15.3% below its record close, in a deep correction ([65]). Tesla remained under pressure after ended merger talks ([66]).
- **Published opinions.** Views are mixed and mostly long-horizon. A bullish 2027 equity view ([67]) and a bullish long-term Nvidia valuation view ([68]) sit beside a neutral piece on Broadcom reporting into an AI chip sell-off ([69]). None addresses a single session, and none is used for direction.
- **Provider analytics.** NewsQuantified records are single-provider, article-linked reactions ([70]). The Microsoft consensus record is a trailing BUY aggregate ([71]). Neither explains Microsoft's 2.2% window gain, whose cause is a GAP.
- **Scheduled entries.** No entry of provider importance 3 or higher is scheduled between 13:30Z and the close. A 10-Year Note Auction is listed for 13:00 New York time at importance 1 ([72]); its result is a GAP. The Federal Reserve decision is scheduled for 2026-12-09 at 14:00 New York time ([73]), and Broadcom reports the same day ([74]).
- **The 14:55Z fall.** No schedule entry of importance 3 or higher coincides with it. Its cause is unknown and is not inferred.

## 8. Earlier opening ranges

The supplied table holds 20 sessions from 2026-11-09 to 2026-12-07. Checked against today's shape, it gives no usable relationship:

- The rest of the session was lower in 11 of 20 and higher in 9.
- After a positive window (11 sessions) the rest was higher in 5 and lower in 6.
- Of the four sessions with an up-gap and a positive window, three were lower afterwards: 2026-11-17, 2026-11-18 and 2026-11-19 ([75], [76], [77]). The exception was 2026-12-01 ([78]).
- Of the four up-gap sessions whose window closed in the lower half of its range, three were higher afterwards: 2026-11-11, 2026-11-27 and 2026-11-30 ([79], [80], [81]). The exception, 2026-11-19, fell 3.9%.

Two reasonable cuts of four sessions each point in opposite directions. A handful of sessions from one volatile month cannot settle direction, and the table is not used for it.

It is used for scale. The median absolute move over the rest of the session was about 0.63%, and only 6 of 20 sessions finished within 0.25% of the window close. In this regime the rest of the session has usually moved.

## 9. Why not sideways, and the strongest contrary case

### Sideways

A case exists. The decision the market is waiting for is a day away, the window closed near the middle of the day's range, and the M5 averages are rising beneath price.

The evidence leans against it. M5 ATR rose from 46.85 to 55.12 on the last bar, D1 ATR stands at 2.82% of price ([8]), and a flat remainder occurred in fewer than a third of the last 20 sessions. A market that has just swung 261 points in thirty minutes and ended with its widest bar is not showing balance.

### Bullish, the strongest alternative

- The index is still above its open and 0.589% above Monday's close.
- Microsoft and Apple, 14.8% of the index between them, held most of their gains ([23], [21]).
- The rest of the index rose about as much as the index since the previous close, so the day's gain is not confined to one stock.
- VIX was 4.7% lower before the open ([82]).
- In the futures, New York took the overnight high rather than selling off after London's sweep.
- The bearish read leans heavily on one five-minute bar. If that bar was a brief liquidation with no news behind it, the M5 uptrend from the open is intact.

This case is real, and it is why confidence is not higher. It does not prevail because the rally failed exactly where the declining hourly structure said it might, because the stocks that were supposed to lead a recovery gave up their gains first, and because the retreat was general while the advance leaned on one name.

## 10. Confidence

**Low to moderate.** The opinion and the confidence are separate.

Confidence rests on three things that agree: an accepted bearish higher-timeframe structure, a rejection at a reference that existed before the open, and participation data showing a narrow advance and a broad decline.

It is limited by:

- the weight carried by a single bar whose cause is unknown;
- the absence of any news after 13:30Z;
- the missing futures bar for 14:55Z to 15:00Z;
- no breadth data beyond the weighted remainder;
- an earlier-sessions sample that does not favour either direction;
- a power-of-three record that is a coin flip.

## 11. What would change the opinion

These are observations for reassessment, not levels to act on.

- **Toward abandoning it:** the cash index trading back above Monday's high of 26,635.73 and holding, then acceptance above the range high of 26,785.01 and the H1 EMA20 near 26,798. That would mean the rejection was absorbed.
- **Leadership repair:** Nvidia and Broadcom regaining their previous closes and session VWAPs, or gains spreading beyond Microsoft.
- **Toward sideways:** price holding above the open of 26,546.51 and the range low of 26,523.99 through the middle of the session without new lows.
- **Supporting it:** trade below the range low, which would put the previous close of 26,454.18 and Monday's low of 26,342.65 in view as the next reference prices.
- **Information not held:** any news or release result after 13:30Z, including whatever lay behind Microsoft's rise and the 14:55Z fall.

## 12. Gaps and limitations

- News, published views and provider records after 2026-12-08T13:30:00Z: GAP.
- Results of the 13:30Z releases and of the 10-year auction: GAP.
- Cause of Microsoft's window gain and of the 14:55Z fall: GAP.
- Futures bar for 14:55Z to 15:00Z: GAP.
- Full-index breadth and sector data: not supplied. The rest-of-index figure is a weighted remainder.
- Cash-index VWAP: not applicable. Stock VWAPs are used only for the stocks.
- Weights are those of the 2026-12-07 close, not live, so point figures are accurate to within a few percent.
- The stocks analysis remains REVISE and unaccepted.
- No trade, setup, entry, stop or target is given or implied. Every price above is an observation.

## Sources

[1] Nasdaq-100, five-minute bar closing 2026-12-08 15:00 UTC: close 26,609.93.
[2] Nasdaq-100, five-minute bar closing 2026-12-08 14:35 UTC: close 26,608.924.
[3] Nasdaq-100, five-minute bar closing 2026-12-08 14:40 UTC: close 26,666.057.
[4] Nasdaq-100, five-minute bar closing 2026-12-08 14:45 UTC: close 26,692.17.
[5] Nasdaq-100, five-minute bar closing 2026-12-08 14:50 UTC: close 26,735.521.
[6] Nasdaq-100, five-minute bar closing 2026-12-08 14:55 UTC: close 26,751.168.
[7] Nasdaq-100, hourly bar closing 2026-12-07 21:00 UTC: close 26,454.947.
[8] Nasdaq-100, daily bar closing 2026-12-07 21:00 UTC: close 26,454.18.
[9] S&P 500, five-minute bar closing 2026-12-08 14:35 UTC: close 7,246.41.
[10] S&P 500, five-minute bar closing 2026-12-08 15:00 UTC: close 7,240.83.
[11] Dow Jones, five-minute bar closing 2026-12-08 14:35 UTC: close 50,561.73.
[12] Dow Jones, five-minute bar closing 2026-12-08 15:00 UTC: close 50,527.441.
[13] MSFT, five-minute bar closing 2026-12-08 15:00 UTC: close 472.21.
[14] META, five-minute bar closing 2026-12-08 15:00 UTC: close 661.22.
[15] AMZN, five-minute bar closing 2026-12-08 15:00 UTC: close 257.77.
[16] AAPL, five-minute bar closing 2026-12-08 15:00 UTC: close 351.737.
[17] GOOGL, five-minute bar closing 2026-12-08 15:00 UTC: close 287.67.
[18] NVDA, five-minute bar closing 2026-12-08 15:00 UTC: close 130.77.
[19] AVGO, five-minute bar closing 2026-12-08 15:00 UTC: close 309.96.
[20] TSLA, five-minute bar closing 2026-12-08 15:00 UTC: close 356.6.
[21] Market, index weights, holdings, MSFT.
[22] Market, index weights, holdings, NVDA.
[23] Market, index weights, holdings, AAPL.
[24] Market, index weights, holdings, AMZN.
[25] Market, index weights, holdings, META.
[26] Market, index weights, holdings, AVGO.
[27] Market, index weights, holdings, GOOGL.
[28] Market, index weights, holdings, TSLA.
[29] Nasdaq-100 E-mini futures: last closed bar 2026-12-08 13:30 UTC, close 26,650, +0.60% since the cash close.
[30] Nasdaq-100 futures, five-minute bar closing 2026-12-08 13:35 UTC: close 26,606.25.
[31] Nasdaq-100 futures, five-minute bar closing 2026-12-08 14:05 UTC: close 26,594.
[32] Nasdaq-100 futures, five-minute bar closing 2026-12-08 14:30 UTC: close 26,573.25.
[33] Unit Labor Costs (QoQ), 2026-12-08 (consensus -1.6, prior -0.7). Economic calendar, Benzinga.
[34] Nonfarm Productivity (QoQ), 2026-12-08 (consensus 4.5, prior 3.6). Economic calendar, Benzinga.
[35] Nasdaq-100 futures, five-minute bar closing 2026-12-08 14:55 UTC: close 26,803.75.
[36] Nasdaq-100 futures, five-minute bar closing 2026-12-08 00:05 UTC: close 26,434.
[37] Nasdaq-100 futures, five-minute bar closing 2026-12-08 06:20 UTC: close 26,722.25.
[38] Nasdaq-100 futures, hourly bar closing 2026-11-30 00:00 UTC: close 26,985.75.
[39] Nasdaq-100 futures, five-minute bar closing 2026-12-07 23:05 UTC: close 26,539.25.
[40] Nasdaq-100 futures, five-minute bar closing 2026-12-08 09:05 UTC: close 26,730.
[41] Nasdaq-100 futures, five-minute bar closing 2026-12-08 09:10 UTC: close 26,732.25.
[42] Nasdaq-100 futures, five-minute bar closing 2026-12-07 18:05 UTC: close 26,409.25.
[43] Nasdaq-100 futures, five-minute bar closing 2026-12-08 14:35 UTC: close 26,622.5.
[44] Nasdaq-100 futures, five-minute bar closing 2026-12-08 14:45 UTC: close 26,720.5.
[45] Nasdaq-100 futures, five-minute bar closing 2026-12-08 14:50 UTC: close 26,770.75.
[46] Nasdaq-100 futures, five-minute bar closing 2026-12-06 23:55 UTC: close 27,101.25.
[47] Nasdaq-100 futures, 15-minute bar closing 2026-12-03 18:00 UTC: close 27,720.75.
[48] S&P 500 futures, five-minute bar closing 2026-12-08 09:10 UTC: close 7,272.25.
[49] Dow Jones futures, five-minute bar closing 2026-12-08 14:30 UTC: close 50,586.
[50] S&P 500 futures, five-minute bar closing 2026-12-08 14:55 UTC: close 7,275.
[51] Dow Jones futures, five-minute bar closing 2026-12-08 14:35 UTC: close 50,593.
[52] S&P 500 E-mini futures: last closed bar 2026-12-08 13:30 UTC, close 7,256.25, +0.34% since the cash close.
[53] Dow Jones E-mini futures: last closed bar 2026-12-08 13:30 UTC, close 50,545, +0.14% since the cash close.
[54] TSLA outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 363.159, -1.34% since the cash close.
[55] MSFT, daily bar closing 2026-12-07 21:00 UTC: close 458.57.
[56] finance.yahoo.com, 2026-12-08: Stock market today: Dow, S&P 500, Nasdaq futures creep higher as chip stocks recover, Fed meeting looms. https://finance.yahoo.com/markets/live/stock-market-today-tuesday-dec-8-dow-sp-500-nasdaq-091431911.html
[57] finance.yahoo.com, 2026-12-08: Premarket movers: Nvidia rebounds, Cogent plunges on FDA safety requirements. https://finance.yahoo.com/markets/stocks/articles/premarket-movers-nvidia-rebounds-cogent-124404439.html
[58] barrons.com, 2026-12-08: Nvidia, AMD, Bloom, SpaceX, GameStop, and More Stocks That Explain Today’s Market. https://www.barrons.com/articles/nvidia-amd-bloom-spacex-gamestop-and-more-stocks-that-explain-todays-market-d7807206?siteid=yhoof2&yptr=yahoo
[59] stocktwits.com, 2026-12-08: Stock Futures Rebound As Investors Eye Fed Meeting — NVDA, AVGO, MU, TSLA In Focus. https://stocktwits.com/news-articles/markets/equity/stock-futures-rebound-as-investors-eye-fed-meeting-nvda-avgo-mu-tsla-in-focus/cN50VvZR9H4
[60] NVDA outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 132.64, +1.38% since the cash close.
[61] AVGO outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 311.7, +0.44% since the cash close.
[62] GOOGL outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 290.52, +0.96% since the cash close.
[63] AAPL outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 348.858, -0.17% since the cash close.
[64] META outside the cash session: last closed bar 2026-12-08 13:30 UTC, close 666.62, +2.43% since the cash close.
[65] finance.yahoo.com, 2026-12-07: Nasdaq 100 bear market status: deep correction, not yet confirmed. https://finance.yahoo.com/markets/stocks/articles/nasdaq-100-bear-market-status-173903686.html
[66] finance.yahoo.com, 2026-12-08: Tesla stock slides again as Elon Musk's SpaceX merger dream falls apart. https://finance.yahoo.com/markets/stocks/article/tesla-stock-slides-again-as-elon-musks-spacex-merger-dream-falls-apart-100741499.html
[67] Morgan Stanley, 2026-12-06: Top Morgan Stanley Strategist Says: Buy U.S. Stocks Now. Should You Be Bullish? | The Motley Fool. https://www.fool.com/investing/2026/12/06/top-morgan-stanley-strategist-says-buy-u-s-stocks-now-should-you-be-bullish/
[68] investing.com, 2026-12-08: Nvidia: Despite New Risks to Its Growth Story, Its Valuation Is Hard to Ignore | Investing.com. https://www.investing.com/analysis/nvidia-despite-new-risks-to-its-growth-story-its-valuation-is-hard-to-ignore-200693091
[69] 247wallst.com, 2026-12-07: Broadcom Reports Into an AI Chip Selloff. What Investors Should Watch. https://247wallst.com/investing/2026/12/07/broadcom-reports-into-an-ai-chip-selloff-what-investors-should-watch/
[70] Newsquantified data (TSLA): S&P 500 Ends Lower as Tesla, Nvidia Shares Plunge; Investor Sentiment Weakens Further, Fear & Greed Index in ‘Fear’ Zone. Benzinga.
[71] Consensus ratings (MSFT). Benzinga.
[72] 10-Year Note Auction, 2026-12-08 (consensus n/a, prior 5.02). Economic calendar, Benzinga.
[73] Fed Interest Rate Decision, 2026-12-09 (consensus 4.25, prior 4). Economic calendar, Benzinga.
[74] admiralmarkets.com, 2026-12-08: Broadcom and Adobe Earnings 9 December 2026: AI Test. https://admiralmarkets.com/analytics/traders-blog/broadcom-adobe-earnings-9-december-2026-ai-test
[75] Nasdaq-100, 15-minute bar closing 2026-11-17 15:00 UTC: close 27,224.318.
[76] Nasdaq-100, 15-minute bar closing 2026-11-18 15:00 UTC: close 27,154.729.
[77] Nasdaq-100, 15-minute bar closing 2026-11-19 15:00 UTC: close 27,601.516.
[78] Nasdaq-100, 15-minute bar closing 2026-12-01 15:00 UTC: close 27,375.123.
[79] Nasdaq-100, 15-minute bar closing 2026-11-11 15:00 UTC: close 28,190.305.
[80] Nasdaq-100, 15-minute bar closing 2026-11-27 15:00 UTC: close 26,203.279.
[81] Nasdaq-100, 15-minute bar closing 2026-11-30 15:00 UTC: close 26,913.428.
[82] Cboe Volatility Index: last closed bar 2026-12-08 13:15 UTC, close 22.21, -4.72% since the cash close.
