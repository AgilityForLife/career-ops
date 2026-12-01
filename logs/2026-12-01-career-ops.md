# Session Log: 2026-12-01 — career-ops daily run

## Portal Scan
- Portals scanned: 32 tracked companies, 12 search queries (8 search groups: Greenhouse/Ashby/Lever generic, Citi, UHG, Deloitte, ServiceNow, EY/KPMG/Booz Allen, J&J, Goldman/JPMorgan/Prudential + contract/C2C)
- New jobs detected: 18 new URLs across all channels (2 evaluable, 8 added to scan-history for future eval, 8 skipped — domain mismatch, closed, engineering management, location)
- Duplicates filtered: ~85% of raw search results were exact duplicates from prior scans (5th consecutive scan with heavy saturation)
- Any anomalies: Calendly Sr TPM (8377452002) appears closed — Greenhouse board shows 0 TPM openings. Citi AI Transformation Group Manager is engineering management (leads ~70 engineers), not PM/delivery — skipped. CyberMedia TPM page redirected to board index. UHG direct-posting-URL 404 pattern continues (3 of 4 UHG URLs 404'd). J&J PSC Operations is contact center management, not tech PM.

## Job Evaluation: ServiceNow Sr Staff TPM — VCSAM
- Role classification: PRIMARY TARGET ROLE
- Why selected: Delivery-governance TPM managing OKR/epic portfolio across vulnerability, configuration, and attack surface management programs. 12+ years PM requirement, executive reporting, gate reviews, agile delivery — delivery-focused not security-engineering.
- Resume chosen: Technical PM resume
- Key strengths match: CS-1 (multi-team programs), CS-3 (gate reviews, governance), CS-4 (executive reporting), CS-5 (cross-functional, FedRAMP), CS-7 (compliance/regulated)
- Key gaps: CS-2 not engaged (security domain, not cloud/data), security domain knowledge gap (VM/CM/ASM specific expertise)
- Confidence (1–10): 7

## Job Evaluation: Deloitte Manager, Program & Project Management (MPPM)
- Role classification: SECONDARY TARGET ROLE
- Why selected: Technology-driven transformation delivery in Human Capital practice. GenAI tool requirement (Claude/ChatGPT/Copilot) is a unique differentiator. Deloitte brand, $128-252.5K comp. URGENT: closes Dec 4.
- Resume chosen: Technical PM resume (lead with CS-1 and GenAI experience)
- Key strengths match: CS-1 (large-scale transformation), CS-5 (executive stakeholders, matrix environment)
- Key gaps: CS-2/CS-3 not engaged (Human Capital, not cloud/DevOps). Domain mismatch (HRIS/workforce tech vs cloud infrastructure). Travel 0-50% concern. Remote/hybrid unspecified.
- Confidence (1–10): 5

## Resume Decision
- Resume used: Technical PM resume for both roles
- Reason: Both are program/delivery management roles where enterprise-scale delivery discipline is the lead differentiator. Agile resume not appropriate — neither role emphasizes Agile coaching/SAFe transformation as core function.
- Any ambiguity: Deloitte role mentions "agile and traditional methods" — could argue for Agile resume, but Human Capital consulting context favors Technical PM framing.
- Missing data from cv.md: No security domain experience for ServiceNow VCSAM role. No HRIS/Workday/workforce technology experience for Deloitte MPPM role.

## Batch Summary
- Total processed: 2 evaluations
- Strong fits: 1 (ServiceNow VCSAM TPM — 3.9/5, PRIMARY)
- Weak fits: 1 (Deloitte MPPM — 3.2/5, SECONDARY)
- Unclear roles: 0
- Patterns noticed: Portal saturation continues deepening — 5th consecutive scan with diminishing returns. The search_queries block in portals.yml is now fully exhausted; only tracked_companies produce marginal new results, and those are increasingly thin. ServiceNow remains the most productive single-company channel (new reqs appearing weekly). Citi's jobs.citi.com direct URLs continue 404ing on WebFetch.

## Final State
- Total outputs: 2 reports, 2 tracker additions, 18 scan-history entries, 2 pipeline additions
- Reports generated: #484 (ServiceNow, 3.9/5), #485 (Deloitte, 3.2/5)
- Applications prepared: 0 (no PDFs generated this run; both roles marked for evaluation, materials prep pending user review)
- Any failed steps: UHG Sr PM Technology Enablement URL 404'd (direct fetch failed, WebSearch mirrors found but no JD extracted). Citi AI Transformation Group Manager 404'd on direct fetch (mirror found but role is engineering management, not PM — skipped regardless).
- Any skipped steps: PDF generation skipped (no strong-fit role warranting immediate PDF without user review). Calendly Sr TPM skipped (closed). J&J PSC Operations skipped (contact center domain mismatch). CyberMedia TPM skipped (board redirect, no JD accessible).
- Confidence (1–10): 7

---

### Session: career-ops daily run

- Objective: Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 32 tracked companies + 12 search queries (8 search groups)
  - New jobs found: 18 new URLs (2 evaluable, 8 queued, 8 skipped)
  - Jobs evaluated: 2
  - Applications prepared: 0 (pending user review)
  - Primary roles: 1 (ServiceNow VCSAM TPM, 3.9/5)
  - Secondary roles: 1 (Deloitte MPPM Manager, 3.2/5)
  - Rejected: 0

- Key Decisions:
  - Skipped Citi AI Transformation Group Manager despite AI-adjacent title — it's an engineering management role (leads ~70 engineers), not a PM/delivery role
  - Skipped J&J PSC Operations despite "Program Manager" title — it's contact center operations management, not tech PM
  - Evaluated Deloitte MPPM despite Human Capital domain mismatch because of GenAI tool requirement differentiator and urgent Dec 4 deadline

- What Worked:
  - Extended WebSearch mode on key channels (Greenhouse, Citi, UHG, ServiceNow) surfaced ServiceNow VCSAM TPM — a genuinely new and strong fit posted Nov 17
  - Cross-referencing scan-history.tsv + reports/ + pipeline.md with grep-based dedup caught all duplicates efficiently

- What Failed:
  - UHG direct-posting URLs continue 404 pattern (3/4 this run). No JDs extracted for new UHG finds.
  - CyberMedia Greenhouse page redirected to board index, not specific JD.

- Friction:
  - Heavy portal saturation — ~85% of raw search results are known duplicates. Diminishing marginal return from unchanged portals.yml search queries.

- Missing Context:
  - UHG Sr PM Technology Enablement & Quality Transformation role details (URL 404'd, WebSearch mirrors didn't match exact title)

- What To Do Differently:
  - Rotate portals.yml search_queries with recency qualifiers ("posted this month" / month name) — this technique worked on 2026-09-28 and should be standing practice
  - Consider adding Dice/Indeed direct site:search queries for contract/C2C roles — the generic C2C search was too broad

- Reusable Insight:
  - ServiceNow continues to be the highest-yield single company in the tracker — new reqs appear almost weekly and the Flexible/Remote work arrangement is consistent

- Top Mistake:
  - None critical this run. Minor: could have batch-fetched more of the new UHG URLs via mirrors before accepting 404 as final.

- Top Improvement Opportunity:
  - The 100+ unprocessed pending URLs from Nov 13-26 scans represent significant backlog. A dedicated evaluation-only run (no scanning) focused on the top 15-20 pending URLs would clear the highest-value backlog.
