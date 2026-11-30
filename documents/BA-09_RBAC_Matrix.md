---
id: BA-09
title: RBAC Matrix
project: FIIT Co. Operational Transformation Initiative
client: FIIT Co. Boxing & Fitness Studio — Leslieville, Toronto
sponsor: Studio Manager, FIIT Co.
prepared_by: David Ezieshi — Business Analyst
version_date: v1.0 · April 14, 2026
---

## PURPOSE

Role-based access control is the boundary between 'operational tool' and 'compliance liability'. This document names every role the Class Management Tool recognises, every resource it protects, and every action each role can perform against each resource. It is the single source of truth that the development partner implements against and the BA validates during UAT.

## ROLES

The current rollout has two roles. A future third role — 'Member' — is anticipated for the customer-facing website but is out of scope for the Class Management Tool in this release.

| **Role** | **Code** | **Description** |
|---|---|---|
| Administrator | admin | Full operational control of the studio. Typically held by the Studio Manager and the Owner. Can manage team, classes, schedules, members, and settings. |
| Instructor | instructor | Day-to-day teaching staff. Can view their own classes, mark attendance, build and edit lesson plans, and read announcements. |
| (Future) Member | member | Reserved for the customer-facing website self-service flow. Not granted in this release. |

## RESOURCES PROTECTED

The matrix covers every resource exposed through the tool's UI and API.

- Team (users, profiles, instructors).
- Roles and scopes.
- Members and memberships.
- Classes and the schedule.
- Bookings.
- Attendance marks.
- Exercise library.
- Lesson plans.
- Announcements.
- Audit log.
- Studio settings and feature flags.

## ACTION TYPES

Each cell in the matrix uses one of the following action codes. A blank cell means the role cannot perform that action. 'O' means the role can only act on records they own (for example, their own classes).

| **Code** | **Meaning** |
|---|---|
| C | Create a new record. |
| R | Read records. |
| U | Update an existing record. |
| D | Delete or archive a record. |
| O | Owner-scoped — access limited to records the user owns. |
| — | No access. |

## PERMISSION MATRIX

Each row is a resource; each column is a role. Cells contain any combination of C, R, U, D, and optionally an O suffix for owner-scoped access.

| **Resource** | **Admin** | **Instructor** |
|---|---|---|
| Team — users & profiles | CRUD | R (self only, O) |
| Roles & scopes | R | — |
| Members | CRUD | R |
| Memberships | CRUD | R |
| Classes — all | CRUD | R |
| Classes — own | CRUD | RU (O) |
| Bookings | CRUD | R |
| Attendance — all | CRUD | R |
| Attendance — own classes | CRUD | CRU (O) |
| Exercise library | CRUD | R |
| Lesson plans — all | CRUD | R |
| Lesson plans — own | CRUD | CRUD (O) |
| Announcements | CRUD | R |
| Audit log | R | — |
| Studio settings | CRUD | — |

## AUTHORISATION RULES

- Admin can impersonate no one; every action is executed as the admin's own account and written to the audit log.
- Role promotion and demotion are Admin-only and logged.
- An Instructor who is deactivated loses session access immediately. Open browser sessions are invalidated on next request.
- A user cannot modify their own role, status, or audit log entries.
- Attendance marks remain editable for seven days after the class end time; beyond that window only an Admin can edit.
- Archived resources remain readable to roles with read access but cannot be mutated except by an Admin with a documented reason.

## ROUTE-LEVEL ENFORCEMENT

RBAC is enforced at three layers. Every layer must independently pass; failure in any layer denies the action.

| **Layer** | **Enforcement** |
|---|---|
| UI | Navigation and action buttons are hidden or disabled when the current role does not hold the required scope. |
| API | Every mutation and query function validates the caller's role and scope before reading or writing data. |
| Data | Convex mutation functions re-check ownership on every record they touch, even when the caller is already authorised for the resource type. |

## TESTING & VERIFICATION

The RBAC matrix is exercised directly by test cases TC-003, TC-014, TC-040, TC-041, and TC-042 in the UAT plan. Any future role or scope change must add or update a corresponding test case and re-run UAT for the affected resources.

## CHANGE CONTROL

Role, resource, and permission changes are proposed by the BA or the development partner, reviewed in the fortnightly working session, versioned here, and implemented in the next build increment.

---

*Portfolio copy, shared with permission of FIIT Co.*
