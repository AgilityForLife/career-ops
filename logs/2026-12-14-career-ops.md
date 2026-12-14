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
4. **Existing pipeline entries from Nov 2026** at 4.0+/5 still at "Evaluada" — higher-priority applications remain unacted on
