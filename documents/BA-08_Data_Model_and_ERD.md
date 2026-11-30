---
id: BA-08
title: Data Model & ERD Reference
project: FIIT Co. Operational Transformation Initiative
client: FIIT Co. Boxing & Fitness Studio — Leslieville, Toronto
sponsor: Studio Manager, FIIT Co.
prepared_by: David Ezieshi — Business Analyst
version_date: v1.0 · April 14, 2026
---

## PURPOSE

This document is the authoritative reference for the Class Management Tool's data model. It exists so that every future conversation about the tool — new features, integrations, reporting, migration — begins from the same shared picture. The BA maintains it alongside the requirements documentation and updates it whenever a schema change is agreed with the development partner.

The model is implemented in Convex, a real-time document database. References between entities are modelled as typed ID fields rather than foreign keys in the relational sense, but the logical relationships described here hold regardless of the physical store.

## ENTITY SUMMARY

| **#** | **Entity** | **Purpose** |
|---|---|---|
| 1 | users | Every account with access to the tool. |
| 2 | profiles | Personal and contact details, split from auth. |
| 3 | roles | Role definitions (Admin, Instructor) and scopes. |
| 4 | members | Studio members — people who take classes. |
| 5 | memberships | Active member plans, status, and expiry. |
| 6 | instructors | Instructor-specific fields layered on a user. |
| 7 | locations | Physical studio locations (prepped for expansion). |
| 8 | rooms | Bookable rooms inside a location. |
| 9 | classes | Scheduled class sessions. |
| 10 | bookings | A member reserving a spot in a class. |
| 11 | attendance | Attendance mark per member per class. |
| 12 | exercises | Exercise library used in lesson plans. |
| 13 | lesson_plans | Ordered exercise sequences used by a class. |
| 14 | announcements | Broadcast messages from admin to team. |
| 15 | audit_log | Append-only log of sensitive mutations. |
| 16 | settings | Studio-wide configuration and feature flags. |

## ENTITY REFERENCE

Every entity is listed with its purpose, its key fields, and inline notes describing validation rules, default values, and relationships to other entities.

#### 3.1 users

One record per account with access to the tool. Authentication attributes live here; personal and contact data live in profiles.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| email | string | Unique; validated against RFC 5322. |
| password_hash | string | Bcrypt hashed; never returned to client. |
| role_id | ID → roles | Drives RBAC across the tool. |
| status | enum | invited \| active \| deactivated. |
| created_at | datetime | Set on account creation. |
| last_sign_in_at | datetime | Null until first successful sign-in. |

#### 3.2 profiles

Personal details linked one-to-one with a user, kept separate so auth rotation and PII handling can evolve independently.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| user_id | ID → users | One-to-one link to users. |
| first_name | string | Required. |
| last_name | string | Required. |
| phone | string | Optional; E.164 format. |
| pronouns | string | Optional, displayed on team page. |
| avatar_url | string | Points to hosted image, not raw bytes. |

#### 3.3 roles

Role definitions and scopes, one row per role. Currently two rows: Admin and Instructor. Adding a new role requires a schema review.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| code | string | Lowercase machine code (e.g. admin). |
| label | string | Human label shown in the UI. |
| scopes | string[] | Array of permission strings — see RBAC matrix. |

#### 3.4 members

Studio members — the people who take classes. Created on first booking; may or may not have a tool user account.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| first_name | string | Required. |
| last_name | string | Required. |
| email | string | Required; used for member communication. |
| phone | string | Optional. |
| mindbody_id | string | Optional; populated during MindBody sync. |
| tags | string[] | Free-form tags, e.g. 'new-member', 'vip'. |

#### 3.5 memberships

Active member plans with status and expiry. A member can have at most one active membership at a time.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| member_id | ID → members | Owning member. |
| plan_code | string | Links to settings.plan_catalog. |
| status | enum | active \| paused \| cancelled \| expired. |
| started_at | datetime | When the plan began. |
| ends_at | datetime | Null for ongoing plans. |
| source | enum | manual \| mindbody — sync origin. |

#### 3.6 instructors

Instructor-specific fields layered on top of a user account.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| user_id | ID → users | One-to-one with a user in role Instructor. |
| specialties | string[] | Tags driving class assignment UI. |
| bio | string | Published on website if opted-in. |
| hire_date | datetime | Used for tenure calculations. |
| is_active | boolean | False retires the instructor from lists. |

#### 3.7 locations

Physical studio locations. Prepared for the planned second location so the schema does not need to change at expansion time.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| name | string | Display name. |
| address | string | Street address. |
| timezone | string | IANA timezone, used by class scheduling. |
| is_primary | boolean | True for Leslieville; false for new sites. |

#### 3.8 rooms

Bookable rooms inside a location. The data model supports multi-room studios even though the current site has a single main floor.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| location_id | ID → locations | Owning location. |
| name | string | Display name, e.g. 'Main Floor'. |
| capacity | number | Hard cap for class scheduling. |
| features | string[] | E.g. 'rings', 'heavy-bags'. |

#### 3.9 classes

A scheduled class session. Joins instructor, room, and lesson plan at a specific time.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| name | string | Class display name. |
| starts_at | datetime | Required; enforced future at creation. |
| ends_at | datetime | Required; must be after starts_at. |
| instructor_id | ID → instructors | Assigned instructor. |
| room_id | ID → rooms | Assigned room; capped by room.capacity. |
| lesson_plan_id | ID → lesson_plans | Optional; attached plan. |
| capacity | number | Defaults to room.capacity; can override. |
| status | enum | scheduled \| cancelled \| completed. |

#### 3.10 bookings

A member reserving a spot in a class. At most one booking per member per class.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| class_id | ID → classes | Target class. |
| member_id | ID → members | Booking member. |
| source | enum | tool \| mindbody — created where. |
| booked_at | datetime | Timestamp of booking creation. |
| status | enum | confirmed \| waitlist \| cancelled. |

#### 3.11 attendance

Attendance mark per member per class. Created lazily on first mark; updated thereafter.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| class_id | ID → classes | Class being attended. |
| member_id | ID → members | Member being marked. |
| status | enum | unmarked \| present \| no_show \| late. |
| note | string | Optional free-text note from instructor. |
| marked_by | ID → users | Instructor who recorded the mark. |
| marked_at | datetime | Timestamp of the latest mark. |

#### 3.12 exercises

Exercise library. Centrally curated; used as building blocks for lesson plans.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| name | string | Required; unique within non-archived. |
| description | string | Instructor-facing coaching notes. |
| muscle_groups | string[] | Tags for filtering. |
| difficulty | enum | beginner \| intermediate \| advanced. |
| is_archived | boolean | Archived exercises are hidden from new plans. |

#### 3.13 lesson_plans

Ordered sequences of exercises plus coaching prompts, attached to classes.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| title | string | Instructor-facing plan title. |
| author_id | ID → users | Creating user. |
| exercises | object[] | Ordered list of {exercise_id, reps, rest}. |
| is_template | boolean | True for reusable, false for class-specific. |
| updated_at | datetime | Last edit timestamp. |

#### 3.14 announcements

Broadcast messages from Admin to the instructor team. Lightweight internal comms channel.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| author_id | ID → users | Posting admin. |
| title | string | Short headline. |
| body | string | Markdown-accepted body. |
| audience | enum | all_instructors \| all_admins. |
| published_at | datetime | Publication time. |

#### 3.15 audit_log

Append-only log of sensitive mutations for accountability.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| actor_id | ID → users | User who performed the action. |
| action | string | Namespaced action code, e.g. 'user.deactivated'. |
| target_type | string | Entity affected. |
| target_id | ID | ID of affected entity. |
| meta | object | Structured change context. |
| at | datetime | Timestamp. |

#### 3.16 settings

Studio-wide configuration and feature flags. Exactly one row.

| **Field** | **Type** | **Notes** |
|---|---|---|
| _id | ID | Primary key. |
| studio_name | string | Display name across the tool. |
| contact_email | string | Fallback contact shown on errors. |
| plan_catalog | object[] | Membership plan definitions. |
| flags | object | Feature flags, e.g. {mindbody_sync: false}. |
| updated_at | datetime | Last configuration change. |

## RELATIONSHIP MAP

The core graph of the data model is best read as three clusters: an identity cluster, a scheduling cluster, and a content cluster.

- Identity: users ←→ profiles (1:1); users → roles (N:1); users ←→ instructors (1:1, optional).
- Scheduling: locations → rooms (1:N); rooms → classes (1:N); instructors → classes (1:N); classes → bookings (1:N); classes → attendance (1:N); members → bookings (1:N); members → attendance (1:N); members → memberships (1:N).
- Content: exercises → lesson_plans (N:M via embedded array); lesson_plans → classes (1:N).
- Cross-cutting: users → audit_log (1:N); settings is standalone and referenced by plan_code on memberships.

## DATA-LAYER BUSINESS RULES

- A member may have at most one active membership at a time.
- An instructor cannot be assigned to two overlapping classes.
- Bookings cannot exceed the class capacity, which cannot exceed the room capacity.
- Attendance can only be marked on classes in status 'completed' or 'scheduled' within thirty minutes of their end time.
- Archived exercises may not be added to new lesson plans but remain readable in historical plans.
- Deactivated users lose session access immediately and their assignments revert to 'unassigned'.

## CHANGE CONTROL

Every schema change — new entity, new field, removed field, relationship change — is proposed by the BA or the development partner, reviewed in the fortnightly working session, and versioned in this document with a short rationale.

---

*Portfolio copy, shared with permission of FIIT Co.*
