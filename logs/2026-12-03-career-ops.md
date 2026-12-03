# Career-Ops Daily Pipeline — 2026-12-03

## Summary

**Scan result: FULLY SATURATED — zero new evaluable URLs.**

All 12 search queries + 32 tracked companies scanned. 8 URLs found from search queries earlier today, but ALL resolved to expired/closed listings when fetched. Tracked company searches returned exclusively known results. One new ServiceNow URL found (744000162780999 Staff TPM) but located in Costa Rica — location deal-breaker.

## Critical Finding: Pipeline Backlog Decay

**17 pending pipeline entries attempted for evaluation — ALL expired or closed:**

| URL | Company | Status |
|-----|---------|--------|
| Cocoon TPM (5684112004) | Cocoon | 404 Not Found |
| SuccessKPI Sr TPD (4643336005) | SuccessKPI | No openings |
| EY Service Delivery Mgr Hoboken (1434451633) | EY | Job no longer available |
| Dice IT PM Procore (00ac6f0d) | Dice | 410 Gone |
| ClearanceJobs Contract PM (8878894) | ClearanceJobs | 410 Gone |
| Riva Solutions Agile PM (oyGmAfwU) | Riva Solutions | Redirect to invalid |
| Aptive Resources PM SME (4304) | Aptive Resources | 410 Gone |
| Dice IT PM Remote (7aeea2ad) | Dice | 410 Gone |
| Myriad360 Portfolio Manager (7929961002) | Myriad360 | Redirect to error |
| ServiceNow Principal TPM (148618994) | ServiceNow | 404 Not Found |
| ServiceNow Senior Staff TPM (140516224) | ServiceNow | 404 Not Found |
| Box Agile Practitioner (7545081) | Box | Role removed from index |
| JRM Construction Systems Mgr (4552788006) | JRM | Role removed from index |
| Chefman unknown role (4186115009) | Chefman | Role removed from index |
| MetLife Principal RTE (9330935) | MetLife | Removed May 15, 2026 |
| Automattic AI Ops Mgr (7558661) | Automattic | 500 Server Error |
| Janea Systems AI Innovation (5489579004) | Janea Systems | 404 Not Found |

**Root cause:** Pipeline entries from Nov 13–26 scans sat unprocessed for 1–3 weeks. Most job postings on Greenhouse, Lever, and staffing boards expire within 7–14 days. The batch evaluation cadence needs to be faster, or entries need to be evaluated within days of discovery.

## Tracked Company Scan Results

| Company Group | New URLs | Notes |
|--------------|----------|-------|
| Citi | 0 | All 19 results already in scan-history |
| ServiceNow | 1 (skipped) | 744000162780999 — Costa Rica location |
| EY | 0 | All results already tracked |
| Deloitte | 0 | All results already tracked |
| JPMorgan | 0 direct | Aggregator results only (The Muse); not actionable |
| Greenhouse search | 0 new | Jun Group already tracked; Iterable 404; Cohere Health role removed |
| Lever search | 0 new | Only Jobgether aggregator reposts |

## Scan-History Additions

8 URLs added to scan-history from earlier search query run (all expired):
- boards.greenhouse.io/myriad360/jobs/7929961002
- dice.com/job-detail/7aeea2ad...
- clearancejobs.com/jobs/8878894
- jobs.jobvite.com/rivasolutions/job/oyGmAfwU
- careers-aptiveresources.icims.com/jobs/4304
- job-boards.greenhouse.io/jrmconstructionmanagementllc/jobs/4552788006
- dice.com/job-detail/00ac6f0d...
- job-boards.greenhouse.io/chefman/jobs/4186115009

New entries from tracked company scan:
- ServiceNow 744000162780999 (Costa Rica — skipped_location)
- Jun Group 8095272002 (closed_404)
- Cohere Health 7602199003 (role_removed)
- Iterable 7351186 (closed_404)

## Reports Generated (additional pass)

| # | Company | Role | Score | Recommendation |
|---|---------|------|-------|---------------|
| 484 | Johnson & Johnson | Manager, PM Capabilities | 2.0/5 | SKIP — PMO tools admin, 1.5 CS, closing today |
| 485 | Nava PBC | Program Manager (Greenhouse) | 3.8/5 | CONDITIONAL — gov delivery PM, SAFe, $138-154K |
| 486 | Deloitte | Delivery Management Engineer III | 3.5/5 | CONDITIONAL — DevOps/Cloud, $116-229K, 50% travel |

Additional live finds:
- **Nava PBC PM** (job-boards.greenhouse.io/navapbc/jobs/4443978009) — Active, evaluated
- **Deloitte DME III** (req 350274) — Active through 12/31/2026, evaluated
- **Phizenix Agile Coach (AI-Native/Agentic)** — Remote, new posting, needs specific URL

Additional attrition (25+ total confirmed closed from Nov 13-26 backlog):
- Deloitte: 7 URLs 404 (Delivery Leader Core FinSys, Operate CoE, Product Eng DM, Manager DM, SM/PDM Eng II, Agility Lead, DMT TPM Sr Consultant)
- Citi: 3 URLs 404 (PM Lead VP Getzville, Low-Latency Infra, PM Exchange Traded Derivatives, PM Lead NYC)
- UHG: 2 URLs 404/redirect (Principal Tech PM, Agile Practitioner 2)
- J&J: 3 URLs 404 (r-109437, r-083700, r-083324)

## Pipeline Status

- **New evaluable entries found today:** 2 (Nava PBC, Deloitte DME III) + 1 pending (Phizenix)
- **Expired entries identified:** 25+
- **Reports written:** 3
- **Next report number:** 489
- **Pipeline health:** DEGRADED — ~70% of Nov 13-26 pending URLs now closed

## Recommendations

1. **Increase scan frequency** — Weekly scans allow too much backlog decay. Daily or every-other-day evaluation of new finds would prevent expiration.
2. **Pipeline cleanup** — Move all 17 expired entries from Pending to Done section with "Expired" notes.
3. **Priority triage** — When new entries are found, evaluate HIGH PRIORITY items same-day before they expire.
4. **Consider direct API scanning** — Greenhouse and Lever APIs return live data vs. search engine indexes which lag by days.
