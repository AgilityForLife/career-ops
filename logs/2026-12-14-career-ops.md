# Session Log — 2026-12-14 Daily Pipeline

**Trigger:** Scheduled task (Career-Ops Daily Pipeline)
**Start:** ~05:06 UTC
**Branch:** claude/magical-gauss-683lv3

## Scan Summary

- **Scope:** 29 tracked companies + 12 search queries + 2 Greenhouse API fetches
- **Gap since last scan:** 3 days (last: 2026-12-11)
- **Raw results:** ~100+ URLs from WebSearch
- **After dedup:** 9 genuinely new URLs (not in scan-history.tsv or applications.md)
- **Pipeline saturation:** HIGH — vast majority of results already tracked

## New URLs Found

| URL | Company | Title | Disposition |
|-----|---------|-------|-------------|
| Citi /104355808048 | Citi | PM Senior Lead FRTB/IMA SVP | Evaluated #524 — 2.9/5, FRTB specialization mismatch |
| ServiceNow /jbr0003844 | ServiceNow | Staff TPM GTM Readiness | SKIP — located in Costa Rica |
| ServiceNow /jbr0001632 | ServiceNow | TPM FDE Applied AI | SKIP — located in Dublin, Ireland |
| ServiceNow /jbr0004503 | ServiceNow | Unknown | CLOSED (404) |
| ServiceNow /jbr0003527 | ServiceNow | Sr Mgr Project/Program (IT) Mgmt | SKIP — IT management role, Santa Clara |
| Cognizant /00071473801 | Cognizant | Sr PM Core Systems Transformation | Evaluated #523 — 3.2/5, Princeton NJ, deadline ~12/25 |
| UHG /98919079408 | UnitedHealth | Agile Practitioner 2 | CLOSED (404) |
| Anthropic /5398328008 | Anthropic | Commercialization PM | SKIP — billing/payments ops domain |
| J&J /r-087862 | J&J | Sr PM Electrophysiology Neuro | CLOSED (404) |

## Evaluations Completed

| # | Company | Role | Score | Recommendation |
|---|---------|------|-------|----------------|
| 523 | Cognizant | Sr PM Core Systems Transformation | 3.2/5 | Borderline proceed — $140-150K NJ hybrid, CS-1+CS-5, no CS-2 |
| 524 | Citi | PM Senior Lead FRTB/IMA SVP | 2.9/5 | Do not apply — FRTB capital-markets specialization required |

## Prior Pending URLs Verified

- J&J Finance RTE r-072301 → CLOSED (404)
- Deloitte AI Technical Project Lead SFL 350679 → CLOSED (404)
- Tessera Labs Sr TPM → JD inaccessible via WebFetch (Ashby page didn't return content)

## Pipeline Status

- **Merge:** 14 entries added to applications.md (backlog from Dec 11 + Dec 14 evaluations)
- **Verify:** 0 errors, 2 pre-existing duplicate warnings
- **Total tracker entries:** 354

## Key Observations

1. **Pipeline deeply saturated** — 3-day scan gap produced only 9 new URLs across 29 companies and 12 search queries. Most job boards are returning the same listings.
2. **Attrition rate extremely high** — of 9 new URLs, only 1 was evaluable and active (Cognizant). 4 were 404/closed, 3 were location mismatches (Costa Rica, Dublin, Santa Clara), 1 was domain mismatch (Anthropic billing ops).
3. **ServiceNow new jbr format** — 3 new postings appeared with jbr-prefixed IDs (instead of 744000* format). All were outside NJ/NY or IT management roles.
4. **Citi FRTB program continues hiring** — both VP and SVP levels open, but requires deep capital-markets expertise not in profile.
5. **Cognizant Core Systems Transformation** is the only actionable new find — $140-150K in Princeton NJ, deadline Dec 25. Score of 3.2/5 is borderline.

## Supplemental Scan (Session 2)

A second automated session ran the full portal scan again, confirming extreme saturation. Additional new URLs found:

| URL | Company | Title | Disposition |
|-----|---------|-------|-------------|
| J&J /r-115107 | J&J | Senior Manager Transformation PMO Execution | Evaluated #523 (updated) — 3.3/5, Raritan NJ/remote, closing Dec 27 |
| GS /153184 | Goldman Sachs | Unknown role | Added to pipeline — verify |
| EY /1440728933 | EY | FS Tech Consulting Product Manager NYC | Added to pipeline — title mismatch concern |
| EY /1440729333 | EY | FS Tech Product OpModel Transformation Mgr NYC | Added to pipeline — Transformation angle interesting |
| GS /152137 | Goldman Sachs | Engineering Associate PM NYC | SKIP — Associate level (junior) |

### Additional Evaluations

| # | Company | Role | Score | Recommendation |
|---|---------|------|-------|----------------|
| 523 | J&J | Sr Manager Transformation PMO Execution | 3.3/5 | SECONDARY; APPLY w/ caveats — QA domain gap but strong regulated delivery fit. Closing Dec 27. |
| 524 | Anthropic | Commercialization Program Manager | 2.5/5 | DO NOT APPLY — billing/payments/commercial ops hard gap |
| 525 | Citi | Senior Markets Transformation PM IMA SVP | 2.8/5 | DO NOT APPLY — capital markets hard gap, closing Dec 15 |
| 526 | Cognizant | Senior PM Core Systems Transformation | 3.4/5 | SECONDARY; APPLY w/ caveats — Princeton NJ hybrid, MES domain mild gap. Closing Dec 25. |

### Session 3 — Continuation (context resumed)

Resumed from context break. Completed remaining work:

1. **Tessera Labs #521 UPDATED to 3.6/5** — JD found via a16z aggregator board (WebSearch). $170-250K remote US. Title near-exact match. Travel concern (sibling roles show up to 70%). Report updated with full evaluation.
2. **ServiceNow Sr Manager PM #525 evaluated at 3.1/5** — Santa Clara/Remote, $166-290K. CX design gap.
3. **Anthropic Commercialization PM #526 evaluated at 2.5/5** — billing/payments ops domain mismatch.
4. **J&J Transformation PMO #533 evaluated at 3.3/5** — Raritan NJ/Remote, $127-219K. QA leadership gap.
5. **EY Product Manager & OpModel Transformation** — both CLOSED (no longer available).
6. **Goldman Sachs #153184** — HTTP 500 error, unverifiable.
7. **Scan history updated:** 1,135 entries (from 1,034). 101 new dedup entries logged.
8. **Tracker:** 356 entries after merge (from 354).
9. **Pipeline health:** 0 errors, 2 pre-existing duplicate warnings.

### Action Items for Erick

1. **Tessera Labs #521** (3.6/5, Remote US, $170-250K) — **highest priority new find**. Title near-exact match. Check live Ashby posting for travel requirements.
2. **Cognizant Core Systems Transformation #527** (3.4/5, Princeton NJ, closing Dec 25) — good CS-1 match, worth applying
3. **J&J Transformation PMO #533** (3.3/5, Raritan NJ / remote, closing Dec 27) — worth considering if QA leadership can be framed via Sanofi experience
4. **EY CT Tech Activation PM #427** (3.8/5, Hoboken NJ, $167-301K) — RE-VERIFIED STILL ACTIVE. Rolling deadline. Already in tracker.
5. **Existing pipeline entries from Nov 2026** at 4.0+/5 still at "Evaluada" — higher-priority applications remain unacted on

### Session 4 — Old Pipeline Cleanup

Verified 37 unprocessed pipeline URLs from Nov 13-20 scans:
- **35 CLOSED** (404/removed/expired) — confirms 95%+ stale rate on 3-4 week old URLs
- **2 ACTIVE** (Deloitte Delivery Mgmt Engineer III & II) — evaluated and rejected (hands-on DevOps engineering roles)
- **1 RE-VERIFIED** (EY CT Tech Activation PM #427) — still active, already tracked at 3.8/5

#### Additional Evaluations

| # | Company | Role | Score | Recommendation |
|---|---------|------|-------|----------------|
| 533 | Deloitte | Delivery Mgmt Engineer III | 2.8/5 | REJECTED — hands-on DevOps engineering (Python, K8s, Terraform) with PM overlay; 50% travel |
| 534 | Deloitte | Delivery Mgmt Engineer II | 2.5/5 | REJECTED — same as above at lower seniority; $86-171K |
| 535 | EY | CT Tech Activation Program Manager (re-eval) | 3.4/5 | Duplicate of #427 (3.8/5) — already tracked |

#### Scan History Additions

Recorded 25+ additional closed URLs to scan-history.tsv covering:
- ServiceNow (5 URLs — all 404)
- Citi (4 URLs — all 404)
- UnitedHealth (5 URLs — all 404)
- J&J (5 URLs — all 404)
- Deloitte (4 URLs — 2 active, 2 closed)
- EY (3 URLs — 1 active [#427], 2 closed)
- JPMorgan (3 URLs — all closed)
- Real Chemistry, Xebia, MetLife, Bounteous (all closed)

### Final State

- **Total reports generated today:** 523-535 (13 reports from multiple sessions)
- **Active evaluable finds today:** 3 (Cognizant 3.2-3.4, J&J 3.3, EY 3.4 re-verified)
- **Re-verified still active:** EY CT Tech Activation PM #427 (3.8/5)
- **Scan-history entries today:** ~125+ new entries (closed + pipeline tracking)
- **Tracker entries:** 356 after merge
- **Pipeline health:** 0 errors, 2 pre-existing duplicate warnings
- **Confidence (1-10):** 8 — thorough scan and cleanup, pipeline deeply saturated

### Key Observations

1. **Pipeline saturation is now extreme** — 3-day scan gap produced only 1-2 genuinely new evaluable roles across 29+ companies and 12 search queries
2. **Old backlog is 100% dead** — every Nov 13-20 URL checked was closed except 2 Deloitte engineering roles (rejected on fit)
3. **Market signal:** Hiring continues at Citi (FRTB-focused), Cognizant (NJ), J&J (NJ pharma), EY (Hoboken) — but new postings are fewer and more specialized
4. **Best actionable opportunity:** Cognizant Core Systems Transformation (closing Dec 25) and J&J Transformation PMO (closing Dec 27) have near-term deadlines
5. **EY #427 remains open** with rolling deadline — higher priority than new finds at 3.8/5

### Recommendation

Prioritize applications in this order:
1. Any Nov pipeline entries still at "Evaluada" with 4.0+/5 scores
2. EY CT Tech Activation PM #427 (3.8/5, rolling, Hoboken NJ)
3. Tessera Labs #521 (3.6/5, remote, $170-250K — verify Ashby posting manually)
4. Cognizant Core Systems #527 (3.4/5, deadline Dec 25)
5. J&J Transformation PMO #523 (3.3/5, deadline Dec 27)
