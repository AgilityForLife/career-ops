# Career-Ops Daily Pipeline — 2027-01-01

## Summary
- **Scan type:** Full portal scan (12 search queries + 35 tracked companies)
- **Gap since last scan:** 15 days (last: 2026-12-17)
- **Raw results processed:** ~100+ WebSearch results across all portals
- **New scan-history entries:** 30 (total now: 1104)
- **New pipeline-worthy URLs:** 17
- **Evaluations this run:** 4 (Palantir #535, Anthropic GRC #561, Cognizant AI TPM #562, Cognizant Sr IT PM #564)
- **Closed/404:** 14 listings confirmed removed (70% closure rate due to holiday gap)
- **Unverified (JS rendering):** 3 (OpenAI PM Lead, Anthropic 4873583008, LaunchDarkly)

## New Pipeline Additions (17 URLs)

### HIGH PRIORITY
1. **OpenAI — Program Manager Lead — Remote US** — First remote PM Lead posting from OpenAI. Strong CS-1/CS-5 fit.
2. **J&J — Sr Program Manager AI Literacy & Adoption — NJ** — AI-adjacent, adoption framing maps directly to CS-6 positioning lock. Near-perfect archetype match.

### STANDARD PRIORITY
3. **Deloitte — Technical Program Manager (req 362365)** — New req, NJ/NY eligible
4. **Deloitte — Appian Product Delivery Mgmt Engineer III (req 368093)** — NJ/NY eligible
5. **ServiceNow — Staff TPM (jbr0004503)** — Unknown team, check remote eligibility
6. **ServiceNow — Sr Staff TPM Moveworks (744000151920039)** — Moveworks infrastructure portfolio
7. **UnitedHealth — Principal Technical PM — Remote** (22468116)
8. **UnitedHealth — Sr PM Enterprise Digital Product — Remote** (96037905024)
9. **UnitedHealth — Sr Program Manager — Remote** (22590122)
10. **UnitedHealth — Agile Practitioner 4 — Remote** (23012241) — New req ID
11. **UnitedHealth — PM Enterprise Imaging — Remote** (95004683184)
12. **UnitedHealth — Sr Principal Project PM — Remote** (21615121)
13. **Anthropic — TPM (unverified title, 4873583008)** — NYC eligible
14. **LaunchDarkly — Sr TPM — Oakland/Remote US**
15. **Palantir — TPM Security — NYC** (new posting, different from prior b5362bc1)
16. **Palantir — Finance Program Manager — NYC**
17. **Citi — Program Management Sr PM — NYC** (85780841120)

### LOGGED BUT FILTERED
- EY Supply Chain AI Procurement Tech Mgr — Hoboken (added to pipeline)
- Deloitte Sr Scrum Master roles — skipped (Tier-4 coaching cap)
- Deloitte Delivery Mgmt Engineer II — skipped (downlevel)
- UHG generic Sr PM roles — skipped (probable duplicates)
- UHG People Leader PM — skipped (management role, not IC)
- UHG Program Ops Lead Irvine — skipped (location)
- Citi Head of PM Wealth — skipped (overlevel)
- Citi IT Business Lead Analyst — skipped (title mismatch)
- EY Technology Deployment Analyst — skipped (title mismatch)
- Goldman Sachs Dallas roles — skipped (location)

## Portal Status
| Portal | Status | Notes |
|--------|--------|-------|
| Anthropic | Active | 1 new unverified role ID |
| ServiceNow | Active | 2 new roles |
| OpenAI | **NEW REMOTE** | First Remote US PM Lead posting |
| Deloitte | Active | 2 new pipeline-worthy reqs |
| EY | Active | 1 new Hoboken find |
| J&J | Active | 1 strong AI-adjacent find |
| UnitedHealth | Active | 5+ new remote PM/TPM reqs |
| Citi | Active | 1 new NYC Sr PM |
| Palantir | Active | 2 new NYC postings |
| LaunchDarkly | New | First appearance in scan |
| Goldman Sachs | Saturated | Only Dallas roles found |
| Cognizant | Saturated | Known roles only |
| Accenture | Saturated | Mid-level/past-deadline only |
| MetLife | Closed | Prior finds all 404/removed |
| Prudential | Closed | Prior finds all 404/closed |
| CoreWeave | Saturated | No new verified postings |

## Pipeline Integrity
- `verify-pipeline.mjs`: 0 errors, 2 pre-existing warnings (known duplicate entries #514/#515, #108/#109)
- No pending TSVs in batch/tracker-additions/
- Scan history: 1104 entries (was 1075)

## Evaluation Results

### Evaluated (4)
| # | Company | Role | Score | Recommendation |
|---|---------|------|-------|----------------|
| 535 | Palantir | TPM Security | 2.5/5 | SKIP — D.C. location, security domain gap, 2/7 CS |
| 561 | Anthropic | PM Security GRC | 3.2/5 | SECONDARY — GRC domain gap; $255K-$270K NYC; stretch |
| 562 | Cognizant | AI Technical PM | 3.5/5 | **PRIMARY — APPLY by Jan 31**; $140K-$155K Remote |
| 564 | Cognizant | Sr IT PM Agile Delivery | 3.3/5 | CONDITIONAL — 5/7 CS but comp floor $88.2K below min |

### Closed/404 (14)
J&J r-073160, Deloitte 362365, Deloitte 368093, ServiceNow jbr0004503, ServiceNow 744000151920039, UHG 22468116, UHG 96037905024, UHG 22590122, UHG 23012241, UHG 95004683184, UHG 21615121, Palantir Finance PM, Citi 85780841120, EY 1428855833

### Unverified — Manual Check Needed (3)
1. **OpenAI — Program Manager Lead Remote US** — WebFetch returned careers index (JS-rendered). **Verify manually — HIGH PRIORITY if still active.**
2. **Anthropic 4873583008** — Greenhouse listing page returned. Title unknown.
3. **LaunchDarkly Sr TPM** — Greenhouse listing returned. Not in visible openings list — likely closed.

## Action Items
1. **URGENT:** Apply to Cognizant AI TPM (#562) before Jan 31 deadline — $140K-$155K Remote, strong cert match
2. **Verify manually:** OpenAI PM Lead Remote US — could be highest-priority find if still active
3. **Consider:** Anthropic Security GRC (#561) if GRC domain gap is bridgeable
4. **Conditional:** Cognizant Sr IT PM (#564) only if comp negotiable to $120K+
5. Process backlog of ~40+ pending URLs from prior scans (Nov 2026) still in pipeline.md
