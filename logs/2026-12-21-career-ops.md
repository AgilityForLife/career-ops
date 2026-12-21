# Career-Ops Daily Pipeline — 2026-12-21

**Run type:** Automated scheduled scan
**Start:** 2026-12-21 ~05:06 UTC
**Branch:** claude/magical-gauss-16r2qu
**Gap since last scan:** 4 days (2026-12-17)

## Scan Summary

| Metric | Value |
|--------|-------|
| Companies scanned | 35+ tracked + 12 search queries |
| Raw results processed | ~300+ across all portals |
| New URLs logged to scan-history | 32 |
| Pipeline-worthy URLs added | 19 |
| Reports generated | 21 (reports 535-555) |
| Tracker entries added/updated | 17 added, 2 updated, 1 skipped |
| Pipeline health | 0 errors, 2 warnings (pre-existing) |

## Best New Find

**#550 NinjaOne — TPM, Cloud Infrastructure & Migration — 4.2/5 PRIMARY**
- Remote (NJ/NY eligible), $150-225K base + equity
- 6/7 Core Strengths engaged (CS-1/2/3/4/5/7)
- Cloud migration from AWS to multi-cloud = direct CS-2/CS-3 match
- Gap: requires specific SaaS cloud migration ownership experience
- Blocker: U.S. citizenship/LPR required (FedRAMP)

## Other Notable Findings

| # | Company | Role | Score | Notes |
|---|---------|------|-------|-------|
| 545 | Google | TPM Lead, Tech Risk Engineering | 3.7/5 | NYC; unverified (needs Playwright) |
| 542 | Google | TPM, Data & Analytics | 3.6/5 | NYC; unverified |
| 538 | UnitedHealth | Director, Technical Project Management | 3.6/5 | Remote; UHG 404 pattern |
| 549 | PwC | PMO Program Management Manager | 3.5/5 | NYC; domain blocked |
| 555 | Citi | PM Lead, Markets | 3.5/5 | NYC $171-250K; 404 |
| 536 | OpenAI | Manager, Delivery Leads NYC | 3.5/5 | NYC $302-335K; people-mgmt gap |
| 552 | Goldman Sachs | Compliance Remediation PM VP | 3.3/5 | NYC; GS 500 error |

## Closed/Unavailable

- Citi PM Lead Markets — 404
- All 4 UnitedHealth roles — 404 (known pattern)
- Amazon TPM Q Customer Success — closed
- Deloitte (2 roles) — 404
- Cognizant Delivery Lead NJ — 404
- Accenture — empty page (closed)

## Unverifiable (batch mode)

- 6 Google roles — require JS rendering
- 2 PwC roles — domain blocked (pwc.recsolu.com)
- Goldman Sachs — HTTP 500

## Data Integrity Fixes

- Fixed duplicate numbering: reports 535/536 had both OpenAI and Citi/GS entries
- Renumbered Citi → 555, PwC Strategist → 553, Deloitte → 554, GS → 552
- Pipeline verify: 0 errors, 2 pre-existing warnings (UHG #514/#515, Glean #108/#109)

## Pass 2 (post-context-compaction)

Continued portal scan after context compaction. Ran Anthropic Greenhouse API (724 jobs, 6 offset calls), Glean API (112 jobs), plus WebSearch for CoreWeave, ServiceNow, Citi, EY, Deloitte, J&J, JPMorgan, UnitedHealth, Google, Lever, Ashby portals.

| Metric | Value |
|--------|-------|
| New URLs logged to scan-history | 14 (1134 total) |
| Pipeline-worthy URLs added | 3 |
| Reports generated | 3 (#556-558) |
| Tracker entries | 1 updated (#157 Anthropic Billing 3.1→3.4), 1 skipped (#155 Enterprise Readiness already 4.0), 1 added (#558 J&J) |

### Pass 2 Evaluations

| # | Company | Role | Score | Label |
|---|---------|------|-------|-------|
| 557 | Anthropic | TPM, Enterprise Readiness | 3.7/5 | SECONDARY (high) — $365K-$435K; CS-7 regulated industries (FS/healthcare/public sector) |
| 556 | Anthropic | TPM, Billing | 3.4/5 | SECONDARY — $290K-$365K; billing domain gap |
| 558 | J&J | Enterprise Coach | 2.5/5 | SKIP — requires 3yr Digital Product Manager experience |

## Closed/Not Found (Pass 3)

Verified 3 remaining pipeline URLs — all closed:
- Accenture (id=14617209) — empty results page, posting removed
- Deloitte Technical SM/PM/BA Remote (req 65324) — 404
- Cognizant Sr Consulting Mgr Delivery Lead NJ (00070746661) — 404

## Actions for Candidate

1. **Apply to NinjaOne #550** (4.2/5) — verify citizenship/LPR, generate Technical PM resume
2. **Verify Google roles** via careers.google.com — especially #545 (3.7/5)
3. **Consider Anthropic TPM Enterprise Readiness** (#557/existing #155, 3.7-4.0/5) — $365K-$435K, strongest CS-7 regulated-industries match among all Anthropic roles
4. **Verify PwC roles** via jobs.us.pwc.com — #549 (3.5/5)
5. **Review OpenAI #535/#536** — strong comp but customer-facing delivery gaps
6. **Search query refresh needed** — all 12 queries fully saturated for 3+ consecutive scans

---

## Session Log

### Session: career-ops daily run

- **Objective:** Execute job scan, evaluation, and application prep pipeline
- **Execution Summary:**
  - Portals scanned: 35+ tracked companies + 12 search queries (4 parallel scan agents)
  - New jobs found: ~60 raw URLs logged to scan-history (1134 total entries)
  - Jobs evaluated: 22 reports generated (reports 536-558)
  - Applications prepared: 0 (all held for candidate review)
  - Primary roles: 1 (NinjaOne #550, 4.2/5)
  - Secondary roles: 8 (Google #545 3.7, Anthropic #557 3.7, UnitedHealth #538 3.6, Google #542 3.6, PwC #549 3.5, OpenAI #536 3.5, Citi #555 3.5, Anthropic #556 3.4)
  - Rejected/SKIP: 13 (closed postings, low scores, or location mismatches)

- **Key Decisions:**
  - Used 4 parallel fork agents to cover all portals concurrently
  - Marked 9+ postings as closed (404s) rather than generating reports for dead links
  - Re-evaluated Anthropic roles against updated JDs (#556 Billing 3.4, #557 Enterprise Readiness 3.7)
  - J&J Enterprise Coach (#558) marked SKIP due to 3yr Digital Product Manager requirement

- **What Worked:**
  - Parallel scanning significantly reduced total wall-clock time
  - Dedup via scan-history.tsv prevented reprocessing ~1000+ previously seen URLs
  - Greenhouse API direct fetch gave clean JD extraction for Anthropic roles

- **What Failed:**
  - 6 Google roles unverifiable without Playwright (JS-rendered pages)
  - PwC domain (pwc.recsolu.com) blocks automated fetch
  - Goldman Sachs careers API returning HTTP 500
  - 7+ postings returned 404 (UnitedHealth, Deloitte, Cognizant, Citi, Amazon)

- **Friction:**
  - Context compaction mid-run required re-loading state
  - Report numbering collisions from parallel agents needed manual renumbering

- **Missing Context:**
  - Playwright browser access would verify Google/PwC roles
  - UnitedHealth career site consistently returns 404 for valid job IDs

- **What To Do Differently:**
  - Add Playwright verification pass for high-score unverified roles
  - Consider WebSearch fallback specifically for Google careers JS pages

- **Reusable Insight:**
  - 4-agent parallel scan pattern works well; each agent should track its own number range to avoid collisions

- **Top Mistake:**
  - Report number collision between agents (550 assigned twice) — fixable but adds merge complexity

- **Top Improvement Opportunity:**
  - Pre-assign number ranges to each parallel agent to eliminate collision risk
