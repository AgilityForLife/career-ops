### Session: career-ops daily run — 2026-12-18

- Objective:
  Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 35 tracked companies + 12 search queries (5 parallel scan agents)
  - New jobs found: 11 genuinely new pipeline-worthy URLs (from ~250 raw results)
  - Jobs evaluated: 11
  - Applications prepared: 0 (batch mode — materials only, no submissions per safety rule)
  - Primary roles: 0
  - Secondary roles: 5 (#536 3.5/5, #538 3.0/5, #541 3.4/5, #542 3.4/5, #543 3.2/5)
  - Rejected: 6 (#535 2.8/5, #537 2.5/5, #539 2.5/5, #540 1.5/5, #544 2.5/5, #545 1.5/5)

- Key Decisions:
  - Classified all 11 roles as SECONDARY TARGET ROLE or REJECTED (no Agile/SM/SAFe primary roles in this batch)
  - #536 Anthropic TPM Enterprise Readiness (3.5/5) skipped by merge-tracker — existing entry #155 has higher score from prior evaluation
  - CoreWeave TPM Eng Excellence (#543) flagged for location verification — aggregator shows Bellevue WA, not NJ/NYC as originally sourced

- What Worked:
  - 3-fork parallel evaluation processed all 11 URLs in ~3.5 minutes total
  - Scan agents correctly identified 11 genuinely new pipeline-worthy URLs from ~250 raw results
  - Merge-tracker correctly caught #536 as duplicate of existing #155

- What Failed:
  - None

- Friction:
  - Context compaction mid-session required rebuilding state from summary
  - CoreWeave location discrepancy between pipeline sourcing and actual JD needs manual verification

- Missing Context:
  - CoreWeave office location confirmation (Livingston NJ vs Bellevue WA)
  - Whether Anthropic TPM Enterprise Readiness #155 was already applied to

- What To Do Differently:
  - Cross-check CoreWeave locations at scan stage before adding to pipeline
  - Consider adding a pre-fetch title verification step to catch 404s before full evaluation

- Reusable Insight:
  - Citi financial services roles consistently engage 4/7 CS with capital markets as the recurring gap — worth noting in profile.yml for future scoring calibration

- Top Mistake:
  - J&J r-092503 turned out to be capital/construction project delivery (not IT/software) and was 404 — wasted an eval slot on a closed/misclassified role

- Top Improvement Opportunity:
  - Add a lightweight pre-fetch step (HEAD request or quick WebFetch) before full evaluation to filter 404s and confirm JD domain alignment — would have saved 1-2 eval slots this run
