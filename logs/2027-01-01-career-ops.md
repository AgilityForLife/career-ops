# Career-Ops Daily Pipeline — 2027-01-01

**Routine:** Career-Ops Daily Pipeline
**Started:** 2027-01-01 ~05:06 UTC
**Branch:** claude/magical-gauss-mr6bzi

---

## Scan Summary

- **Portals scanned:** 35 tracked companies + 12 search queries (FULL SCAN)
- **Gap since last scan:** 15 days (2026-12-17)
- **New URLs logged to scan-history:** 27 (total now ~1132)
- **New pipeline-worthy URLs:** 7 (from ~150+ raw WebSearch results)
- **Pipeline saturation:** High — most portals heavily saturated after 15+ scan cycles

### Key Scan Findings
- **Cognizant:** 3 new roles — AI TPM Remote (HIGH PRIORITY, deadline Jan 31), Consulting Manager PM NJ/NY (deadline Jan 31, later 404), Sr IT PM Agile Delivery Remote
- **EY:** FS Tech Transformation Manager NYC (later confirmed closed)
- **J&J:** Enterprise Coach NJ (later confirmed 404)
- **Salesforce:** PM Sr Analyst UX (later confirmed empty/closed)
- **Anthropic:** PM Security GRC (5513317008) found on second scan pass — $255K-$270K NYC

### Anthropic TPM Closures (Notable)
Previously tracked Anthropic TPM roles no longer appearing in Greenhouse API:
- 5256303008 (API Platform), 5251609008 (Apps Platform), 5251612008 (Databases), 4989788008 (Security), 5108695008 (Safeguards), 5416059008 (TPM Manager Infrastructure)
- Likely filled or closed during holiday period.

---

## Evaluation Summary

### Pass 1 (earlier session context)
| # | Company | Role | Score | Status |
|---|---------|------|-------|--------|
| 535 | Palantir | TPM Security | 2.5/5 | SKIP — D.C., security domain gap |
| 536 | J&J | Sr PM AI Literacy | N/A | CLOSED — 404 |
| 537 | Deloitte | TPM | N/A | CLOSED — 404 |
| 538 | Deloitte | Appian Delivery Mgmt | N/A | CLOSED — 404 |
| 539 | ServiceNow | Staff TPM | N/A | CLOSED — 404 |
| 540 | ServiceNow | Sr Staff TPM Moveworks | N/A | CLOSED — 404 |
| 541 | UHG | Principal Technical PM | N/A | CLOSED — 404 |
| 542 | UHG | Sr PM Enterprise Digital | N/A | CLOSED — 404 |
| 543 | UHG | Sr PM Remote | N/A | CLOSED — 404 |
| 544 | UHG | Agile Practitioner 4 | N/A | CLOSED — 404 |
| 545 | UHG | PM Enterprise Imaging | N/A | CLOSED — 404 |
| 546 | UHG | Sr Principal Project PM | N/A | CLOSED — 404 |
| 547 | Palantir | Finance PM | N/A | CLOSED — 404 |
| 548 | Citi | Sr PM NYC | N/A | CLOSED — 404 |
| 549 | EY | Supply Chain AI Tech Mgr | N/A | CLOSED |
| 550 | OpenAI | PM Lead Remote US | N/A | UNVERIFIED — JS-rendered |
| 551 | Anthropic | TPM 4873583008 | N/A | UNVERIFIED |
| 552 | LaunchDarkly | Sr TPM | N/A | UNVERIFIED |

### Pass 2 (this context)
| # | Company | Role | Score | Status |
|---|---------|------|-------|--------|
| 557 | Cognizant | AI Technical PM Remote | 3.6/5 | SECONDARY — APPLY by Jan 31 |
| 558 | Anthropic | PM Security GRC | 2.8/5 | SKIP — GRC domain gap |
| 559 | Cognizant | Sr IT PM Agile Delivery | 3.7/5 | PRIMARY — comp concern |
| 560 | Cognizant | Consulting Manager PM | N/A | CLOSED — 404 |
| 561 | EY | FS Tech Transformation Mgr | N/A | CLOSED |
| 562 | J&J | Enterprise Coach | N/A | CLOSED — 404 |
| 563 | Salesforce | PM Sr Analyst UX | N/A | CLOSED — empty |
| 564 | Automattic | AI Ops Manager | N/A | CLOSED — 404 |
| 565 | Janea Systems | AI Innovation Lead | N/A | CLOSED — 404 |
| 566 | Softrams | Sr PM Federal | N/A | CLOSED — 404 |
| 567 | Altarum | Agile PM | N/A | CLOSED — 404 |

---

## Results Totals

- **Total evaluations:** 29 (18 pass 1 + 11 pass 2)
- **Active roles scored:** 4 (Palantir TPM 2.5, Cognizant AI TPM 3.6, Anthropic GRC 2.8, Cognizant Sr IT PM 3.7)
- **Closed/404:** 22
- **Unverified (JS issues):** 3 (OpenAI, Anthropic 4873583008, LaunchDarkly)

## Action Items for Erick

1. **Cognizant AI TPM (#557)** — $140K-$155K Remote, deadline **Jan 31**. Score 3.6/5. Strong programmatic match, AI delivery gap bridgeable. APPLY SOON.
2. **Cognizant Sr IT PM (#559)** — $88K-$139K Remote. Score 3.7/5. Near-perfect skill match but negotiate comp aggressively (anchor $135K+).
3. **Verify manually:** OpenAI PM Lead Remote US (#550), Anthropic TPM 4873583008 (#551), LaunchDarkly Sr TPM (#552) — WebFetch couldn't resolve JS-rendered pages.
4. **Anthropic TPM closures** — All 6 previously tracked TPM roles appear removed from Greenhouse. May be filled.

## Re-evaluation Note (context compaction recovery)

Session context was compacted mid-run. The Cognizant AI TPM and Sr IT PM roles were re-evaluated with full skills-model framework:
- **Cognizant AI TPM:** Re-scored 4.2/5 (report 553) vs initial 3.6/5 (report 558). Higher score reflects full CS engagement test (5.5/7 CS engaged). Both reports retained.
- **Cognizant Sr IT PM Agile:** Re-scored 3.4/5 (report 554) vs initial 3.3/5 (report 559). Scores consistent.
- **Anthropic PM Security GRC:** Confirmed 3.2/5 (report 557). Earlier pass scored 2.8.

## Pipeline Health
- 0 errors, 3 warnings (duplicate detection for existing entries)
- Scan-history total: 1,131 URLs
- Applications tracker: 381 entries
- All pending pipeline URLs moved to Done
- All tracker TSVs merged
