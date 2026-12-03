# Structured online market snapshot

Methodology: Indicators are calculated deterministically from provider OHLC; values are not copied from technical-summary pages and are not sourced from MT5.

## Indicator matrix

Symbol | TF | Latest closed bar timestamp UTC | Close | Change | Change % | EMA20 | EMA50 | EMA200 | RSI14 | MACD line | MACD signal | MACD hist | ATR14 | Bar high | Bar low | Bar range | 20-bar high | 20-bar low | Direct source URL
--- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---
NAS100 | D1 | 2026-12-02T14:30:00Z | 27367.55 | -156.2148 | -0.567563 | 27302.66 | 28200.65 | 27955.48 | 48.431922 | -517.9756 | -665.419 | 147.4434 | 776.8267 | 27511.23 | 27202.12 | 309.1133 | 28829.66 | 24910.48 | https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
NAS100 | H1 | 2026-12-02T20:30:00Z | 27367.31 | -107.5957 | -0.391614 | 27218.94 | 26948.35 | 27658.09 | 59.617381 | 229.5201 | 256.049 | -26.528903 | 175.5701 | 27484.01 | 27366.76 | 117.2422 | 27570.37 | 26855.48 | https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
NAS100 | M15 | 2026-12-02T20:45:00Z | 27367.31 | -84.1875 | -0.306677 | 27427.73 | 27334.05 | 26928.18 | 44.518759 | 17.661724 | 23.321606 | -5.659882 | 58.688963 | 27462.9 | 27366.76 | 96.138672 | 27494.95 | 27274.34 | https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
NAS100 | M5 | 2026-12-02T20:55:00Z | 27367.31 | -57.392578 | -0.209273 | 27446.68 | 27436.37 | 27190.27 | 28.900725 | -3.975316 | 6.534511 | -10.509827 | 24.746612 | 27409.27 | 27366.76 | 42.501953 | 27494.95 | 27366.76 | https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=5m&range=5d&includePrePost=false&events=div%2Csplits
US500 | D1 | 2026-12-02T14:30:00Z | 7401.2598 | -2.94043 | -0.039713 | 7378.2442 | 7497.4572 | 7353.9771 | 49.241677 | -80.103924 | -99.504342 | 19.400417 | 134.2783 | 7427.3599 | 7381.75 | 45.609863 | 7715.5698 | 6882.6602 | https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
US500 | H1 | 2026-12-02T20:30:00Z | 7402.5098 | -15.410156 | -0.207742 | 7372.5458 | 7322.9955 | 7434.0362 | 62.387611 | 41.753197 | 45.842861 | -4.089664 | 31.627675 | 7419.3301 | 7400.7998 | 18.530273 | 7427.3599 | 7304.9399 | https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
US500 | M15 | 2026-12-02T20:45:00Z | 7402.5098 | -13.050293 | -0.175985 | 7411.8341 | 7393.9086 | 7320.7122 | 45.374108 | 3.765715 | 5.39311 | -1.627395 | 9.914033 | 7417.3398 | 7400.7998 | 16.540039 | 7425.8501 | 7393.1602 | https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
US500 | M5 | 2026-12-02T20:55:00Z | 7402.5098 | -6.120117 | -0.082608 | 7414.6018 | 7413.2687 | 7369.9525 | 30.049052 | -1.137859 | 0.529456 | -1.667315 | 4.398975 | 7408.4902 | 7400.7998 | 7.69043 | 7423.1201 | 7400.7998 | https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?interval=5m&range=5d&includePrePost=false&events=div%2Csplits
US30 | D1 | 2026-12-02T14:30:00Z | 51257.32 | 321.9922 | 0.632159 | 50922.18 | 51447.75 | 50739 | 51.320762 | -356.2158 | -443.3308 | 87.115046 | 797.7166 | 51429.33 | 50952.09 | 477.2383 | 53710.61 | 47998.86 | https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
US30 | H1 | 2026-12-02T20:30:00Z | 51266.32 | -89.269531 | -0.173826 | 51023.25 | 50695.62 | 51180.47 | 65.717239 | 260.8087 | 267.8722 | -7.063546 | 189.1823 | 51363.2 | 51256.81 | 106.3906 | 51429.33 | 50703.33 | https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
US30 | M15 | 2026-12-02T20:45:00Z | 51266.32 | -74.488281 | -0.145086 | 51297.64 | 51155.07 | 50682.38 | 49.790765 | 48.621049 | 64.765408 | -16.14436 | 60.791256 | 51345.44 | 51256.81 | 88.632812 | 51399.38 | 51252.86 | https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
US30 | M5 | 2026-12-02T20:55:00Z | 51266.32 | -29.398438 | -0.057312 | 51331.79 | 51312.48 | 51039.65 | 33.497412 | -3.680705 | 5.989722 | -9.670427 | 28.337285 | 51317.91 | 51256.81 | 61.101562 | 51399.38 | 51256.81 | https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=5m&range=5d&includePrePost=false&events=div%2Csplits
NVDA | D1 | 2026-12-02T14:30:00Z | 151.72 | -4.949997 | -3.159505 | 164.1368 | 185.7088 | 197.239 | 39.69638 | -13.795306 | -15.392476 | 1.59717 | 11.757534 | 153.43 | 149.22 | 4.209991 | 206.79 | 124.5 | https://query1.finance.yahoo.com/v8/finance/chart/NVDA?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
NVDA | H1 | 2026-12-02T20:30:00Z | 151.83 | -0.615005 | -0.403428 | 152.8133 | 153.0244 | 173.1939 | 48.005619 | 0.281586 | 0.654753 | -0.373167 | 2.551356 | 153 | 151.35 | 1.649994 | 159.98 | 147.74 | https://query1.finance.yahoo.com/v8/finance/chart/NVDA?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
NVDA | M15 | 2026-12-02T20:45:00Z | 151.83 | -0.839996 | -0.550204 | 152.6483 | 153.0047 | 153.3501 | 41.32845 | -0.293678 | -0.379723 | 0.086045 | 0.94078 | 153 | 151.35 | 1.649994 | 153.43 | 150.8702 | https://query1.finance.yahoo.com/v8/finance/chart/NVDA?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
AAPL | D1 | 2026-12-02T14:30:00Z | 350.95 | -0.23999 | -0.068336 | 350.4766 | 343.7934 | 312.5771 | 52.065502 | 2.649158 | 3.036508 | -0.38735 | 7.614069 | 352.31 | 349.46 | 2.850006 | 360.83 | 338.3 | https://query1.finance.yahoo.com/v8/finance/chart/AAPL?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
AAPL | H1 | 2026-12-02T20:30:00Z | 351.04 | -0.639984 | -0.181979 | 351.9709 | 352.0371 | 348.5915 | 45.610593 | -0.444314 | -0.34713 | -0.097184 | 2.037438 | 352.29 | 350.48 | 1.809998 | 356.52 | 348.45 | https://query1.finance.yahoo.com/v8/finance/chart/AAPL?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
AAPL | M15 | 2026-12-02T20:45:00Z | 351.04 | -0.869995 | -0.247221 | 351.534 | 351.7274 | 351.8802 | 44.279352 | 0.080064 | 0.087627 | -0.007563 | 0.818246 | 351.98 | 350.48 | 1.5 | 352.29 | 350.31 | https://query1.finance.yahoo.com/v8/finance/chart/AAPL?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
MSFT | D1 | 2026-12-02T14:30:00Z | 476.54 | 1.080017 | 0.227152 | 501.7082 | 507.0314 | 472.4135 | 34.875412 | -11.635025 | -7.946796 | -3.688229 | 15.573897 | 478.22 | 468.07 | 10.149994 | 559.15 | 468.07 | https://query1.finance.yahoo.com/v8/finance/chart/MSFT?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
MSFT | H1 | 2026-12-02T20:30:00Z | 476.73 | -1.199982 | -0.251079 | 479.0715 | 487.2219 | 507.3767 | 42.288434 | -4.079963 | -4.525321 | 0.445358 | 4.025215 | 478.02 | 475.4922 | 2.527802 | 495.87 | 468.065 | https://query1.finance.yahoo.com/v8/finance/chart/MSFT?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
MSFT | M15 | 2026-12-02T20:45:00Z | 476.73 | -0.349976 | -0.073358 | 475.4002 | 476.8882 | 488.3724 | 55.887163 | 0.452057 | -0.065733 | 0.51779 | 1.562174 | 477.26 | 475.4922 | 1.767822 | 478.22 | 470.3 | https://query1.finance.yahoo.com/v8/finance/chart/MSFT?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
AMZN | D1 | 2026-12-02T14:30:00Z | 262.47 | -0.01001 | -0.003814 | 257.4902 | 256.5126 | 248.3941 | 53.747538 | 0.382777 | 0.247833 | 0.134943 | 10.04477 | 267 | 260.89 | 6.109985 | 275.34 | 235.96 | https://query1.finance.yahoo.com/v8/finance/chart/AMZN?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
AMZN | H1 | 2026-12-02T20:30:00Z | 262.56 | 0.75 | 0.286467 | 259.231 | 257.2158 | 257.2254 | 64.546647 | 2.311075 | 2.160623 | 0.150452 | 2.65049 | 262.78 | 261.25 | 1.529999 | 267 | 251.15 | https://query1.finance.yahoo.com/v8/finance/chart/AMZN?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
AMZN | M15 | 2026-12-02T20:45:00Z | 262.56 | 1.139984 | 0.436074 | 261.7318 | 260.4219 | 257.1981 | 56.888436 | 0.260204 | 0.35877 | -0.098566 | 1.048427 | 262.78 | 261.35 | 1.429993 | 263.4599 | 260.8907 | https://query1.finance.yahoo.com/v8/finance/chart/AMZN?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
META | D1 | 2026-12-02T14:30:00Z | 646.3 | -1.669983 | -0.257725 | 626.1099 | 639.5995 | 637.9953 | 54.272758 | -6.043715 | -13.14314 | 7.099425 | 24.279585 | 655.75 | 637.71 | 18.039978 | 655.75 | 558.68 | https://query1.finance.yahoo.com/v8/finance/chart/META?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
META | H1 | 2026-12-02T20:30:00Z | 646.52 | 0.619995 | 0.095989 | 639.1509 | 626.2127 | 632.1831 | 62.383642 | 7.836656 | 9.398086 | -1.561431 | 6.838832 | 647.32 | 643.45 | 3.869995 | 655.75 | 625.12 | https://query1.finance.yahoo.com/v8/finance/chart/META?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
META | M15 | 2026-12-02T20:45:00Z | 646.52 | 0.110046 | 0.017024 | 644.4213 | 642.5522 | 624.9781 | 57.428896 | 0.128435 | -0.260787 | 0.389222 | 2.675081 | 646.8 | 643.45 | 3.349976 | 647.5 | 637.905 | https://query1.finance.yahoo.com/v8/finance/chart/META?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
AVGO | D1 | 2026-12-02T14:30:00Z | 340.36 | -1.5 | -0.438776 | 328.4423 | 338.0527 | 353.2044 | 53.25558 | -3.057432 | -4.75119 | 1.693758 | 18.707578 | 343.88 | 334.93 | 8.950012 | 369.82 | 278 | https://query1.finance.yahoo.com/v8/finance/chart/AVGO?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
AVGO | H1 | 2026-12-02T20:30:00Z | 339.97 | -2.959991 | -0.863147 | 335.0863 | 327.7971 | 331.1372 | 61.10735 | 6.867886 | 7.361836 | -0.49395 | 4.647337 | 343.32 | 339.97 | 3.350006 | 346.06 | 321.98 | https://query1.finance.yahoo.com/v8/finance/chart/AVGO?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
AVGO | M15 | 2026-12-02T20:45:00Z | 339.97 | -2.450012 | -0.715499 | 341.6807 | 338.6362 | 327.2167 | 44.704756 | 0.618259 | 0.792472 | -0.174213 | 1.724485 | 342.9099 | 339.97 | 2.939911 | 343.8799 | 336.58 | https://query1.finance.yahoo.com/v8/finance/chart/AVGO?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
GOOGL | D1 | 2026-12-02T14:30:00Z | 291.63 | -8.350006 | -2.783521 | 289.3479 | 306.1577 | 320.6738 | 48.956898 | -6.51965 | -10.145357 | 3.625707 | 11.780811 | 299.94 | 290.8 | 9.140015 | 304.97 | 262.73 | https://query1.finance.yahoo.com/v8/finance/chart/GOOGL?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
GOOGL | H1 | 2026-12-02T20:30:00Z | 291.76 | -0.149994 | -0.051384 | 291.7184 | 287.232 | 295.3872 | 53.532965 | 2.732624 | 3.89602 | -1.163396 | 2.92852 | 292.11 | 291.1 | 1.009979 | 301.68 | 285.23 | https://query1.finance.yahoo.com/v8/finance/chart/GOOGL?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
GOOGL | M15 | 2026-12-02T20:45:00Z | 291.76 | 0.140015 | 0.048013 | 292.9658 | 293.1879 | 286.891 | 37.725557 | -0.884404 | -0.8918 | 0.007396 | 0.98829 | 292.11 | 291.1 | 1.009979 | 294.13 | 291.1 | https://query1.finance.yahoo.com/v8/finance/chart/GOOGL?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
TSLA | D1 | 2026-12-02T14:30:00Z | 424.59 | 0.130005 | 0.030628 | 391.8878 | 382.3749 | 380.7879 | 62.656973 | 8.58182 | 3.660908 | 4.920912 | 18.525986 | 427.86 | 415.43 | 12.429993 | 427.86 | 338.15 | https://query1.finance.yahoo.com/v8/finance/chart/TSLA?interval=1d&range=2y&includePrePost=false&events=div%2Csplits
TSLA | H1 | 2026-12-02T20:30:00Z | 424.49 | -2.660004 | -0.622733 | 417.6208 | 403.4761 | 387.6001 | 67.800077 | 8.408879 | 9.315456 | -0.906577 | 4.712718 | 427.41 | 424.35 | 3.059998 | 427.86 | 405.52 | https://query1.finance.yahoo.com/v8/finance/chart/TSLA?interval=60m&range=3mo&includePrePost=false&events=div%2Csplits
TSLA | M15 | 2026-12-02T20:45:00Z | 424.49 | -2.240021 | -0.524927 | 424.9276 | 421.1869 | 401.6645 | 51.077912 | 1.26348 | 1.326875 | -0.063395 | 1.610077 | 427.27 | 424.35 | 2.919983 | 427.86 | 421.391 | https://query1.finance.yahoo.com/v8/finance/chart/TSLA?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits

## Independent index and stock daily-close cross-checks

Symbol | Status | Session | Primary close | Cross-check close | Difference % | Provider | Provider symbol | Direct source URL
--- | --- | --- | ---: | ---: | ---: | --- | --- | ---
NAS100 | VERIFIED | 2026-12-02 | 27367.55 | 27367.56 | 0.000005 | CNBC Quote Cache | .NDX | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=.NDX&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
US500 | VERIFIED | 2026-12-02 | 7401.2598 | 7401.26 | 0.000003 | CNBC Quote Cache | .SPX | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=.SPX&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
US30 | VERIFIED | 2026-12-02 | 51257.32 | 51257.32 | 0.000001 | CNBC Quote Cache | .DJI | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=.DJI&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
NVDA | VERIFIED | 2026-12-02 | 151.72 | 151.72 | 0.000001 | CNBC QUOTE CACHE | NVDA | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=NVDA&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
AAPL | VERIFIED | 2026-12-02 | 350.95 | 350.95 | 0.000003 | CNBC QUOTE CACHE | AAPL | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=AAPL&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
MSFT | VERIFIED | 2026-12-02 | 476.54 | 476.54 | 0.000002 | CNBC QUOTE CACHE | MSFT | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=MSFT&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
AMZN | VERIFIED | 2026-12-02 | 262.47 | 262.47 | 0 | CNBC QUOTE CACHE | AMZN | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=AMZN&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
META | VERIFIED | 2026-12-02 | 646.3 | 646.3 | 0.000002 | CNBC QUOTE CACHE | META | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=META&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
AVGO | VERIFIED | 2026-12-02 | 340.36 | 340.36 | 0.000004 | CNBC QUOTE CACHE | AVGO | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=AVGO&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
GOOGL | VERIFIED | 2026-12-02 | 291.63 | 291.63 | 0.000002 | CNBC QUOTE CACHE | GOOGL | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=GOOGL&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json
TSLA | VERIFIED | 2026-12-02 | 424.59 | 424.59 | 0.000001 | CNBC QUOTE CACHE | TSLA | https://quote.cnbc.com/quote-html-webservice/restQuote/symbolType/symbol?symbols=TSLA&requestMethod=quick&noform=1&partnerId=2&fund=1&exthrs=0&output=json

## NAS100 recent closed bars

TF | Bar timestamp UTC | Open | High | Low | Close | Volume
--- | --- | ---: | ---: | ---: | ---: | ---:
D1 | 2026-11-20T14:30:00Z | 26184.76 | 26429.09 | 24910.48 | 25028.98 | 12469600000
D1 | 2026-11-23T14:30:00Z | 26889.29 | 27018.88 | 26386.42 | 26746.1 | 11346040000
D1 | 2026-11-24T14:30:00Z | 26298.14 | 26433.6 | 25935.47 | 26214.17 | 9222160000
D1 | 2026-11-25T14:30:00Z | 25309.61 | 26081.65 | 24970.66 | 26046.9 | 11362660000
D1 | 2026-11-27T14:30:00Z | 26479.97 | 26757.2 | 26166.87 | 26726.39 | 5545100000
D1 | 2026-11-30T14:30:00Z | 26890.69 | 27191.74 | 26853.86 | 27065.43 | 11946120000
D1 | 2026-12-01T14:30:00Z | 27203.94 | 27570.93 | 27103.38 | 27523.77 | 9503560000
D1 | 2026-12-02T14:30:00Z | 27374.31 | 27511.23 | 27202.12 | 27367.55 | 1381623000
H1 | 2026-12-01T16:30:00Z | 27423.63 | 27465.12 | 27347.75 | 27417.67 | 141091307
H1 | 2026-12-01T17:30:00Z | 27424.07 | 27472.42 | 27392.98 | 27429.48 | 129870811
H1 | 2026-12-01T18:30:00Z | 27430.13 | 27520.02 | 27403.89 | 27492.63 | 125751206
H1 | 2026-12-01T19:30:00Z | 27495.18 | 27548.74 | 27490.54 | 27530.11 | 132492627
H1 | 2026-12-01T20:30:00Z | 27533.01 | 27570.37 | 27494.85 | 27520.47 | 139527000
H1 | 2026-12-02T14:30:00Z | 27403.86 | 27507.38 | 27204.47 | 27228.9 | 0
H1 | 2026-12-02T15:30:00Z | 27237.14 | 27404.43 | 27232.8 | 27312.2 | 157458384
H1 | 2026-12-02T16:30:00Z | 27307.51 | 27414.77 | 27295.2 | 27409.63 | 107435559
H1 | 2026-12-02T17:30:00Z | 27409.13 | 27493.9 | 27403.83 | 27438.18 | 110216737
H1 | 2026-12-02T18:30:00Z | 27437.88 | 27477.36 | 27400.62 | 27454.52 | 113930679
H1 | 2026-12-02T19:30:00Z | 27449.16 | 27494.95 | 27433.43 | 27474.91 | 117142355
H1 | 2026-12-02T20:30:00Z | 27480.7 | 27484.01 | 27366.76 | 27367.31 | 127413277
M15 | 2026-12-02T17:00:00Z | 27371.27 | 27382.12 | 27324.31 | 27355.05 | 26156620
M15 | 2026-12-02T17:15:00Z | 27354.36 | 27414.77 | 27354.36 | 27409.63 | 26100615
M15 | 2026-12-02T17:30:00Z | 27409.13 | 27470.87 | 27403.83 | 27470.87 | 27166819
M15 | 2026-12-02T17:45:00Z | 27471.88 | 27493.9 | 27443.43 | 27471.68 | 30406818
M15 | 2026-12-02T18:00:00Z | 27466.81 | 27466.81 | 27432.87 | 27440.28 | 28412147
M15 | 2026-12-02T18:15:00Z | 27442.72 | 27483.56 | 27434.26 | 27438.18 | 24230953
M15 | 2026-12-02T18:30:00Z | 27437.88 | 27451.01 | 27400.62 | 27444.28 | 26667234
M15 | 2026-12-02T18:45:00Z | 27446.04 | 27453.55 | 27414.46 | 27414.46 | 27294841
M15 | 2026-12-02T19:00:00Z | 27416.41 | 27477.36 | 27415.47 | 27460.22 | 34009480
M15 | 2026-12-02T19:15:00Z | 27459.95 | 27464.03 | 27439.54 | 27454.52 | 25959124
M15 | 2026-12-02T19:30:00Z | 27449.16 | 27452.55 | 27436.67 | 27438.1 | 25768291
M15 | 2026-12-02T19:45:00Z | 27439.92 | 27481.81 | 27433.43 | 27468.41 | 27578554
M15 | 2026-12-02T20:00:00Z | 27469.06 | 27494.95 | 27465.35 | 27485.53 | 28428474
M15 | 2026-12-02T20:15:00Z | 27484.41 | 27490.2 | 27468.45 | 27474.91 | 35367036
M15 | 2026-12-02T20:30:00Z | 27480.7 | 27484.01 | 27442.8 | 27451.5 | 44826277
M15 | 2026-12-02T20:45:00Z | 27452.41 | 27462.9 | 27366.76 | 27367.31 | 82587000
M5 | 2026-12-02T19:00:00Z | 27416.41 | 27445.08 | 27415.47 | 27438.33 | 10650764
M5 | 2026-12-02T19:05:00Z | 27437.21 | 27477.36 | 27428.74 | 27463.14 | 15173069
M5 | 2026-12-02T19:10:00Z | 27463.06 | 27465.68 | 27451.86 | 27460.22 | 8185647
M5 | 2026-12-02T19:15:00Z | 27459.95 | 27464.03 | 27449.62 | 27451.79 | 9040069
M5 | 2026-12-02T19:20:00Z | 27448.56 | 27460.61 | 27439.54 | 27450.07 | 8605558
M5 | 2026-12-02T19:25:00Z | 27448.69 | 27458.4 | 27445.38 | 27454.52 | 8313497
M5 | 2026-12-02T19:30:00Z | 27449.16 | 27450.92 | 27438.88 | 27443.78 | 9043884
M5 | 2026-12-02T19:35:00Z | 27443 | 27452.55 | 27438.29 | 27438.29 | 8281702
M5 | 2026-12-02T19:40:00Z | 27436.67 | 27448.05 | 27436.67 | 27438.1 | 8442705
M5 | 2026-12-02T19:45:00Z | 27439.92 | 27454.18 | 27433.43 | 27453.11 | 9549896
M5 | 2026-12-02T19:50:00Z | 27453.33 | 27458.31 | 27440.52 | 27454.01 | 7701137
M5 | 2026-12-02T19:55:00Z | 27456.19 | 27481.81 | 27456.19 | 27468.41 | 10327521
M5 | 2026-12-02T20:00:00Z | 27469.06 | 27482.72 | 27465.35 | 27482.72 | 9289103
M5 | 2026-12-02T20:05:00Z | 27485 | 27490.8 | 27476.2 | 27490.8 | 9649129
M5 | 2026-12-02T20:10:00Z | 27490.11 | 27494.95 | 27485.53 | 27485.53 | 9490242
M5 | 2026-12-02T20:15:00Z | 27484.41 | 27484.41 | 27471.71 | 27475.96 | 13790068
M5 | 2026-12-02T20:20:00Z | 27476.23 | 27482.31 | 27468.45 | 27480.19 | 10414086
M5 | 2026-12-02T20:25:00Z | 27479.83 | 27490.2 | 27473.65 | 27474.91 | 11162882
M5 | 2026-12-02T20:30:00Z | 27480.7 | 27484.01 | 27451.73 | 27456.13 | 14893018
M5 | 2026-12-02T20:35:00Z | 27455.03 | 27461.69 | 27442.8 | 27451.74 | 14576565
M5 | 2026-12-02T20:40:00Z | 27453.5 | 27462.22 | 27451.5 | 27451.5 | 15356694
M5 | 2026-12-02T20:45:00Z | 27452.41 | 27461.24 | 27442.34 | 27452.29 | 17165000
M5 | 2026-12-02T20:50:00Z | 27461.87 | 27462.9 | 27424.38 | 27424.71 | 29819000
M5 | 2026-12-02T20:55:00Z | 27409.27 | 27409.27 | 27366.76 | 27367.31 | 35603000

## Live incomplete bars

- None reported by the provider at the snapshot time.

## Errors

- None.

## Warnings

- This is a research snapshot, not a broker quote or execution price.
- The provider endpoint is public but unofficial; cross-check decision-critical closes.
- The final live bar is excluded from indicator calculations while a session is open.
- NAS100 H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/%5ENDX?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- US500 H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/%5EGSPC?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- US30 H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/%5EDJI?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- NVDA H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status WITHHELD_COMPONENT_VOLUME_UNVERIFIED. Source: https://query1.finance.yahoo.com/v8/finance/chart/NVDA?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- AAPL H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/AAPL?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- MSFT H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/MSFT?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- AMZN H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/AMZN?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- META H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/META?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- AVGO H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/AVGO?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- GOOGL H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/GOOGL?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- TSLA H1 2026-11-27T17:30:00Z: reconstructed OHLC from all required closed M15 candles at 2026-11-27T17:30:00Z;2026-11-27T17:45:00Z; volume status AGGREGATED. Source: https://query1.finance.yahoo.com/v8/finance/chart/TSLA?interval=15m&range=1mo&includePrePost=false&events=div%2Csplits
- 25 provider bars at/outside regular session boundaries were excluded, including closing-auction and early-close buckets.
- 25 zero-volume terminal close markers were excluded from intraday indicator calculations.
- MT5 was not accessed.

## Benzinga supplementary market evidence

Optional stock delayed-close checks. Benzinga candles are not required for readiness. Primary candles and independent daily-close checks determine market readiness.

Symbol | Delayed-close comparison
--- | ---
AAPL | VERIFIED (350.95)
AMZN | VERIFIED (262.47)
AVGO | VERIFIED (340.36)
GOOGL | VERIFIED (291.63)
META | VERIFIED (646.3)
MSFT | VERIFIED (476.54)
NVDA | VERIFIED (151.72)
TSLA | VERIFIED (424.59)
- Delayed quote: FETCHED; [direct source](https://api.benzinga.com/api/v2/quoteDelayed?symbols=NVDA%2CAAPL%2CMSFT%2CAMZN%2CMETA%2CAVGO%2CGOOGL%2CTSLA).
