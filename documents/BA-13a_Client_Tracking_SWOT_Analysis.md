---
id: BA-13a
title: Client Tracking Platform - SWOT Analysis
project: FIIT Co. Operational Transformation Initiative
client: FIIT Co. Boxing & Fitness Studio - Leslieville, Toronto
sponsor: Studio Manager, FIIT Co.
prepared_by: David Ezieshi - Lead Business Analyst
companion_to: BA-13 Vendor Comparison Matrix
---

> **Note on this version.** A SWOT analysis was part of the Scope 3 research presented to the studio in March 2026, but
> the original file was not kept. This document was reconstructed in November 2026 from the project's own research
> record: Elicitation Log entry EL-003, the Vendor Comparison Matrix (BA-13), Business Requirements BR-T-01 to BR-T-05,
> and Risk Register entries R-006 and R-015. Prices are the indicative list prices recorded at the time of evaluation.

## 1. PURPOSE

FIIT Co. needed a tool to track personal-training clients between sessions: check-ins, workout history, goals and
progress. MindBody runs bookings and memberships but is not built for the coaching relationship, and progress notes
lived in coaches' heads and personal notebooks.

Scope 3 was a **buy recommendation only**: find the best off-the-shelf tool for the studio's needs and budget, and give
the sponsor a clear choice with reasons. This SWOT looks at each candidate from FIIT Co.'s point of view:

- **Strengths and weaknesses:** what the tool itself does well or poorly against FIIT's requirements.
- **Opportunities and threats:** what choosing it could open up for the studio, and what could go wrong after purchase.

The SWOT came first and shaped the weighted scoring in BA-13. The scoring turns these judgments into comparable numbers.

## 2. WHAT THE STUDIO NEEDED

| ID | Requirement | Priority |
|---|---|---|
| BR-T-01 | Evaluate at least 6 off-the-shelf client-tracking platforms | Must |
| BR-T-02 | Integrate with MindBody, or at least support data import | Must |
| BR-T-03 | Fit FIIT Co.'s budget (working target: under $300 CAD a month all-in) | Must |
| BR-T-04 | Scale to more than one location (a second studio is planned) | Should |
| BR-T-05 | Support Apple Health or fitness-app export | Could |

Two further needs shaped the evaluation criteria in BA-13:

- **Trainer adoption is the real test.** Trainers and members must both find value in under a minute, or the tool will
  not be used. A tool nobody opens is a cost with no return.
- **Mobile first.** Trainers coach on the floor and members check in from their phones.

## 3. HOW THE FIELD WAS NARROWED

| Stage | Result |
|---|---|
| Market scan (Mar 2 - Mar 24) | 8 platforms across 4 categories: standalone coach platforms (Trainerize, Exercise.com, HeavyCoach, FitSW, FitBoard), a MindBody-native add-on (FitMetrix), hardware plus software (InBody with LookInBody), and a budget alternative (Wellness Living). This met BR-T-01. |
| Options presented to the studio | 5 options: Trainerize, TrueCoach, My PT Hub, MindBody's own Client Portal add-on, and a custom Notion-plus-Airtable workflow |
| Eliminated early | MindBody Client Portal and Notion-plus-Airtable (reasons in section 4) |
| Shortlist, scored in BA-13 | Trainerize 4.55, TrueCoach 4.00, My PT Hub 3.90 (out of 5.00) |
| Recommendation | Trainerize, through a one-month paid pilot; TrueCoach as the fallback |

## 4. SWOT BY OPTION

### 4.1 Trainerize - recommended

![SWOT grid: Trainerize](../images/swot_trainerize.png)

<details>
<summary>Text version</summary>

| | Helpful | Harmful |
|---|---|---|
| **Internal (the tool)** | **Strengths**<br>- Built for personal trainers and boutique studios, so the coaching workflow fits how FIIT trainers already work<br>- Strongest programming depth of the three: exercise library, program builder, progression tracking<br>- Best engagement tools: in-app messaging, check-ins and an established habit tracker<br>- Branded member app included in the Studio plan<br>- Studio plan covers up to 2 locations<br>- Apple Health sync supported (BR-T-05) | **Weaknesses**<br>- Not the cheapest option: $250 CAD a month ($3,000 a year), against $140 CAD for My PT Hub<br>- MindBody link is indirect (Zapier-style), not a native connection, so member identity may still need some re-keying<br>- Data export is average (scored 3 of 5), which matters if the studio ever leaves |
| **External (for FIIT)** | **Opportunities**<br>- Moves coaching notes out of coaches' heads and notebooks into one shared record<br>- Same plan can carry the second location without a new contract<br>- Member app and habit tracking give members a reason to engage between classes<br>- A pilot with three trainers and ten members lets the studio test adoption before committing | **Threats**<br>- Owned by ABC Fitness, which adds a risk of price changes over a 24-month horizon<br>- Exact MindBody integration path and plan-level Apple Health support still need confirming with the vendor (R-015)<br>- Purchase depends on the sponsor's budget sign-off, which was still open at engagement close (R-006) |

</details>

### 4.2 TrueCoach - fallback

![SWOT grid: TrueCoach](../images/swot_truecoach.png)

<details>
<summary>Text version</summary>

| | Helpful | Harmful |
|---|---|---|
| **Internal (the tool)** | **Strengths**<br>- Highly regarded by one-on-one coaches; clean, easy interface (scored 5 of 5 on coaching UX, level with Trainerize)<br>- Strong video library and form-check workflow, useful for technique-heavy boxing coaching<br>- Strong mobile app | **Weaknesses**<br>- Highest monthly cost: $260 USD a month on the Team plan<br>- Priced per coach seat<br>- Programming and engagement tools a step behind Trainerize (4 of 5 each)<br>- Same indirect MindBody link as the others |
| **External (for FIIT)** | **Opportunities**<br>- Ready fallback if the Trainerize pilot misses its adoption threshold<br>- Video form checks could support remote coaching between sessions | **Threats**<br>- Per-seat pricing grows quickly as FIIT adds instructors and the second location<br>- Billed in US dollars, so exchange-rate changes move the real cost |

</details>

### 4.3 My PT Hub - lowest cost

![SWOT grid: My PT Hub](../images/swot_mypthub.png)

<details>
<summary>Text version</summary>

| | Helpful | Harmful |
|---|---|---|
| **Internal (the tool)** | **Strengths**<br>- Cheapest: $140 CAD a month for unlimited clients ($1,680 a year)<br>- Broadest feature set for the price | **Weaknesses**<br>- Less polished interface, especially on the instructor side (4 of 5 on coaching UX)<br>- Support quality varies during North American hours (3 of 5) |
| **External (for FIIT)** | **Opportunities**<br>- Lowest-cost way to start digital client tracking if the budget is tight<br>- Unlimited-client pricing suits growth in member numbers | **Threats**<br>- Weaker trainer experience risks low adoption, which would waste even a small spend<br>- A European-focused vendor with less North American presence (3 of 5 on vendor stability) |

</details>

### 4.4 MindBody Client Portal add-on - eliminated early

![SWOT grid: MindBody Client Portal add-on](../images/swot_mindbody_portal.png)

<details>
<summary>Text version</summary>

| | Helpful | Harmful |
|---|---|---|
| **Internal (the tool)** | **Strengths**<br>- Sits inside the system the studio already uses, so no second login and no re-keying of members | **Weaknesses**<br>- Lacks the coaching features the studio needs: no workout programming and no engagement tools |
| **External (for FIIT)** | **Opportunities**<br>- One vendor, one bill, one support line | **Threats**<br>- Deepens dependence on a single vendor for every member-facing process<br>- Would not solve the core problem, so a second tool would likely be needed later anyway |

</details>

### 4.5 Custom Notion-plus-Airtable workflow - eliminated early

![SWOT grid: Custom Notion-plus-Airtable workflow](../images/swot_notion_airtable.png)

<details>
<summary>Text version</summary>

| | Helpful | Harmful |
|---|---|---|
| **Internal (the tool)** | **Strengths**<br>- Can be shaped exactly to FIIT's way of working<br>- Low subscription cost | **Weaknesses**<br>- Fails the adoption test with non-technical trainers<br>- No ready-made member app, check-ins or habit tracking |
| **External (for FIIT)** | **Opportunities**<br>- Could serve as a temporary notes store while a platform is chosen | **Threats**<br>- Depends on one person to build and maintain it; breaks when that person leaves<br>- Scope 3 was buy-only, so a custom build was outside the brief |

</details>

## 5. SWOT SUMMARY

| Option | Biggest strength | Biggest weakness | Biggest opportunity | Biggest threat | Outcome |
|---|---|---|---|---|---|
| Trainerize | Coaching depth and engagement | Not the cheapest; indirect MindBody link | Covers the second location on one plan | Price changes under ABC Fitness | **Recommended** (4.55) |
| TrueCoach | Clean coaching UX and video form checks | Highest cost, priced per seat | Ready fallback | Cost grows with every new instructor | **Fallback** (4.00) |
| My PT Hub | Lowest price | Weaker trainer experience | Cheapest way to start | Low adoption | Shortlisted (3.90) |
| MindBody Client Portal | Already in place | No coaching features | Single vendor | Does not solve the problem | Eliminated |
| Notion-plus-Airtable | Fully custom | Fails trainer adoption | Temporary stopgap | One-person dependency | Eliminated |

## 6. FROM SWOT TO RECOMMENDATION

The SWOT showed that **adoption, not price, was the deciding factor.** The cheapest tool carried the highest risk of
going unused, and the research showed that the studio's real loss was coaching knowledge kept in notebooks. So the
weighted scoring in BA-13 gives half its weight to the three criteria that drive adoption: coaching UX (20%),
programming depth (15%) and engagement tools (15%). Price fit carries 15%.

On that basis Trainerize scored highest (4.55 of 5.00). The SWOT also shaped how the recommendation is delivered:

- **Paid pilot first.** One month on the Studio tier with three trainers and ten opt-in members.
- **Clear go or no-go test.** Full rollout only if at least two of the three trainers and six of the ten members use it
  daily.
- **Named fallback.** If the pilot misses the threshold, TrueCoach is next and the evaluation reopens.
- **Questions to settle before signing.** The exact MindBody integration path and plan-level Apple Health support. The
  March scan described the MindBody link as API-based; the April review found it indirect, so this is confirmed with
  the vendor before purchase rather than assumed.

## 7. DECISION AND STATUS

The recommendation was presented to the sponsor and documented in BA-13. Under the Scope 3 brief, the purchase decision
and contract sit with the studio. At engagement close the only open item was budget confirmation (R-006).

## SOURCES

- [Vendor Comparison Matrix (BA-13)](BA-13_Vendor_Comparison_Matrix.md): criteria, weights, scores, pricing, risks and
  pilot plan
- [Elicitation Log](FIIT_Co_Elicitation_Log.pdf), EL-003: the 8-platform market scan
- [Business Requirements Document](FIIT_Co_Business_Requirements_Document.pdf), BR-T-01 to BR-T-05
- [Requirements Traceability Matrix](FIIT_Co_Requirements_Traceability_Matrix.pdf), Scope 3 rows
- [Risk Register](FIIT_Co_Risk_Register.pdf), R-006 and R-015

---

*Portfolio copy, shared with permission of FIIT Co.*
