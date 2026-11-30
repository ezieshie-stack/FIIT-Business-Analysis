# Change Management Log

**FIIT Co. Technology Roadmap & Requirements**
FIIT-2026-001 | v1.0 Final | April 25, 2026 | Ebubechukwu David Ezieshi, Lead Business Analyst

## 1. Purpose

This Change Management Log records every significant change to scope, approach, schedule, or deliverables during the
FIIT Co. engagement. Each entry captures the rationale, impact, and approval path so that decisions made during the
project can be traced and audited.

## 2. Change Management Process

- Proposed change is raised by a team member or stakeholder (email, meeting, Slack).
- Lead Business Analyst documents the proposal: summary, rationale, impact on scope, schedule, quality, cost.
- If the change affects stakeholder expectations, the Studio Manager or the Program Coordinator is consulted.
- Approval recorded: who approved, when, via what channel.
- Change log entry created with a unique CR-ID.
- Implementation status tracked to completion.

## 3. Change Request Register

### CR-001 - Data Model Expansion

| Field | Detail |
|---|---|
| Date raised | March 26, 2026 |
| Raised by | Program Coordinator (during the Studio Manager requirements meeting) |
| Description | Expand the data model from 6 entities to 12+ with a "source of truth library" architecture. Every class, category, instructor, tier, equipment, and pathway must reference a master library table. No free-form entries permitted. |
| Rationale | Enforce referential integrity and enable cascading renames/updates. Prevents data drift as the number of entries grows. |
| Impact | Scope: +6 library tables, cascade logic for renames. Schedule: neutral - absorbed into Scope 2 build. Quality: positive. |
| Approval | Program Coordinator, verbal, March 26, 2026. |
| Implementation status | Complete. Live in production. |

### CR-002 - 10-Minute Buffer Rule

| Field | Detail |
|---|---|
| Date raised | March 26, 2026 |
| Raised by | Program Coordinator |
| Description | Minimum 10-minute gap must exist between consecutive classes for the same instructor. Tool must flag violations but permit override with acknowledgement. |
| Rationale | Allows instructors transition time, matches real-world studio operation. |
| Impact | Scope: +1 business rule, +1 UI override flow. Schedule: minimal. |
| Approval | Program Coordinator, March 26, 2026. |
| Implementation status | Complete. |

### CR-003 - Meeting Platform Change (Teams to Google Meet)

| Field | Detail |
|---|---|
| Date raised | April 2, 2026 |
| Raised by | FIIT team + Studio Manager |
| Description | All future stakeholder meetings to be conducted via Google Meet instead of Microsoft Teams. |
| Rationale | Teams caused repeated connectivity issues for the Studio Manager (Mac compatibility). |
| Impact | Scope: none. Schedule: none. Quality: positive (fewer meeting interruptions). |
| Approval | Program Coordinator + Studio Manager, verbal, April 2, 2026. |
| Implementation status | Complete. |

### CR-004 - Additional Scope: Customer-Facing Website

| Field | Detail |
|---|---|
| Date raised | April 9, 2026 |
| Raised by | Studio Manager (post-Scope-2 demo) |
| Description | Add a customer-facing website rebuild to the project. Next.js + Convex, shared backend with the ops tool, self-service CMS. |
| Rationale | Scope 1 UAT revealed 7 meaningful bugs on the Squarespace site. The Studio Manager wanted a full rebuild rather than patching Squarespace. |
| Impact | Scope: +1 major deliverable (7 public pages, 3 legal pages, 10 CMS modules). Schedule: tight but feasible - early Scope 2 delivery created capacity. Cost: no budget impact (infrastructure on free tier). |
| Approval | Studio Manager, email, April 9, 2026. |
| Implementation status | Complete. Deployed April 15, ten days ahead of baseline. |

### CR-005 - CMS Module Expansion (3-4 to 10)

| Field | Detail |
|---|---|
| Date raised | April 15, 2026 |
| Raised by | David Ezieshi (Lead BA) |
| Description | Expand the Customer Website CMS from the original 3-4 admin surfaces (trainers, pricing, blog) to 10: trainers, community collaborators, class formats, pricing plans, blog posts, locations, testimonials, FAQ, promo videos, website images. |
| Rationale | Goal of full self-service for the Studio Manager. Every content surface on the public site should be editable without a developer. |
| Impact | Scope: +6 admin modules. Schedule: absorbed into CMS build window. Cost: none. |
| Approval | Program Coordinator (coordinator review), April 22, 2026. |
| Implementation status | Complete. |

### CR-006 - Admin-Only Gating on Website CMS

| Field | Detail |
|---|---|
| Date raised | April 22, 2026 |
| Raised by | David Ezieshi |
| Description | All 11 Website CMS admin pages must be restricted to admin role only. Instructors should not see Website admin routes in the sidebar or be able to access them via direct URL. |
| Rationale | Security hardening before final walkthrough with the Studio Manager. Avoids accidental public-content edits by instructor-level accounts. |
| Impact | Scope: +1 route guard hook, +11 page-level admin checks. Schedule: minimal. |
| Approval | Internal (David), April 22, 2026. |
| Implementation status | Complete. |

### CR-008 - Schedule Data Cleanup

| Field | Detail |
|---|---|
| Date raised | April 23, 2026 |
| Raised by | David Ezieshi (pre-walkthrough UAT) |
| Description | Delete 74 polluted schedule records (stale dates + orphan instructor IDs + made-up class names) and reseed with a clean 25-class demo week using real instructor and class names. |
| Rationale | Pre-walkthrough UAT identified that the homepage schedule widget was rendering inconsistent and embarrassing data. Fresh seed provides a clean demo surface. |
| Impact | Scope: +1 one-shot cleanup mutation, +1 seed mutation. Data: 74 records deleted, 25 records created. Schedule: 30 minutes of work. |
| Approval | Internal (David), April 23, 2026. |
| Implementation status | Complete. |

---

*Portfolio copy, shared with permission of FIIT Co.*
