# Career-Ops Daily Pipeline — 2026-12-03

## Run Summary

| Metric | Value |
|--------|-------|
| Date | 2026-12-03 |
| Tracked Companies Scanned | 32 |
| Search Queries Executed | 12 |
| New Evaluable URLs Found | 2 |
| Evaluations Written | 3 |
| Pipeline URLs Cleaned (Closed) | 15 |
| Scan History Entries Added | 33 |
| Pipeline Health | 0 errors, 1 warning (pre-existing) |

## Scan Results

**Status: EXTREME SATURATION** — 5th consecutive full scan with near-zero new evaluable URLs.

Across 32 tracked companies and 12 search queries, only 2 genuinely new/evaluable postings were found:
1. **Nava PBC — Program Manager** (Greenhouse, remote US) — new posting
2. **EY — Program Manager CT Tech Activation** (Hoboken, NJ) — posted Dec 2

All other results were either already tracked, already in scan-history, or confirmed closed.

## Evaluations

### #484 — Johnson & Johnson — Manager PM Capabilities
- **Score:** 2.0/5 | **Verdict:** DO NOT APPLY
- **Report:** [484](../reports/484-jnj-manager-pm-capabilities-2026-12-03.md)
- Core Strengths engaged: 1.5 (CS-5 partial)
- PM tools administration role, not enterprise delivery
- Pharma/drug development domain gap; closing Dec 3

### #485 — Nava PBC — Program Manager
- **Score:** 3.7/5 | **Verdict:** APPLY w/ caveats
- **Report:** [485](../reports/485-nava-pbc-program-manager-2026-12-03.md)
- Core Strengths engaged: 5.5 (CS-1, CS-3, CS-5, CS-6, CS-7, CS-4 partial)
- Remote US; $138.6K-$154K range
- Government consulting experience gap (required)
- 2nd requisition — see #443 at $157K-$177K (prefer if still open)

### #486 — EY — Program Manager CT Tech Activation
- **Score:** 3.0/5 | **Verdict:** BORDERLINE
- **Report:** [486](../reports/486-ey-program-manager-hoboken-2026-12-03.md)
- Core Strengths engaged: 2.5 (CS-1 partial, CS-5 partial, CS-7 partial)
- Hoboken NJ; strategy/ops CTO role; $167K-$300K NYC metro band
- Existing #427 scored 3.8/5 — merge-tracker correctly skipped duplicate

## Pipeline Cleanup

Removed 15 URLs from Pending (confirmed closed via WebFetch):
- Cocoon (Ashby) — closed
- SuccessKPI (Greenhouse) — closed
- J&J r-110854 and r-109437 — closed
- Citi (3 URLs) — 404 pattern
- Deloitte (3 URLs) — closed
- EY (2 AI URLs) — closed
- UHG Agile Practitioner (2 URLs) — closed

## Data Integrity

- `node merge-tracker.mjs`: Merged 3 new TSV files; removed 2 stale duplicates post-merge
- `node verify-pipeline.mjs`: 0 errors, 1 warning (pre-existing Glean #108/#109 duplicate)
- Scan-history.tsv: 1015 entries (was 982)
- Applications.md: 316 entries (was 313)

## Recommendations

1. **Query refresh needed** — saturation across all portals suggests current queries are exhausted. Consider adding new ATS domains (Workday, iCIMS, Jobvite), broadening role keywords, or adding more AI-native companies.
2. **Longer scan cadence** — with 5 consecutive near-zero scans, moving to every 3-4 days would save resources without missing much.
3. **Nava PBC #443 vs #485** — verify if the higher-comp posting (#443, $157K-$177K) is still open before applying to the lower one.
