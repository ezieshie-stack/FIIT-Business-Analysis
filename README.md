# FIIT Co. Business Systems Analysis: Website, Staff Portal and BA Document Set

A Toronto boxing and fitness studio ran on Squarespace, MindBody, spreadsheets and paper. I led the FIIT team that replaced
that patchwork with a live customer website and a staff portal, with the website launched 10 days ahead of schedule.

| Customer website | Staff portal |
|---|---|
| ![FIIT Co. customer website home page](images/screenshot_website_home.png) | ![Staff portal exercise library](images/screenshot_staff_portal.png) |

**Live site:** [fiitco.ca](https://fiitco.ca)

## The problem

FIIT Co. was growing from a two-coach studio to a twelve-instructor team, with a second location planned. Class schedules,
lesson plans and attendance lived in spreadsheets and paper notes. The public website had broken navigation, no referral or
guest-pass flow, and eight defects found in testing.

## What I did

I led a George Brown College co-op team (the FIIT team) from February to April 2026, working with the studio manager as
sponsor. The project grew as we learned, and I managed each change through a written
[change log](documents/FIIT_Co_Change_Management_Log.md):

| Date | What changed | Raised by |
|---|---|---|
| March | Tested the existing website: 8 defects, 13 recommendations, 82% navigation health | Original scope |
| March 26 | Staff portal data model grew from 6 to 12+ entities (16 by handover), built around one master library so data stays clean as it grows | Program coordinator |
| April 9 | Staff portal deployed to production | Original scope |
| April 9 | Full customer website rebuild added, because our testing showed the old site was not worth patching | Sponsor, after our demo |
| April 15 | Customer website deployed, 10 days ahead of schedule | |
| April 15 | Self-service content editing grown from 3-4 sections to 10, so the studio never needs a developer to update the site | Me |
| April 22 | Website editing restricted to admin accounts | Me |
| April 23 | Pre-handover data cleanup: 74 bad schedule records removed, real schedule loaded | Me |

How the pieces fit together:

```mermaid
flowchart LR
    V[Visitors and members] --> W[Customer website<br/>fiitco.ca]
    S[Studio staff] --> P[Staff portal<br/>schedules, lesson plans,<br/>front desk, website editing]
    W <--> D[(Shared real-time<br/>database)]
    P <--> D
    W -- Book a class --> M[MindBody<br/>memberships and bookings]
    P -. Front desk applies<br/>referral credits .-> M
```

## The result

- **Customer website live** at fiitco.ca. The class schedule updates from the staff portal within seconds.
- **6 of the 7 open bugs** from the original website test were fixed by the rebuild
  ([re-test on April 23, 2026](documents/UAT_Comparison_Feb_vs_Apr.pdf)). The test found 8 defects; one was already
  resolved before the rebuild, leaving 7 open.
- **Staff portal in use by the studio:** about 8 staff use it today. It has 28 screens covering schedules, lesson plans, exercise library, equipment,
  delivery logs, the front desk's referral and guest-pass tracking, and 12 website-editing sections, with a monthly
  Excel report.
- **Client-tracking vendor recommended** with weighted scoring and a one-month pilot plan
  ([vendor comparison](documents/BA-13_Vendor_Comparison_Matrix.md)).
- **Full BA document set** handed over at closure, and the system is still supported after handover (latest update:
  October 2026).

## My role

**Lead Business Analyst and Platform Administrator**, George Brown College co-op engagement with FIIT Co. (Feb-Apr 2026).

I designed and led delivery of FIIT's staff portal and customer website, acting as product owner: I set priorities and
decided what went into each release. I ran elicitation and sponsor briefings, and defined the data model (16 entities),
user roles and permissions, and the integration approach with MindBody. I wrote the requirements and documentation set and
led UAT acceptance and signed off. As platform administrator I set up and manage the hosting, database and code accounts, and I still
support the system after handover. I led a six-person co-op team in an agile setup where scope changed week to week.

## Methods used

| BA area | Methods | Where to see them |
|---|---|---|
| Planning and governance | BA plan, stakeholder analysis and map, RACI, communication plan, WBS and Gantt, RAID log, risk register, change control, decision log | [BA Plan](documents/FIIT_Co_Business_Analysis_Plan_v2_Final.pdf), [Stakeholder Plan](documents/FIIT_Co_Stakeholder_Management_Plan.pdf), [RAID Log](documents/BA-06_RAID_Log.md) |
| Elicitation | Structured interviews (27-question guide), workshops with live prototype demos, observation, document analysis, iterative prototyping (Excel v1 to v4) | [Elicitation Log](documents/FIIT_Co_Elicitation_Log.pdf), [Excel prototype](documents/FIIT_Co_Class_Management_Tool_Prototype.xlsx) |
| Analysis and modelling | BPMN process maps with swimlanes (16, current and future state), personas and journey maps, data modelling and business rules, role-based access matrix, site maps, user flows, wireframes, integration analysis | [Process Workflow Diagrams](documents/FIIT_Co_Process_Workflow_Diagrams.pdf), [Data Model](documents/BA-08_Data_Model_and_ERD.md), [Design Package](documents/FIIT_Co_Design_Documentation_Package.pdf) |
| Requirements | BRD and PRD, functional and non-functional requirements (including WCAG 2.1 AA accessibility), user stories with INVEST and Given/When/Then acceptance criteria, MoSCoW prioritisation, traceability matrix, definition of done | [BRD](documents/FIIT_Co_Business_Requirements_Document.pdf), [User Stories](documents/FIIT_Co_User_Stories_and_Acceptance_Criteria.pdf), [RTM](documents/FIIT_Co_Requirements_Traceability_Matrix.pdf) |
| Solution evaluation | UAT plan, test cases and severity ranking, before-and-after re-test, vendor selection across five tools using SWOT analysis, weighted scoring and cost-benefit analysis, pilot plan, benefits realisation with KPIs | [UAT Report](documents/FIIT_Co_UAT_Plan_and_Report.pdf), [Vendor Comparison](documents/BA-13_Vendor_Comparison_Matrix.md), [SWOT Analysis](documents/BA-13a_Client_Tracking_SWOT_Analysis.md), [Benefits Plan](documents/BA-18_Benefits_Realization_Plan.md) |
| Handover | User manual, website editing guide, training plan, closure report, lessons learned | [Closure Report](documents/BA-16_Closure_Report.md), [Lessons Learned](documents/BA-17_Lessons_Learned.md) |

## What I would do differently

- **Map the current process in the first session.** Process maps and the data model came after discovery; drawing the
  as-is map on day one would have surfaced gaps sooner.
- **Open the RAID log before the charter,** so the charter can point to specific risks instead of describing them.
- **Bring the hardest stakeholder decisions forward.** Brand-voice and training-philosophy questions blocked more work
  than expected; next time they go into week one, not week three.

More in [Lessons Learned](documents/BA-17_Lessons_Learned.md).

## The documents

Start here if you only read three: [Executive Summary](documents/BA-05_Executive_Summary.md),
[Process Workflow Diagrams](documents/FIIT_Co_Process_Workflow_Diagrams.pdf),
[Lessons Learned](documents/BA-17_Lessons_Learned.md).

| | | |
|---|---|---|
| [![Class scheduling process map, future state](images/process_map_p1_class_scheduling_future.png)](documents/FIIT_Co_Process_Workflow_Diagrams.pdf) | [![Requirements traceability matrix](images/thumb_rtm.png)](documents/FIIT_Co_Requirements_Traceability_Matrix.pdf) | [![UAT comparison, February vs April](images/thumb_uat_comparison.png)](documents/UAT_Comparison_Feb_vs_Apr.pdf) |
| Process map: class scheduling, future state | Requirements traceability matrix | UAT re-test: original bugs vs rebuild |
| [![Staff portal site map](images/sitemap_staff.png)](documents/FIIT_Co_Design_Documentation_Package.pdf) | [![Staff portal dashboard wireframe](images/wireframe_staff_dashboard.png)](documents/FIIT_Co_Design_Documentation_Package.pdf) | [![Engagement Gantt chart](images/gantt.png)](documents/FIIT_Co_Work_Breakdown_Structure.pdf) |
| Staff portal site map | Staff portal dashboard wireframe | Engagement timeline |

[![SWOT for Trainerize, the recommended client-tracking tool](images/swot_trainerize.png)](documents/BA-13a_Client_Tracking_SWOT_Analysis.md)

SWOT for the recommended client-tracking tool, one of five options compared. See the
[full SWOT analysis](documents/BA-13a_Client_Tracking_SWOT_Analysis.md) and the
[weighted scoring](documents/BA-13_Vendor_Comparison_Matrix.md).

| Stage | Documents |
|---|---|
| Planning | [Project Charter](documents/BA-01_Project_Charter.md), [Business Analysis Plan](documents/FIIT_Co_Business_Analysis_Plan_v2_Final.pdf), [Stakeholder Register and RACI](documents/BA-02_Stakeholder_Register_RACI.md), [Stakeholder Management Plan](documents/FIIT_Co_Stakeholder_Management_Plan.pdf), [Work Breakdown Structure](documents/FIIT_Co_Work_Breakdown_Structure.pdf), [Executive Summary](documents/BA-05_Executive_Summary.md) |
| Discovery | [Elicitation Log](documents/FIIT_Co_Elicitation_Log.pdf), [Personas and Journey Maps](documents/BA-04_Personas_and_Journey_Maps.md), [Process Maps, current and future](documents/BA-11_Process_Maps_AsIs_ToBe.md), [Process Workflow Diagrams](documents/FIIT_Co_Process_Workflow_Diagrams.pdf), [Vendor Comparison](documents/BA-13_Vendor_Comparison_Matrix.md), [SWOT Analysis](documents/BA-13a_Client_Tracking_SWOT_Analysis.md) |
| Requirements | [Business Requirements](documents/BA-03_Business_Requirements_Document.md) ([full BRD](documents/FIIT_Co_Business_Requirements_Document.pdf)), [Product Requirements](documents/FIIT_Co_Product_Requirements_Document.pdf), [User Stories and Acceptance Criteria](documents/FIIT_Co_User_Stories_and_Acceptance_Criteria.pdf), [User Story Backlog](documents/BA-10_User_Story_Backlog.md), [MoSCoW Priority Matrix](documents/FIIT_Co_MoSCoW_Priority_Matrix.pdf), [Requirements Traceability Matrix](documents/FIIT_Co_Requirements_Traceability_Matrix.pdf) ([summary](documents/BA-12_Requirements_Traceability_Matrix.md)) |
| Design | [Product Design Document](documents/FIIT_Co_Product_Design_Document.pdf), [Design Documentation Package](documents/FIIT_Co_Design_Documentation_Package.pdf) (site maps, user flows, wireframes), [Data Model and ERD](documents/BA-08_Data_Model_and_ERD.md), [Roles and Permissions Matrix](documents/BA-09_RBAC_Matrix.md), [Excel prototype](documents/FIIT_Co_Class_Management_Tool_Prototype.xlsx) |
| Testing | [UAT Plan and Test Cases](documents/BA-07_UAT_Plan_and_Test_Cases.md), [UAT Plan and Report](documents/FIIT_Co_UAT_Plan_and_Report.pdf), [UAT Comparison, Feb vs Apr](documents/UAT_Comparison_Feb_vs_Apr.pdf) |
| Control | [RAID Log](documents/BA-06_RAID_Log.md), [Risk Register](documents/FIIT_Co_Risk_Register.pdf), [Change Management Log](documents/FIIT_Co_Change_Management_Log.md) |
| Handover and closure | [User Manual](documents/BA-14_User_Manual.md), [Website Editing Guide](documents/FIIT_Co_CMS_User_Guide.md), [Training Plan](documents/BA-15_Training_Plan.md), [Closure Report](documents/BA-16_Closure_Report.md), [Lessons Learned](documents/BA-17_Lessons_Learned.md), [Benefits Realization Plan](documents/BA-18_Benefits_Realization_Plan.md) |

## Technical detail

- **Built with:** Next.js web apps on Vercel, with a shared Convex real-time database
- **MindBody:** stays the system of record for memberships. Its standard plan has no open connection (API), so referral
  credits are applied by the front desk by design. Upgrade paths are documented.
- **Process maps:** 16 BPMN diagrams (current and future state) in [process-maps](process-maps), viewable in any BPMN
  tool such as [bpmn.io](https://demo.bpmn.io)
- **Data source:** real client engagement; documents shared with the studio owner's permission. Staff names are replaced
  with roles, and no member data is included. The Excel prototype uses fictional sample data.

---

David Ezieshi, Business Analyst, Toronto. [LinkedIn](https://www.linkedin.com/in/david-ezieshi/)
