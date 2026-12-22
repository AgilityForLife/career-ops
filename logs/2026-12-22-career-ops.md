# Session Log: 2026-12-22 career-ops daily run

### Session: career-ops daily run

- **Objective:**
  Execute job scan, evaluation, and application prep pipeline

- **Execution Summary:**
  - Portals scanned: 12 search queries + 35 tracked companies (47 total)
  - New jobs found: 48 new URLs logged to scan-history (1074→1122)
  - Pipeline-worthy URLs added: 20
  - Jobs evaluated: 20
  - Applications prepared: 0 (no scores high enough to warrant prep without manual verification)
  - Primary roles: 1 (#538 Cognizant AI TPM — 3.5/5)
  - Secondary roles: 3 (#537 GovCIO 3.0/5, #543 PwC 3.0/5, #549 Google 3.0/5)
  - Rejected: 16 (8 closed/stale, 4 location deal-breakers, 4 domain/fit mismatch)

## Portal Scan
- Portals scanned: 47 (12 search queries + 35 tracked companies)
- New jobs detected: 48 total (20 pipeline-worthy, 13 Dice undisclosed-employer, 15 skipped at scan stage)
- Duplicates filtered: ~400+ (heavy saturation across all segments)
- Any anomalies:
  - KPMG jobs.kpmg.us: zero direct results (broken since Sep 2026)
  - Goldman Sachs scan_query: non-functional for direct site results (5+ scans)
  - IBM/Microsoft portals: non-functional, aggregator-only results
  - Merck jobs.merck.com: 410-gone pattern continues
  - MetLife: no direct jobs.metlife.com results, all aggregator-sourced and majority stale
  - 8 of 20 pipeline URLs were closed/stale on fetch (40% stale rate)

## Batch Summary
- Total processed: 20
- Strong fits (3.0+): 4
- Weak fits (below 3.0): 8
- Closed/stale: 8
- Patterns noticed:
  - Aggregator-sourced leads (BuiltIn, Monster, Dice) have extremely high stale rate (~60-80%)
  - MetLife aggregator leads were ALL stale (3/3 removed months ago)
  - Direct ATS URLs (Greenhouse, Lever, iCIMS) have much better live rate
  - Cognizant continues to be a productive channel (2nd new AI TPM find)
  - Google roles need careful location checking (2/3 were location deal-breakers)

## Job Evaluations

### #538 — Cognizant AI Technical Program Manager [PRIMARY TARGET ROLE]
- Role classification: PRIMARY
- Why selected: AI program delivery at enterprise scale, remote, strong CS-1/CS-4/CS-5 engagement
- Resume chosen: Technical PM resume (AI/cloud delivery focus)
- Key strengths match: Enterprise program delivery, executive reporting, cross-functional alignment
- Key gaps: AI-specific tooling depth (bridgeable via BTII AI initiatives)
- Confidence: 7/10 — Strong title match, closes Jan 31 2027 so actively hiring

### #537 — GovCIO Project Manager Remote [SECONDARY TARGET ROLE]
- Role classification: SECONDARY
- Why selected: Federal digitization PM, remote, CS-1/CS-5/CS-7 engaged
- Key strengths match: Regulated delivery, cross-functional coordination
- Key gaps: JD partially inaccessible, federal-specific domain experience thin
- Confidence: 5/10 — Conservative score due to limited JD visibility

### #543 — PwC PMO Program Management Manager [SECONDARY TARGET ROLE]
- Role classification: SECONDARY
- Why selected: PMO management at enterprise scale, NYC, wide comp band ($99K-$232K)
- Key strengths match: Program delivery governance, stakeholder alignment
- Key gaps: JD inaccessible (JS-rendered), posted Aug 2026 (may be stale)
- Confidence: 4/10 — Needs verification of active status and full JD

### #549 — Google TPM Lead Tech Risk Engineering [SECONDARY TARGET ROLE]
- Role classification: SECONDARY
- Why selected: TPM leadership, CS-1/CS-5/CS-7, NYC location
- Key strengths match: Risk management, compliance, enterprise delivery
- Key gaps: Google-specific PSS domain, Payment Services focus
- Confidence: 5/10 — Location confirmed NYC, but domain specificity is a gap

## Resume Decision
- Resume used: N/A (no PDFs generated this run — all 3.0+ scores are borderline/need verification)
- Reason: Best candidate (#538 at 3.5/5) warrants tailored resume but needs Erick's review first
- Any ambiguity: PwC and Google roles have inaccessible/incomplete JDs
- Missing data from cv.md: None — all metrics sourced correctly

## Final State
- Total outputs: 20 reports + 20 tracker entries + 48 scan-history additions
- Reports generated: 20 (reports/535-554)
- Applications prepared: 0 (held for Erick's review)
- Any failed steps: None
- Any skipped steps: PDF generation skipped (no scores warrant prep without verification)
- Confidence: 7/10

- **Key Decisions:**
  - Skipped 13 Dice undisclosed-employer listings at scan stage (no employer identity verification possible)
  - Applied Tier-4 de-emphasis cap to J&J Enterprise Coach (#551) and MetLife Agile Coach (#552)
  - Rejected Glean TPM LLM Infra (#540) despite 5/7 CS engagement — SF 4-day onsite is a hard deal-breaker
  - Applied location deal-breaker override to Cognizant Eden Prairie MN (#539), Google TX (#550)

- **What Worked:**
  - 4-way parallel scan cut scan time significantly
  - 4-way parallel evaluation processed 20 jobs efficiently
  - Cognizant continues producing new evaluable finds
  - Scan-history dedup prevented wasted eval slots on known URLs

- **What Failed:**
  - 40% stale rate on pipeline URLs (8/20 closed on fetch) — wasted eval budget
  - MetLife aggregator leads were 100% stale (3/3)
  - Merck aggregator lead was expired 6 months ago
  - Multiple JDs inaccessible via WebFetch (JS-rendered sites)

- **Friction:**
  - JS-rendered career sites (PwC, Cognizant, Google) return empty on WebFetch
  - Aggregator-sourced leads have unreliable freshness signals
  - ServiceNow jbr-format URLs don't resolve consistently

- **Missing Context:**
  - PwC #543: Full JD content needed for confident scoring
  - Google #549: Payment Services domain depth to assess fit properly
  - Cognizant #538: Exact team/product area would help tailor resume

- **What To Do Differently:**
  - Deprioritize BuiltIn/Monster aggregator-sourced leads — apply a staleness discount or verify freshness before spending eval slots
  - Consider dropping MetLife from aggregator-only scanning (zero direct jobs.metlife.com results, all stale)
  - Add recency qualifiers to search queries to reduce saturation re-discovery

- **Reusable Insight:**
  - Direct ATS URLs (Greenhouse, Lever, iCIMS, company career sites) have ~75% live rate vs ~25% for aggregator-sourced leads. Prioritize eval budget accordingly.

- **Top Mistake:**
  - Evaluating 3 MetLife aggregator leads that were all 11-16+ months stale. Should have verified freshness before spending eval slots.

- **Top Improvement Opportunity:**
  - Pre-fetch verification step: Before full evaluation, do a quick WebFetch/HEAD check to confirm the URL is live. Skip closed/404 URLs without writing a full report. Would have saved 8 eval slots this run.
