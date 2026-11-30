---
id: BA-02
title: Stakeholder Register & RACI Matrix
project: FIIT Co. Operational Transformation Initiative
client: FIIT Co. Boxing & Fitness Studio — Leslieville, Toronto
sponsor: Studio Manager, FIIT Co.
prepared_by: David Ezieshi — Business Analyst
version_date: v1.0 · April 14, 2026
---

## PURPOSE

A stakeholder register turns the cast of a project from a guess into a map. It names every person or group whose decisions or day-to-day work are touched by the engagement, positions them by influence and interest, and commits the BA to a specific way of engaging each one. The RACI matrix that follows then assigns accountability for every major deliverable, so no artefact ships without a clear owner and no stakeholder is surprised at hand-off.

This register is maintained by the Business Analyst throughout the engagement and re-reviewed at the start of each workstream. Any change in stakeholder membership, influence, or engagement approach is logged in the change log alongside the RAID and decision logs.

## STAKEHOLDER REGISTER

Eight stakeholders have been formally identified. Roles, responsibilities, and contact expectations are recorded below.

| **ID** | **Stakeholder** | **Role & Interest** |
|---|---|---|
| S1 | Studio Manager, FIIT Co. | Project Sponsor. Owns operational outcomes, approves scope changes, signs off deliverables, and holds the relationship with the BA day-to-day. |
| S2 | Owner — Founder & Head Coach | Executive Owner. Brand voice, training philosophy, and any decision touching member experience. Guardian of the 'three pillars' positioning. |
| S3 | David Ezieshi — Business Analyst Lead | BA for the engagement. Owns discovery, requirements, documentation, vendor analysis, UAT governance, and stakeholder communication across all four workstreams. |
| S4 | Development & Design Partner | Full-stack developer and web designer for the engagement. Delivers the Class Management Tool, the customer-facing website, and all UI/UX work from the BA's requirements. |
| S5 | FIIT Co. Instructor Team (~12 trainers) | End users of the Class Management Tool. Feed the exercise library, review lesson plan flows, and run team UAT. |
| S6 | FIIT Co. Members & Community | End users of the customer-facing website, referral and guest-pass flows, and any downstream client tracking platform. |
| S7 | George Brown College BA Co-op Coordinator | Academic oversight. Reviews artefacts for academic credit and confirms learning outcomes have been met. |
| S8 | Vendors (MindBody, Trainerize, Vercel, Convex) | External system providers. Indirect stakeholders whose APIs, pricing, and roadmap constrain what can be built. |

## INFLUENCE / INTEREST POSITIONING

Each stakeholder is positioned on a two-axis grid: how much influence they hold over project decisions, and how much day-to-day interest they have in the outcome. This drives how the BA engages them.

| **Quadrant** | **Influence** | **Interest** | **Stakeholders** | **Strategy** |
|---|---|---|---|---|
| Manage Closely | High | High | S1 Studio Manager, S2 Owner | Deep, regular engagement. Structured working sessions, written decision confirmations within 24 hours, full access to all artefacts. |
| Keep Satisfied | High | Low | S7 Academic Coordinator | Periodic summary updates, clean artefact hand-off, no unnecessary noise. |
| Keep Informed | Low | High | S5 Instructor Team, S4 Dev Partner | Clear briefs, fast feedback loops, regular demos. Lightweight documentation tuned for operators and builders. |
| Monitor | Low | Low | S6 Members, S8 Vendors | Light-touch monitoring. User research and vendor health checks as needed; no standing cadence. |

## ENGAGEMENT PLAN BY STAKEHOLDER

Engagement is intentionally right-sized. Tight timelines and a small sponsor team mean communication has to be deliberate, not constant.

| **Stakeholder** | **Cadence** | **Channel** | **Purpose** |
|---|---|---|---|
| S1 Studio Manager | Fortnightly working session + weekly written update | Video call + email | Decisions, reviews, UAT debriefs, sign-offs. |
| S2 Owner | Ad-hoc for brand and training decisions | The Studio Manager relay or direct email | Brand voice, training philosophy, any member-facing decision. |
| S3 David (BA) | Continuous | All artefacts, all channels | Drives the engagement. |
| S4 Dev Partner | Continuous delivery cycle | Direct briefs + review artefacts | Build the tools, iterate on design feedback, surface technical constraints. |
| S5 Instructors | One-week team UAT window | Shared tool link + feedback form | Validate the Class Management Tool under real-use conditions. |
| S6 Members | One-time discovery + optional website review | Testimonials, user research | Inform persona and journey map work. |
| S7 Co-op Coordinator | Milestone updates | Submission portal + email | Academic credit, co-op learning outcome evidence. |
| S8 Vendors | As needed | Vendor documentation + support | Confirm pricing, API capabilities, and rate limits. |

## RACI MATRIX — DELIVERABLES × STAKEHOLDERS

R = Responsible (does the work). A = Accountable (answers for the result — only ever one). C = Consulted (provides input before the work is done). I = Informed (kept up to date after the work is done). Deliverables are listed in rough chronological order across all four workstreams.

| **Deliverable** | **S1 Studio Manager** | **S2 Owner** | **S3 BA** | **S4 Dev Partner** | **S5 Trainers** | **S7 Co-op** |
|---|---|---|---|---|---|---|
| Project Charter | A | C | R | C | I | I |
| Stakeholder Register & RACI | C | I | A/R | C | I | I |
| UAT of current website (Scope 1) | A | C | R | C | I | I |
| Business Requirements Document | A | C | R | C | C | I |
| Class Management Tool — requirements | A | C | R | C | C | I |
| Class Management Tool — build | I | I | A | R | I | I |
| Class Management Tool — team UAT | A | I | R | C | R | I |
| Client Tracking vendor comparison | A | C | R | I | I | I |
| Customer website — requirements & IA | A | C | R | C | I | I |
| Customer website — build & design | I | C | A | R | I | I |
| Referral system design | A | C | R | C | I | I |
| Guest pass system design | A | C | R | C | I | I |
| Portfolio documentation set | I | I | A/R | I | I | C |
| Project closure & lessons learned | A | I | R | C | I | C |

## COMMUNICATION PREFERENCES

- The Studio Manager prefers Google Meet over Microsoft Teams; Teams on Mac has caused intermittent connectivity issues and is avoided for working sessions.
- Written decisions are confirmed back to the sponsor within 24 hours of every session by the BA.
- Instructors receive short, task-focused messages; long documentation is kept for the BA and the sponsor.
- The academic coordinator receives milestone updates with the portfolio document set attached, rather than a running feed.
- No stakeholder communication uses Slack, Discord, or Teams chat threads as the system of record; email and shared documents are the canonical channels.

## CHANGE CONTROL

Changes to this register — new stakeholders, removed stakeholders, or a material change in influence or engagement approach — are logged by the BA in the change log maintained alongside the RAID log and referenced from the next weekly status report. The register is re-reviewed in full at the start of each workstream.

---

*Portfolio copy, shared with permission of FIIT Co.*
