# Career-Ops Daily Pipeline — 2026-12-02

## Scan Summary

- **Portals scanned:** 32 tracked companies + 12 search queries + Greenhouse API direct calls
- **New URLs found:** 38 total (24 via web search passes 1-2, 14 via Greenhouse API pass 3)
- **New URLs added to pipeline:** 28 (10 skipped — location SF/Seattle/London/CA-only)
- **Evaluations completed this session:** 4 (reports #487-490)

## Key Findings

### MAJOR: CoreWeave NJ/NYC TPM Cluster (12 new roles)
Greenhouse API direct calls broke through the "saturated" ceiling — web search had missed these direct-ATS postings. CoreWeave has 12+ new TPM roles, most with Livingston NJ and/or Manhattan NY presence. Comp ranges $157K-$237K base + equity + bonus.

**Top 3 evaluated:**
| # | Role | Score | Comp | Location | Priority |
|---|------|-------|------|----------|----------|
| 489 | Staff TPM Infra Maintenance & Change Mgmt | 4.5/5 | $177-237K+eq | Livingston NJ | **HIGH — APPLY** |
| 488 | Senior TPM | 4.4/5 | $157-210K+eq | Livingston NJ | PROCEED |
| 490 | TPM Engineering Excellence | 4.3/5 | $157-210K+eq | Livingston NJ | PROCEED |

**9 additional CoreWeave roles in pipeline (unevaluated):**
- Sr TPM Assurance Engineering (Manhattan)
- Sr TPM Offensive Security (Manhattan)
- Sr TPM Production IAM (Manhattan)
- Sr TPM Product Security (Manhattan)
- Sr TPM Security Program Operations (Manhattan)
- Sr TPM Security Risk & M&A (Manhattan)
- Sr TPM Compute Firmware (Manhattan)
- Sr TPM Capacity Delivery (NJ/NY)
- Dev PM Data Center Development (NJ)

### Anthropic PM Cloud Partners — SKIP
- Report #487 — Score 2.2/5
- Despite "Remote-Friendly" tag, requires SF/Seattle office 2 days/week
- Marketing PM role, not TPM — 1/7 CS engaged

### Scan-History Growth
- Added 37 new entries to scan-history.tsv (lines 992-1028)
- 14 added to pipeline, 23 logged as skipped (location/domain)
- Anthropic: 16 new IDs tracked (13 SF-only, 1 London, 2 already in pipeline from pass 1)
- OpenAI: 6 new SF-only URLs logged
- Glean: 1 new CA-only URL logged

## Scan Technique Insight

**API-driven scan broke the "saturated" pattern.** For 5 consecutive scans, web search reported Big Tech/AI as "saturated — zero new evaluable URLs." Direct Greenhouse API calls to CoreWeave revealed 12 genuinely new TPM roles that web search never surfaced. Recommend integrating API calls as a standard scan step for all companies with Greenhouse boards.

## Pipeline State
- Pipeline entries pending evaluation: ~190+ (from Nov 13-Dec 2 scans)
- Tracker entries: 319 (after merge)
- Pipeline health: OK (1 known warning — Glean duplicate #108/#109)

## Evaluations Detail
- #487: Anthropic PM Cloud Partners → 2.2/5 SKIP (marketing role, SF/Seattle required)
- #488: CoreWeave Sr TPM → 4.4/5 PROCEED (6/7 CS, NJ, DCIM/asset migration)
- #489: CoreWeave Staff TPM Infra Maintenance → 4.5/5 **HIGH PRIORITY** (6/7 CS, CS-3 dominant, NJ, $177-237K)
- #490: CoreWeave TPM Engineering Excellence → 4.3/5 PROCEED (6/7 CS, CS-3 strong, NJ, CI/CD governance)
