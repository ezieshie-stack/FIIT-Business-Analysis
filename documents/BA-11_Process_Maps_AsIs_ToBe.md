---
id: BA-11
title: Process Maps — As-Is & To-Be
project: FIIT Co. Operational Transformation Initiative
client: FIIT Co. Boxing & Fitness Studio — Leslieville, Toronto
sponsor: Studio Manager, FIIT Co.
prepared_by: David Ezieshi — Business Analyst
version_date: v1.0 · April 14, 2026
---

## PURPOSE & METHOD

Process mapping is the BA's lens on how work actually happens. Walking a process end-to-end, step by step, with the people who live inside it, surfaces the friction that never comes out in a requirements conversation. This document maps five processes at FIIT Co. in their current state, names the pain, and describes the future state the transformation delivers.

Each process is documented as a step-by-step swimlane. The left column is the step number, followed by the actor, the action, and the system or artefact the step touches. Pain points are called out inline as italic notes in the current-state maps, and benefits are summarised at the end of each future-state map.

The five processes covered here are: (P1) class scheduling, (P2) attendance and check-in, (P3) lesson plan preparation, (P4) new member onboarding, and (P5) monthly operations review.

## P1 — CLASS SCHEDULING

### 2.1 Current State (As-Is)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Studio Manager | Opens MindBody and a weekly schedule spreadsheet. | MindBody, Google Sheets |
| 2 | Studio Manager | Drafts next week's class slots in the spreadsheet. | Google Sheets |
| 3 | Studio Manager | Messages individual instructors to confirm availability. | WhatsApp, SMS |
| 4 | Instructors | Reply with availability or changes. | WhatsApp, SMS |
| 5 | Studio Manager | Manually re-enters confirmed slots into MindBody. | MindBody |
| 6 | Studio Manager | Emails a screenshot of the schedule to the team. | Email |
| 7 | Instructors | Save the screenshot locally to reference. | Phone camera roll |

Pain points: Two systems of record (spreadsheet and MindBody) drift out of sync regularly; scheduling depends on synchronous chat replies; the team has no single live source; the Studio Manager spends roughly ninety minutes a week on the loop.

### 2.2 Future State (To-Be)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Studio Manager | Opens the Class Management Tool schedule view. | Class Management Tool |
| 2 | Studio Manager | Creates next week's classes in one sitting; the tool auto-checks instructor and room conflicts. | Class Management Tool |
| 3 | Class Management Tool | Publishes the schedule to the whole team the moment it is saved. | Real-time DB |
| 4 | Instructors | Open 'My Classes' on their phone and see their week. | Class Management Tool |
| 5 | Instructors | Raise any change requests directly from the class detail page. | Class Management Tool |
| 6 | Studio Manager | Approves or adjusts the change inline. | Class Management Tool |

Benefits: One source of truth, zero manual re-entry, conflict prevention at the moment of save, and the Studio Manager's weekly scheduling time drops from ninety minutes to under twenty.

## P2 — ATTENDANCE & CHECK-IN

### 3.1 Current State (As-Is)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Instructor | Opens a paper sign-in sheet at the front of class. | Paper |
| 2 | Members | Write their names on the sheet. | Paper |
| 3 | Instructor | Verbally confirms any last-minute walk-ins. | Memory |
| 4 | Instructor | At end of day, photographs the sheet and texts it to the Studio Manager. | Phone camera, WhatsApp |
| 5 | Studio Manager | Enters attendance counts into a monthly spreadsheet. | Google Sheets |
| 6 | Studio Manager | Reconciles with MindBody bookings once a month. | MindBody, Sheets |

Pain points: Data entry happens twice; handwriting is illegible on roughly one sheet in ten; no-show tracking is effectively absent; month-end reconciliation takes half a day and still misses entries.

### 3.2 Future State (To-Be)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Instructor | Opens the class on their phone at start time. | Class Management Tool |
| 2 | Instructor | Taps each arriving member to mark them Present; any absences become No Show automatically after class end. | Class Management Tool |
| 3 | Instructor | Adds a note on any late arrival. | Class Management Tool |
| 4 | Class Management Tool | Writes attendance to the real-time database. | Convex DB |
| 5 | Studio Manager | Opens the weekly report with live counts, no reconciliation needed. | Class Management Tool |

Benefits: No double entry, no paper, no month-end reconciliation. Attendance flows directly from the instructor's phone into the admin dashboard in real time.

## P3 — LESSON PLAN PREPARATION

### 4.1 Current State (As-Is)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Instructor | Opens a personal notebook or Notes app. | Paper / Apple Notes |
| 2 | Instructor | Drafts exercises from memory and past sessions. | Memory |
| 3 | Instructor | Searches Instagram or YouTube for fresh ideas. | Social media |
| 4 | Instructor | Brings notes to class; no visibility to the Studio Manager or the Owner. | Paper / Phone |

Pain points: Every instructor reinvents plans individually; there is no shared library; the Owner's training philosophy is not uniformly reflected; the Studio Manager cannot see what is being taught.

### 4.2 Future State (To-Be)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | The Owner / the Studio Manager | Maintain the curated exercise library. | Class Management Tool |
| 2 | Instructor | Opens the lesson plan builder and picks from the library. | Class Management Tool |
| 3 | Instructor | Saves the plan to the upcoming class. | Class Management Tool |
| 4 | Studio Manager | Reviews plans across the week on one screen. | Class Management Tool |
| 5 | Instructor | Reuses or clones plans between classes. | Class Management Tool |

Benefits: Consistent pedagogy across the team, visible quality assurance for the Studio Manager and the Owner, reduced instructor prep time, and a training corpus that grows instead of leaving with each instructor.

## P4 — NEW MEMBER ONBOARDING

### 5.1 Current State (As-Is)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Prospect | Finds FIIT Co. on Instagram and visits the Squarespace site. | Instagram, Squarespace |
| 2 | Prospect | Clicks 'Book a Class' and is taken to MindBody. | MindBody |
| 3 | Prospect | Creates a MindBody account, signs a waiver, books a trial. | MindBody |
| 4 | Front Desk | Greets the new member with no prior context. | Memory |
| 5 | Front Desk | Asks for waiver confirmation and class choice. | MindBody |
| 6 | Instructor | Introduces themselves during warm-up. | In-person |

Pain points: Booking requires account creation before the prospect has even met the studio; the front desk has no profile or history when the member walks in; the first experience feels impersonal.

### 5.2 Future State (To-Be)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Prospect | Browses the new customer-facing website; sees live class schedule and trainer bios. | Customer Website |
| 2 | Prospect | Books a trial through the website, which deep-links into MindBody for payment. | Website → MindBody |
| 3 | Class Management Tool | Creates a lightweight member record tagged 'new'. | Class Management Tool |
| 4 | Front Desk | Sees the new member in 'Today's arrivals' with name and chosen class. | Class Management Tool |
| 5 | Instructor | Sees the new member flagged on the attendance screen. | Class Management Tool |
| 6 | Studio Manager | Follows up after class through the member record. | Class Management Tool |

Benefits: The first touchpoint becomes recognisable. The front desk and the instructor both know who is new, and the Studio Manager has a follow-up surface built in.

## P5 — MONTHLY OPERATIONS REVIEW

### 6.1 Current State (As-Is)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Studio Manager | Exports attendance and revenue from MindBody. | MindBody |
| 2 | Studio Manager | Pulls handwritten attendance photos from WhatsApp. | WhatsApp |
| 3 | Studio Manager | Reconciles into a monthly spreadsheet. | Google Sheets |
| 4 | Studio Manager | Calculates utilisation, churn, and instructor hours manually. | Google Sheets |
| 5 | Studio Manager | Shares findings with the Owner in a summary email. | Email |

Pain points: Half a day every month consumed by reconciliation; decisions are reactive because the data is always a month stale; no visibility into class-level health while it still matters.

### 6.2 Future State (To-Be)

| **Step** | **Actor** | **Action** | **System / Artefact** |
|---|---|---|---|
| 1 | Class Management Tool | Serves live weekly and monthly reports. | Class Management Tool |
| 2 | Studio Manager | Opens the operations dashboard. | Class Management Tool |
| 3 | Studio Manager | Reviews attendance, utilisation, no-show rate, and lesson plan coverage. | Class Management Tool |
| 4 | Studio Manager | Shares the dashboard link with the Owner; no email export. | Class Management Tool |
| 5 | The Studio Manager & the Owner | Discuss interventions in the working session. | Video call |

Benefits: Decisions become weekly instead of monthly. The half-day reconciliation disappears. The Studio Manager and the Owner spend their joint time deciding what to do, not reconstructing what happened.

## SUMMARY OF BENEFITS

| **Process** | **Current Pain** | **Expected Benefit** |
|---|---|---|
| P1 Scheduling | Two systems of record; 90 min/week of manual reconciliation. | Single tool; under 20 min/week; conflict prevention at save. |
| P2 Attendance | Paper → photo → sheet; month-end reconciliation half-day. | Tap-in-class; live reports; zero reconciliation. |
| P3 Lesson Plans | Fragmented personal notes; inconsistent pedagogy. | Shared library; visible quality; consistent brand. |
| P4 Onboarding | Impersonal first contact; no front-desk context. | Known member at the door; warmer first experience. |
| P5 Monthly Review | Half-day reconciliation; decisions on stale data. | Live dashboards; weekly decision cadence. |

## CHANGE CONTROL

Process maps are living artefacts. Any material change to an operational process — new role, new system, new step, or a step removed — is logged by the BA with a date and a short rationale, and the affected map is re-drawn in the next document version.

---

*Portfolio copy, shared with permission of FIIT Co.*
