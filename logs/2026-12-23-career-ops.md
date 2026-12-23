# Career-Ops Daily Pipeline — 2026-12-23

---

### Session: career-ops daily run

- Objective:
  Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 47 (35 tracked companies + 12 search queries)
  - New jobs found: 22 pipeline-worthy URLs identified (15 from Big Tech/AI + search queries, 7 from finance/healthcare)
  - Jobs evaluated: 8 full reports (#535-542), 8 quick-scored inline
  - Applications prepared: 0 (no roles above 4.0 apply threshold)
  - Primary roles: 0
  - Secondary roles: 5 (CoreWeave Staff TPM 3.6, Cognizant AI TPM 3.5, Anthropic TPM Enterprise Readiness 3.4, Anthropic TPM Billing 3.4, Citi Sr PM C13 3.1)
  - Rejected: 3 (CoreWeave Business Continuity 3.1, Anthropic PM Security GRC 3.0, J&J Enterprise Coach 3.0)

- Key Decisions:
  - Split 47 portals into 4 parallel fork agents (search queries, Big Tech/AI, consulting/gov, finance/healthcare) for speed
  - Report 538 numbering collision between Anthropic Security GRC and Cognizant AI TPM — resolved by renaming Cognizant to 542
  - All 7 finance/healthcare new URLs returned 404/closed/stale on verification — zero evaluable roles from that segment
  - Consulting/gov segment fully saturated (zero new URLs, 3+ consecutive scans)
  - Re-evaluated Anthropic TPM Enterprise Readiness (was 4.0 in Sept, now 3.4 — scope narrower than expected)

- What Worked:
  - Parallel agent scanning completed 47 portals efficiently
  - CoreWeave Greenhouse API still productive (7 new TPM/PM roles)
  - Deduplication against 1,075-entry scan-history worked correctly

- What Failed:
  - Finance/healthcare portal scan_queries are non-functional for direct-site results (JPMorgan, Merck, MetLife, Prudential all return only aggregator mirrors)
  - Report numbering collision from parallel agents operating on the same codebase

- Friction:
  - Parallel agents committing independently created overlapping commit messages
  - Finance/healthcare fork was report-only (didn't write files), requiring manual processing afterward
  - Goldman Sachs higher.gs.com returns 500 errors — scan_query needs updating from goldmansachs.com/careers

- Missing Context:
  - Direct careers site URLs for JPMorgan (eightfold.ai), MetLife, Prudential — WebSearch only returns aggregator mirrors
  - Goldman Sachs higher.gs.com API/format knowledge for proper scraping

- What To Do Differently:
  - Have all fork agents write to separate staging files instead of committing independently
  - Update scan_queries for JPMorgan (→ jpmorgan.eightfold.ai), Goldman Sachs (→ higher.gs.com), MetLife, Prudential to target actual careers domains
  - Consider reducing scan cadence for saturated segments (consulting/gov, finance/healthcare) to weekly

- Reusable Insight:
  - At 47 portals / 6-day cadence, raw saturation rate is ~95%+ (only 22 of ~300+ raw results were genuinely new, and only 15 of those were evaluable). The scanning investment is hitting diminishing returns. Best ROI: Greenhouse API companies (Anthropic, CoreWeave) and UnitedHealth direct careers site.

- Top Mistake:
  - Not having agents coordinate report numbering — caused collision requiring manual fix

- Top Improvement Opportunity:
  - Reconfigure non-functional scan_queries (JPMorgan, Goldman Sachs, MetLife, Prudential, Merck) to target actual careers domains instead of stale indexed pages

## Portal Scan
- Portals scanned: 47 (35 tracked companies + 12 search queries)
- New jobs detected: 22 pipeline-worthy URLs (15 evaluable, 7 closed/stale)
- Duplicates filtered: ~280+ (from ~300+ raw results)
- Any anomalies: Goldman Sachs higher.gs.com 500 errors; JPMorgan/MetLife/Prudential/Merck zero direct-site hits; report 538 numbering collision

## Batch Summary
- Total processed: 16 (8 full reports + 8 quick-scored)
- Strong fits: 0 (none above 4.0)
- Weak fits: 5 (3.1-3.6 range)
- Unclear roles: 0
- Patterns noticed: Market saturation at ~95%+ dedup rate; CoreWeave sole volume producer but all domain-specialized; Anthropic posting volume stable but roles increasingly specialized (billing, GRC)

## Final State
- Total outputs: 8 reports (535-542), scan-history updated to 1,117 entries
- Reports generated: 8 (535-anthropic-enterprise-readiness, 536-coreweave-business-continuity, 537-coreweave-compute-infra, 538-anthropic-security-grc, 539-anthropic-tpm-billing, 540-anthropic-pm-security-grc, 541-citi-sr-pm-c13, 542-cognizant-ai-tpm)
- Applications prepared: 0 (no roles above 4.0 threshold)
- Any failed steps: Finance/healthcare evaluation (all 7 URLs 404/closed)
- Any skipped steps: PDF generation (no roles above apply threshold)
- Confidence (1–10): 8 — thorough scan with strong deduplication; zero missed opportunities above threshold; market genuinely saturated

## New Finds Summary

| Company | Role | Score | Action |
|---------|------|-------|--------|
| CoreWeave | Staff TPM, Compute & Infrastructure | 3.6/5 | PREPARE ONLY — best batch fit |
| Cognizant | AI Technical Program Manager | 3.5/5 | PREPARE ONLY (report 542) — remote, strong governance match |
| CoreWeave | Sr TPM, Capacity Delivery | 3.5/5 | SKIP — capacity-planning domain gap |
| Anthropic | TPM, Enterprise Readiness (re-eval) | 3.4/5 | RE-EVAL (report 535) from 4.0→3.4 |
| Anthropic | TPM, Billing | 3.4/5 | MONITOR (report 539) — billing domain gap |
| CoreWeave | Staff TPM, Inference | 3.4/5 | SKIP — ML inference domain gap |
| Citi | Senior Project Manager C13 | 3.1/5 | LOW PRIORITY (report 541) — under-leveled |
| CoreWeave | Senior TPM, Business Continuity (ISO 22301) | 3.1/5 | SKIP — ISO 22301 absent |
| Anthropic | PM Security GRC | 3.0/5 | SKIP (report 540) — GRC ops domain gap |
| J&J | Enterprise Coach | 3.0/5 | SKIP — Tier 4 coaching cap; closed Dec 23 |

## Market Signal

**Near-saturation confirmed.** 9 months of daily/near-daily scanning across 47 portals. 95%+ dedup rate. No new roles above 4.0 apply threshold. Best find: CoreWeave Staff TPM Compute & Infra at 3.6/5 ($188-275K, Livingston NJ). Consider reducing scan cadence for saturated segments or reconfiguring broken portal queries.
