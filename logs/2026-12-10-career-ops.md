### Session: career-ops daily run — 2026-12-10

- Objective:
  Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 32 tracked companies + 12 search queries (full coverage via 4 parallel agents)
  - New jobs found: 7 new pipeline URLs (3 UHG Remote, 1 Goldman Sachs NYC, 1 Citi NYC repost, 1 J&J NJ, 1 Anthropic)
  - Jobs evaluated: 6 (#484 Citi 4.3/5, #485 Anthropic 3.4/5, #486 Deloitte 3.3/5, #487 OpenAI 2.8/5, #488 Palantir 2.5/5, #489 Goldman Sachs 2.8/5)
  - Applications prepared: 0 (evaluation only — safety rule)
  - Primary roles: 1 (Citi TPM Applied AI & Agents SVP — 4.3/5)
  - Secondary roles: 2 (Anthropic TPM Compute 3.4/5, Deloitte PMO Ops 3.3/5)
  - Rejected: 3 (OpenAI Security PM 2.8/5, Goldman Sachs VP Change Mgmt 2.8/5, Palantir TPM DC 2.5/5)

- Key Decisions:
  - Ran 4 parallel scan agents for full portal coverage despite 14-day gap since last scan
  - Evaluated Goldman Sachs despite "Change Management" title — confirmed PM-equivalent but finance domain is hard gap
  - Marked 4 URLs as 404 (3 UHG, 1 J&J) rather than leaving pending indefinitely
  - Re-evaluated existing Anthropic entry (#159) from 2.8 to 3.4 instead of creating duplicate
  - Scored Citi TPM AI & Agents as HIGH PRIORITY (4.3/5, 6/7 CS engaged, $192-288K)

- What Worked:
  - Parallel agent scanning completed full portal coverage in ~15 minutes
  - Dedup against 1,000+ scan-history entries prevented redundant processing
  - Report numbering resolved correctly (484-489 sequential)
  - Pipeline merge and verify scripts ran cleanly (0 errors, 1 pre-existing warning)
  - Citi TPM AI & Agents identified as highest-priority role of the batch

- What Failed:
  - UHG URLs consistently 404 — recurring pattern across 6+ scans; career site may require Playwright
  - J&J DePuy Synthes role 404'd before evaluation (r-084489 likely closed)
  - 14-day scan gap caused ~50 pending URLs to expire before evaluation
  - ServiceNow and J&J career sites blocking proxy IP (403)

- Friction:
  - Report numbering collision between parallel agents (two #484s) — required manual renumbering
  - Merge script fuzzy dedup initially blocked Anthropic entry
  - UHG, J&J, ServiceNow career sites block WebFetch; need Playwright for reliable access

- Missing Context:
  - UHG job descriptions for 3 potentially high-fit remote roles (all 404'd)
  - J&J DePuy Synthes role details (404'd before evaluation)
  - Whether Citi 102161077472 is a true repost of 102042992832 or a new req

- What To Do Differently:
  - Scan every 3-5 days maximum to prevent URL expiration
  - Use Playwright for UHG, J&J, and ServiceNow URLs instead of WebFetch
  - Assign sequential report numbers from central counter before dispatching to parallel agents
  - Prioritize evaluating new URLs immediately rather than batching over 2 weeks

- Reusable Insight:
  - Financial services roles (Goldman Sachs GBM) requiring "finance industry experience" are effectively unreachable from insurance/pharma background — deprioritize GBM-specific roles in future scans
  - Career site URLs have a ~7-10 day active window on average; scanning bi-weekly loses 60%+ of opportunities

- Top Mistake:
  - 14-day scan gap — lost access to potentially high-fit UHG roles that 404'd

- Top Improvement Opportunity:
  - Increase scan frequency to every 3-5 days; add Playwright fallback for 403/404-blocked career sites (UHG, J&J, ServiceNow)
