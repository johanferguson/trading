# S&P 500 Review

## Verdict: PASS_WITH_LIMITATIONS

Revision 2 corrects every prior finding. All material claims, timestamps, values, evidence labels, admission statuses, and exclusions checked are supported by the unchanged frozen evidence. Limitations are properly disclosed: US500 factual catalyst coverage is incomplete, no admitted US500-specific event explains the session, and watchlist structured data cannot establish index breadth or contribution.

## Integrity and scope verification

All six input hashes and the revision-2 report hash were rechecked after review and match the frontmatter. The ledger confirms `HISTORICAL` mode, cutoff `2026-12-03T04:14:51Z`, snapshot `web-2e3185b94d739931`, US500 provider symbol `^GSPC`, and 36 requested/36 complete market series.

All US500 final observations are closed bars:

- D1: `/market/instruments/US500/timeframes/D1/charting/series/500`
- H1: `/market/instruments/US500/timeframes/H1/charting/series/437`
- M15: `/market/instruments/US500/timeframes/M15/charting/series/533`
- M5: `/market/instruments/US500/timeframes/M5/charting/series/353`

Each final row has `vwap_status: NOT_APPLICABLE_INDEX_VOLUME`. No substituted ETF, futures, CFD, membership, breadth, weight, sector, or constituent-contribution claim appears.

## Independent evidence assessment

| Evidence family | Assessment | Exact evidence references |
|---|---|---|
| Market/charting | All required US500 timeframes are usable. Final values and bar-open/bar-close times are correct. | `/market/instruments/US500/timeframes/D1/charting/series/500`; `/market/instruments/US500/timeframes/H1/charting/series/437`; `/market/instruments/US500/timeframes/M15/charting/series/533`; `/market/instruments/US500/timeframes/M5/charting/series/353` |
| Factual news | Fourteen events are ADMITTED overall, but none are US500-specific. BEA is an ADMITTED primary macro record, not a session-catalyst record. | `/news/news_events/27`; US500-linked excluded records `/news/news_events/0`, `/news/news_events/3`, `/news/news_events/11`, `/news/news_events/15`, `/news/news_events/20`, `/news/news_events/35` |
| Published analysis | Six ADMITTED US500 claims retain contemporaneous disagreement and correctly label post-close views as subsequent context. | `/analysis/analysis_claims/0`, `/analysis/analysis_claims/1`, `/analysis/analysis_claims/6`, `/analysis/analysis_claims/16`, `/analysis/analysis_claims/38`, `/analysis/analysis_claims/43` |
| WIIM | No WIIM dataset exists in either provider-data branch. | `/news/provider_data/datasets`; `/analysis/provider_data/datasets` |
| NewsQuantified | 150 supported watchlist records exist; none are US500-scoped. | `/analysis/provider_data/datasets/newsquantified_data` |
| Calendar | Supported Benzinga observations are correctly treated as `PROVIDER_ANALYTICS`, not proof of an index reaction. | `/news/provider_data/datasets/economics/records/2`, `/news/provider_data/datasets/economics/records/3`, `/news/provider_data/datasets/economics/records/32`, `/news/provider_data/datasets/economics/records/43`, `/news/provider_data/datasets/economics/records/44`, `/news/provider_data/datasets/economics/records/45`, `/news/provider_data/datasets/economics/records/46`, `/news/provider_data/datasets/economics/records/47`, `/news/provider_data/datasets/economics/records/48` |
| Ratings/fundamentals/activity | No supported US500-scoped record supports index valuation, breadth, or contribution. | `/news/provider_data/datasets/ratings_analysts`; `/news/provider_data/datasets/financials`; `/news/provider_data/datasets/unusual_options_activity`; `/analysis/provider_data/datasets/analyst_insights`; `/analysis/provider_data/datasets/bulls_vs_bears` |
| Data quality | Market data is complete; content collection remains PARTIAL. One disclosed reconstructed H1 history bar does not change final H1 values. | `/market/coverage`; `/market/warnings`; `/news/entity_health/US500`; `/news/status`; `/analysis/status` |

## Claim audit

- Checked labelled material claims: 13.
- Checked unnumbered material assertions: 7.
- Total checks: 20.
- Supported: 20.
- Open findings: 0.

| Claim / assertion | Result | Exact evidence |
|---|---|---|
| SP500-C01 | PASS | `/market/instruments/US500/timeframes/D1/charting/series/500`; `/market/instruments/US500/timeframes/H1/charting/series/437`; `/market/instruments/US500/timeframes/M15/charting/series/533`; `/market/instruments/US500/timeframes/M5/charting/series/353`; `/analysis/analysis_claims/16` |
| SP500-C02 | PASS | `/news/provider_data/datasets/economics/records/32`; `/news/provider_data/datasets/economics/records/43`; `/news/provider_data/datasets/economics/records/44`; `/news/provider_data/datasets/economics/records/45`; `/news/provider_data/datasets/economics/records/46`; `/news/provider_data/datasets/economics/records/47`; `/news/provider_data/datasets/economics/records/48`; `/news/news_events/27` |
| SP500-C03 | PASS | `/analysis/analysis_claims/0`; `/analysis/analysis_claims/1`; `/analysis/analysis_claims/6`; `/analysis/analysis_claims/16`; `/analysis/analysis_claims/38`; `/analysis/analysis_claims/43` |
| SP500-C04 | PASS | `/market/instruments/US500/timeframes/D1/charting/series/499`; `/market/instruments/US500/timeframes/D1/charting/series/500`; `/market/instruments/NAS100/timeframes/D1/charting/series/499`; `/market/instruments/NAS100/timeframes/D1/charting/series/500`; `/market/instruments/US30/timeframes/D1/charting/series/499`; `/market/instruments/US30/timeframes/D1/charting/series/500` |
| SP500-C05 | PASS | `/news/provider_data/datasets/economics/records/32`; `/news/provider_data/datasets/economics/records/43`; `/news/provider_data/datasets/economics/records/44`; `/news/provider_data/datasets/economics/records/45`; `/news/provider_data/datasets/economics/records/46`; `/news/provider_data/datasets/economics/records/47`; `/news/provider_data/datasets/economics/records/48` |
| SP500-C06 | PASS | `/news/news_events/27` |
| SP500-C07 | PASS | `/news/entity_health/US500`; `/news/news_events/1`; `/news/news_events/2`; `/news/news_events/9`; `/news/news_events/16` |
| SP500-C08 | PASS | `/analysis/analysis_claims/16` |
| SP500-C09 | PASS | `/analysis/analysis_claims/38` |
| SP500-C10 | PASS | `/analysis/analysis_claims/43` |
| SP500-C11 | PASS | `/analysis/analysis_claims/0`; `/analysis/analysis_claims/1`; `/analysis/analysis_claims/6` |
| SP500-C12 | PASS | `/market/instruments/US500/timeframes/M5/charting/session_levels` |
| SP500-C13 | PASS | `/news/provider_data/datasets/economics/records/2`; `/news/provider_data/datasets/economics/records/3` |
| D1/H1/M15/M5 numeric tables | PASS | `/market/instruments/US500/timeframes/D1/charting/series/500`; `/market/instruments/US500/timeframes/H1/charting/series/437`; `/market/instruments/US500/timeframes/M15/charting/series/533`; `/market/instruments/US500/timeframes/M5/charting/series/353` |
| Provider update times | PASS | `/news/provider_data/datasets/economics/records/2`; `/news/provider_data/datasets/economics/records/3`; `/news/provider_data/datasets/economics/records/32`; `/news/provider_data/datasets/economics/records/43`; `/news/provider_data/datasets/economics/records/44`; `/news/provider_data/datasets/economics/records/45`; `/news/provider_data/datasets/economics/records/46`; `/news/provider_data/datasets/economics/records/47`; `/news/provider_data/datasets/economics/records/48` |
| Publication times | PASS | `/news/news_events/1`; `/news/news_events/2`; `/news/news_events/9`; `/news/news_events/16`; `/analysis/analysis_claims/0`; `/analysis/analysis_claims/1`; `/analysis/analysis_claims/6`; `/analysis/analysis_claims/16`; `/analysis/analysis_claims/38`; `/analysis/analysis_claims/43` |
| Admission/exclusion handling | PASS | `/news/news_events/0`; `/news/news_events/3`; `/news/news_events/11`; `/news/news_events/15`; `/news/news_events/20`; `/news/news_events/35`; `/analysis/analysis_claims/0`; `/analysis/analysis_claims/1`; `/analysis/analysis_claims/6`; `/analysis/analysis_claims/16`; `/analysis/analysis_claims/38`; `/analysis/analysis_claims/43` |
| Cash-index VWAP treatment | PASS | `/market/instruments/US500/timeframes/D1/charting/series/500`; `/market/instruments/US500/timeframes/H1/charting/series/437`; `/market/instruments/US500/timeframes/M15/charting/series/533`; `/market/instruments/US500/timeframes/M5/charting/series/353` |
| Matched-return arithmetic | PASS | `/market/instruments/US500/timeframes/D1/charting/series/499`; `/market/instruments/US500/timeframes/D1/charting/series/500`; `/market/instruments/NAS100/timeframes/D1/charting/series/499`; `/market/instruments/NAS100/timeframes/D1/charting/series/500`; `/market/instruments/US30/timeframes/D1/charting/series/499`; `/market/instruments/US30/timeframes/D1/charting/series/500` |
| Evidence-family coverage | PASS | `/news/provider_data/datasets`; `/analysis/provider_data/datasets`; `/market/instruments/US500/timeframes/D1`; `/market/instruments/US500/timeframes/H1`; `/market/instruments/US500/timeframes/M15`; `/market/instruments/US500/timeframes/M5` |

## Findings

| Severity | Location / claim | Problem | Evidence | Required correction |
|---|---|---|---|---|
| None | — | No unresolved author error found in revision 2. | — | — |

## Prior-finding reconciliation

| Revision-1 finding | Revision-2 verification |
|---|---|
| SP500-C01 said the 7,401.26 close was below the 7,400–7,410 band. | Resolved: revision 2 correctly says the close was within the band. Evidence: `/market/instruments/US500/timeframes/D1/charting/series/500`; `/analysis/analysis_claims/16`. |
| SP500-C05 mixed FACT with provider analytics. | Resolved: revision 2 labels the calendar material `PROVIDER_ANALYTICS`. Evidence: `/news/provider_data/datasets/economics/records/32`; `/news/provider_data/datasets/economics/records/43`; `/news/provider_data/datasets/economics/records/44`; `/news/provider_data/datasets/economics/records/45`; `/news/provider_data/datasets/economics/records/46`; `/news/provider_data/datasets/economics/records/47`; `/news/provider_data/datasets/economics/records/48`. |
| Claim traceability used brace/range shorthand. | Resolved: revision 2 supplies exact material record paths and explicit bar paths/times. |

## Remaining evidence limitations

- `data_status: PARTIAL` remains appropriate because US500 factual-news acquisition is incomplete: `/news/entity_health/US500`.
- No admitted US500-specific factual event establishes a cause for the 2 December cash move: `/news/news_events/0`, `/news/news_events/3`, `/news/news_events/11`, `/news/news_events/15`, `/news/news_events/20`, `/news/news_events/35`.
- Post-close company news and post-close published opinions are not causal evidence for the earlier cash close: `/news/news_events/1`, `/news/news_events/2`, `/news/news_events/9`, `/news/news_events/16`, `/analysis/analysis_claims/0`, `/analysis/analysis_claims/1`, `/analysis/analysis_claims/6`.
- Watchlist observations cannot proxy for S&P 500 breadth, composition, weights, sectors, or contribution: `/analysis/provider_data/datasets/newsquantified_data`.
- Cash-index VWAP is unavailable by design: `/market/instruments/US500/timeframes/D1/charting/series/500`, `/market/instruments/US500/timeframes/H1/charting/series/437`, `/market/instruments/US500/timeframes/M15/charting/series/533`, `/market/instruments/US500/timeframes/M5/charting/series/353`.
- The disclosed reconstructed H1 historical bar remains a provenance limitation, not a defect in the final H1 reading: `/market/warnings`.

