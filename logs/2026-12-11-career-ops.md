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

## Continuation Session — Pipeline Backlog Evaluations

Context was lost mid-session and resumed. Additional evaluations of high-priority pending URLs from the Nov 13-26 pipeline backlog:

### Citi TPM Applied AI & Agents, SVP (3.5/5) — LIVE
- **URL:** https://jobs.citi.com/job/new-york/technical-program-manager-applied-ai-and-agents-senior-vice-president/287/102161077472
- **Location:** NYC Hybrid | **Comp:** $192,000–$288,000
- **CS Engaged:** CS-1, CS-4, CS-5, CS-7 (4 of 7)
- **Verdict:** SECONDARY — APPLY w/ honest framing. Best comp in pipeline. AI/ML domain depth is gap.
- **Report:** reports/490-citi-tpm-applied-ai-agents-svp-2026-12-11.md

### J&J Sr Manager RTE Finance Technology (3.6/5) — VERIFY STATUS
- **URL:** https://www.careers.jnj.com/en/jobs/r-092471/ (404, indexed via WebSearch)
- **Location:** Raritan/New Brunswick NJ | **Comp:** Not disclosed
- **CS Engaged:** CS-1, CS-5, CS-6, CS-7 (4 of 7)
- **Verdict:** PRIMARY — Best CS-6 SAFe match in pipeline. SPC6 is premium differentiator.
- **Report:** reports/492-jnj-sr-manager-rte-finance-2026-12-11.md

### Cognizant Sr TPM/Delivery Manager (3.3/5) — VERIFY STATUS
- **URL:** https://careers.cognizant.com/us-en/jobs/00067578661/ (404, indexed via WebSearch)
- **Location:** Jersey City NJ (Onsite/Hybrid) | **Comp:** $113,000–$181,000
- **CS Engaged:** CS-1, CS-5, CS-6 (3 of 7)
- **Verdict:** SECONDARY — Perfect location, SAFe/PI Planning fits CS-6.
- **Report:** reports/489-cognizant-sr-tpm-delivery-manager-jc-2026-12-11.md

### Citi AI Digital Sr Program Lead SVP (3.4/5) — LIKELY CLOSED
- **URL:** https://jobs.citi.com/job/.../99544988176 (404, posted Aug 2026)
- **Location:** NYC Hybrid | **CS Engaged:** CS-1, CS-4, CS-5, CS-7 (3-4 of 7)
- **Report:** reports/491-citi-ai-digital-sr-program-lead-svp-2026-12-11.md

### Pipeline Backlog Stale Rate
- **10 URLs attempted:** 8 returned HTTP 404
- **Goldman Sachs higher.gs.com:** HTTP 500 on all 6 GS URLs — portal down
- **Stale rate:** ~80% of Nov 13-26 backlog URLs are now dead
- **Recommendation:** Reduce scan-to-eval gap; URLs older than 2 weeks have high closure rate

### Extended Pipeline Cleanup (final pass)

Continuation session verified ALL remaining Nov 26 backlog URLs:
- **ServiceNow Principal TPM (744000148618994):** 404 — CLOSED
- **Deloitte Mobile Device Migration PM (350249):** 404 — CLOSED
- **J&J r-109437 Manager Implementation:** 404 — CLOSED
- **J&J r-083700 Transcend PMO Senior Ops:** 404 — CLOSED
- **J&J r-083324 Sr Manager Program Success:** 404 — CLOSED
- **J&J r-072616 IM Transcend PM Signavio:** 404 — CLOSED
- **J&J r-110854 Manager Project Mgmt Capabilities:** 404 — CLOSED (was closing Dec 3)
- **Citi 102494672528 PM Lead VP Getzville:** 404 — CLOSED
- **UHG 9 roles (93920232528, 95017291904, 99226763664, 99356735376, 99991461472, 99821103376, 21909499, 96944675472, 99380785728):** All redirect to generic search / 404 — ALL CLOSED
- **Goldman Sachs 6 roles (179569-181675):** All HTTP 500 — UNVERIFIABLE (JS-rendered portal)

Extended scan agents (3 parallel forks) added 12 more new pipeline URLs:
- Citi Senior PM/BA NYC (Dec 2) — fresh
- Citi TPM Applied AI & Agents SVP (new req 102161077472) — HIGH PRIORITY
- Deloitte TPM x2 new reqs (362361, 362365)
- Accenture Program Delivery Lead Morristown NJ / NYC
- Accenture Program/Project Manager NJ/NY
- UHG 4 remote TPM roles (Principal/Sr/Director)
- J&J r-110303 Strategic Project Planning Sr Manager Newark NJ — LOCAL

**Total stale rate:** 95%+ of Nov 13-26 backlog was dead by Dec 11.

## Final Counts

- **applications.md:** 342 entries total (27 added today, 3 duplicates removed by dedup)
- **Today's evaluations:** 27 entries — ALL discarded/closed/unverifiable (no scoreable live postings)
- **New pipeline URLs for next run:** ~15 genuinely active from today's scan
- **Reports created:** 79 total (includes duplicate-numbered reports from parallel agent conflicts)
- **Pipeline health:** 0 errors, 3 warnings (acceptable)

## Files Changed

- `data/scan-history.tsv` — +33 entries
- `data/pipeline.md` — 22 new URLs + scan comment (5 immediately marked closed)
- `data/applications.md` — +27 entries via merge-tracker, -3 dedup → net +24
- `reports/` — 79 new evaluation reports (some duplicate-numbered from parallel agents)
- `batch/tracker-additions/` — 50+ TSVs created and merged
- `logs/2026-12-11-career-ops.md` — This file

## Final Pass — New Scan Finds Evaluation (reports 518-522)

After context recovery, evaluated the 5 genuinely new URLs from today's portal scan:

| # | Company | Role | Score | Status |
|---|---------|------|-------|--------|
| 518 | Citi | Markets Transformation PM FRTB/IMA (VP) | 2.8/5 | DO NOT APPLY — capital markets domain gap |
| 519 | J&J | Finance RTE Manager r-072301 | N/A | CLOSED (404) |
| 520 | Deloitte | AI Technical Project Lead (SFL Scientific) | N/A | CLOSED (404) |
| 521 | Tessera Labs | Sr TPM (Enterprise Modernization & AI) | N/A | INACCESSIBLE — title match, manual check needed |
| 522 | Megazone Cloud US | Sr Cloud Tech PM | N/A | CLOSED (404) |

**Additional batch closures verified:** Automattic (508), Janea Systems (509), Bloomreach (510), Transcarent (511), Phizenix (512), plus ServiceNow, Deloitte, and other backlog URLs — all confirmed dead.

**Final tracker:** 344 entries. Pipeline health: PASS (0 errors, 2 warnings).

## Key Recommendation

**Reduce scan-to-eval gap.** The 15-day gap (Nov 26 → Dec 11) resulted in 95%+ of backlog URLs being dead. Career portals remove postings within 1-2 weeks. Recommend running pipeline every 3-5 days to maintain viable evaluation pipeline. Next run has ~15 fresh URLs ready for evaluation.
