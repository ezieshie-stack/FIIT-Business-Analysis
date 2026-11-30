---
id: BA-06
title: RAID Log
project: FIIT Co. Operational Transformation Initiative
client: FIIT Co. Boxing & Fitness Studio — Leslieville, Toronto
sponsor: Studio Manager, FIIT Co.
prepared_by: David Ezieshi — Business Analyst
version_date: v1.0 · April 14, 2026
---

## PURPOSE & GOVERNANCE

A RAID log is the BA's early-warning system. It names every risk the project is carrying, every assumption it depends on, every issue that has already surfaced, and every external dependency that could block delivery. Each entry has an owner, a status, and a clear trigger for escalation. Without a RAID log, a project runs on vibes; with one, the team sees trouble before it becomes a crisis.

This log is maintained by the Business Analyst and reviewed in the fortnightly working session with the sponsor. New entries can be raised by any stakeholder through the BA. Closed entries remain in the log with their closure note for the duration of the engagement.

Severity is scored from 1 (catastrophic) to 5 (negligible). Likelihood runs from 1 (almost certain) to 5 (remote). The risk score is the product of the two, lower numbers demanding faster attention.

## RISKS

Risks are potential events that have not yet happened but would hurt the project if they did. Each one has a mitigation plan the team can act on before the risk fires.

| **ID** | **Risk** | **Sev** | **Lik** | **Mitigation** | **Owner** |
|---|---|---|---|---|---|
| R-01 | Instructor UAT participation is low and the Class Management Tool ships without real-use validation. | 2 | 3 | BA runs an async feedback form and a single 30-minute walkthrough call; sponsor personally nominates three UAT champions. | BA |
| R-02 | MindBody API rate limits or pricing block the read-only member integration. | 3 | 3 | Vendor diligence before committing to integration; fallback is a manual weekly export-import until integration is cleared. | BA |
| R-03 | Sponsor time is consumed by day-to-day gym operations and review cadence slips. | 2 | 3 | Fortnightly 45-minute working session pre-booked end of engagement; decisions confirmed in writing inside 24 hours. | BA |
| R-04 | Brand voice or training philosophy decisions require the Owner but he is unreachable during a build sprint. | 3 | 3 | BA front-loads brand voice and training-philosophy decisions in discovery; the Studio Manager holds delegated sign-off for non-core items. | BA |
| R-05 | Scope 2b website slips past the second-location launch window. | 2 | 2 | Delivery is split into an MVP (home, class schedule, trainer bios, contact) and an enhanced release (referral, guest pass); MVP ships on the critical path. | BA |
| R-06 | Vercel or Convex pricing changes before second-location launch. | 4 | 4 | Architecture keeps frontend and data layer portable; swap path to a self-hosted Next.js plus Postgres backend is documented in the BRD appendix. | BA |
| R-07 | Instructor team rejects the tool on aesthetics or perceived complexity despite meeting requirements. | 3 | 3 | Instructor personas drive UI copy and flow; early low-fi walkthrough before development to catch aesthetic pushback. | BA |
| R-08 | Guest pass system is abused by a small group and drives revenue loss instead of acquisition. | 3 | 4 | One pass per member per month; front-desk verification; pass usage is tracked and reviewed in monthly operations report. | BA |

## ASSUMPTIONS

Assumptions are statements the project is treating as true without having proven them. Each one is labelled with a validation plan so the BA knows how and when to confirm it.

| **ID** | **Assumption** | **Validation** | **Owner** | **Status** |
|---|---|---|---|---|
| A-01 | Sponsor can give the BA two fortnightly working sessions and one weekly written review window for the duration of the engagement. | Confirmed in writing during charter review. | BA | Confirmed |
| A-02 | Instructor team will adopt a new digital tool if it clearly saves time and matches their existing workflow. | Validated through one-week team UAT window on Class Management Tool. | BA | In progress |
| A-03 | Current MindBody subscription remains in place through the end of the engagement. | Confirmed in charter review; BA re-checks during vendor analysis for client tracking. | BA | Confirmed |
| A-04 | FIIT Co. retains rights to trainer photographs, member testimonials, and marketing copy currently in use. | BA collects written confirmation during content audit for Scope 2b. | BA | Pending |
| A-05 | A second Toronto location inside eighteen months is still the sponsor's strategic intent and therefore a design driver for the operational stack. | Re-confirmed in the fortnightly working session whenever strategy changes. | BA | Confirmed |
| A-06 | The engagement is academically bounded by the George Brown College BA co-op program and will close at the end of the academic term. | Confirmed with academic coordinator during charter review. | BA | Confirmed |

## ISSUES

Issues are things that have already happened and are actively affecting the project. They have an owner, an impact, and a target resolution date.

| **ID** | **Issue** | **Impact** | **Resolution** | **Status** |
|---|---|---|---|---|
| I-01 | Sponsor experienced intermittent connectivity in Microsoft Teams on Mac, disrupting the March 26 working session. | Half of the scheduled agenda was deferred to the April 9 follow-up. | Working sessions moved permanently to Google Meet. | Closed |
| I-02 | Initial Class Management Tool deployment at fiit-ops.vercel.app was inaccessible; live URL is fiit-ops-kappa.vercel.app. | BA memory and one-pager referenced the wrong URL. | URL corrected in portfolio documentation and sponsor communication. | Closed |
| I-03 | Vercel edge cache served a twenty-hour stale redirect to Safari and blocked sponsor from opening the Class Management Tool. | One-day loss of sponsor access window for UAT preparation. | Forced a fresh production deployment to bust the edge cache; verified by the BA on April 14. | Closed |
| I-04 | Scope 2b customer website URL is not yet confirmed with the sponsor. | Sponsor cannot validate the site in progress; second sponsor email is pending. | BA sends the working URL once the MVP build reaches first review. | Open |

## DEPENDENCIES

Dependencies are external inputs the project cannot deliver without. Each one names the provider, the needed output, and the impact of a delay.

| **ID** | **Dependency** | **Provider** | **Needed By** | **Impact if Late** |
|---|---|---|---|---|
| D-01 | Brand voice sign-off on the customer-facing website copy. | S2 Owner | Week before Scope 2b MVP freeze. | MVP cannot ship; review slips one cycle. |
| D-02 | MindBody read-only API keys for member integration. | S1 Studio Manager / S8 MindBody | Ahead of Class Management Tool full launch. | Tool launches with manual export-import fallback. |
| D-03 | Client-tracking vendor pricing confirmation. | S8 Vendor (Trainerize current pick) | Before Scope 3 sign-off. | Vendor decision cannot be locked; sponsor carries risk. |
| D-04 | Final trainer photographs and bios. | S5 Instructor Team | End of discovery for Scope 2b. | Website ships with placeholder content and a second cycle of review. |
| D-05 | Academic coordinator submission windows for portfolio artefacts. | S7 Co-op Coordinator | Each program milestone. | Academic credit submission is delayed. |

## CHANGE CONTROL

New entries to the RAID log can be raised by any stakeholder via the BA. Changes in severity, likelihood, status, or owner are logged against the entry with a date and a short note. The log is versioned alongside the charter, register, and BRD, and every closed entry is retained in the log for the duration of the engagement so that the lessons-learned review at closure has a complete record.

---

*Portfolio copy, shared with permission of FIIT Co.*
