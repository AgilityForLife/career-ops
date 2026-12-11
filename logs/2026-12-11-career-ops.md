# Career-Ops Session Log — 2026-12-11

## Summary

Automated daily pipeline scan. 15-day gap since last scan (2026-11-26).

## Scan Results

- **Search queries executed:** 10 WebSearch queries across Greenhouse, Ashby, Lever, Citi, EY, ServiceNow, JPMorgan, Deloitte, J&J, Anthropic
- **Raw candidates surfaced:** ~80+ from WebSearch
- **After dedup vs scan-history.tsv (1016 entries):** 10 genuinely new pipeline URLs identified
- **Verified live:** 1 (Citi FRTB/IMA PM)
- **Confirmed closed/404:** 5 (EY NextGen AI, EY Supply Chain AI, EY WAM, ServiceNow Staff TPM, 3E Technical PM AI)
- **Unverified SPA:** 1 (Tessera Labs — Ashby SPA rendering)
- **Remaining pipeline adds:** 3 (Citi PM Lead, J&J Finance RTE, Deloitte AI Tech Project Lead)

## Evaluations

### #489 — Citi: Markets Transformation PM – FRTB/IMA, VP (3.0/5)
- **URL:** https://jobs.citi.com/job/new-york/program-management-lead/287/104355808224
- **Location:** NYC Hybrid | **Comp:** $129.8K–$194.8K
- **CS Engaged:** CS-5, CS-7 (2 of 7)
- **Verdict:** BORDERLINE — DO NOT APPLY. Capital-markets front-office domain experience required; cv.md has no trading/FRTB background. Score exactly 3.0 but weak due to domain gap.
- **Closes:** Dec 15, 2026

### #484-488 — Closed Postings (earlier this session)
- EY Service Delivery Manager Hoboken — CLOSED
- Cocoon TPM — CLOSED (Greenhouse 404)
- SuccessKPI Sr Technical Program Director — CLOSED
- Deloitte Software Product Delivery Manager — CLOSED (req 327118 removed)
- Box Agile Practitioner/Leader — CLOSED (removed from live board)

## Pipeline State

- **scan-history.tsv:** 1016 → 1049 entries (+33 from this scan)
- **pipeline.md:** 10 new URLs added under Dec 11 scan comment; 5 immediately marked CLOSED after verification
- **applications.md:** 340 entries (22 new from merge, 2 skipped as duplicates)
- **verify-pipeline.mjs:** 0 errors, 2 warnings (known false positives: Glean #108/#109, UHG #514/#515)

## Saturation Notes

- **EY Hoboken:** 3 of 3 newly-found roles were CLOSED ("The Job is no longer available"). EY's careers site continues the pattern of surfacing dead listings in WebSearch results.
- **ServiceNow:** New req ID 744000162780999 returned 404. ServiceNow continues to have unstable posting URLs.
- **Ashby portals:** Tessera Labs SPA only rendered title, not full JD. Ashby remains unreliable for WebFetch.
- **Search queries:** Heavily saturated — most results were duplicates of prior scans. Consider query refresh.
- **Most productive channel this scan:** Citi (1 genuinely new evaluable posting from 4 raw results).

## Data Quality

- 5 of 10 new pipeline URLs confirmed closed on first verification attempt (50% stale rate)
- Ashby SPA rendering continues to block JD extraction
- 15-day scan gap did not materially improve yield vs daily scanning — saturation plateau confirmed

## Files Changed

- `data/scan-history.tsv` — +33 entries
- `data/pipeline.md` — 10 new URLs + scan comment
- `data/applications.md` — +22 entries via merge-tracker
- `reports/489-citi-program-management-lead-frtb-ima-2026-12-11.md` — New evaluation
- `batch/tracker-additions/` — 1 new TSV (489), 24 merged
- `logs/2026-12-11-career-ops.md` — This file
