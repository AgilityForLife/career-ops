# Career-Ops Daily Pipeline — 2026-12-25

**Triggered:** 2026-12-25 05:06 UTC (automated scheduled task)
**Branch:** claude/magical-gauss-1rl2b7

---

## Scan Summary

- **Search queries run:** 12 portal queries + 35 tracked companies
- **Gap since last scan:** 8 days (last: 2026-12-17)
- **Total URLs scanned:** ~200+ across all sources
- **New URLs added to scan-history:** 19 entries (1074 → 1145)
- **New pipeline entries:** 5 (3 closed on verification, 1 false positive, 1 evaluated)

## New Finds

### Evaluated
| # | Company | Role | Score | Location | Comp | Status |
|---|---------|------|-------|----------|------|--------|
| 535 | Cognizant | AI Technical Program Manager – Remote | 3.7/5 | Remote US | $140-155K | **APPLY** — CS-1 strong, all preferred certs match |
| 536 | J&J | Sr Manager Transformation PMO Execution | 2.8/5 | Remote/NJ | $127-218.5K | SKIP — QA med device gap, deadline Dec 27 |

### Closed on Verification
- J&J r-115914 (Enterprise Coach, NJ) — 404
- J&J r-072329 (Transcend Process Manager, Titusville NJ) — 404

### Skipped
- Anthropic 5042159008 — false positive (listings index page)
- Cognizant 00071400861 — Sr Agile PM, Eden Prairie MN (out of geo, closed today)
- Citi 104928525984 — PM Lead VP, Getzville NY (out of geo, near Buffalo)
- Google: 6 TPM roles — skipped (4-day onsite policy)
- Amazon: 3 TPM roles — skipped (location unconfirmed, likely onsite)
- Palantir 842d6bc5 — Deployment Strategist, Colorado Springs (out of geo)
- Dice 79d1a428 — TPM, Mt Laurel NJ (onsite)

## Saturated Companies (no new finds)
CoreWeave, OpenAI, Palantir, Goldman Sachs, Prudential, UnitedHealth, Merck, MetLife (aggregator mirrors only)

## Company Scan Results
| Company Group | New URLs | Notes |
|---------------|----------|-------|
| Financial Services | 1 new (Citi, out of geo) | J&J: 2 closed. Others: saturated |
| Big Tech | 9 new (Google/Amazon, mostly onsite) | CoreWeave/OpenAI/Palantir: saturated |
| Consulting/Gov | 2 new (Accenture unverified) | Deloitte/Booz Allen/Cognizant: mostly known |
| AI Companies | 1 false positive (Anthropic) | Anthropic/Glean: board-level only |
| Portal Searches | 0 new (all previously seen) | Greenhouse/Lever/Ashby/Dice: saturated |

## Pipeline Health
- Merge: ✅ +3 added (#536, #537, #538), 1 updated (#535 score 3.6→3.7), 2 skipped
- Verify: 🟡 0 errors, 3 warnings (known duplicate pairs)
- Total tracker entries: 356

## Extended Evaluation (Pass 2)

Anthropic Greenhouse API deep scan found 4 additional NYC-eligible roles:

| # | Company | Role | Score | Location | Comp | Status |
|---|---------|------|-------|----------|------|--------|
| 539 | Anthropic | TPM, Billing | 3.3/5 | SF/NYC | $290-365K | SECONDARY — billing domain gap |
| 540 | Anthropic | TPM, Enterprise Readiness | 3.8/5 | SF/NYC | $365-435K | PRIMARY — re-eval of #155 (4.0/5), still top target |
| 537 | Anthropic | PM, Security GRC | 3.2/5 | NYC/SF/SEA/DC | $255-270K | SECONDARY — GRC ops focus |

Also scanned: JPMorgan, Citi, Deloitte, Accenture, Cognizant, Prudential, MetLife, Merck, UnitedHealth, EY, Booz Allen/Leidos/SAIC. All fully saturated.

## Cleanup (Consolidation Pass)
- Removed duplicate report files: 535-cognizant-ai-tpm-remote, 538-cognizant-ai-tpm-remote
- Removed duplicate tracker entry #538 (same Cognizant role as #535)
- Added missing #540 (Anthropic Enterprise Readiness) to applications.md
- Final verify-pipeline.mjs: 0 errors, 2 warnings (pre-existing UHG/Glean duplicates)
- Final tracker: 357 entries, last #540

## Notes
- Christmas Day run — most portals quiet, minimal fresh postings
- 8-day scan gap covered without missing actionable opportunities
- **Top priority:** Anthropic TPM Enterprise Readiness (#540, 3.8/5) — still open, RECOMMEND APPLICATION
- Cognizant AI TPM (#535, 3.7/5) is the second-best find — APPLY recommended, deadline 2027-01-31
- J&J Transformation PMO (#536, 2.8/5) — SKIP, QA domain gap + near deadline
- Remaining pending URLs: Myriad360 x2, PwC, EY x2, Amazon x2, Cprime, Cognizant Sr Agile PM
- Next scan recommended in 3-4 days (2026-12-28 or 2026-12-29)

## Session Retrospective

- What Worked: Parallel 4-agent scan completed all portals in ~13 min; Anthropic deep scan surfaced 3 new roles
- What Failed: Duplicate Cognizant evaluation across agents; #540 missed from tracker on first pass
- Friction: Christmas holiday freeze, JPMorgan aggregator-only links
- Top Mistake: No pre-evaluation dedup between parallel agents
- Top Improvement: Add dedup coordination stage before distributing evaluation work
- Reusable Insight: Anthropic Enterprise Readiness is first role with strong CS-7 (regulated compliance) alignment — prioritize over other Anthropic TPM roles
