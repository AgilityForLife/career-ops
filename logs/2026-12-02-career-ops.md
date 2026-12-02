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

## Continuation Session (Pass 2)

### Financial Services Deep Scan
- **Citi:** 3 new URLs found, all 3 confirmed closed (404)
- **Goldman Sachs:** 5 new URLs found — higher.gs.com requires JS rendering, can't verify via WebFetch. Need manual browser check.
  - PM GBM Electronic Trading ($130-250K) — /roles/181778
  - 2x Engineering Associate PM — /roles/179775, /roles/152137
  - Implementation PM Compliance Remediation VP — /roles/140990
  - PM TBD — /roles/152916
- **MetLife:** 1 new URL (Sr Project Lead Control Functions NYC) — confirmed closed (removed Jan 2026)

### Full Coverage Verification (All Groups)
Ran web searches for all 32 tracked companies + 12 search queries. Results: 100% saturation confirmed across Big Tech/AI, Consulting/Gov, Healthcare/Pharma, and all portals.yml queries. Zero new URLs beyond what prior session and Financial Services deep scan found.

### Closure Audit: 20 Pipeline URLs Confirmed Closed
| Company | Count | Details |
|---------|-------|---------|
| Citi | 5 | PM Lead, Head PM Director, IT Lead, TPM AI Agents SVP, AI Digital Sr PM SVP |
| MetLife | 4 | Principal RTE, Agile Enablement Lead, Principal Tech PM, Director Agile Portfolio |
| CoreWeave | 1 | TPM Enterprise Readiness |
| EY | 1 | Service Delivery Manager Hoboken |
| SuccessKPI | 1 | Sr Technical Program Director |
| Prudential | 1 | Lead TPM Newark |
| ServiceNow | 1 | Principal TPM Strategic PM |
| Cognizant | 1 | Sr TPM/Delivery Manager JC (was HIGH PRIORITY) |
| J&J | 1 | Sr Manager RTE (was HIGH PRIORITY, CS-6) |
| Dice | 2 | PM CDAO JC, Agile PM/SM Digital Transformation |

## Pipeline Cleanup
- **20 URLs confirmed closed** and marked in pipeline.md (Citi 5, MetLife 4, CoreWeave 1, EY 1, SuccessKPI 1, Prudential 1, ServiceNow 1, Cognizant 1, J&J 1, Dice 2)
- **7 URLs marked as evaluated** (#484-490)
- **2 new J&J URLs added** (Transcend Process Manager OTC + GTS — likely weak CS fit)
- Pipeline health: OK (0 errors, 1 pre-existing warning)

## Final Statistics
- **New URLs found this scan:** 40 total (38 from web+API + 2 J&J)
- **Evaluations completed:** 7 reports (#484-490)
- **Strong fits (4.0+):** 3 — all CoreWeave NJ-based TPM roles
- **Moderate fits (3.0-3.9):** 1 — Anthropic Commercialization PM
- **Skips (<3.0):** 3 — Anthropic AI Outcomes Mgr, Customer PM Exec Briefings, PM Cloud Partners
- **URLs closed on verification:** 20
- **Pipeline entries remaining:** ~170+ pending evaluation
- **Tracker total:** 319 entries

### Action Items
1. **APPLY: CoreWeave #489** — Staff TPM Infra Maintenance, Livingston NJ, $177-237K, 4.5/5
2. **Review: CoreWeave #488, #490** — Sr TPM and TPM Engineering Excellence, both 4.3-4.4/5
3. **Evaluate: 9 remaining CoreWeave roles** still in pipeline (Sr TPM Security cluster + Capacity Delivery + Dev PM)
4. **Manual verify: Goldman Sachs 5 URLs** — need browser access to higher.gs.com
5. **Consider: Pipeline cleanup** — bulk-close stale URLs older than 30 days to reduce noise
6. **Reconfigure Merck portal** — 7+ consecutive scans with zero ATS results
