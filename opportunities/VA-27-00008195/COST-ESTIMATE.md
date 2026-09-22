# ROM Cost Estimate & Basis of Estimate (BOE) — PLANNING ONLY

**Opportunity:** VA Technology Acquisition Center (Eatontown, NJ) — RFI 36C10B26Q0830 / PD VA-27-00008195
**Title:** Document Control Management System – SharePoint Online Integration
**Requiring activity:** VA OALC, Office of Procurement Policy
**NAICS:** 541519 · **PSC:** 7A21
**PoP modeled:** Base 01 Dec 2026 – 30 Nov 2027; one 12-month Option Period
**Prepared by:** Pricing & Cost Analyst
**Date:** 2026-09-22
**Baseline staffing source:** `DELIVERY-STAFFING-PLAN.md` (Technical Solutions Architect, 2026-09-22), Scenario C

---

## 0. STATUS AND LIMITATIONS — READ FIRST

> **THIS IS A ROUGH ORDER OF MAGNITUDE (ROM) PLANNING ESTIMATE. IT IS NOT A PRICE, A QUOTE, A BID, OR A COMMITMENT.**
>
> - This opportunity is at **RFI stage**. No solicitation has been issued, no proposal submitted, **no award made**. The "assume we won" framing in the tasking is a planning device only.
> - **No Government cost estimate (IGCE) has been published.** Nothing here is calibrated to a Government number.
> - **The firm has no historical indirect rates.** Every fringe, overhead, G&A and fee figure below is a *synthetic assumption* built from small-GovCon norms, not from the firm's books. They must be replaced with actuals from a real trial balance before any priced submission.
> - **No vendor quotes exist.** The ISV subscription license and professional-services figures are **labeled placeholders**, not quotes. The license figure in particular is the single largest unknown in the entire model and is capable of swinging total contract value by a factor of ~4.
> - **This model is not DCAA-compliant and is not an auditable cost proposal.** It is a planning tool. Anything requiring an adequate accounting system representation (SF 1408), Cost Accounting Standards coverage, or certified cost or pricing data (FAR 15.403 / TINA) must be reviewed by a qualified accountant or cost/price analyst before submission. See §8.6.
> - The entire cost structure is **contingent on two unresolved compliance questions** (limitation on subcontracting base; supply vs. service classification / nonmanufacturer rule). Either could make the prime position non-viable. See §8.3–§8.4.

**Confidence:** Low-to-moderate. Labor hours: moderate confidence (derived from a detailed PD-traced LOE build). Labor rates: moderate (market-normed, unverified). ISV professional services: low. ISV subscription license: **very low** — placeholder only.

---

## 1. RATE ASSUMPTIONS AND INDIRECT STRUCTURE

### 1.1 Why these rates are assumptions, not rates

The firm is a solo-employee LLC with no prior federal prime award, therefore no incurred-cost history, no provisional billing rates, no DCAA-audited pool structure. The rates below are **constructed** from:

- Typical small/micro GovCon indirect structures for a virtual, no-facility, PM-model services firm
- Market salary norms for federal program management and IT compliance roles in the DC/NJ corridor
- The requirement that the resulting billing rates remain defensible for price reasonableness under FAR 15.404-1(b)

**Rate currency discipline (standing obligation):** These rates must be re-derived from the firm's actual trial balance annually and before every proposal. Reusing this estimate's rates on a future pursuit without recalculation is exactly the stale-rate failure mode that produces either an unwinnable price or an unprofitable award.

### 1.2 Prime indirect rate structure (ASSUMED)

| Pool | Rate | Base | Basis of estimate |
|---|---|---|---|
| **Fringe** | **28.0%** | Direct labor | Employer FICA/Medicare ~7.65%, FUTA/SUTA ~0.9%, health insurance ~11%, retirement (SEP/solo 401k employer) ~5%, PTO/holiday accrual ~3.5%. Small-GovCon fringe typically 25–35%; 28% is mid-range for a firm offering real benefits, which is necessary to attract a W-2 deputy. |
| **Overhead** | **15.0%** | Direct labor + fringe | Deliberately low. No facility (virtual/home office), no unbillable delivery bench, no lab, no GFE. Covers contract-specific tooling, collaboration/security software, professional development, recruiting. Typical small GovCon OH is 25–45%; a solo virtual PM-model firm legitimately runs 12–20%. **A CO may challenge a rate this low as understating cost — be prepared to defend it with the no-facility narrative.** |
| **G&A** | **12.0%** | Total cost input (prime labor + fringe + OH + prime ODC) | Accounting/tax, business insurance base, legal/corporate, banking, SAM/VetCert/registration maintenance, B&P and bid costs, owner's non-contract admin time, marketing. Small-business G&A commonly 8–20%. |
| **Fee (profit)** | **8.0%** | Prime labor cost + indirects | Low-risk FFP services. FAR 15.404-4 weighted guidelines for a services effort with modest contractor risk and no facilities investment typically support 6–10%. 8% is defensible. |
| **Subcontract handling** | **5.0%** | Subcontract cost (VOSB-2, ISV professional services) | Real, documentable prime effort: LOS tracking and monthly labor-dollar reconciliation, invoice review, flow-down administration, deliverable submission on subs' behalf, teaming agreement administration. |
| **Fee on subcontracted effort** | **6.0%** | Subcontract cost + handling | Prime carries VA-facing performance and breach liability (incl. VAAR 852.211-76 liquidated damages) for work performed inside the ISV's boundary. Effective combined markup on subs: **11.3%**. |
| **License handling + fee** | **3.0% + 2.0%** | License cost | Combined **5.06%**. Deliberately thin: this is a near-pure buy/resell with low prime effort, and a large-dollar pass-through will attract price-reasonableness scrutiny. The associated prime work (Monthly VA License Report assembly) is already priced in P2 labor and is not double-counted here. |
| **Escalation** | **3.0%** | Option-year labor and license | FY27→FY28 placeholder. Validate against BLS ECI (private industry, professional/management) at proposal time. |

**Resulting prime wrap factor on direct salary:** 1.28 × 1.15 × 1.12 × 1.08 = **1.7805**

### 1.3 Prime labor category rate build (ASSUMED)

| Code | Labor category | Direct salary/hr | Annual equiv (1,860 hr) | + Fringe 28% | + OH 15% | + G&A 12% | **+ Fee 8% = Billing rate** |
|---|---|---|---|---|---|---|---|
| **P1** | Program Manager (Owner), Key Personnel | $95.00 | $176,700 | $121.60 | $139.84 | $156.62 | **$169.15** |
| **P2** | Program Support Specialist / Deputy PM | $48.00 | $89,280 | $61.44 | $70.66 | $79.13 | **$85.47** |
| **P3** | Compliance / IA Coordinator (fractional ISSO-equiv.) | $72.00 | $133,920 | $92.16 | $105.98 | $118.70 | **$128.20** |
| **P4** | Section 508 / Accessibility Test Coordinator | $58.00 | $107,880 | $74.24 | $85.38 | $95.62 | **$103.27** |

**BOE for salaries:** P1 at $176.7K reflects a 15+ year federal program manager with key-personnel designation and CO/COR interface responsibility — consistent with GS-14/15-equivalent contractor pricing in the NJ/DC corridor. P2 at $89.3K reflects a mid-level program support/deputy role. P3 at $133.9K reflects an ISSO-equivalent compliance practitioner (FedRAMP ConMon, POA&M, control evidence) — a genuinely scarce skill. P4 at $107.9K reflects a certified accessibility test professional (WCAG 2.1 AA, assistive technology).

**Important:** Under the recommended Scenario C structure, **only P1 is prime labor.** P2/P3/P4 are employed by VOSB-2 and priced at VOSB-2's rates (§1.4). P1–P4 prime rates are retained here for the Scenario A downside case (§7.2) and for any future rebalancing.

### 1.4 VOSB-2 subcontractor rates (ASSUMED — no teammate identified, no quote obtained)

Rates below are **prices to the prime** (i.e., VOSB-2's own cost + their indirects + their profit). They are market-normed placeholders and must be replaced with a real subcontractor quote.

| VOSB-2 labor category | Rate to prime | Basis |
|---|---|---|
| Deputy PM / Program Support Specialist | $98/hr | Small-business federal program support; below the prime's own equivalent because VOSB-2 carries thinner indirects on delivery staff. |
| Compliance / Information Assurance Coordinator | $148/hr | FedRAMP ConMon / ISSO-equivalent; scarce skill, premium rate. |
| Section 508 / Accessibility Test Coordinator | $125/hr | Certified accessibility tester with assistive-technology lab. |
| SharePoint/M365 Migration & Taxonomy Specialist | $135/hr | M365 content type / metadata architecture. |
| Training & Change Management Specialist | $115/hr | Job aid and curriculum development. |
| Tier-1 User Support Specialist | $88/hr | Help-desk tier, business hours. |
| Release / UAT Coordination & Tier-1/2 Triage | $110/hr | Blended coordination role. |

### 1.5 ISV rates (PLACEHOLDER — no quote, no GSA schedule pricing located)

| Element | Placeholder | Basis |
|---|---|---|
| ISV professional services blended rate | **$180 / $215 / $260 per hour** (low / point / high) | FedRAMP-authorized enterprise SaaS vendor federal professional-services blended rates typically fall in the $185–$275 range; GSA schedule pricing for this specific vendor was **not located**. The Technical Solutions Architect used $200 as an illustrative placeholder; $215 is used here as the point estimate to reflect the FedRAMP-boundary premium on ATO-support labor. |
| ISV subscription license | **See §4 — this is the dominant unknown.** | No AvePoint (or equivalent) FedRAMP/GSA pricing was located. §4 builds a structured range with explicit reasoning. |

---

## 2. BASELINE STRUCTURE AND SCOPE ASSUMPTIONS

The cost model prices **Scenario C** from the staffing plan (prime + teamed VOSB + FedRAMP-authorized ISV), which is the only structure the Technical Solutions Architect found to be comfortably LOS-compliant.

**Cost-relevant assumptions carried forward from the staffing plan (each one is a cost risk if wrong):**

| Ref | Assumption | Cost consequence if wrong |
|---|---|---|
| A1 | No Generative AI in the offering | +150–250 ISV hrs (~$36K–$70K) + ~10 hrs/mo prime compliance oversight (~$20K/yr) |
| A2 | ISV is FedRAMP Moderate authorized but **holds no VA ATO** → PD §6.1 path | If the ISV *does* hold a VA ATO (§6.2 path), base-year cost drops materially: VAID, 3PAO SAP/SAR coordination and ATO-support labor largely fall away. Estimated base-year reduction **$150K–$250K**. This is a **price-competitiveness** criterion, not just a schedule one — see §8.5. |
| A4 | ~400,000 **named/potential** read users, not 400,000 concurrent | If literal concurrency and/or per-named-user licensing applies, see the §4.4 excursion: total contract value roughly triples to quadruples. |
| A5 | Position risk Tier 1/Low or Tier 2/Moderate | Tier 3/High lengthens onboarding by months, compresses the usable base year, and may shift contractor-funded investigation costs upward. |
| A7 | Minimal custom code | SHARE IT Act / FAR 52.227-14 delivery obligations add ISV cost and create a teaming negotiation exposure. |
| **NEW — C1** | **VA furnishes the underlying Microsoft 365 / SharePoint Online seat licensing for its 400,000 personnel.** The contractor supplies only the add-on document-control SaaS application licensing. | PD §5.5 as literally written ("all software licenses … required for … its proposed application(s)") could be read to require the contractor to supply M365 seats for 400K users. That would add well over **$100M/year** and is plainly not the Government's intent. **Add to the RFI clarification list.** The model assumes the narrow reading. |
| **NEW — C2** | PD §5.3 MPI/ICN integration is **non-applicable** to an Entra-ID-authenticated document repository | If applicable as written, an MPI integration is real engineering — estimated **+$80K–$180K** ISV cost in the base year. |

**Scenario C hours (from staffing plan §2.3, §2.4, §2.6, §3.3):**

| Party | Base-year hours | Option-year hours |
|---|---|---|
| PRIME (P1 owner only) | 765 | 640 |
| VOSB-2 (absorbed P2/P3/P4 + migration/taxonomy/508/training/Tier-1 + 250 shifted base / 150 shifted option) | 1,992 | 1,350 |
| ISV professional services | 1,450 | 500 |
| **Total** | **4,207** | **2,490** |

> *Note on the 2,300 / 900 ISV hour figures in the tasking:* those are the **Scenario A / pre-shift** hours (no VOSB-2 teammate). They are priced explicitly in §7.2 as the downside case. Under Scenario C the architect shifts work to VOSB-2, reducing ISV professional services to ~1,450 base / ~500 option.

---

## 3. LABOR BASIS OF ESTIMATE

### 3.1 Prime labor — Base Year

| Role | Hours | BOE for hours | Rate | Cost |
|---|---|---|---|---|
| P1 Program Manager (Owner) | 765 | Phase 1 (Mo 1–3) @ 90 hr/mo = 270: award+3bd roster, award+5d forms package, kickoff, PMP, subcontract stand-up, TRM initiation, VAID/DTC cadence. Phase 2 (Mo 4–12) @ 55 hr/mo = 495: monthly deliverable cycle (ConMon scans, POA&M, License Report, Progress Report), ConMon + Sustainment meetings, UAT/acceptance, quarterly roster refresh, option-year planning, risk/change management, on-call primary for the 1-hour incident SLA. | $169.15 | **$129,400** |
| **Prime labor subtotal, base year** | **765** | | | **$129,400** |

### 3.2 Prime labor — Option Year

| Role | Hours | BOE | Rate (esc. 3%) | Cost |
|---|---|---|---|---|
| P1 Program Manager (Owner) | 640 | 50 hr/mo recurring × 12 = 600, plus 40 hrs one-time option-exercise ramp. No implementation surge; recurring compliance, annual TMS #10176 re-certification, annual privacy/security self-assessment, 508 re-validation on major releases. | $174.22 | **$111,504** |
| **Prime labor subtotal, option year** | **640** | | | **$111,504** |

### 3.3 VOSB-2 subcontract labor — Base Year

| Category | Hours | BOE | Rate | Cost |
|---|---|---|---|---|
| Deputy PM / Program Support | 390 | 40 hr/mo Mo 1–3 + 30 hr/mo Mo 4–12. Deliverable register, roster administration (incl. the 1-day change SLA), forms chasing, training-cert tracking, minutes, License Report assembly/reconciliation, sub invoice review, **named alternate on the 1-hour/24-hour notification chain.** | $98 | $38,220 |
| Compliance / IA Coordinator | 300 | 40 hr/mo Mo 1–3 (control evidence register build, TRM submission, ATO package support) + 20 hr/mo Mo 4–12 (ConMon artifact review, POA&M aging, Addendum B artifact custody). | $148 | $44,400 |
| 508 / Accessibility Test Coordinator | 252 | 132 hrs absorbed P4 LOE (burst Mo 2–3, 8 hr/mo steady) + 120 hrs independent WCAG 2.1 AA test execution moved from ISV scope. E204/E205/E207/E208 scoping, AT compatibility verification, defect log, VA 508 Office liaison. | $125 | $31,500 |
| SharePoint/M365 Migration & Taxonomy | 300 | SOP/forms/job-aid inventory, content type and metadata model design, migration execution and validation. Moved from ISV scope per Scenario C. | $135 | $40,500 |
| Training & Change Management | 200 | Job aids, quick-reference guides, content-admin training, end-user rollout comms. | $115 | $23,000 |
| Tier-1 User Support | 300 | Business-hours first-line support from go-live (~Mo 7) through Mo 12. | $88 | $26,400 |
| Release / UAT Coordination & Tier-1/2 Triage | 250 | Scenario C additional shift from ISV to raise the similarly-situated ratio. | $110 | $27,500 |
| **VOSB-2 subtotal, base year** | **1,992** | Blended **$116.22/hr** | | **$231,520** |

### 3.4 VOSB-2 subcontract labor — Option Year

| Category | Hours | Rate | Cost (before escalation) |
|---|---|---|---|
| Deputy PM / Program Support | 336 | $98 | $32,928 |
| Compliance / IA Coordinator | 216 | $148 | $31,968 |
| 508 / Accessibility Test Coordinator | 148 | $125 | $18,500 |
| SharePoint/M365 Migration & Taxonomy | 60 | $135 | $8,100 |
| Training & Change Management | 80 | $115 | $9,200 |
| Tier-1 User Support | 360 | $88 | $31,680 |
| Release / UAT Coordination & Triage | 150 | $110 | $16,500 |
| **Subtotal** | **1,350** | | $148,876 |
| **× 3.0% escalation** | | | **$153,342** |

### 3.5 ISV professional services

| Period | Hours | Low @$180 (esc.) | **Point @$215 (esc.)** | High @$260 (esc.) |
|---|---|---|---|---|
| Base year | 1,450 | $261,000 | **$311,750** | $377,000 |
| Option year | 500 | $92,700 | **$110,725** | $133,900 |

**BOE for ISV base-year hours (1,450):** solution configuration (content types, TOC/catalog rendering, scheduled publication + automatic archival workflow, RBAC, notifications, Entra SSO integration, branding) ~700–900 hrs; VA ATO support (VAID authoring, 3PAO SAP/SAR coordination, Zero Trust control evidence, TRM technical data) ~250–400 hrs; continuous monitoring (monthly scans, POA&M, sustainment meetings, license telemetry) ~180–240 hrs; 508 remediation against the defect log ~80–160 hrs; residual Tier-2/3 technical support and release management. Migration/taxonomy, 508 test execution, Tier-1 support and release/UAT coordination have been moved to VOSB-2 under Scenario C.

**BOE for ISV option-year hours (500):** ConMon (scans/POA&M/sustainment) is the floor at ~180–240 hrs and does not decline; plus residual Tier-2/3 support, release management, and 508 re-validation on major releases.

---

## 4. ISV SUBSCRIPTION LICENSE — PLACEHOLDER ESTIMATE

> ### ⚠ THIS IS THE DOMINANT UNKNOWN IN THE ENTIRE MODEL.
> **No vendor quote exists. No AvePoint (or equivalent) FedRAMP or GSA schedule pricing was located.** Every figure in this section is a reasoned placeholder constructed from general commercial market structure. It must be replaced with a written vendor quote, stated on an explicit user-count basis, before any number is communicated externally.

### 4.1 What drives the number

1. **User count basis.** PD Table 1 says "approximately 400,000 **concurrent** read-access users." PD §1.0 says "an enterprise user base of approximately 400,000 VA personnel." These are orders of magnitude apart. Assumption A4 reads this as ~400,000 *named/potential* users.
2. **Seat mix.** The overwhelming majority are read-only. Content administrators (create/edit/publish) are realistically a few hundred across the Office of Procurement Policy and its contributing organizations. System administrators are a handful. Most governance-SaaS vendors price authoring/admin seats at a large multiple of read seats — or include read access entirely.
3. **FedRAMP premium.** A FedRAMP Moderate (GovCloud) instance typically carries a **20–40% premium** over the commercial SKU, reflecting boundary hosting, ConMon overhead, and 3PAO cost. Partially offset by GSA schedule / federal volume discounting.
4. **Volume tiering.** At 400K users, per-seat list pricing is essentially never applied. Enterprise agreements, tenant-wide flat pricing, or steeply tiered pricing (80–95% off list) is the norm.

### 4.2 Three plausible pricing structures

| Band | Structure | Annual license | Assessment |
|---|---|---|---|
| **Band 1 — Enterprise / tenant-wide flat** | Single agency-wide subscription, unlimited read, bounded admin seats | **$150K – $450K / yr** | **Most likely.** A narrow-function SOP publishing/document-control module sold tenant-wide to a single federal agency office lands in the low-to-mid six figures annually. |
| **Band 2 — Hybrid seat + platform** | ~300–600 content-admin seats @ $400–$900/yr ($120K–$540K) + read-tier platform fee ($75K–$200K) | **$250K – $650K / yr** | Plausible. Common structure where the vendor wants per-seat expansion revenue. |
| **Band 3 — Literal per-named-user (400K)** | Even at a deeply discounted $2.50–$6.00 per user per year | **$1.0M – $2.4M / yr** | **Excursion, not baseline.** If the ISV insists on per-named-user pricing across all 400K, the license alone exceeds every other contract element combined and likely makes the acquisition unaffordable as scoped. **Must be killed by the RFI clarification question (staffing plan R-6/A4).** |

### 4.3 Selected planning figure

| | Low | **Point** | High |
|---|---|---|---|
| **Base-year license (placeholder)** | **$150,000** | **$250,000** | **$500,000** |
| Option-year license (+3% esc.) | $154,500 | $257,500 | $515,000 |

**Reasoning for the $250K/yr point estimate:**
- The commercial benchmark rule of thumb (license ≈20% of total, services ≈80%) applied to our base-year services stack (~$670K prime + VOSB-2 + ISV PS at cost) implies a license near $170K. That supports the lower half of Band 1.
- The FedRAMP Moderate premium and the 400K-user read scale push upward from that.
- $250K sits at the upper end of Band 1 / lower end of Band 2, which is the defensible middle of the two forces.
- **At the point estimate, license is 25.4% of base-year value and 38.8% of option-year value.** The rising option-year share is normal and expected — implementation services fall away while the subscription persists. This is a useful talking point if a CO questions option-year price composition.

### 4.4 Band 3 excursion — the deal-shaping risk

If per-named-user pricing at 400K applies, holding everything else constant:

| | Band 3 low ($1.0M/yr) | Band 3 high ($2.4M/yr) |
|---|---|---|
| Base + option total contract value | **~$3.33M** | **~$6.32M** |

**The license question alone swings total contract value from ~$1.4M to ~$6.3M — a factor of roughly 4.5.** No responsible price can be submitted until it is resolved. The RFI clarification question on concurrent-vs-named users is therefore not a technical nicety; it is the single highest-value action available in the RFI window.

---

## 5. OTHER DIRECT COSTS (ODC)

### 5.1 Base year

| ODC element | Amount | Basis of estimate |
|---|---|---|
| **Personnel security / background investigations** | $10,000 | ~8 individuals require PIV/VA network access in the base year (P1 owner, P2 alternate, P3, P4, plus 2–3 ISV/VOSB-2 technical staff per staffing plan A6). Per person: commercial prescreen $150, travel to nearest VA electronic fingerprinting office $250, administrative/notary/FIPS-encrypted transmittal incidentals $100 = **$500 × 8 = $4,000**. Plus **$6,000 contingency** in case VA requires contractor-funded Tier 2 investigations (~$700 ea. × 8) rather than PSAC-sponsored. **Open question for `compliance-contracts-officer`: confirm whether VA sponsors investigation cost on this vehicle.** |
| **Travel** | $8,000 | 6 traveler-trips: kickoff (2 travelers), 2 in-person program reviews (1–2 travelers), UAT/acceptance support (1 traveler). Per traveler-trip at GSA FY27 rates: airfare $450 + lodging 2 nights @ ~$258 = $516 + M&IE 2.5 days @ ~$79 (75% first/last) = $198 + local transport/parking $120 ≈ **$1,285**. Rounded to $1,300 × 6 = $7,800 → $8,000. *Note: post-2020 VA program reviews are predominantly virtual; this is a modest allowance and should be a cost-reimbursable NTE CLIN, not FFP.* |
| **Incremental cyber liability / technology E&O insurance** | $7,500 | **Only the incremental, contract-driven limit increase is charged direct**; baseline GL/workers' comp/E&O premium is treated as G&A to avoid double-counting. Driver: VAAR 852.211-76 liquidated damages for data breach (credit monitoring costs), and the prime carries VA-facing liability for incidents occurring inside the ISV's boundary. $2M/$2M tech E&O + cyber for a firm at this revenue level with federal PII/sensitive-data exposure: ~$6,000–$14,000/yr. **Mitigation that saves real money: require the ISV to carry primary $10M cyber and name the prime as additional insured — far cheaper than buying the limit ourselves.** |
| **Subcontract / teaming legal review** | $6,000 | One-time at award: ISV teaming and reseller agreement, VOSB-2 subcontract, FAR/VAAR flow-downs, data-rights boundary (SHARE IT Act / FAR 52.227-14), non-circumvention, pay-when-paid terms. *Caution: pre-award negotiation is B&P (an indirect/unallowable-as-direct cost); only post-award subcontract administration legal work is chargeable direct. Split accordingly.* |
| **FIPS-validated secure file exchange / encrypted transmittal tooling** | $1,200 | Required for roster + full SSN transmission to the COR (PD §8.0) and for FedRAMP artifact exchange. Note the FIPS 140-2 → 140-3 transition (certificates moved to the Historical List as of 22 Sep 2026) — confirm tooling is 140-3 validated. |
| **Performance / payment bonding** | **$0** | **NOT REQUIRED.** This is a commercial services/SaaS acquisition. FAR 28.102 bonding requirements attach to construction contracts over $150K; FAR 28.103-2 states performance and payment bonds generally shall not be used for other than construction absent a specific determination. No advance payment bond is contemplated. **Do not carry a bonding line.** |
| **ODC subtotal, base year** | **$32,700 → $33,000** | |
| + G&A @ 12% (no fee on ODC) | $3,960 | Fee is not applied to travel or pass-through ODC — standard practice and expected by a CO. |
| **Burdened ODC, base year** | **$36,960** | |

### 5.2 Option year

| ODC element | Amount | Basis |
|---|---|---|
| Personnel security / background investigations | $4,000 | ~3 replacements/additions + annual roster maintenance incidentals. |
| Travel | $5,500 | 4 traveler-trips (2 program reviews, 1 option-exercise/annual review) at escalated rates. |
| Incremental cyber / tech E&O insurance | $7,700 | $7,500 + 3% premium escalation. |
| Subcontract / teaming legal | $0 | One-time at award. |
| Secure file exchange tooling | $1,250 | |
| Bonding | $0 | Not required. |
| **ODC subtotal, option year** | **$18,450 → $18,500** | |
| + G&A @ 12% | $2,220 | |
| **Burdened ODC, option year** | **$20,720** | |

---

## 6. ROM TOTAL ESTIMATED AWARD VALUE

### 6.1 Base year — Scenario C, point estimate

| Element | Cost to prime | Markup applied | **Price to Government** |
|---|---|---|---|
| Prime labor (P1, 765 hrs @ $169.15) | $119,815 (cost) | 8% fee | **$129,400** |
| VOSB-2 subcontract labor (1,992 hrs) | $231,520 | 5% handling + 6% fee = ×1.113 | **$257,682** |
| ISV professional services (1,450 hrs @ $215) | $311,750 | ×1.113 | **$346,978** |
| ISV subscription license (placeholder) | $250,000 | 3% handling + 2% fee = ×1.0506 | **$262,650** |
| Prime ODC | $33,000 | G&A 12%, no fee | **$36,960** |
| **BASE YEAR TOTAL** | | | **$1,033,670** |

### 6.2 Option year — Scenario C, point estimate

| Element | Cost to prime | **Price to Government** |
|---|---|---|
| Prime labor (P1, 640 hrs @ $174.22) | $103,244 | **$111,504** |
| VOSB-2 subcontract labor (1,350 hrs, esc.) | $153,342 | **$170,670** |
| ISV professional services (500 hrs @ $221.45) | $110,725 | **$123,237** |
| ISV subscription license (placeholder, esc.) | $257,500 | **$270,530** |
| Prime ODC | $18,500 | **$20,720** |
| **OPTION YEAR TOTAL** | | **$696,661** |

### 6.3 ROM range — base + option

| Case | Base year | Option year | **Total (base + option)** |
|---|---|---|---|
| **Low** (license $150K/yr, ISV PS $180/hr) | $872,125 | $568,384 | **~$1.44M** |
| **Point** (license $250K/yr, ISV PS $215/hr) | $1,033,670 | $696,661 | **~$1.73M** |
| **High** (license $500K/yr, ISV PS $260/hr) | $1,368,943 | $992,981 | **~$2.36M** |
| *Band 3 excursion* (per-named-user license) | *$2.2M–$3.6M* | *$1.1M–$2.7M* | ***~$3.3M – $6.3M*** |

> ### ROM TOTAL ESTIMATED AWARD VALUE: **$1.4M – $2.4M (base + option), point estimate ~$1.73M**
> Conditional on the license landing in Band 1/Band 2. If Band 3 applies, the range moves to $3.3M–$6.3M and the acquisition is likely restructured or descoped by VA.

### 6.4 Cross-check against the labor-rate comparable ($4,868,650.79 / 3 yr ≈ $1.62M/yr)

| | Comparable (VA SCDIO SDVOSB sole-source) | This estimate |
|---|---|---|
| Structure | Base + 2 options (36 months) | Base + 1 option (24 months) |
| Annual run rate | ~$1.62M/yr | ~$0.87M/yr average ($1.03M base, $0.70M option) |
| Nature | Labor-heavy Program/Project Management Support Services — SharePoint-*related*, but a staffing/PM services buy | Platform + services buy: a SaaS license plus a much smaller services wrapper |

**Interpretation — this estimate at ~54% of the comparable's annual run rate is the right shape, for three reasons:**
1. The comparable is buying **bodies**: a full PM support services contract at ~$1.62M/yr of labor implies roughly 6–9 FTE of PM/analyst staff. This requirement carries ~0.4 FTE of prime labor, ~1.1 FTE of VOSB-2, and ~0.8 FTE of ISV services — about 2.3 FTE total, roughly a third of the comparable's headcount.
2. This scope is a **defined single-office document system** (OALC Office of Procurement Policy SOPs, forms, job aids), not an enterprise-wide program management office. Content volume is plausibly hundreds to low thousands of documents.
3. Offsetting that, this requirement carries a **license line the comparable does not have**, plus a full FedRAMP/VA ATO compliance workstream. That is what keeps it from being a $400K deal.

**The comparable is useful as a labor-rate sanity check, and it passes:** our blended labor economics (prime $169/hr, VOSB-2 $116/hr blended, ISV $215/hr) are consistent with what VA has demonstrably paid for SDVOSB SharePoint-adjacent PM support. **It is not a total-price anchor** and should not be cited as one.

### 6.5 Cross-check against the commercial SharePoint-governance benchmark

Benchmark: enterprise-grade SharePoint governance/document-control SaaS deployments (license + implementation + migration + governance + training) commonly $150K–$2M+ total for large complex rollouts; license ≈20%, services ≈80%.

| Check | Result |
|---|---|
| Total in benchmark band? | Yes — $1.73M sits in the **upper-middle** of the $150K–$2M band. |
| License share of base year | 25.4% (vs. ~20% benchmark) — explained by the FedRAMP Moderate premium and 400K-user scale. Reasonable. |
| License share over 2 years | 30.8% — higher because option-year services compress while the subscription persists. Structurally expected. |

**Where in the range does this scope sit, and why?** *Upper-middle, not the top.* Arguments for a lower position: no custom software development (configuration only); no clinical or PHI data; no multi-site physical rollout; a single requiring office's content corpus; VA furnishes the M365 tenant. Arguments for a higher position: the 400K-user read scale is genuinely enterprise; the FedRAMP + VA ATO apparatus (§6.1 path — VAID, 3PAO SAP/SAR, ConMon onboarding) is a real workstream that commercial benchmarks do not include at all; the LOS structure forces a second VOSB into the team, which adds coordination cost a commercial buyer would not incur. Net: **~$1.7M for base + option is the defensible middle.** A number below ~$1.2M would start to look cost-unrealistic against the ATO workstream; a number above ~$2.6M would need the Band-3 license to justify it.

---

## 7. WHAT THIS COSTS THE PRIME — THE OWNER'S ACTUAL ECONOMICS

> **This is the section the owner cares about.** It separates the prime's own money from pass-through money.

### 7.1 Scenario C (recommended baseline), point estimate

#### Base year

| | Amount |
|---|---|
| **REVENUE (total contract value, base year)** | **$1,033,670** |
| *Less* — paid out to ISV (subscription license) | ($250,000) |
| *Less* — paid out to ISV (professional services) | ($311,750) |
| *Less* — paid out to VOSB-2 (subcontract labor) | ($231,520) |
| **Total pass-through to subs/vendors** | **($793,270)** |
| **PRIME RETAINED REVENUE** | **$240,400** |

**Composition of the $240,400 retained:**

| Source | Amount |
|---|---|
| Prime's own labor billings (765 hrs @ $169.15) | $129,400 |
| Markup on VOSB-2 (handling + fee, 11.3%) | $26,162 |
| Markup on ISV professional services (11.3%) | $35,228 |
| Markup on ISV license (5.06%) | $12,650 |
| ODC billings (burdened) | $36,960 |
| **Total** | **$240,400** |

**Against that, the prime's own costs:**

| Cost | Amount | Note |
|---|---|---|
| Owner's charged salary (765 hrs × $95) | $72,675 | Real W-2 compensation to the owner. |
| Employer payroll taxes + benefits on charged hours (fringe 28%) | $20,349 | FICA/Medicare, health insurance, retirement contribution, PTO accrual. |
| Allocable overhead actually spent (765 × $18.24) | $13,954 | Contract tooling, software, security stack, professional development. |
| Allocable G&A actually spent (765 × $16.78 + $3,960 on ODC) | $16,797 | Accounting, tax, legal, banking, insurance base, registrations, B&P. |
| Direct ODC cash out (travel, BIs, cyber/E&O increment, legal, tooling) | $33,000 | |
| Pass-through to subs/vendors | $793,270 | |
| **TOTAL CASH OUT** | **$950,045** | |
| **BASE-YEAR PRE-TAX PROFIT** | **$83,625** | |

*Reconciliation check:* $9,585 fee on prime labor + $26,162 VOSB-2 markup + $35,228 ISV PS markup + $12,650 license markup = **$83,625.** ✓

#### Option year

| | Amount |
|---|---|
| **REVENUE (option year)** | **$696,661** |
| Pass-through to ISV license / ISV PS / VOSB-2 | ($257,500 / $110,725 / $153,342) = ($521,567) |
| **PRIME RETAINED REVENUE** | **$175,094** |
| Owner's charged salary (640 × $97.85) | ($62,624) |
| Fringe on charged hours | ($17,535) |
| Allocable OH + G&A actually spent | ($25,305) |
| Direct ODC cash out | ($18,500) |
| **OPTION-YEAR PRE-TAX PROFIT** | **$51,130** |

#### Two-year roll-up (base + option, point estimate)

| Metric | Amount |
|---|---|
| Total contract value | **$1,730,331** |
| Paid out to ISV + VOSB-2 (pass-through) | **$1,314,837** (76.0%) |
| **Prime retained revenue** | **$415,494** (24.0%) |
| Owner's salary + fringe/benefits over 24 months | **$173,183** |
| Firm overhead/G&A absorbed by this contract | **$56,056** |
| Direct ODC cash out | **$51,500** |
| **PRE-TAX PROFIT (2 years)** | **$134,755** |
| **Owner's total economic benefit (comp + profit)** | **$307,938** |

**Margin metrics:**

| Metric | Value | Comment |
|---|---|---|
| Profit as % of total contract value | **7.8%** | Looks thin — but that denominator is 76% pass-through. This is the wrong metric for a PM-model prime. |
| **Profit as % of prime retained revenue** | **32.4%** | The meaningful margin number. |
| Owner's total take (comp + profit) as % of contract value | 17.8% | |
| **Owner's economic return per hour of own labor** | **$219/hr** | $307,938 ÷ 1,405 owner hours. This is the number that justifies the PM-only prime model. |

### 7.2 Owner's profit sensitivity

| Case | Base-year profit | Option-year profit | **2-year pre-tax profit** |
|---|---|---|---|
| **Low** (license $150K, ISV PS $180) | $72,830 | $43,881 | **~$117K** |
| **Point** (license $250K, ISV PS $215) | $83,625 | $51,130 | **~$135K** |
| **High** (license $500K, ISV PS $260) | $103,648 | $66,778 | **~$170K** |

> ### ⚠ KEY INSIGHT: the license uncertainty is a *competitiveness* risk, not a *margin* risk.
> A **3.3× swing in license price** ($150K → $500K/yr) moves the owner's 2-year profit only **$117K → $170K (+45%)**, because the license markup is intentionally thin. The owner's profit is dominated by their own labor fee and subcontract markup, both of which are stable. **What the license uncertainty actually threatens is whether VA can afford the requirement at all and whether our total price is competitive — not whether the deal is worth doing for the owner.** Frame it that way for the principal.

### 7.3 Downside — Scenario A (no VOSB-2 teammate secured)

If no VOSB-2 teammate is found, P2/P3/P4 must become **prime W-2 employees** to count toward the LOS test at all, and ISV professional services rise to the unshifted 2,300 base / 900 option hours.

| Element | Base year |
|---|---|
| Prime labor (P1 765 + P2 390 + P3 300 + P4 132 = 1,587 hrs) | $214,822 |
| ISV professional services (2,300 hrs @ $215 + 11.3%) | $550,379 |
| ISV license + prime ODC | $262,650 + $36,960 |
| **Scenario A base-year total** | **~$1,064,811** |
| Prime's additional staff cost (3 employees' salary + fringe on charged hours) | ($61,409) cash out |
| **Owner's base-year profit** | **~$72,000** (fee $15,913 + ISV markups $55,879 + license markup $12,650, less the added employer risk) |

**But the real problem with Scenario A is not the margin — it is that it fails the 50% LOS test in the base year.** Similarly-situated share would be $214,822 / ($214,822 + $550,379) = **28.1%**. Scenario A is therefore not a bidable prime position; it is a **no-bid-as-prime** signal. Carry it as documentation of why VOSB-2 is mandatory, not as an alternative structure.

### 7.4 Comparison — priming vs. subbing to the ISV

| Position | Annual revenue to the owner's LLC | Annual pre-tax profit |
|---|---|---|
| **Prime** (Scenario C) | $1.03M base / $0.70M option | **~$84K base / ~$51K option** |
| **Sub to the ISV** (own labor + small fee only) | ~$130K–$145K/yr | ~$10K–$15K/yr |

**Priming is worth roughly $60K–$70K/year of additional profit to the owner versus subbing** — plus prime past performance, which is the strategic asset. That is the number for the bid/no-bid conversation. It also means the prime position is worth spending real effort on the LOS and teaming work required to secure it.

### 7.5 ⚠ WORKING CAPITAL — the binding practical constraint

**This, not margin, is what actually kills solo primes.** The prime must pay VOSB-2 and the ISV before VA pays the prime.

Worst-case month 1–2 cash exposure, if the ISV bills the annual license in advance and VA pays in arrears on a 30–60 day cycle:

| Outflow before first VA payment lands (~day 60–75) | Amount |
|---|---|
| ISV annual license, billed in advance | $250,000 |
| VOSB-2, 2 months | ~$50,000 |
| ISV professional services, 2 months | ~$80,000 |
| **Peak working capital requirement** | **~$380,000** |

A solo LLC almost certainly does not have $380K of working capital. **Three mandatory mitigations, in priority order:**

1. **Pay-when-paid (ideally pay-if-paid) terms in both the ISV agreement and the VOSB-2 subcontract.** Non-negotiable. Without this, do not prime.
2. **Structure the license as a separate CLIN billable at the start of the period of performance.** Annual-in-advance payment for commercial software subscriptions is routine and is supported under FAR Part 12 commercial financing (FAR 52.232-29/-30) and the FAR 32.404 exceptions. Ask for it explicitly.
3. **Line of credit as a backstop only.** Avoid invoice factoring — at 1.5–3%/month it would consume **20–40% of the entire two-year profit**. Model it as a last resort, not a plan.

With (1) and (2) in place, peak working capital drops to roughly one month of VOSB-2 + ISV services (~$65K), which is manageable. **Route to `compliance-contracts-officer` as a required term, not a nice-to-have.**

---

## 8. PRICING RISK REGISTER

### 8.1 R-P1 — Unpriced ISV license and professional services (CRITICAL / CERTAIN)

The license is unquoted and swings total contract value by ~4.5× (§4.4). Professional-services rate is also unquoted (±$80/hr band = ±$116K base year).

**Actions:**
- Submit the concurrent-vs-named-user clarification in the RFI response. Highest-value action in the RFI window.
- Obtain a **written ISV quote with an explicitly stated user-count basis**, valid through award date + 90 days, before any priced submission.
- Also confirm assumption **C1** (VA furnishes the underlying M365/SharePoint Online seats) — the literal reading of PD §5.5 would add nine figures.
- Structure the license as a **separate, quantity-variable CLIN** so the prime is not exposed if VA's actual user count differs from the quoted basis.

### 8.2 R-P2 — Contract type: FFP vs. T&M/labor-hour

> ### RECOMMENDATION: **FIRM-FIXED-PRICE, in a segmented CLIN structure.**

| CLIN | Scope | Recommended type | Why |
|---|---|---|---|
| 0001 | SaaS subscription license | **FFP, unit-priced** (per seat tier or per tenant-year) | Matches PSC 7A21 and PD Table 0's part-number/quantity CLIN. Prime bears no cost risk — the ISV quote locks it. Requires a stated user-count basis + quantity-variation terms. |
| 0002 | Implementation / transition (PD Task 1.1) | **FFP, milestone-based — with a Government-caused-delay carve-out** | See the caution below. If VA will not carve out the ATO gate, fall back to **FFP-LOE**. |
| 0003 | Ongoing technical support & program management (PD Task 1.2) | **FFP, monthly recurring** | Well-defined recurring deliverable set (5 monthly deliverables). Predictable for both parties; gives the owner even cash flow. |
| 0004 | Travel / ODC | **Cost-reimbursable NTE, no fee** | Standard. Do not fix-price travel. |

**Why FFP overall — four arguments, strongest first:**

1. **The firm has no DCAA-approved accounting system.** T&M and cost-reimbursable contract types trigger a pre-award accounting system adequacy determination (SF 1408) that this firm would **fail**. FFP avoids that gate entirely. *This is the decisive argument.*
2. **T&M requires a D&F** that no other contract type is suitable (FAR 16.601(d)). For a well-defined commercial SaaS subscription with an enumerated deliverable list, VA is unlikely to grant one.
3. **FAR Part 12 presumption.** A commercial SaaS item is presumptively acquired FFP.
4. **FFP locks the owner's margin at award** — provided the ISV and VOSB-2 agreements are **FFP back-to-back**, with identical PoP, identical deliverable definitions, and termination-for-convenience flow-down. Without back-to-back fixed pricing, FFP transfers cost-growth risk onto the prime with no offset.

**Caution — the two real FFP risks:**
- **Schedule risk on CLIN 0002.** Under the §6.1 path, VA ATO may not land until month 5–7 of the base year, and the ATO timeline is **Government-controlled**. Accepting milestone-based FFP without a Government-caused-delay carve-out puts a VA-caused delay directly on a solo prime's balance sheet.
- **LOE risk.** At 765 base-year owner hours, a **20% LOE overrun costs ~$19K — about 23% of base-year profit.** Recommend carrying a **10% LOE management reserve inside the FFP price** (≈77 hrs / ~$13K) and tracking actual hours from day 1 so the firm has real data for the next bid.

### 8.3 R-P3 — Limitation on subcontracting base (CRITICAL — blocks finalization)

**The cost model cannot be finalized until `compliance-contracts-officer` resolves whether the subscription license is excluded from the LOS base as materials.**

| Treatment | Similarly-situated share, base year | Result |
|---|---|---|
| **License excluded** (services base = prime labor + VOSB-2 + ISV PS = $734,060; similarly-situated = $387,082) | **52.7%** | Passes — but by only **2.7 points**. |
| **License included** (base = $1,033,670; similarly-situated = $387,082) | **37.4%** | **FAILS.** |
| License included, at the LOW license band | 44.4% | **Still fails.** |

> **No plausible structure clears 50% if the license counts in the LOS base.** This is a bid-stopper.

**Two further findings `compliance-contracts-officer` needs:**

1. **My rate build narrows the LOS cushion from the staffing plan's ~58% to 52.7%.** Two causes: (a) the prime's fully-burdened rate ($169.15) came in near the architect's $165 placeholder while ISV professional services came in above it ($215 vs. $200); (b) **a subtlety the staffing plan missed — the LOS test is measured on *amounts paid by the Government*, i.e. marked-up prices, not costs. Marking subcontracts up at 11.3% while the prime's own labor carries only 8% fee mechanically *worsens* the ratio.** Modeling it on costs overstates compliance.

2. **Recommended fix — shift ~200 more base-year hours from ISV to VOSB-2.** Concrete effect:
   - Removes 200 × $215 × 1.113 = **$47,859** from the ISV side
   - Adds 200 × $116.22 × 1.113 = **$25,872** to the VOSB-2 side
   - **New similarly-situated share: 58.0%** — restores an 8-point cushion
   - **Reduces base-year price by ~$22,000** (improves competitiveness)
   - **Costs the owner only ~$2,700 of markup** over the base year
   - **Verdict: do it.** $2,700 is cheap insurance on a compliance failure that would void the award.
   - Adjusted base-year ROM with this shift: **~$1,011,600**.

3. **Do not publish any LOS percentage in the RFI response** until this is confirmed in writing. RFI §22 and §37 both ask for it directly, so a number will have to be stated — make sure it is the right one.

### 8.4 R-P4 — Supply vs. service classification and the nonmanufacturer rule (CRITICAL — potential bid-stopper)

NAICS 541519 is a **services** code. PSC 7A21 is a software **product** code. PD Table 0's CLIN carries a part number and quantity — the structure of a supply buy.

**If this is solicited as supplies under a VOSB/SDVOSB set-aside, the nonmanufacturer rule (13 CFR 121.406(b)) likely applies**, requiring the prime to supply the product of a **small business** manufacturer unless a class waiver exists. AvePoint is not a small business.

> **If the NMR applies with no waiver, the prime cannot legally supply an AvePoint license under a set-aside, and the entire teaming model collapses.** This is arguably the single largest structural risk in the model — larger than the license price question, because it is binary.

**Action:** `compliance-contracts-officer` to research whether a class waiver exists for this product class, and escalate to `principal`. Raise as an RFI comment under the PD-sufficiency question (staffing plan §7 item 9 already drafts it).

### 8.5 R-P5 — Cost realism and competitive position (MODERATE)

**We are not at low-price/cost-realism risk.** At ~$1.03M base year for a 400K-user FedRAMP SaaS with a full VA ATO workstream, the bid is on the credible side. The realism exposure runs the **opposite** direction:

- A competitor teaming with an ISV that **already holds a VA ATO** (PD §6.2 path) drops the VAID / 3PAO SAP-SAR / ATO-support workstream entirely and could **underbid us by $150K–$250K in the base year.**
- **Therefore: treat staffing-plan assumption A2 (ISV VA-ATO status) as a *price-competitiveness* go/no-go criterion, not only a schedule one.** Verify VA ATO status in the FedRAMP Marketplace before committing to any ISV. An ISV with an existing VA ATO is worth a materially higher professional-services rate.

### 8.6 R-P6 — Certified cost or pricing data / TINA threshold (MODERATE)

| Case | Base + option total | vs. $2M TINA threshold |
|---|---|---|
| Low | ~$1.44M | Under |
| Point | ~$1.73M | Under |
| **High** | **~$2.36M** | **OVER** |
| **Band 3 excursion** | **$3.3M–$6.3M** | **Well over** |

The commercial product/service exception (FAR 15.403-1(b)(3)) **probably** applies to a commercial SaaS item — but "probably" is not a plan, and the services wrapper around the license may not qualify on the same basis.

**Action:** If the license lands at the high end or Band 3 materializes, **escalate to `principal` for outside accountant engagement** before any certified submission. Also flag to `compliance-contracts-officer`: the firm cannot make an adequate-accounting-system representation, which constrains both contract type (§8.2) and any data-certification obligation.

### 8.7 R-P7 — Other pricing risks

| Risk | Impact | Mitigation |
|---|---|---|
| **Option year not exercised** (Government discretion) | Owner's 2-year profit drops from ~$135K to ~$84K | No fixed multi-year commitments to VOSB-2 or the ISV beyond the base period without a termination-for-convenience flow-down. |
| **ISV price increase between RFI (Sep 2026) and award (Dec 2026)** | Direct margin erosion under FFP | Quote validity through award + 90 days, in writing. |
| **ISV bids direct or teams with a competitor** (staffing plan R-13) | No platform → no bid | Non-circumvention / exclusivity clause for this specific opportunity. |
| **SDVOSB-only set-aside emerges** (RFI Set-Aside field is blank; prime is VOSB, not SDVOSB) | Prime is ineligible; entire model moot | `capture-manager` / `principal` to monitor. Have a sub position ready (§7.4). |
| **Base-year hours overrun under FFP** | ~$19K per 20% overrun | 10% LOE management reserve in the FFP price; track actual hours from day 1. |
| **Rate staleness** | Future bids mispriced | Re-derive fringe/OH/G&A from actuals annually and before every proposal. This estimate's rates expire the moment the firm has one year of real books. |

---

## 9. HANDOFFS

| To | What |
|---|---|
| `principal` | **ROM: $1.4M–$2.4M (base + option), point ~$1.73M.** Owner's 2-year pre-tax profit: **~$117K–$170K, point ~$135K**, plus ~$173K of owner salary/benefits. Priming is worth ~$60–70K/yr more than subbing (§7.4). Two escalations: (1) the nonmanufacturer-rule question (§8.4) may make the prime position illegal, not merely hard; (2) if the license lands high, total exceeds the $2M TINA threshold and an outside accountant must be engaged (§8.6). |
| `compliance-contracts-officer` | §8.3 (LOS base — license as materials; and the finding that the test runs on marked-up prices, which narrows the cushion to 52.7%), §8.4 (supply/service + NMR), §7.5 (pay-when-paid terms and advance license billing are **required contract terms**, not preferences), §8.6 (no adequate accounting system representation available — constrains contract type). |
| `proposal-manager` | This BOE as the cost-volume skeleton. **Do not release any dollar figure or LOS percentage externally until §8.3 and §8.4 are resolved and a real ISV quote is in hand.** |
| `technical-solutions-architect` | Two feedback items: (1) the recommended **200-hour shift from ISV to VOSB-2** in the base year (§8.3) — please confirm it is technically sensible and identify which specific tasks move; (2) the LOS ratio is 52.7%, not 58%, at my rates — the difference is markup asymmetry on subcontracts. |
| `capture-manager` | The **written ISV quote with a stated user-count basis** is the single highest-value pre-proposal artifact (§8.1). Also weight VOSB-2 selection toward firms whose staff already hold current VA PIVs — it is a schedule *and* cost lever. Prefer an ISV that already holds a **VA ATO**: §8.5 shows it is worth $150K–$250K of base-year price competitiveness. |
| `security-compliance-lead` | Insurance sizing in §5.1 assumes the ISV carries primary $10M cyber with the prime as additional insured. Please confirm that is achievable against the VAAR 852.211-76 liquidated-damages exposure, or the prime's own premium rises materially. |

---

*ROM planning estimate. Not a price, quote, bid, or commitment. No award has been made; this opportunity is at RFI stage. All rates are synthetic assumptions pending the firm's actual indirect rate development; all vendor costs are placeholders pending written quotes. Not a DCAA-compliant or auditable cost proposal — requires review by a qualified accountant or cost/price analyst before any submission that relies on an adequate accounting system, CAS compliance, or certified cost or pricing data.*
