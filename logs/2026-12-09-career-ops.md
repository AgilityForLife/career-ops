### Session: career-ops daily run — 2026-12-09

- Objective:
  Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 12 search queries across ServiceNow, Citi, Deloitte, EY, UnitedHealth, J&J, Goldman Sachs, general aggregators
  - New jobs found: 12 genuinely new URL IDs identified (ServiceNow ×2, Citi ×1, Deloitte ×1, UnitedHealth ×2, EY ×4, J&J ×2)
  - Jobs evaluated: 3 (only 3 live postings from entire pipeline backlog + fresh searches)
  - Applications prepared: 0 (PDFs not generated — no Playwright in batch mode)
  - Primary roles: 1 (Citi PM Senior Lead — 4.0/5)
  - Secondary roles: 2 (Citi TPM Applied AI — 3.8/5, EY PM Hoboken — 3.4/5)
  - Rejected: 0

- Evaluations:
  - #484: Citi TPM Applied AI & Agents, SVP — NYC Hybrid — $192K-$288K — 3.8/5 SECONDARY
  - #485: EY Program Manager CT Tech Activation — Hoboken NJ — $139K-$313K — 3.4/5 SECONDARY
  - #486: Citi Program Management Senior Lead — NYC Hybrid — $203K-$240K — 4.0/5 PRIMARY (updated existing entry #452 from 3.4→4.0)

- Key Decisions:
  - Prioritized processing live postings over stale backlog. After discovering ~95% of Nov 13-26 pending URLs are expired (404/closed), shifted to fresh searches.
  - Classified Citi TPM AI as SECONDARY despite strong CS engagement (4 CS) due to material AI/ML technical literacy gap.
  - Upgraded Citi PM Senior Lead from prior 3.4 to 4.0 based on detailed evaluation showing strong data governance, regulatory transformation, and executive reporting match.
  - Skipped ServiceNow Staff TPM JBR0003844 — location is Costa Rica, not US.

- What Worked:
  - Fresh December 2026 searches uncovered the Citi TPM AI repost (102161077472) that replaced the expired version.
  - Cross-referencing scan-history.tsv dedup prevented re-adding known URLs.
  - Merge script correctly handled the score upgrade for Citi PM Senior Lead.

- What Failed:
  - ~95% of the pipeline backlog (90+ URLs from Nov 13-26) is expired. This is a critical pipeline staleness problem. URLs from just 2-3 weeks ago are already 404.
  - Multiple entire company portals returned 404 for all URLs: J&J (all 7+ URLs), Deloitte (all 10+ URLs), UnitedHealth (all 10+ URLs), Cognizant, Palantir, Softrams, Altarum.
  - Only EY and Citi had any live postings from the backlog.

- Friction:
  - WebFetch 404 rate was extremely high (~95%), wasting many API calls on dead URLs.
  - Pipeline backlog accumulated without processing, allowing mass expiration.
  - Some company career portals (Goldman Sachs, Anthropic) don't expose JDs to WebFetch.

- Missing Context:
  - Exact posting dates for pipeline URLs would help prioritize freshest listings.
  - Knowledge of typical posting lifespan per company (Deloitte URLs seem to expire fastest).

- What To Do Differently:
  - Process pipeline URLs within 7 days of discovery — the 2-3 week backlog is too stale.
  - Add timestamp metadata to pipeline entries to enable age-based prioritization.
  - Consider daily or every-3-day scan cadence instead of weekly to catch postings before they expire.
  - Focus scan effort on company career sites with longest posting durations.

- Reusable Insight:
  - Job posting half-life is approximately 10-14 days for most ATS platforms. Pipeline entries older than 2 weeks should be assumed stale and verified before evaluation.

- Top Mistake:
  - Not processing the high-priority pipeline entries sooner. The J&J RTE role (CS-6 match!) and Cognizant Sr TPM (local NJ, strong CS-1/CS-5) were both excellent fits that expired before evaluation.

- Top Improvement Opportunity:
  - Implement a pipeline freshness check as the first step of every daily run: batch-verify all Pending URLs for liveness before spending time on evaluations. Mark expired ones immediately. This would save significant time and prevent evaluating dead links.

## Portal Scan
- Portals scanned: 12 search queries + 30 tracked companies
- New jobs detected: 12 new URL IDs (not all fetchable with full URLs from search results)
- Duplicates filtered: Most search results were already in scan-history.tsv
- Any anomalies: Massive pipeline staleness — ~95% of Nov 13-26 backlog expired

## Batch Summary
- Total processed: 3 evaluations
- Strong fits: 1 (Citi PM Senior Lead — 4.0/5)
- Weak fits: 1 (EY PM Hoboken — 3.4/5)
- Unclear roles: 0
- Patterns noticed: Citi actively reposting AI TPM roles; EY posting fresh Hoboken PM roles in December; most other companies' November postings have cycled off

## Resume Decision
- Resume used: Technical PM resume recommended for all 3 roles
- Reason: All 3 roles are program management focused, not Agile coaching. Financial Services hiring context for Citi roles.
- Any ambiguity: None
- Missing data from cv.md: None

## Final State
- Total outputs: 3 reports, 3 TSV entries, pipeline updated, scan history updated
- Reports generated: 484, 485, 486
- Applications prepared: 0 (evaluation-only run, no PDFs generated)
- Any failed steps: None
- Any skipped steps: PDF generation (no Playwright in batch mode)
- Confidence (1–10): 7 — evaluations are solid but limited by massive pipeline staleness
