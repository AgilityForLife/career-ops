### Session: career-ops daily run

- Objective:
  Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 32 tracked companies + 12 search queries + Anthropic/Glean Greenhouse API
  - New jobs found: 20 genuinely new URLs (16 Anthropic, 2 Glean, 1 Citi, 1 Anthropic SF-only skipped)
  - Jobs evaluated: 8 (6 full reports + 2 quick rejections)
  - Applications prepared: 0 (all PREPARE ONLY or SKIP — no strong enough fit for immediate application)
  - Primary roles: 0
  - Secondary roles: 5 (Anthropic Life Sciences 3.7, Citi Applied AI 3.6, Anthropic SOX 3.5, Anthropic Enterprise Readiness 3.5, Anthropic Agent Safety 3.0)
  - Rejected: 3 (Anthropic Corporate Engineering 3.0 SKIP, Cloud Partners 2.2, Commercialization PM 2.8)

- Key Decisions:
  - Prioritized Anthropic API scan over individual company WebSearch because Anthropic had 16 new TPM roles (massive hiring wave)
  - Skipped SF-only roles (Workforce Transformation PM) per location filter
  - Skipped Mountain View-only Glean roles per location filter
  - Evaluated top 8 roles by CS engagement score, deferred 10 pending roles for next run
  - Merge-tracker correctly skipped Citi (#433 existing 4.0+) and Anthropic Enterprise Readiness (#155 existing 4.0+) — these are re-posts or similar roles already scored higher

- What Worked:
  - Greenhouse API pagination captured all 16 new Anthropic TPM roles in one pass
  - Scan-history dedup effectively filtered ~200+ known results
  - CS Engagement Test scoring consistently identified best-fit roles
  - Merge-tracker dedup prevented duplicate entries for Citi and Anthropic Enterprise Readiness

- What Failed:
  - WebSearch site: filters not reliably enforced (IBM, ServiceNow, Salesforce all returned aggregator mirrors)
  - Could not spawn fork agents (depth limit 1) — had to run all scans serially, reducing throughput

- Friction:
  - Anthropic API is 488K characters requiring 5 paginated WebFetch calls — slow but complete
  - Most tracked company portals returning saturated results (same jobs as 2026-11-26 scan)

- Missing Context:
  - Erick's current AI/ML depth — several strong-fit roles (Citi Applied AI, Anthropic Agent Safety) blocked by AI/ML domain gaps. If Erick has taken AI/ML courses or built AI projects since last profile update, these roles could score higher.

- What To Do Differently:
  - Consider adding an AI-skills section to cv.md capturing BTII AI coaching + Claude Code usage depth
  - Focus future scans on Anthropic API first (highest new-role yield per scan)
  - 10 Anthropic roles remain pending — evaluate in next run

- Reusable Insight:
  - Anthropic is the highest-yield portal in the system. 16 new roles in 12 days vs. 0-1 from most other portals. Consider increasing Anthropic scan frequency.

- Top Mistake:
  - None critical. Slight over-scoping on tracked companies when most are saturated.

- Top Improvement Opportunity:
  - Add AI/ML skills narrative to profile to unlock the 3-4 Anthropic/Citi roles where AI domain gap is the only blocker.
