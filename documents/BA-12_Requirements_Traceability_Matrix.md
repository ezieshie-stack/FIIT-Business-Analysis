---
id: BA-12
title: Requirements Traceability Matrix
project: FIIT Co. Operational Transformation Initiative
client: FIIT Co. Boxing & Fitness Studio — Leslieville, Toronto
sponsor: Studio Manager, FIIT Co.
prepared_by: David Ezieshi — Business Analyst
version_date: v1.0 · April 14, 2026
---

## PURPOSE

The Requirements Traceability Matrix is the BA's proof that every requirement in the BRD survived the journey to implementation and was actually tested. Each row answers four questions: what did we promise, who asked for it, how was it built, and how do we know it works.

The RTM is maintained alongside the BRD, the User Story Backlog, and the UAT Plan. Any requirement that does not appear in this matrix is either descoped (with a signed change note) or evidence of a gap the BA needs to close before sign-off.

## LEGEND

| **Column** | **Meaning** |
|---|---|
| Req ID | Business or functional requirement ID from the BRD (BR-, FR-, NFR-). |
| Summary | Short restatement of the requirement for quick scanning. |
| Source | The stakeholder or document that originated the requirement. |
| User Story | The story in the User Story Backlog that delivers the requirement. |
| Test Case | The test case in the UAT Plan that validates the requirement. |
| Status | Current verdict: Built, In UAT, Passed, Failed, or Deferred. |

## BUSINESS REQUIREMENTS TRACEABILITY

High-level business requirements map to one or more user stories and typically several test cases. The 'Status' column reflects the state as of the current UAT window.

| **Req ID** | **Summary** | **Source** | **Stories** | **Test Cases** | **Status** |
|---|---|---|---|---|---|
| BR-01 | Single source of truth for class schedule and team. | Charter, the Studio Manager | US-010, US-011, US-012 | TC-010–014 | In UAT |
| BR-02 | Role-based access for Admin and Instructor. | The Studio Manager, BA | US-001, US-002, US-003 | TC-001–004, TC-040–042 | In UAT |
| BR-03 | Attendance captured at the class, not after. | The Program Coordinator, instructors | US-020, US-021, US-022 | TC-020–023 | In UAT |
| BR-04 | Curated exercise library drives lesson plans. | Owner | US-030, US-031 | TC-030–032 | In UAT |
| BR-05 | Operations reporting available to Admin in real time. | Studio Manager | US-022 | TC-023 | In UAT |
| BR-06 | Customer-facing website reflects live brand and schedule. | The Studio Manager, the Owner | US-100, US-101 | TC-web-pending | In Build |
| BR-07 | Refer-a-friend program with tracked rewards. | Studio Manager | US-110, US-111 | TC-web-pending | In Build |
| BR-08 | Monthly guest-pass program with front-desk verification. | Studio Manager | US-120, US-121 | TC-web-pending | In Build |

## FUNCTIONAL REQUIREMENTS TRACEABILITY — CLASS MANAGEMENT TOOL

| **Req ID** | **Summary** | **Story** | **Test Case** | **Status** |
|---|---|---|---|---|
| FR-01 | Email invitation flow for new instructors. | US-001 | TC-001 | Passed |
| FR-02 | Role-based dashboard routing on sign-in. | US-001, US-003 | TC-001–003 | Passed |
| FR-03 | Direct-URL bypass protection. | US-003 | TC-003 | Passed |
| FR-04 | Create, edit, cancel class with conflict detection. | US-010, US-011, US-012 | TC-010–013 | In UAT |
| FR-05 | 'My Classes' scoped to the current instructor. | US-010 | TC-014 | In UAT |
| FR-06 | Tap-through attendance marking with status cycle. | US-020 | TC-020 | In UAT |
| FR-07 | Attendance revert within edit window. | US-021 | TC-022 | In UAT |
| FR-08 | Weekly attendance report with totals. | US-022 | TC-023 | In UAT |
| FR-09 | Exercise library CRUD with archive. | US-030 | TC-030, TC-032 | In UAT |
| FR-10 | Lesson plan builder linked to class. | US-031 | TC-031 | In UAT |

## FUNCTIONAL REQUIREMENTS TRACEABILITY — CUSTOMER WEBSITE

| **Req ID** | **Summary** | **Story** | **Test Case** | **Status** |
|---|---|---|---|---|
| FR-11 | Public home page with live class schedule block. | US-100 | TC-web-pending | In Build |
| FR-12 | Trainer profile pages with bio and specialties. | US-101 | TC-web-pending | In Build |
| FR-13 | Class catalogue with filterable view. | US-100 | TC-web-pending | In Build |
| FR-14 | Contact form with anti-spam and confirmation. | US-100 | TC-web-pending | In Build |
| FR-15 | MindBody deep-link handoff for booking. | US-100 | TC-web-pending | In Build |
| FR-16 | Referral link generation and capture. | US-110 | TC-web-pending | In Build |
| FR-17 | Admin referral dashboard. | US-111 | TC-web-pending | In Build |
| FR-18 | Monthly guest pass issuance with quota. | US-120 | TC-web-pending | In Build |
| FR-19 | Front-desk guest pass verification. | US-121 | TC-web-pending | In Build |

## NON-FUNCTIONAL REQUIREMENTS TRACEABILITY

| **Req ID** | **Summary** | **Validation Approach** | **Status** |
|---|---|---|---|
| NFR-01 | 95th percentile page load under 2.5s on 4G. | Synthetic check + Lighthouse run. | In UAT |
| NFR-02 | Tool available 99.5% of operational hours. | Vercel/Convex uptime dashboards. | In UAT |
| NFR-03 | All mutations logged to audit_log. | Spot check from UAT test runs. | In UAT |
| NFR-04 | WCAG 2.1 AA on customer website. | Accessibility audit in Wave 3. | Pending |
| NFR-05 | Mobile-first responsive on 320–768px. | Preview testing across devices. | In UAT |
| NFR-06 | Code covered by documentation for handover. | Docs set + README in repo. | In Build |
| NFR-07 | Observability via Vercel logs. | Vercel log review during UAT. | In UAT |
| NFR-08 | Portability off Vercel/Convex if needed. | Architecture appendix in BRD. | Documented |
| NFR-09 | Data retention aligned with privacy posture. | Retention policy in settings. | Pending |
| NFR-10 | No secrets in client-side bundles. | Code review during build. | Passed |

## GAPS & DEFERRALS

Every requirement not yet in UAT is either 'In Build' — expected to land before sign-off — or explicitly deferred with a change note. There are currently no silent gaps. The two items in 'Pending' status (NFR-04 accessibility audit and NFR-09 retention policy) are assigned to Wave 3 of the portfolio delivery.

## CHANGE CONTROL

The RTM is re-generated whenever a requirement, story, or test case is added, removed, or renamed. The BA reviews the RTM at every fortnightly working session as part of the status update, and the sponsor signs off the final RTM as part of project closure.

---

*Portfolio copy, shared with permission of FIIT Co.*
