# Career-Ops Daily Pipeline — 2026-11-30

## Scan Summary

- **Scan type:** Targeted scan of 4 high-yield channels (Citi, ServiceNow, EY, J&J)
- **Last full scan:** 2026-11-26 (4 days ago)
- **Scan-history entries:** 987 (was 982)
- **New URLs found:** 5 genuinely new (not in scan-history.tsv)
- **New URLs added to pipeline:** 2 (J&J Finance RTE Manager, EY NextGen AI Manager)
- **New URLs skipped:** 3 (domain mismatch: J&J Transcend POM/MAKE, EY Procurement Tech; duplicate role: EY FSO WAM Hoboken vs NY)
- **New evaluations completed:** 0

## Key Finding: Massive Pipeline Attrition

**Critical:** The entire pending pipeline (~40+ URLs from Nov 13-26 scans) has experienced near-total attrition. Of ~15 URLs spot-checked:

| URL | Company | Status |
|-----|---------|--------|
| J&J r-072301 Finance RTE Manager | J&J | 404 — CLOSED |
| EY 1396995633 NextGen AI Manager | EY | "No longer available" |
| Cognizant 00067578661 Sr TPM/DM | Cognizant | 404 — CLOSED |
| J&J r-092471 Sr Mgr RTE | J&J | 404 — CLOSED |
| ServiceNow 744000148618994 Principal TPM | ServiceNow | 404 — CLOSED |
| EY 1434451633 Service Delivery Mgr | EY | "No longer available" |
| MetLife RTE Composite AI | MetLife | Removed May 2026 |
| Cocoon TPM 5684112004 | Cocoon | 404 — CLOSED |
| SuccessKPI Sr TPM Director | SuccessKPI | "No current openings" |
| Citi Program Mgmt SVP 87632959920 | Citi | 404 — CLOSED |
| Box Agile Practitioner 7545081 | Box | Redirects to main listing |
| UHG Agile Practitioner 21909499 | UHG | 404 — CLOSED |
| Deloitte Sr Mgr Delivery Leader 360060 | Deloitte | 404 — CLOSED |
| Softrams Sr PM 46ad45c0 | Softrams | 404 — CLOSED |
| ServiceNow Director TPM 744000137206440 | ServiceNow | 404 — CLOSED |
| Deloitte Product Eng DM 319183 | Deloitte | 404 — CLOSED |
| Prudential Lead TPM 82373181 | Prudential | "No longer accepting" |

**Implication:** Job postings in this market are closing within days of posting. The 4-day gap between scans (Nov 26 → Nov 30) was enough for the vast majority of pending URLs to close. Recommendation: increase scan frequency to daily or every-other-day, and evaluate high-priority URLs within 24h of discovery.

## New URLs Added to Scan History (2026-11-30)

1. `r-072301` — J&J Finance RTE Manager — **closed_404**
2. `1396995633` — EY NextGen AI Manager Hoboken — **closed_no_longer_available**
3. `r-084888` — J&J Transcend Manager POM/MAKE — skipped_domain_mismatch_supply_chain
4. `1428855833` — EY Digital and AI Procurement Tech Manager — skipped_domain_mismatch_procurement
5. `1441072133` — EY FSO Tech Solution Delivery WAM Mgr Hoboken — skipped_duplicate_role_of_1435517933

## Pipeline State

- **Reports:** 483 total (last: #483 Deloitte Sr Mgr Lead Delivery Leader, 2026-11-26)
- **Pending URLs:** ~40+ (but most verified closed as of today)
- **Scan saturation:** Extreme — portals returning same results, new finds closing before evaluation

## Recommendations

1. **Increase scan frequency** to daily to catch roles before they close
2. **Evaluate same-day** any HIGH PRIORITY URL discovered in future scans
3. **Prune pending pipeline** — bulk-verify remaining URLs and move closed ones to Done
4. **Consider broadening search** — add new portals/companies or expand geographic/domain filters
5. **Direct company monitoring** — for top-priority employers (J&J, Citi, EY, Cognizant), consider monitoring their careers pages directly rather than relying on aggregator discovery

---

## Run 2 — Anthropic Evaluations + Full Verification Sweep

### Anthropic Batch Evaluation (11 roles)

Evaluated all 11 Anthropic TPM/PM roles discovered in portal scans:

| # | Role | Score | Disposition |
|---|------|-------|-------------|
| — | TPM Model Quality & Benchmarks | — | SKIP — specialized ML benchmarking |
| — | TPM Model Training & Quality | — | SKIP — specialized ML training infra |
| — | TPM Engineering Productivity | — | SKIP — specialized dev-tools platform |
| — | TPM AI Safety (Alignment Science) | — | SKIP — research-adjacent |
| — | TPM Inference | — | SKIP — specialized ML serving |
| — | TPM AI Safety (Alignment Finetuning) | — | SKIP — research-adjacent |
| — | TPM Platform | — | SKIP — cloud infra platform (3 CS but Anthropic bar) |
| — | TPM Research Infrastructure | — | SKIP — ML research infra |
| — | TPM Trust & Safety | — | SKIP — content moderation domain |
| 484 | TPM Life Sciences | 3.0/5 | MONITOR — no domain blocker, CS-1/CS-5 fit |
| 485 | TPM SOX Compliance | 3.0/5 | MONITOR — CS-7 strong but specialized domain gap |

**Reports generated:** #484, #485 (both at 3.0/5, below 4.0 apply threshold)

### Full Pipeline Verification Sweep

Verified all pending pipeline entries (~80+ URLs) via Playwright. Results:

- **21 entries confirmed CLOSED** — marked with strikethrough in pipeline.md
- **Closures span:** Cocoon, SuccessKPI, Box, Automattic, Janea, Softrams, Altarum, Phizenix, Xebia, EY (3), Citi (2), CoreWeave, Palantir IS PM, Booz Allen, Nava/QBA, GovCIO, Bloomreach, Transcarent
- **1 new discovery:** JPMorgan Lead TPM Data Tech Risk & Controls — Jersey City — $147-200K (found via Dice similar-jobs during verification)
- **Unverifiable (bot-blocked):** J&J (Cloudflare 403), ServiceNow (403), Cognizant (403), Deloitte (406) — recommend manual check
- **Still open but SKIP:** Palantir TPM DC (clearance/location mismatch)

### Portal Scan Status

5th consecutive scan returning near-zero new results across all 35 tracked companies and 12 search queries. Configuration is fully saturated — same URLs recycling.

### Pipeline State (End of Day)

- **Reports:** 485 total (latest: #485 Anthropic TPM SOX Compliance)
- **Scan-history entries:** 987+
- **Commits:** 3 today (`3cc8b5b` scan, `d3555d9` Anthropic evals, `758bcc5` closure sweep)
- **Branch:** `claude/magical-gauss-d4z558` — pushed to origin

### Action Items for User

1. **Manual verification needed:** J&J (5 roles), ServiceNow (7 roles), Cognizant (1 role) — bot-blocked, cannot auto-verify
2. **New JPMorgan lead:** Lead TPM Data Tech Risk & Controls (JC, $147-200K) — evaluate if interested
3. **Anthropic MONITOR roles:** #484 Life Sciences, #485 SOX Compliance — both 3.0/5, apply only if no stronger options
4. **Portal saturation:** Consider adding new companies/portals or broadening search terms
5. **Market velocity:** Entries closing within 3-5 days — evaluate high-priority URLs within 24h of discovery
