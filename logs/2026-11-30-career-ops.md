# Career-Ops Daily Pipeline — 2026-11-30

---

### Session: career-ops daily run

- Objective:
  Execute job scan, evaluation, and application prep pipeline

- Execution Summary:
  - Portals scanned: 35 tracked companies + 12 search queries (3 parallel agents)
  - New jobs found: 17 genuinely new URLs (5 consulting/tech/AI, 11 Anthropic, 1 JPMorgan)
  - Jobs evaluated: 2 full evaluations (#484, #485)
  - Applications prepared: 0 (both evaluations at 3.0/5 — monitor threshold, not apply-eligible)
  - Primary roles: 0
  - Secondary roles: 0
  - Rejected/Skipped: 15 (9 Anthropic domain-mismatch skips, 5 closed on verification, 1 domain mismatch)

- Key Decisions:
  - Triaged 11 Anthropic roles: 9 immediate SKIP (ML/research/specialized domains), 2 evaluated at 3.0/5
  - Marked 21 pending pipeline URLs as CLOSED after verification sweep
  - Did not pursue roles below 3.0/5 threshold per skills-model.md scoring rules
  - Flagged massive pipeline attrition as critical finding for user

- What Worked:
  - 3-agent parallel scan covered all 35 companies efficiently
  - Anthropic API endpoint returned fresh structured data for clean evaluation
  - Pipeline verification sweep cleared 21 stale entries, improving data quality

- What Failed:
  - 0 apply-eligible roles found — 5th consecutive scan at near-zero yield
  - Bot-blocking (Cloudflare 403) prevented verification of J&J, ServiceNow, Cognizant, Deloitte URLs
  - All 5 newly-found consulting/tech URLs were already closed when fetched

- Friction:
  - 4-day scan gap (Nov 26 → Nov 30) caused massive attrition — most pending URLs died before evaluation
  - Portal saturation extreme — same URLs recycling across all 12 search queries and 35 tracked companies

- Missing Context:
  - User's current application status on previously-prepared roles (20+ "awaiting Erick's go" since Sep-Nov)
  - Whether any of the 20+ prepared resumes were actually submitted
  - User's interest level in Anthropic 3.0/5 "monitor" roles (#484 Life Sciences, #485 SOX Compliance)

- What To Do Differently:
  - Increase scan frequency to daily (the 4-day gap was fatal to pipeline freshness)
  - Evaluate HIGH PRIORITY URLs within hours of discovery, not in next scan cycle
  - Add new companies/portals — current 35 tracked companies are fully saturated
  - Consider Indeed, ZipRecruiter, or direct ATS monitoring for faster discovery

- Reusable Insight:
  - Job postings in this market segment close within 3-5 days. Any pipeline with >48h latency between discovery and evaluation loses most of its candidates to closure. Speed-to-evaluate is the single highest-leverage improvement.

- Top Mistake:
  - None this run (clean execution). The systemic issue is scan cadence — the pipeline's 4-day gap is the root cause of zero yield.

- Top Improvement Opportunity:
  - Daily automated scans with same-day evaluation of any role scoring 3.5+ would dramatically improve yield. The current batch-and-wait model is losing candidates to market velocity.

---

## Portal Scan Detail

### Agent 1: Consulting / Tech / AI Companies
- Channels: Citi, ServiceNow, EY, J&J, Deloitte, Accenture, Cognizant, CoreWeave, OpenAI, IBM, Booz Allen, Dice, LinkedIn
- New URLs found: 5 genuinely new
- Evaluable: 0 (all 5 closed on verification)
- Skipped: 3 (domain mismatch, duplicate)

### Agent 2: Greenhouse / Ashby / Lever Portals
- Channels: Anthropic API, Glean API, 4 search queries across boards.greenhouse.io, jobs.ashbyhq.com, jobs.lever.co
- New URLs found: 11 (all Anthropic)
- Evaluated: 2 at 3.0/5 (#484 TPM Life Sciences, #485 TPM SOX Compliance)
- Skipped: 9 (specialized ML/research/domain mismatch)

### Agent 3: Financial Services / Healthcare
- Channels: Citi, Goldman Sachs, JPMorgan, Prudential, MetLife, J&J, Merck, UnitedHealth Group
- New URLs found: 1 (JPMorgan Lead TPM Data Tech Risk & Controls — JC — $147-200K)
- Closures verified: 21 pending URLs confirmed closed
- Bot-blocked: J&J, ServiceNow, Cognizant, Deloitte (Cloudflare 403)

---

## Evaluations

| # | Company | Role | Score | Disposition | Label |
|---|---------|------|-------|-------------|-------|
| 484 | Anthropic | TPM Life Sciences | 3.0/5 | MONITOR | [SECONDARY TARGET ROLE] |
| 485 | Anthropic | TPM SOX Compliance | 3.0/5 | MONITOR | [SECONDARY TARGET ROLE] |

Both roles at the 3.0/5 threshold. Life Sciences has CS-1/CS-5 fit, explicitly says life sciences background not required. SOX Compliance has 5 CS engaged but specialized SOX program experience gap. Neither recommended for immediate application unless no stronger options exist.

---

## Pipeline Attrition (Critical Finding)

21 pending URLs from Nov 13-26 scans confirmed CLOSED:

| Company | Role | Original Scan | Status |
|---------|------|---------------|--------|
| Cocoon | TPM | Nov 26 | 404 |
| SuccessKPI | Sr TPM Director | Nov 26 | No openings |
| Box | Agile Practitioner | Nov 26 | Redirects |
| Automattic | AI Ops Manager | Nov 20 | 404 |
| Janea Systems | AI Innovation Lead | Nov 20 | 404 |
| Softrams | Sr Program Manager | Nov 20 | 404 |
| Altarum | Agile PM | Nov 20 | 404 |
| Phizenix | RTE NYC | Nov 19 | 404 |
| Xebia | Agile/PM | Nov 19 | 404 |
| EY | Service Delivery Mgr | Nov 26 | No longer available |
| EY | CT Tech Activation PM | Nov 19 | No longer available |
| EY | AI Technical PM | Nov 19 | No longer available |
| Citi | Program Mgmt SVP | Nov 26 | 404 |
| Citi | PM Lead Product Dev | Nov 19 | 404 |
| CoreWeave | Bare Metal TPM | Nov 19 | 404 |
| Palantir | IS PM NYC | Nov 13 | 404 |
| Booz Allen | AI PM McLean | Nov 13 | 404 |
| Nava/QBA | Program Manager | Nov 13 | 404 |
| GovCIO | Program Manager | Nov 13 | 404 |
| Bloomreach | Director TPM | Nov 20 | 404 |
| Transcarent | TPM | Nov 20 | 404 |

**Root cause:** Market velocity — PM/TPM postings in NJ/NY/Remote close within 3-5 days.

---

## Action Items for User

1. **Manual verification needed:** J&J (5 roles), ServiceNow (7 roles), Cognizant (1 role) — bot-blocked during scan
2. **New JPMorgan lead:** Lead TPM Data Tech Risk & Controls — Jersey City — $147-200K — evaluate if interested
3. **Anthropic 3.0/5 roles:** #484 Life Sciences, #485 SOX Compliance — apply only if no stronger options
4. **20+ prepared resumes pending:** Multiple roles from Sep-Nov have "awaiting Erick's go" status — submit before they close
5. **Portal saturation:** Consider adding new companies/portals or broadening search terms

---

## Pipeline Health

- `node merge-tracker.mjs` — ✅ No pending additions
- `node verify-pipeline.mjs` — ✅ 0 errors, 1 warning (pre-existing #108/#109 Glean false positive)
- Reports: 485 total
- Scan-history: 993 entries
- Branch: `claude/magical-gauss-d4z558` — pushed to origin

---

## Validation Check

- No vague language: ✅
- At least 1 insight: ✅ (market velocity insight — 3-5 day closure window)
- Numeric fields filled: ✅
- File written successfully: ✅
