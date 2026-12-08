### Session: career-ops daily run

- Objective:
  Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 32 tracked companies + 12 search queries + Anthropic/Glean Greenhouse API
  - New jobs found: 20 genuinely new URLs (16 Anthropic, 2 Glean, 1 Citi, 1 Anthropic SF-only skipped)
  - Jobs evaluated: 13 (8 from pass 1 + 5 from pass 2, including re-evaluations with corrected numbering)
  - Applications prepared: 0 (all PREPARE ONLY or SKIP — no strong enough fit for immediate application)
  - Primary roles: 0
  - Secondary roles: 5 (Anthropic Enterprise Readiness 3.6/5, Citi TPM Applied AI SVP 3.5/5, Anthropic SOX Compliance 3.5/5, Anthropic Life Sciences 3.0/5 SKIP, ServiceNow GTM 3.0/5 SKIP)
  - Rejected: 2 (Anthropic PM Cloud Partners 1.5/5, Glean Forward Deployed PM 1.5/5)
  - Pipeline attrition: 163+ pending URLs from Nov 13-26 confirmed dead (all 404)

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
  - CRITICAL: 12-day scan gap (Nov 26 → Dec 8) caused total pipeline attrition. Scan at least every 5 days to prevent this.

- Reusable Insight:
  - Anthropic is the highest-yield portal in the system. 16 new roles in 12 days vs. 0-1 from most other portals. Consider increasing Anthropic scan frequency.

- Top Mistake:
  - None critical. Slight over-scoping on tracked companies when most are saturated.

- Top Improvement Opportunity:
  - Add AI/ML skills narrative to profile to unlock the 3-4 Anthropic/Citi roles where AI domain gap is the only blocker.

---

### Pass 2 Addendum (context continuation)

- Additional evaluations: 5 (ServiceNow GTM 3.0 SKIP, Citi SVP 3.5, Anthropic Enterprise Readiness 3.6, Anthropic SOX 3.5, Anthropic Life Sciences 3.0 SKIP)
- Additional rejections: 2 (Anthropic PM Cloud Partners 1.5, Glean FD PM 1.5)
- Pipeline cleanup: Confirmed 163+ stale URLs from Nov 13-26 all returning 404
- Tracker entries: 8 total (#484-#491) merged via merge-tracker.mjs
- verify-pipeline.mjs: 0 errors, 1 known warning (#108/#109 Glean duplicate)

### Pass 3 Addendum (final continuation)

- Report numbering cleanup: Deleted 3 duplicate re-evaluation reports, renumbered 3 unique-role reports to #492-494
- Portal scan pass 3: 20 companies (Consulting+Gov + Financial+Healthcare), 8 new URLs added
- Additional evaluations: 2 (Citi Sr PM/BA 2.9 REJECTED, Chainguard Sr TPM 3.2 SECONDARY)
- Cognizant Sr Consulting Mgr BI returned 404 — marked closed
- Deferred to next run: 5 UHG remote roles, 1 Leidos Newark, 10 Anthropic roles
- Final tracker: 322 entries, max #496, 0 errors, 1 known warning
- Total reports this session: 15 (#484-#496 with cleanup)
- Total new pipeline URLs: 28
- Applications submitted: 0 (safety rule enforced)
