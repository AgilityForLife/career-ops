# Session Log — 2026-12-17

### Session: career-ops daily run

- Objective:
  Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 35 tracked companies + 12 search queries (47 total, via 4 parallel scan agents)
  - New jobs found: 40 new URLs logged to scan-history (1034 → 1074)
  - Jobs evaluated: 14 (1 backlog from Dec 11 + 13 new from Dec 17 scan)
  - Applications prepared: 0 (evaluation-only mode per safety rules)
  - Primary roles: 1 (Tessera Labs Sr TPM Enterprise Modernization, 3.8/5)
  - Secondary roles: 7 (Anthropic Life Sciences 3.7, Anthropic SOX 3.2, Anthropic Agent Safety 3.2, Anthropic Pacing 3.2, J&J PMO 3.1, PwC TPM 3.0, Anthropic Inference 3.0)
  - Rejected: 6 (Anthropic Life Sci Research 2.5, Anthropic Corp Eng 2.5, ServiceNow GTM 2.5, Cognizant MES 2.5, Anthropic Cloud Partners 1.5)

- Key Decisions:
  - Classified Tessera Labs as only PRIMARY based on strong 4+ CS engagement and remote/US eligibility
  - Anthropic Life Sciences TPM rated highest Anthropic role (3.7/5) — Sanofi pharma overlap is genuine differentiator, and role explicitly doesn't require life sciences background
  - Rejected Anthropic Life Sciences Research despite pharma adjacency — hard domain gate (drug dev/molecular bio/clinical research)
  - Rejected ServiceNow GTM — Costa Rica location, not US
  - Scored PwC conservatively (3.0) due to JD inaccessibility — network policy blocks jobs.us.pwc.com

- What Worked:
  - 4 parallel scan agents completed all 47 portals efficiently
  - 3 parallel evaluation forks processed 14 reports concurrently
  - Anthropic Greenhouse API continues to be the most productive source (15 new NYC-eligible IDs)
  - Merge script handled all 13 TSV files cleanly (12 added, 1 skipped as existing)
  - Pipeline verify passed with 0 errors

- What Failed:
  - PwC careers site (jobs.us.pwc.com) blocked by network policy — could not fetch JD
  - Goldman Sachs higher.gs.com continues to return 500 errors — 2 new role IDs unverifiable
  - JPMorgan careers site not indexed — only aggregator (TheMuse/Dice) results available

- Friction:
  - Context was compacted mid-session due to conversation length — required re-reading system context files
  - Some report numbering gaps from prior scans (no report #522 date correction needed)

- Missing Context:
  - AI/ML domain experience not in cv.md — limits scoring confidence for Anthropic roles requiring domain depth
  - SOX/IT audit experience gap — SOX Compliance role (3.2) would benefit from any SOX-adjacent evidence

- What To Do Differently:
  - Consider adding Anthropic Greenhouse board as a direct-API scan target rather than relying on WebSearch
  - MetLife and Prudential direct career sites remain unindexable — may need Playwright-based scanning

- Reusable Insight:
  - Anthropic roles cluster around domain specialization (life sciences, security, compliance, inference). The candidate's best path in is through roles that value cross-domain program delivery over domain depth — Life Sciences TPM (5439391008) is the archetype.

- Top Mistake:
  - None critical this run. Minor: created duplicate TSV file for PwC (534-pwc-tpm.tsv and 534-pwc-engineering-mgr-tpm.tsv) — cleaned up before merge.

- Top Improvement Opportunity:
  - Anthropic Life Sciences TPM should be prioritized for manual application. It's the strongest new find: $290K-$365K, Sanofi pharma R&D credibility, explicit "no life sciences background required" language.

## Score Distribution (Dec 17 evaluations)

| Score Range | Count | Roles |
|-------------|-------|-------|
| 3.5+ (Strong) | 2 | Tessera Labs 3.8, Anthropic Life Sci 3.7 |
| 3.0-3.4 (Moderate) | 6 | Anthropic SOX/Safety/Pacing 3.2, J&J PMO 3.1, PwC/Anthropic Inference 3.0 |
| <3.0 (Weak/Reject) | 6 | Life Sci Research/Corp Eng/ServiceNow/Cognizant 2.5, Cloud Partners 1.5 |

## Pipeline Health
- applications.md: 352 entries (up from 340)
- scan-history.tsv: 1074 entries (up from 1034)
- Pipeline warnings: 2 pre-existing (UHG #514/#515, Glean #108/#109 possible duplicates)
- Pipeline errors: 0
