# Career-Ops Daily Pipeline — 2026-12-28

**Trigger:** Scheduled task (Career-Ops Daily Pipeline)
**Start:** 2026-12-28 ~05:06 UTC
**Branch:** claude/magical-gauss-xp0oh1

## Scan Summary

- **Last scan:** 2026-12-17 (11-day gap)
- **Portals scanned:** 12 search queries + ~35 tracked companies (Consulting/Gov, Enterprise Tech, Financial, Healthcare, AI/Tech)
- **Total URLs checked:** ~200+ across WebSearch results
- **Already in scan-history:** ~95% (heavy saturation — most roles seen in prior scans)
- **New URLs found:** 30+ new entries added to scan-history.tsv (including aggregator links)
- **New pipeline entries:** 23 total added to pipeline.md (11 first pass + 12 second pass)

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

## Second Pass — Finance/Healthcare/Aggregator Deep Scan

After context compaction, completed full scan of Finance/Healthcare companies and aggregator links:

| Company | Role | Location | Status |
|---------|------|----------|--------|
| Citi | Head of PM, Governance & Agile Transformation (Director) | NYC | **Closed** (404) |
| Citi | Project Management Lead | NYC | **Closed** (404) |
| Goldman Sachs | Implementation & Execution PM, Compliance Remediation (VP) | NYC | Unverified (server 500) |
| UnitedHealth | Principal Technical PM | Remote | **Closed** (404) |
| UnitedHealth | Director Technical PM | Remote | **Closed** (404) |
| UnitedHealth | Principal Project PM | — | **Closed** (404) |
| UnitedHealth | Agile Practitioner 4 | Remote | **Closed** (404) |
| Prudential | Director PM | — | Unverified (TheMuse 403) |
| MetLife | Principal Technology PM | Cary NC | **Closed** (removed Jan 2026) |
| MetLife | Director Enterprise Program Leader | Bridgewater NJ | **Closed** (removed Aug 2025) |
| JPMorgan | Lead TPM | — | Unverified (TheMuse 403) |
| JPMorgan | Stocks & Bonds Lead TPM | — | Unverified (TheMuse 403) |

**Outcome:** 8 of 12 confirmed closed, 1 server error, 3 unverifiable (aggregator 403). No new evaluations from this batch.

## Actions Taken
1. Scanned all configured portals and tracked companies (12 queries + 35 companies)
2. Deduped against scan-history.tsv (1095+ entries)
3. Added 30+ new entries to scan-history.tsv (including aggregator links and skipped entries)
4. Added 23 new entries to pipeline.md across two passes
5. Verified all 23 URLs — 14 confirmed closed, 4 unverifiable (network/403), 4 unverifiable (JD extraction), 1 evaluated
6. Evaluated Cognizant AI TPM → Report #535 (3.8/5, APPLY w/ caveats, deadline Jan 31 2027)
7. Created tracker TSV and merged via merge-tracker.mjs
8. Normalized all statuses to English canonical labels (352 entries after dedup)
9. Fixed verify-pipeline.mjs and normalize-statuses.mjs for English canonical consistency
10. Deduped scan-history.tsv (removed 18 duplicate entries from context compaction)
11. Deduped applications.md (removed 1 dup: #524 Anthropic TPM Life Sciences)
12. Ran verify-pipeline.mjs — 0 errors, 2 pre-existing warnings
13. Committed and pushed changes

## Third Pass — Big Tech + AI Deep Scan

After context compaction, completed full scan of Big Tech + AI companies:

| Company | Role | Location | Status |
|---------|------|----------|--------|
| ServiceNow | Sr Staff IT Project/Program Mgr | Remote | **Closed** (404) |
| ServiceNow | Senior Manager Project/Program Mgmt | Remote | **Evaluated 3.5/5** |
| ServiceNow | Program Director | Remote | **Closed** (404) |
| ServiceNow | Program Lead Transformation Enablement | Remote | **Closed** (404) |
| ServiceNow | Program Manager | Remote | **Closed** (404) |
| Anthropic | Program Manager, Security GRC | NYC/SF/Seattle/DC | **Evaluated 3.4/5** |
| Anthropic | Legal PM, AI Model Development | SF/NYC | SKIP (legal domain) |
| Google | TPM Lead | Unknown | Unverified (JS-rendered) |
| Google | Senior Leadership TPM | Unknown | Unverified (JS-rendered) |
| Google | TPM, Digital Delivery & BIM Strategy | Unknown | SKIP (BIM/construction domain) |

**Outcome:** 4 of 10 confirmed closed, 2 evaluated, 2 skipped, 2 unverifiable (JS-rendered). Reports #536 (Anthropic 3.4/5) and #537 (ServiceNow 3.5/5) generated.

### #536 — Anthropic Program Manager, Security GRC (NYC Hybrid)
- **Score:** 3.4/5
- **Comp:** $255,000–$270,000 USD (exceptional)
- **CS Engagement:** 3 fully (CS-4, CS-5, CS-7) + 2 partial (CS-1, CS-3)
- **Recommendation:** PREPARE ONLY — strong CS-7 compliance match, LLM automation alignment
- **Key gap:** Security GRC domain experience (candidate's regulated delivery is insurance/pharma, not infosec)
- **Report:** reports/536-anthropic-security-grc-pm-2026-12-28.md

### #537 — ServiceNow Sr Manager, Project/Program Management (Remote)
- **Score:** 3.5/5
- **Comp:** $165,500–$289,600 base + equity
- **CS Engagement:** 4 fully (CS-1, CS-3, CS-4, CS-5) + 2 partial (CS-2, CS-6)
- **Recommendation:** APPLY w/ caveats — CSM/CRM/HCM platform gap, people management gap
- **Key gap:** ServiceNow platform experience, customer experience design in CSM/CRM/HCM
- **Report:** reports/537-servicenow-sr-mgr-pm-2026-12-28.md

## Final State
- **Applications:** 354 entries (+2 from new evaluations)
- **Scan history:** 1125 entries
- **Last report:** #537
- **Pipeline health:** 0 errors, 2 warnings (pre-existing known dups: #514/#515, #108/#109)
- **Reports this run:** #535 (Cognizant 3.8/5), #536 (Anthropic 3.4/5), #537 (ServiceNow 3.5/5)
- **Total new URLs found:** 21 unique across all scans
- **Closed/404:** 22 URLs confirmed closed
- **Unverified:** 7 URLs (network, JS-rendered, aggregator 403)
- **Skipped:** 3 (domain mismatch, downlevel)
- **Confidence:** 7/10
