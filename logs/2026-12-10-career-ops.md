# Session Log: career-ops daily run

### Session: career-ops daily run — 2026-12-10

- **Objective:**
  Execute job scan, evaluation, and application prep pipeline

- **Execution Summary:**
  - Portals scanned: 12 search queries + 35 tracked company searches (full coverage)
  - New jobs found: 15 (from initial 6 targeted searches) + 10 additional candidates checked (all closed/mismatch) = 25 total URLs checked
  - Net new evaluable: 1 (Citi TPM AI SVP). All other candidates were already tracked, closed (404), location mismatch, or domain mismatch
  - Jobs evaluated: 5 (Citi TPM AI SVP 4.3/5, Anthropic TPM Compute 3.4/5 update, Deloitte PMO Ops 3.3/5, OpenAI Security PM 2.8/5, Palantir TPM 2.5/5)
  - Applications prepared: 0 (evaluation only)
  - Primary roles: 1 (Citi TPM AI SVP 4.3/5)
  - Secondary roles: 2 (Anthropic TPM Compute 3.4/5, Deloitte PMO Ops 3.3/5)
  - Rejected: 2 (OpenAI Security PM 2.8/5, Palantir TPM 2.5/5) + 24 URLs closed/mismatch

- **Key Decisions:**
  - Prioritized Citi TPM AI role as the only genuinely active, evaluable listing from the scan
  - Skipped ServiceNow Costa Rica posting despite title match (location dealbreaker)
  - Did not evaluate J&J Library Services PM (clear domain mismatch)
  - Identified Citi role as re-posting (new req ID 102161077472 vs prior 102042992832) — updated existing tracker entry rather than creating duplicate

- **What Worked:**
  - Targeted company searches (Citi, ServiceNow, J&J, Anthropic) found new URLs that generic search queries missed
  - Dedup process cleanly identified 15 genuinely new URLs from ~50+ search results
  - Merge script correctly identified the re-posting and updated the existing entry

- **What Failed:**
  - 9 of 15 new URLs were already closed (404) — high attrition rate indicates long delay between when these were indexed by search engines and when we fetched them
  - Generic portals.yml search queries returned zero new evaluable URLs (fully saturated since Sep 2026)
  - Extended scan of all 35 tracked companies (IBM, Microsoft, AWS, Google, OpenAI, CoreWeave, Accenture, Deloitte, KPMG, PwC, EY, Booz Allen, Leidos, SAIC, Cognizant, JPMorgan, Citi, Goldman, Prudential, MetLife, J&J, Merck, UHG, Palantir, Glean, WSP, AECOM, Parsons, Salesforce, ServiceNow) yielded 10 additional candidate URLs — all closed or mismatched

- **Friction:**
  - WebFetch 404 errors required checking each URL individually — no batch validation available
  - Several Greenhouse URLs redirect to company job listing pages instead of returning 404, requiring extra fetch to confirm job is gone

- **Missing Context:**
  - No way to determine when J&J/ServiceNow roles were actually closed
  - Anthropic job ID 5114705008 couldn't be mapped to a specific role title

- **What To Do Differently:**
  - Consider adding direct career page scraping for J&J, ServiceNow, Deloitte (their career sites cycle roles faster than search engines index)
  - Add date-range filtering to search queries to reduce stale results

- **Reusable Insight:**
  - URL attrition rate (60%+ closed within 2 weeks) suggests scanning frequency should increase, or the pipeline should process URLs faster after discovery
  - Citi re-posts roles with new req IDs — dedup should check by company+title, not just URL

- **Top Mistake:**
  - Duplicate TSV created for Deloitte PMO (#485 and #486) — resolved by removing duplicate during merge cleanup

- **Top Improvement Opportunity:**
  - Direct career page scraping would catch fresh postings before they appear in search engine results, reducing the closed-URL attrition problem
