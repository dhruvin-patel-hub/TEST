# Delivery & Staffing Plan — Planning Exercise (Not an Award)

**Opportunity:** VA Technology Acquisition Center (Eatontown, NJ) — RFI 36C10B26Q0830 / PD VA-27-00008195
**Title:** Document Control Management System – SharePoint Online Integration
**Requiring activity:** VA OALC, Office of Procurement Policy
**NAICS:** 541519 · **PSC:** 7A21
**PoP modeled:** Base 01 Dec 2026 – 30 Nov 2027; one 12-month Option Period
**Prepared by:** Technical Solutions Architect
**Date:** 2026-09-22
**Status:** PLANNING ONLY. This opportunity is at RFI stage. No solicitation has been issued, no proposal submitted, and no award made. This document is an internal "assume-we-won" delivery model built to give `pricing-cost-analyst` a labor basis of estimate. Every number below is a planning estimate, not a quote or a commitment.

---

## 0. Standing Assumptions (flag each to `principal` / `compliance-contracts-officer` before this feeds a real bid)

| # | Assumption | Why it matters | If wrong |
|---|---|---|---|
| A1 | **No Generative AI in the offering.** The solution is deterministic document control (versioning, scheduled publication, archival, TOC rendering). No LLM, no AI-assisted search/summarization. | Avoids the entire PD §5.7/5.7.1/5.7.1.1/5.7.1.2 documentation package: Statement of Attestation, AI System/LLM Development & Operation Documentation Package (acceptable use policy, model/system/data cards, pre/post-training activity disclosure, bias evaluation results + methodology, enterprise control description, third-party modification disclosure), Compliance Monitoring & Reporting Plan, Corrective Action Plan, AI Model/LLM Change Disclosure. | Adds a substantial ISV documentation burden and a **continuing** prime obligation (10-business-day COR notification on material deviation, change disclosures with VA pre-approval before implementation). Estimated add: 150–250 ISV hours + ~10 hrs/mo prime compliance oversight. See §6, R-9. |
| A2 | **The ISV is already FedRAMP-authorized at Moderate but does *not* hold a current VA ATO** for this offering. → PD **§6.1** path ("FedRAMP Authorized but not VA Authorized"). | Drives the single largest schedule risk in the base year. | If the ISV *does* hold a VA ATO, PD §6.2 applies, the 3PAO SAP/SAR/VAID work drops out, and the base year is materially cheaper and lower-risk. **This is a go/no-go teaming criterion — confirm before committing.** |
| A3 | Prime is a solo-employee VA-verified **VOSB** (not SDVOSB), acting as PM-only prime. | VOSB, not SDVOSB — affects eligibility if the eventual solicitation is set aside SDVOSB-only. RFI Set-Aside field is blank. | An SDVOSB-only set-aside makes the prime ineligible to prime; teaming position flips to sub. Escalate to `principal`. |
| A4 | PD Table 1 "approximately 400,000 **concurrent** read-access users" is read as **~400,000 named/potential users**, with realistic concurrency in the low tens of thousands. | 400K literal concurrency is an extraordinary engineering and licensing requirement; it is also inconsistent with PD §1.0 narrative ("enterprise user base of approximately 400,000 VA personnel"). | Licensing cost could dominate total contract value and would reshape the LOS math (see §4). **Submit as an RFI clarification question.** |
| A5 | Position risk designation is **Tier 1/Low or Tier 2/Moderate**, not Tier 3/High. | PD Table 3 (§7.1) is **blank** — no tier is marked against Task 1.1 Solution Implementation or Task 1.2 Ongoing Technical Support. | Tier 3/High Risk BI lengthens onboarding by months and shrinks the usable base year. **Submit as an RFI clarification question.** |
| A6 | Only a small named roster needs VA network/data access; the SaaS operates outside the VA security boundary, so most ISV engineering staff work inside the ISV's own FedRAMP boundary. | Minimizing the PIV-required roster is the single most effective schedule-risk mitigation available (see §6, R-1). | If VA requires PIV for all configuration staff, the ramp lengthens by 4–10 weeks. |
| A7 | Custom code first produced under the contract is minimal (configuration/branding, not net-new SPFx solutions). | Governs SHARE IT Act (§5.8) and FAR 52.227-14 unlimited-rights delivery exposure. | If custom SPFx/Power Platform components are built, VA gets unlimited rights to that code — a contract-negotiation conflict with a commercial ISV. |
| A8 | Progress reporting cadence is **monthly** (PD §5.7.1.1 contains an unresolved `<Weekly or Monthly> Progress Reports` placeholder). | Weekly reporting roughly doubles the prime's recurring reporting LOE. | Add ~10–14 hrs/mo across PM + PM Support. |

---

## 1. Work Breakdown — Prime vs. ISV vs. VOSB Teammate

Delivery team modeled as three parties:

- **PRIME** — the solo VOSB LLC. Program management, VA/COR interface, compliance administration, deliverable control, subcontract management. No hands-on engineering.
- **ISV** — the FedRAMP-authorized SharePoint-native document/records governance vendor (AvePoint or functional equivalent). Platform, FedRAMP artifacts, core configuration/integration engineering, product support, continuous monitoring.
- **VOSB-2** — a second small SDVOSB/VOSB technical teammate (see §4 for why this is recommended rather than optional). M365/SharePoint configuration support, content migration, taxonomy, Section 508 testing, training/job aids, Tier-1 user support.

### 1.1 Product / functional requirements (PD §1.0, §1.1, Table 1 Salient Characteristics)

| PD requirement (Table 1) | Owner | Notes |
|---|---|---|
| SharePoint Online-native integration OR SharePoint-embedded SaaS app | ISV | Core platform. Prime confirms the delivered model matches the CLIN description (PD Table 0 line item: "SharePoint Online-Native application"). |
| Support ~400,000 read-access users | ISV | Subject to A4 clarification. ISV supplies scale/performance evidence. |
| SOP content renders as formatted readable page (not a file needing a separate app) | ISV | Primary functional differentiator; drives the "no Document Library navigation" requirement. |
| Catalog/TOC view: title, version #, synopsis of changes, effective date, direct hyperlinks | ISV config + **VOSB-2** (metadata model, content type design) | |
| Complete revision history; attachments/references preserved per version at publication | ISV | |
| Archived versions read-only, accessible to authorized personnel for audit | ISV | |
| Future-dated scheduled publication with automatic archival of prior active version | ISV | Workflow configuration; highest-complexity config item. |
| RBAC: end user (read), content admin (create/edit/publish), system admin | ISV config; **PRIME** reviews role matrix against VA Least Privilege expectations | |
| Draft/pending isolation from end-user view | ISV | |
| End users never navigate a SharePoint Document Library | ISV | Acceptance-relevant — verify explicitly in UAT script. |
| Search/filter by title, doc number, effective date, category, keyword | ISV + **VOSB-2** (metadata/taxonomy) | |
| Automated notifications (upcoming publications, expirations, review cycles) | ISV | |
| Renders on Windows desktop, tablet, mobile | ISV; **VOSB-2** verifies in 508/device test matrix | |
| Entra ID (Azure AD) SSO | ISV + VA OIT tenant admins; **PRIME** brokers the VA-side coordination | Dependency on VA, not on us — track as external dependency. |
| Section 508 / WCAG 2.1 AA | ISV (ACR/VPAT + remediation); **VOSB-2** independent test; **PRIME** coordinates VA 508 Office review | Note the PD conflict: §2.1 cites **WCAG 2.0 A/AA**, Table 1 cites **WCAG 2.1 AA**. Plan to the stricter (2.1 AA). |
| FedRAMP Moderate OR operation entirely within VA's existing M365 tenant | ISV | The "entirely within VA tenant" alternative is a meaningfully different compliance path — worth an RFI question on whether VA will accept it. |
| IPv6-only + dual-stack | ISV (USGv6 statement) | See R-5; this is unlikely to be literally satisfiable for an M365-dependent service. |
| Sustainable products | N/A per Table 1 | **PRIME** still files a one-line self-certification/non-applicability statement per §3.0. |

### 1.2 General requirements (PD §5.x)

| PD § | Requirement | PRIME | ISV | VOSB-2 |
|---|---|---|---|---|
| 5.1 | VA Technical Reference Model (TRM) — only TRM-approved technologies; provide all info needed for TRM approval **prior to use on VA network** | Owns the TRM entry/renewal workflow, chases VA TRM POC, tracks decision | Supplies product technical data, version roadmap, dependency list | — |
| 5.2 | Zero Trust / VA Critical Security Controls — **non-negotiable, POA&Ms will not be accepted** for new systems | Tracks control-by-control evidence, maintains the evidence register, escalates gaps to CO/COR | Implements and evidences every control | — |
| 5.3 | SSN Reduction / ICN as primary identifier / MPI integration | Drafts the applicability statement | Confirms no SSN storage; identity is Entra ID only | — |
| 5.4 | IPv6-only and dual-stack (USGv6, NIST SP 500-267Br1, SP 800-119) | Submits ISV compliance statement, negotiates any deviation with CO | Produces USGv6 posture statement | — |
| 5.5 | All software licenses + licensing maintenance for life of contract | Procures, administers, reconciles | Supplies | — |
| 5.6 | TIC 3.0 / VA Directive 6513 | Coordination only | Provides architecture evidence | — |
| 5.7 | Generative AI | **Negative attestation** (no AI in solution) + contract-change trigger if that ever changes | Confirms in teaming agreement that no AI feature will be enabled in the VA tenant without prime's written approval | — |
| 5.8 | SHARE IT Act / FAR 52.227-14 unlimited rights to custom code | Maintains a custom-code register; delivers at contract end | Delivers any custom-developed code + docs, data models, schemas, config scripts | Delivers any custom artifacts it produces |

### 1.3 FedRAMP / ATO / continuous monitoring (PD §6.1 — assumed path per A2)

| PD §6.1 obligation | Due | PRIME | ISV |
|---|---|---|---|
| FISMA compliance | Continuous | Oversight | Owns |
| Remain FedRAMP-compliant; make documentation/logical access available | Continuous | Coordinates VA access requests | Owns |
| FedRAMP-authorized at required impact level (Moderate assumed) | At award | Verifies in FedRAMP Marketplace pre-teaming | Owns |
| Assist with VA ATO process | Continuous | **Runs the VA-side cadence**: DTC/ISSO meetings, action tracking, escalation | Technical content |
| Provide SSP **repository ID + link to VA PM/COR/DTC within 5 calendar days of award** | Award + 5 cal days | Transmits, logs, confirms receipt | Supplies |
| Develop **VA Implementation Diagram (VAID)** with VA DTC SME | Early base year | Schedules DTC SME sessions, tracks to closure | Authors |
| Provide most recent 3PAO **SAP** results | Early base year | Transmits | Supplies |
| Complete 3PAO **SAR** | Base year | Tracks | Owns (3PAO engagement) |
| Most recent monthly production scans + scan upload schedule **within 30 cal days of award** | Award + 30 cal days | Transmits, logs | Supplies |
| Availability for monthly ConMon meetings **within 30 cal days of award** | Award + 30 cal days | Provides prime availability + names ISV participants | Supplies |
| **1-hour** notification of new/unanticipated vulnerabilities or failed safeguards | Continuous, 24/7 | **Prime is the notifying party to VA** — requires an on-call chain (see §6, R-3) | Flow-down obligation, 1-hour to prime |
| FedRAMP data management compliance | Continuous | Oversight | Owns |
| VA ATO issued before live VA data | Gate | Manages the gate; sequences non-production work behind it | Supports |
| Participate in FedRAMP ConMon per Strategy Guide | Continuous | Attends, minutes, action tracking | Owns technical |
| Monthly Agency + FedRAMP **Sustainment meetings** post-ATO | Monthly | Attends, records, reports to COR | Attends |
| **Continuous Monitoring Monthly Scans** + **monthly POA&M reports** | Monthly | Reviews, packages, submits, tracks POA&M aging | Produces |
| **Monthly VA License Report** — subscription license counts **by specific VA site** | Monthly | Assembles and submits; reconciles against ISV telemetry + VA tenant data | Supplies raw usage data |

> **Dependency flag:** the Monthly VA License Report requires license counts broken out **by VA site**. Tenant-wide Entra SSO does not naturally produce site-level attribution. Confirm with the ISV, pre-award, that it can produce site-level reporting; otherwise the prime inherits a manual reconciliation burden every month. Raise as an RFI comment on PD sufficiency (RFI item: "Does the draft PD provide sufficient detail…").

### 1.4 Personnel security (PD §7.1, §8.0) — **100% PRIME-owned**

This is the clearest block of genuinely prime-performed labor and should be described that way in any capability statement.

| Obligation | Due | Owner |
|---|---|---|
| Prescreen all personnel requiring system access | Pre-onboarding | PRIME |
| **Contractor Staff Roster** to COR (Deliverable A) — prime + all subcontractor employees, full name, DOB, POB, BI level, facility, BI submit date, PIV issue date, PIV number, PIV no-longer-needed date, notification date, return date | **3 business days after award**; refreshed within 5 working days after each calendar quarter; within **1 day** of any change | PRIME |
| Full SSNs to COR via FIPS-validated encrypted channel | With roster | PRIME |
| OF-306, Self-Certification of Continuous Service, VA Form 0710, PSAC Fingerprint Request Form | **5 days after award** | PRIME collects from all parties |
| Coordinate nearest VA electronic fingerprinting office through COR | Early | PRIME |
| eAPP (SF-85/85P/86) submission; signed signature pages encrypted to COR **within 3 business days** of PSAC notification | Per-person | PRIME chases each individual |
| VA Privacy & Information Security Awareness + Rules of Behavior (TMS #10176), initial and annual; certificates to COR **within 5 days of contract initiation** and annually | Recurring | PRIME |
| Withdraw any unfavorably adjudicated employee | On notice | PRIME |
| **24-hour** written notice to COR/CO on separation, discontinuation, threat, undisclosed background change, revoked work authorization | Continuous | PRIME |
| PIV badge return to nearest PIV Badge Issuance Office; VA property return | On offboarding | PRIME |

### 1.5 Addendum B — VA information security/privacy (recurring, prime-managed)

| Obligation | Cadence | Owner |
|---|---|---|
| **1-hour** suspected security/privacy incident report to VA ESD (855-673-4357), then incident number to COR/CO within 1 hour | 24/7/365 | PRIME (flow-down to ISV/VOSB-2) |
| Incident detail package (date/time, individuals, location, cause, data volume, remediation) + rolling written updates | Per incident | PRIME assembles, ISV supplies facts |
| **Annual** privacy and security self-assessment, copies to COR/CO | Annual (base + option) | PRIME coordinates, ISV produces |
| Data destruction plan per VA Dir 6500 / NIST 800-88, prior to termination/completion; self-certification within 30 business days of termination | End of contract | PRIME submits, ISV executes |
| **SBOM** in an NTIA-conformant format | At delivery + on major version change | ISV; PRIME transmits |
| Secure software development self-attestation per OMB M-26-05 / EO 14028 (or 3PAO assessment in lieu) | At award and on major version change | ISV; PRIME transmits |
| Cryptographic system documentation; FIPS 140-2/successor + NIST 800-52; remote key establishment; 30-business-day emergency re-key capability | At award | ISV |
| Supply chain risk management documentation (chain of custody, inventory mgmt, integrity mgmt for sub-supplier components); FIPS-conformant hash for delivered software/patches; 15 CFR Part 7 ICTS compliance | At award | ISV; PRIME maintains the file |
| Audit/assessment support (VA, OIG, GAO, 3PAO) — commence within 30 business days of notice | On demand | PRIME coordinates; ISV provides evidence |
| Vulnerability/material defect disclosure summary within 30 business days of discovery | Per event | ISV; PRIME transmits |
| Remediation per VA ISKS timelines / CISA BOD 22-01, BOD 19-02 | Continuous | ISV |

### 1.6 Consolidated deliverables register

| ID | Deliverable | PD § | Cadence | Author | Submitter |
|---|---|---|---|---|---|
| A | Contractor Staff Roster | 8.0 / Tbl 4 | Award+3 bd; quarterly; 1 day on change | PRIME | PRIME |
| B | SSP repository ID + link | 6.1 | Award+5 cal days | ISV | PRIME |
| C | Personnel security forms package (OF-306, VA 0710, PSAC fingerprint, continuous service) | 8.0 | Award+5 days | PRIME | PRIME |
| D | TMS #10176 training certificates + signed Rules of Behavior | Add. B §4 | Award+5 days; annual | PRIME | PRIME |
| E | Most recent 3PAO SAP results | 6.1 | Early base | ISV | PRIME |
| F | VA Implementation Diagram (VAID) | 6.1 | Base year, with VA DTC SME | ISV | PRIME |
| G | Most recent production scans + scan upload schedule | 6.1 | Award+30 cal days | ISV | PRIME |
| H | ConMon meeting availability | 6.1 | Award+30 cal days | PRIME | PRIME |
| I | 3PAO Security Assessment Report (SAR) | 6.1 | Base year | ISV (3PAO) | PRIME |
| J | Continuous Monitoring Monthly Scans | 6.1 | Monthly post-ATO | ISV | PRIME |
| K | POA&M Reports | 6.1 | Monthly | ISV | PRIME |
| L | **Monthly VA License Report** (counts by VA site) | 6.1 | Monthly post-ATO | ISV data + PRIME assembly | PRIME |
| M | Progress Report | 5.7.1.1 placeholder | Monthly (A8) | PRIME | PRIME |
| N | Section 508 ACR/VPAT + conformance demonstration | 2.3 | At delivery; on major release | ISV + VOSB-2 test | PRIME |
| O | Sustainable products non-applicability self-certification | 3.0 | At award | PRIME | PRIME |
| P | SBOM | Add. B | At delivery; major version | ISV | PRIME |
| Q | Secure software development self-attestation (M-26-05) | Add. B | At award; major version | ISV | PRIME |
| R | Annual privacy & security self-assessment | Add. B | Annual | ISV + PRIME | PRIME |
| S | Data destruction plan + end-of-contract self-certification | Add. B | Pre-termination; +30 bd | ISV + PRIME | PRIME |
| T | AI Statement of Attestation / AI documentation package | 5.7 | **N/A per A1** | — | — |

**19 active deliverables, 5 of them recurring monthly.** That recurring monthly load (J, K, L, M, plus ConMon/Sustainment meeting attendance and roster currency) is the structural argument for why this is not a one-person job — see §2.

---

## 2. Prime-Side Labor Categories and Level of Effort

### 2.1 Can one person do this alone? No.

Four specific PD obligations make a single-person delivery team untenable, independent of total workload:

1. **1-hour incident reporting, 24/7/365** (PD §6.1 and Addendum B §5). A solo owner cannot credibly staff a one-hour notification SLA across vacation, illness, travel, and sleep. A named alternate with VA-credentialed access is required.
2. **1-day roster update on any personnel change** (PD §8.0). Same coverage problem, at a 1-business-day SLA.
3. **Key-person single point of failure across a 24-month potential PoP.** A CO evaluating a PM-only prime will look for succession/backup. Having none is a scoring liability and a real delivery risk.
4. **Simultaneous monthly cycle.** ConMon scans + POA&M review + License Report reconciliation + Progress Report + Sustainment meeting all land in the same window each month, while the owner is also doing business development on other pursuits.

**Conclusion:** the plan assumes **1 full-time-equivalent-in-aggregate prime team composed of the owner plus 2–3 fractional/part-time roles**, not 1.0 FTE of one person. This is still a "PM-only prime" model — none of these roles do hands-on platform engineering.

### 2.2 Prime labor categories

| Code | Labor category | Role on this contract | Status | VA access / BI needed |
|---|---|---|---|---|
| **P1** | **Program Manager (Owner)** — Key Personnel | COR/VA PM interface, contract management, subcontract management, monthly progress reporting, escalation authority, ConMon/Sustainment meeting lead, risk and change management | Owner, W-2 | Yes — PIV, BI per §7.1 tier |
| **P2** | **Program Support Specialist / Deputy PM** | Deliverable register upkeep, roster administration, forms chasing, training certificate tracking, meeting minutes, license report assembly and reconciliation, subcontractor invoice review, **designated alternate for the 1-hour/24-hour notification chain** | Fractional 1099 or part-time W-2 | Yes — PIV, same tier |
| **P3** | **Compliance / Information Assurance Coordinator (fractional ISSO-equivalent)** | ConMon artifact review, POA&M aging and escalation, VA TRM submission and renewal, Zero Trust control evidence register, incident coordination, annual privacy/security self-assessment coordination, Addendum B artifact custody (SBOM, M-26-05 attestation, crypto docs, SCRM docs) | Fractional consultant, ~2 days/week early, ~1 day/week steady | Yes — PIV |
| **P4** | **Section 508 / Accessibility Test Coordinator** | Independent WCAG 2.1 AA validation against PD §2.1 scoping (E204, E205, E207, E208), assistive-technology compatibility verification, defect log to ISV, VA 508 Office liaison, acceptance-testing evidence per §2.3 | Task-based / burst, not an FTE | Possibly — depends on test environment access |

> **Routing note:** P3's scope (Zero Trust control evidence, ConMon, incident response, FedRAMP artifact custody) should be reviewed by `security-compliance-lead` before this narrative is finalized. I have not validated the control-evidence approach against VA ISKS specifics.

> **Staffing option:** P2, P3, and P4 can all be sourced from **VOSB-2** rather than bought as independent consultants. Doing so makes their cost count toward the similarly-situated 50% test (see §4) instead of being neutral-to-negative. This is the recommended structure.

### 2.3 Level of effort — Base Year (12 months)

**Phase 1 — Transition & Implementation (Months 1–3, Dec 2026 – Feb 2027).** Front-loaded: award+3-day roster, award+5-day forms and SSP repository ID, award+30-day scans and ConMon availability, kickoff, VAID development, TRM submission, configuration design reviews, content migration planning.

| Role | Hrs/month | 3-month subtotal |
|---|---|---|
| P1 Program Manager (Owner) | 90 | 270 |
| P2 Program Support Specialist | 40 | 120 |
| P3 Compliance/IA Coordinator | 40 | 120 |
| P4 Section 508 Coordinator | ~20 avg (burst in Mo 2–3) | 60 |
| **Phase 1 total** | | **570** |

**Phase 2 — Steady State O&M (Months 4–12).** Monthly deliverable cycle, ConMon/Sustainment meetings, UAT and acceptance, 508 acceptance, quarterly roster refresh, option-year planning.

| Role | Hrs/month | 9-month subtotal |
|---|---|---|
| P1 Program Manager (Owner) | 55 | 495 |
| P2 Program Support Specialist | 30 | 270 |
| P3 Compliance/IA Coordinator | 20 | 180 |
| P4 Section 508 Coordinator | 8 | 72 |
| **Phase 2 total** | | **1,017** |

**Base Year prime-side total: ~1,587 hours**

| Role | Base year hours | FTE-equiv (@1,860 hrs) |
|---|---|---|
| P1 Program Manager (Owner) | 765 | 0.41 |
| P2 Program Support Specialist | 390 | 0.21 |
| P3 Compliance/IA Coordinator | 300 | 0.16 |
| P4 Section 508 Coordinator | 132 | 0.07 |
| **Total** | **1,587** | **0.85** |

Note the shape: the owner is at ~41% utilization on this contract, which is the realistic ceiling for a solo owner who must also run capture, corporate admin, and other pursuits. The remaining ~0.44 FTE is genuinely other people's time.

### 2.4 Level of effort — Option Year (12 months)

No implementation surge; recurring compliance, sustainment, annual re-certifications (TMS #10176 annual training, annual privacy/security self-assessment, 508 re-validation on major releases), plus a short option-exercise ramp in Month 1.

| Role | Hrs/month | Plus one-time | Option year hours | FTE-equiv |
|---|---|---|---|---|
| P1 Program Manager (Owner) | 50 | +40 (option ramp) | 640 | 0.34 |
| P2 Program Support Specialist | 28 | — | 336 | 0.18 |
| P3 Compliance/IA Coordinator | 18 | — | 216 | 0.12 |
| P4 Section 508 Coordinator | 4 | +40 (annual re-validation) | 88 | 0.05 |
| **Total** | | | **1,280** | **0.69** |

**Two-year prime-side total: ~2,867 hours.**

### 2.5 ISV / subcontractor level of effort (for sizing the split only)

Not the prime's cost to control, but needed for §3–4.

| ISV workstream | Base year hrs | Option year hrs |
|---|---|---|
| Solution configuration (Task 1.1): content types, TOC/catalog, publication + archival workflow, RBAC, notifications, Entra SSO integration, branding, rendering | 900–1,300 | 150–250 |
| Content migration + taxonomy execution (SOP inventory, forms, job aids) | 250–450 | 50–100 |
| VA ATO support: VAID, 3PAO SAP/SAR coordination, Zero Trust control evidence, TRM data | 250–400 | 60–120 |
| Continuous monitoring: monthly scans, POA&M, sustainment meetings, license telemetry | 180–240 | 180–240 |
| 508 remediation against defect log | 80–160 | 40–80 |
| Tier-2/3 technical support (Task 1.2), training material, release management | 200–300 | 250–350 |
| **ISV professional services subtotal** | **~1,860–2,850 (midpoint ~2,300)** | **~730–1,140 (midpoint ~900)** |

*Separately:* the **subscription/license fee** for ~400K named users. Not labor. Potentially the single largest line item on the contract, and treated as materials/ODC for LOS purposes (see §4.2).

### 2.6 Recommended VOSB-2 level of effort

If VOSB-2 absorbs P2/P3/P4 plus takes on migration, taxonomy, 508 testing, training development, and Tier-1 support from the ISV scope:

| VOSB-2 workstream | Base year hrs | Option year hrs |
|---|---|---|
| Absorbed P2/P3/P4 roles | 822 | 640 |
| Content migration + taxonomy (moved from ISV) | 300 | 60 |
| 508 independent testing (moved from ISV) | 120 | 60 |
| Training material / job aids / change management | 200 | 80 |
| Tier-1 user support (moved from ISV) | 300 | 360 |
| **VOSB-2 subtotal** | **~1,742** | **~1,200** |

Under this structure the ISV's professional services drop to roughly **1,600–1,800 base / 600–700 option** hours.

---

## 3. Labor Cost Split — Prime vs. Subcontractor

> **Rates below are placeholders purely to produce a ratio.** `pricing-cost-analyst` should replace every rate with actual wrap rates, the firm's indirect structure, and real ISV/teammate quotes. Do not treat any dollar figure here as a price.

**Placeholder fully-burdened billing rates:** P1 $165/hr · P2 $105/hr · P3 $140/hr · P4 $120/hr · VOSB-2 blended $135/hr · ISV professional services blended $200/hr.

### 3.1 Scenario A — Prime + ISV only (no second VOSB)

| Party | Base year labor | Option year labor | 2-yr labor |
|---|---|---|---|
| PRIME (P1–P4, all in-house/independent consultants) | ~$225K | ~$182K | ~$407K |
| ISV professional services (2,300 / 900 hrs @ $200) | ~$460K | ~$180K | ~$640K |
| **Total labor** | **~$685K** | **~$362K** | **~$1,047K** |
| **Prime share of labor** | **~33%** | **~50%** | **~39%** |

**Scenario A fails the 50% test in the base year.** Even crediting P2/P3/P4 as prime employees (which requires them to be actual employees, not independent contractors — see §4.3), base-year prime share lands near one-third.

### 3.2 Scenario B — Prime + VOSB-2 + ISV (RECOMMENDED)

| Party | Base year labor | Option year labor | 2-yr labor |
|---|---|---|---|
| PRIME (P1 owner only, employee labor) | ~$126K | ~$106K | ~$232K |
| VOSB-2 (similarly situated) | ~$235K | ~$162K | ~$397K |
| ISV professional services (~1,700 / ~650 hrs @ $200) | ~$340K | ~$130K | ~$470K |
| **Total labor** | **~$701K** | **~$398K** | **~$1,099K** |
| **Similarly-situated share (Prime + VOSB-2)** | **~$361K / 51.5%** | **~$268K / 67%** | **~$629K / 57%** |

**Scenario B clears 50% in both periods**, with the base year clearing by a thin ~1.5-point margin — too thin to bid without a cushion.

### 3.3 Scenario C — Scenario B with additional scope pulled to the VOSB team (RECOMMENDED TARGET)

Move release-management coordination, UAT administration, and a further slice of Tier-1/Tier-2 triage from ISV to VOSB-2 (≈ +250 base / +150 option hours), and move P2/P3/P4 to VOSB-2 employment rather than independent consultants:

| Party | Base year labor | Share | Option year labor | Share |
|---|---|---|---|---|
| PRIME | ~$126K | 18% | ~$106K | 27% |
| VOSB-2 | ~$269K | **39%** | ~$182K | **46%** |
| ISV professional services | ~$290K | 42% | ~$105K | 27% |
| **Similarly-situated total** | **~$395K** | **~58%** | **~$288K** | **~73%** |

**Target the Scenario C structure: ~58% similarly-situated in the base year, ~73% in the option year**, giving roughly 8 points of margin against the 50% floor for the tighter of the two periods.

### 3.4 What this means for `pricing-cost-analyst`

- Model **Scenario C** as the baseline. Carry Scenario A as a downside case to show what happens if no VOSB-2 teammate is secured.
- The prime's *own* labor is only ~18% of contract labor in the base year. **The 50% threshold is met by prime + similarly-situated VOSB, not by the prime alone.** The RFI response must name the VOSB teammate(s) — RFI §37 explicitly asks for the prime's planned percentage and, if under 50%, the names of team members filling the gap.
- **Licenses are excluded from the LOS base as materials** (13 CFR 125.6(c)/(e)(3) for services). This is load-bearing. If licenses were included, no plausible structure reaches 50%. Get `compliance-contracts-officer` to confirm before the ratio is asserted anywhere externally.
- Add a distinct pricing element for ISV **subscription/licensing** at the ~400K-user scale. It is not modeled above and may exceed all labor combined.

---

## 4. Limitation on Subcontracting — Analysis and Open Questions

### 4.1 The applicable test

For a VOSB set-aside **services** contract: at least 50% of the amount paid by the Government for contract performance must be spent on employees of the prime **or employees of other similarly situated entities** (other VA-verified SDVOSB/VOSB). RFI §22 and §37 both ask this directly. §37 is the controlling language for our purposes: *"whether at least 50% of the cost incurred would be expended for prime employees or employees of other eligible SDVOSB/VOSB firms… include the prime planned percentage and if under 50%, the names of the potential team members."*

### 4.2 Unresolved: is this a supply or a service buy?

**NAICS 541519** (Other Computer Related Services) is a services code. **PSC 7A21** is a software *product* code. The LOS test is materially different for supplies (and the nonmanufacturer rule may come into play, with the ISV as manufacturer). The CLIN structure in PD Table 0 — a line item with a part number and quantity for a "SharePoint Online-Native application" — reads like a supply buy.

**Action:** `compliance-contracts-officer` to resolve, and consider raising it as an RFI comment (the RFI invites comments on PD sufficiency). Our entire 50% story depends on which test applies. Flagging to `principal` as well, since it may affect whether priming is viable at all.

### 4.3 Independent contractors do not automatically count as "employees"

P2/P3/P4 engaged as 1099 consultants of the prime are not clearly "prime employees" for LOS purposes. Two clean options:
- Bring them on as part-time W-2 employees of the prime (increases prime's countable share, increases the prime's administrative and payroll burden), **or**
- Source them through VOSB-2 as VOSB-2 employees (countable as similarly situated, lower prime admin burden). **Recommended.**

### 4.4 VOSB-2 selection criteria

- VA-verified SDVOSB or VOSB in SBA VetCert (verify status currency at proposal time and re-verify at award).
- Demonstrated M365/SharePoint Online configuration and migration past performance — ideally with VA.
- Staff already holding VA PIV credentials from prior VA work. **This is worth weighting heavily** — it directly mitigates the largest schedule risk (R-1).
- Willing to sign a teaming agreement with LOS-supporting reporting (monthly labor-dollar reporting so the prime can evidence the 50% test throughout performance).

---

## 5. Schedule Model

### 5.1 Base year milestone sequence

| Window | Milestone | Gate/Dependency |
|---|---|---|
| Award + 3 bd | Contractor Staff Roster submitted (Deliverable A) | Requires DOB/POB/SSN from every named individual **collected pre-award** |
| Award + 5 cal days | SSP repository ID + link to VA PM/COR/DTC (B) | ISV supplies |
| Award + 5 days | Personnel security forms package (C); TMS #10176 certs (D) | |
| Award + 5–10 days | Kickoff with VA PM/COR; PMP and communications plan | |
| Award + 2–6 weeks | Electronic fingerprinting; SAC submission and adjudication | **Critical path** |
| Award + 30 cal days | Recent production scans + upload schedule (G); ConMon availability (H) | |
| Month 1–2 | VA TRM submission initiated | Must complete **before use on VA network** |
| Month 1–3 | VAID developed with VA DTC SME (F); 3PAO SAP results (E) | |
| Month 2–4 | PIV issuance (post-favorable SAC + BI scheduled) | **Gate for VA network access** |
| Month 2–5 | Configuration build in ISV/non-production environment; taxonomy and content type design; migration inventory | Can proceed **without** VA ATO if no live VA data |
| Month 3–6 | 3PAO SAR (I); VA ATO package submission and adjudication | **Gate for live VA data** |
| Month 4–6 | Section 508 testing, ACR/VPAT, defect log, remediation (N) | |
| Month 5–7 | **VA ATO issuance (target)** | Hard gate |
| Month 6–8 | Content migration with live data; UAT; acceptance at destination | Post-ATO |
| Month 7–12 | Steady-state O&M; monthly J/K/L/M cycle; Sustainment meetings | |
| Month 10–11 | Option-year readiness review; annual privacy/security self-assessment (R) | |

### 5.2 The schedule problem in one sentence

Under the §6.1 path, **VA ATO may not land until Month 5–7 of a 12-month base year**, leaving roughly 5–7 months of actual production operation in the base period. Every proposal narrative should sequence non-ATO-dependent work (design, configuration in the ISV boundary, taxonomy, training material, 508 testing against non-production) into Months 1–6 so the ATO gate is not the critical path for everything.

---

## 6. Risks and Dependencies

Ranked by expected impact on a solo-owner prime.

### R-1 — Background investigation / PIV lead time (HIGH / LIKELY)
Roster due 3 business days after award; forms in 5 days; fingerprints coordinated through the COR; eAPP turned around in 3 business days per person. Unescorted access requires favorably adjudicated SAC + TMS #10176 + signed Rules of Behavior + valid PIV; PIV issues only after favorable SAC *and* DCSA-scheduled BI. Realistic elapsed time to a working PIV: **6–14 weeks**, longer if PD Table 3 resolves to Tier 3/High.
**Mitigations:** (1) collect all roster data (full name, DOB, POB, SSN) from prime, VOSB-2, and ISV named staff **before** award so Deliverable A goes out on day 1, not day 3; (2) weight VOSB-2 selection toward firms with staff holding current VA PIVs; (3) minimize the PIV-required roster per A6 — SaaS outside the VA boundary means most ISV engineers need no VA network access; (4) front-load non-access-dependent work; (5) name a backup for every PIV-required role so one unfavorable adjudication doesn't stop work.

### R-2 — VA ATO timeline, not just FedRAMP status (HIGH / LIKELY)
FedRAMP authorization ≠ VA authorization. PD §6.1 is an entire additional workstream (VAID with a VA DTC SME, 3PAO SAR, scans, ConMon onboarding) and "successful issuance of a VA ATO will be required before live VA data can be used."
**Mitigations:** (1) **verify pre-teaming whether the ISV already holds a VA ATO** — if yes, PD §6.2 applies and this risk largely disappears; make it a teaming go/no-go; (2) require the ISV to name its ATO/FedRAMP program lead as a dedicated resource in the teaming agreement; (3) propose a phased acceptance schedule that decouples configuration acceptance from data-migration acceptance; (4) ask VA in the RFI response whether the "operation entirely within the existing VA M365 tenant" alternative in PD Table 1 would shorten the authorization path.

### R-3 — 1-hour incident notification, 24/7/365, with a solo prime (HIGH / MODERATE)
Two separate 1-hour clocks: vulnerability/safeguard-failure notification (§6.1) and suspected security/privacy incident reporting to VA ESD plus incident number to COR within one hour (Addendum B §5). Addendum B also attaches **liquidated damages** under VAAR 852.211-76 for data breach costs.
**Mitigations:** (1) documented on-call roster — P1 primary, P2 alternate, both PIV-credentialed; (2) 30-minute flow-down SLA on the ISV and VOSB-2 so the prime has time inside the 1-hour window; (3) pre-written notification templates and a standing ESD contact card; (4) cyber liability insurance sized against the liquidated damages exposure — route to `compliance-contracts-officer` and `security-compliance-lead`; (5) indemnification and insurance requirements in the ISV teaming agreement, since the prime carries VA-facing liability for an incident occurring inside the ISV's boundary.

### R-4 — LOS 50% achievability and the supply/service classification (HIGH / MODERATE)
See §4. Prime's own labor is ~18% of base-year labor under the recommended structure. The 50% is met only by adding VOSB-2. If no suitable VOSB-2 is secured, or if licenses are ruled into the LOS base, or if the buy is classified as a supply, the prime position may not be viable.
**Mitigations:** identify and letter-of-intent a VOSB-2 teammate before any proposal; get a written compliance read on the LOS base; carry Scenario A as the documented downside. Escalate to `principal` if VOSB-2 cannot be secured — that is a teaming-strategy decision, not a technical one.

### R-5 — IPv6-only requirement vs. M365 reality (MODERATE / LIKELY)
PD §5.4 requires the solution to support **IPv6-only** operation per OMB M-21-07 and the USGv6 profile, and Table 1 restates it. A SharePoint Online-native application inherits Microsoft 365's network posture, which is not fully IPv6-only. This is likely unsatisfiable as literally written by *any* offeror.
**Mitigation:** submit as an RFI comment under the PD-sufficiency question; propose dual-stack compliance with a documented IPv6-only readiness statement; get the CO's position in writing before bid.

### R-6 — "400,000 concurrent read-access users" (MODERATE / LIKELY)
Table 1 says concurrent; §1.0 says "enterprise user base of approximately 400,000." The difference is orders of magnitude in performance engineering and, more importantly, in license cost.
**Mitigation:** RFI clarification question. Price the license line with a clearly stated user-count basis so `pricing-cost-analyst` isn't guessing.

### R-7 — Monthly VA License Report site-level attribution (MODERATE / MODERATE)
See the dependency flag in §1.3. If the ISV cannot produce license counts by VA site, the prime inherits a recurring manual reconciliation of unknown effort.
**Mitigation:** pre-award technical confirmation from the ISV; if unavailable, add ~8–12 hrs/month to P2 and flag the gap in the RFI response.

### R-8 — Key-person concentration (MODERATE / MODERATE)
One owner, no bench. Illness, a competing pursuit, or a family event puts a 3-business-day and several 1-day SLAs at risk.
**Mitigation:** the P2 alternate arrangement in §2.2; documented runbooks for every recurring deliverable so a substitute can execute; name the alternate in the proposal as backup Key Personnel.

### R-9 — Scope creep into Generative AI (MODERATE / LOW)
A1 assumes no AI. But ISVs ship AI features into SaaS products continuously, often enabled by default. If an AI-assisted search or summarization capability lights up in the VA tenant, PD §5.7's full apparatus attaches retroactively — and §5.7 makes compliance "a material condition of eligibility for payment," with termination for cause as a stated remedy.
**Mitigation:** contractual prohibition in the teaming agreement on enabling any AI/LLM feature in the VA tenant without the prime's prior written approval; ISV notice obligation on AI feature roadmap; a standing agenda item in monthly ISV reviews. Route to `security-compliance-lead`.

### R-10 — SHARE IT Act / data rights conflict with a commercial ISV (MODERATE / LOW)
PD §5.8 and Addendum B require unlimited Government rights (FAR 52.227-14) to custom code first produced, including documentation, data models, schemas, configuration scripts, and build/deploy artifacts. A commercial ISV will resist anything that touches product IP.
**Mitigation:** negotiate the boundary explicitly in the teaming agreement — COTS product IP stays with the ISV; VA-specific custom artifacts are deliverable with unlimited rights. Maintain a custom-code register from day 1 (P3 task). Route to `compliance-contracts-officer`.

### R-11 — Zero Trust controls with no POA&M relief (MODERATE / LOW)
PD §5.2 states the VA Critical Security Controls are "not negotiable" and that **POA&Ms will not be accepted** for new systems. Any control the ISV cannot implement is a hard stop, not a managed finding.
**Mitigation:** control-by-control gap assessment with the ISV **before** teaming commitment, not after award. Route to `security-compliance-lead`.

### R-12 — SSN reduction / MPI-ICN integration as written (LOW / MODERATE)
PD §5.3 requires integration with VA Master Person Index for identity traits using ICN as primary identifier. For an SOP/forms document library authenticating employees via Entra ID, this is almost certainly non-applicable — but as written it would require an MPI integration with real cost.
**Mitigation:** RFI comment requesting confirmation of non-applicability; carry a contingency note for `pricing-cost-analyst`.

### R-13 — ISV channel conflict (LOW / MODERATE)
The ISV may bid direct, or through a large integrator, or team with a competing SDVOSB.
**Mitigation:** exclusivity or at minimum a non-circumvention clause in the teaming agreement for this specific opportunity. Owner-to-owner relationship work by `capture-manager` during the RFI window; a demonstration offer to VA (RFI §29 invites this) is a natural joint activity that surfaces the ISV's intent early.

### R-14 — Option year not exercised (LOW / MODERATE)
At the Government's discretion.
**Mitigation:** avoid fixed commitments (multi-year VOSB-2 retainers, long-term consultant contracts) that extend past the base period without a termination-for-convenience flow-down.

---

## 7. RFI Response Recommendations (for `capture-manager` / `proposal-manager`)

The RFI is due **1:00 PM EST, 30 Sept 2026** to Ana.Subashi@va.gov, max **6 pages**. Items this plan surfaces that belong in that response:

**PD sufficiency comments (RFI invites these directly):**
1. Table 1 "400,000 concurrent read-access users" vs. §1.0 "user base of approximately 400,000" — request clarification of concurrency vs. named users.
2. PD Table 3 (§7.1) position risk designations are **blank** for both Task 1.1 and Task 1.2 — request tier designation, as it drives BI type, cost, and onboarding schedule.
3. IPv6-only (§5.4) is likely unsatisfiable for any SharePoint Online-native solution — request confirmation that dual-stack with an IPv6-readiness statement is acceptable.
4. Impact level placeholders in §6.0/§6.1/§6.2 are unfilled (`<<Insert Impact Level from the Data Security Categorization>>`) — request the categorization; Table 1 implies Moderate.
5. §5.7.1.1 contains an unresolved `<Weekly or Monthly> Progress Reports` placeholder — request the intended cadence.
6. §5.3 SSN reduction / MPI-ICN integration — request confirmation of non-applicability for an Entra-ID-authenticated document repository.
7. Request confirmation of whether "operation entirely within the existing VA M365 tenant" (Table 1, Data Residency) is an accepted alternative to FedRAMP Moderate, and whether it shortens the VA authorization path.
8. §2.1 cites WCAG **2.0** A/AA while Table 1 cites WCAG **2.1** AA — request reconciliation.
9. NAICS 541519 (services) vs. PSC 7A21 (software product) and the part-number/quantity CLIN structure — request confirmation of whether this will be solicited as supplies or services, as it governs the limitation-on-subcontracting test.
10. The RFI DESCRIPTION paragraph states the purpose is to "modernize and optimize its warehouse operations," which appears inconsistent with the document control scope — worth a polite note, as it suggests the RFI narrative was adapted from another requirement.

**Required content per RFI §22/§28/§37:** name the VOSB-2 teammate(s), state the prime's planned percentage and the combined similarly-situated percentage, and identify which PD requirements are subcontracted. §3.3 Scenario C gives the numbers; do not publish a percentage until `compliance-contracts-officer` confirms the LOS base treatment of licenses.

**RFI §29:** offering a demonstration of the ISV platform is low-cost, high-visibility market-research positioning, and it surfaces the ISV's own bid intent (R-13). Recommend taking it.

---

## 8. Handoffs

| To | What |
|---|---|
| `pricing-cost-analyst` | §2.3/§2.4 LOE tables, §2.5/§2.6 subcontractor hours, §3 split scenarios. Replace all placeholder rates. Add the ISV subscription/license line, which is not modeled here and may exceed total labor. Model Scenario C as baseline, Scenario A as downside. |
| `security-compliance-lead` | §1.3 (FedRAMP/ATO path), §1.5 (Addendum B obligations), R-3 (1-hour incident chain + liquidated damages), R-9 (AI scope creep), R-11 (Zero Trust, no POA&M relief). Review before any narrative is finalized. |
| `compliance-contracts-officer` | §4 in full — LOS test, supply vs. service classification, employee vs. 1099 treatment, license-as-materials question. R-10 (SHARE IT / data rights), R-3 (liquidated damages, insurance). |
| `capture-manager` | §7 RFI response recommendations; VOSB-2 identification; ISV relationship and exclusivity (R-13). |
| `principal` | Two decisions: (1) proceed with teaming outreach to the ISV contingent on VA-ATO status verification (R-2, A2); (2) whether the prime position is viable if no VOSB-2 teammate can be secured (R-4) or if an SDVOSB-only set-aside emerges (A3). |
| `proposal-manager` | §1 work breakdown and §1.6 deliverables register as the skeleton for a technical volume, if a solicitation follows. |

---

*Planning document. Not a proposal, quote, or commitment. All estimates require validation against an actual solicitation.*
