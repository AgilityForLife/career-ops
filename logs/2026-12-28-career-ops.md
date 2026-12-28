# Career-Ops Daily Pipeline — 2026-12-28

**Trigger:** Scheduled task (Career-Ops Daily Pipeline)
**Start:** 2026-12-28 ~05:06 UTC
**Branch:** claude/magical-gauss-xp0oh1

## Scan Summary

- **Last scan:** 2026-12-17 (11-day gap)
- **Portals scanned:** 12 search queries + ~35 tracked companies (Consulting/Gov, Enterprise Tech, Financial, Healthcare, AI/Tech)
- **Total URLs checked:** ~200+ across WebSearch results
- **Already in scan-history:** ~95% (heavy saturation — most roles seen in prior scans)
- **New URLs found:** 11 genuinely new entries added to scan-history.tsv
- **New pipeline entries:** 8 high/medium priority added to pipeline.md

## New Finds

| Company | Role | Location | Status |
|---------|------|----------|--------|
| Cognizant | AI Technical Program Manager | Remote | **Evaluated 3.9/5 — APPLY** |
| PwC | PMO PM Manager, Commercial Tech & Innovation | NYC | Added to pipeline |
| PwC | Program Strategist Manager | NYC | Added to pipeline |
| EY | FS Tech Product Op Model Transformation Mgr | NYC | **Closed** (no longer available) |
| EY | FS Tech Product Manager | NYC | Added to pipeline |
| Parsons | Senior IT PM, Strategy & Roadmap | NYC | Added to pipeline |
| J&J | Enterprise Coach | Raritan NJ | Added to pipeline (hybrid 3d/wk) |
| Google | TPM II, Design & Delivery Core | NYC | Added to pipeline |
| MetLife | Sr Agile Coach II | Cary NC | **Closed** (removed May 2026) |
| Amazon | Sr TPM Ad Tech Ops Prime Video | NYC | Skipped (ad tech domain) |
| EY | Technology Deployment Analyst | Hoboken NJ | Skipped (analyst level) |

## Evaluations

### #535 — Cognizant AI Technical Program Manager (Remote)
- **Score:** 3.9/5
- **Comp:** $140,000–$155,000 FTE + incentive (well above $105K target)
- **CS Engagement:** 5–7 of 7 (CS-1 strong, CS-4 engaged, CS-5 strong)
- **Recommendation:** APPLY — deadline Jan 31, 2027
- **Key gap:** Direct AI/automation program leadership (bridgeable via transformation framing)
- **Report:** reports/535-cognizant-ai-tpm-2026-12-28.md

## Pipeline Health
- Applications: 353 entries (was 352, +1 from this scan)
- Scan history: ~1095 entries
- Last report: #535
- Health check: 0 errors, 2 pre-existing warnings (known dups)

## Network Limitations
- jobs.us.pwc.com: blocked by session network policy (couldn't fetch PwC JDs)
- Google careers: JS-rendered, couldn't extract JD via WebFetch
- Several company career sites returned only aggregator results via WebSearch

## Status Normalization (codebase cleanup)
- Converted all remaining Spanish statuses in applications.md to English canonical labels
  - 231 "Evaluada" → "Evaluated" (earlier pass)
  - 122 additional: Descartado→Discarded, NO APLICAR→SKIP, Rechazado→Rejected, Aplicado→Applied
- Updated `verify-pipeline.mjs` CANONICAL_STATUSES from Spanish to English; moved Spanish to ALIASES
- Updated `normalize-statuses.mjs` canonical array from Spanish to English; added Spanish→English alias mappings
- Final pipeline health: **0 errors, 2 warnings** (pre-existing known dups: #514/#515 UnitedHealth, #108/#109 Glean)

## Actions Taken
1. Scanned all configured portals and tracked companies
2. Deduped against scan-history.tsv (1095+ entries)
3. Added 11 new entries to scan-history.tsv
4. Added 11 new entries to pipeline.md (8 from scan, 3 verified closed)
5. Verified 11 URLs — 3 closed (Myriad360, RIVA Solutions, J&J, EY, MetLife), 4 unverifiable (network), 1 evaluated
6. Evaluated Cognizant AI TPM → Report #535 (3.8/5, APPLY w/ caveats, deadline Jan 31 2027)
7. Created tracker TSV and merged via merge-tracker.mjs
8. Normalized all statuses to English canonical labels (353 entries total)
9. Fixed verify-pipeline.mjs and normalize-statuses.mjs for English canonical consistency
10. Ran verify-pipeline.mjs — 0 errors, 2 pre-existing warnings
11. Committed and pushed changes
