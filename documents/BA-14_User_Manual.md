---
id: BA-14
title: Class Management Tool — User Manual
project: FIIT Co. Operational Transformation Initiative
client: FIIT Co. Boxing & Fitness Studio — Leslieville, Toronto
sponsor: Studio Manager, FIIT Co.
prepared_by: David Ezieshi — Business Analyst
version_date: v1.0 · April 14, 2026
---

## HOW TO READ THIS MANUAL

This manual is organised by role and then by task. If you are an Admin, start with Section 3; every routine responsibility you have is listed there. If you are an Instructor, start with Section 4. Section 2 covers sign-in, which everyone needs. Section 5 covers common problems, and Section 6 points you at support when the manual falls short.

Every task is written as a numbered list. The words 'tap' and 'click' are used interchangeably — the tool works the same way on phone and desktop.

## GETTING STARTED

#### 2.1 Accept Your Invitation

1. Open the invitation email sent to your studio address.
2. Tap the 'Accept invitation' button in the email body.
3. On the page that opens, enter a password of at least ten characters with one number.
4. Tap 'Create account'. You will be taken straight to your dashboard.

#### 2.2 Sign In

1. Open fiit-ops-kappa.vercel.app in your browser.
2. Enter your studio email and your password.
3. Tap 'Sign in'. You will land on the dashboard that matches your role.

#### 2.3 Sign Out

1. Tap your avatar in the top right of any page.
2. Choose 'Sign out'. You will be returned to the sign-in screen.

#### 2.4 Reset Your Password

1. On the sign-in screen, tap 'Forgot password?'.
2. Enter your studio email and tap 'Send reset link'.
3. Open the email and tap the reset link inside five minutes.
4. Choose a new password and tap 'Update password'.

## ADMIN GUIDE

Admins can do everything in the tool. Every task in this section is either restricted to you or available to you with broader scope than an Instructor.

### 3.1 Managing the Team

#### 3.1.1 Invite a New Instructor

1. Open 'Team' from the side navigation.
2. Tap 'Invite instructor'.
3. Enter the instructor's first name, last name, and studio email.
4. Tap 'Send invitation'. The new instructor appears in the list with status 'Invited'.

#### 3.1.2 Promote an Instructor to Admin

1. Open the team member's profile from 'Team'.
2. Tap the 'Change role' button.
3. Choose 'Admin' from the dropdown and confirm the change.

#### 3.1.3 Deactivate a Team Member

1. Open the team member's profile.
2. Tap 'Deactivate'. Read the warning carefully.
3. Confirm by typing the team member's last name and tapping 'Deactivate'.
4. Their sessions are invalidated immediately and any classes they were running become 'Unassigned' on the schedule.

### 3.2 Managing Classes

#### 3.2.1 Create a New Class

1. Open 'Schedule' from the side navigation.
2. Tap 'New class' in the top-right.
3. Fill in name, date, start and end time, room, and instructor.
4. Set capacity (defaults to the room's maximum).
5. Optionally attach a lesson plan. Tap 'Create'.

#### 3.2.2 Edit an Existing Class

1. Open 'Schedule'.
2. Tap the class you want to change.
3. Tap 'Edit'. Update the fields you need.
4. Tap 'Save changes'. The updated class appears across the team immediately.

#### 3.2.3 Cancel a Class

1. Open the class from 'Schedule'.
2. Tap 'Cancel class'.
3. Enter the reason for cancellation in the note field.
4. Tap 'Confirm cancellation'. The class status becomes 'Cancelled' and all bookings are marked accordingly.

### 3.3 Reporting

#### 3.3.1 View the Weekly Attendance Report

1. Open 'Reports' from the side navigation.
2. Choose 'Weekly attendance'.
3. Use the week picker to select the week you want to review.
4. Review totals by class, instructor, and day. No-shows are shown in the right-hand column.

#### 3.3.2 Export a Report

1. Open any report.
2. Tap 'Export' in the top-right.
3. Choose the format (CSV or PDF). The file downloads to your device.

### 3.4 Managing the Exercise Library

#### 3.4.1 Add an Exercise

1. Open 'Library' from the side navigation.
2. Tap 'Add exercise'.
3. Enter the exercise name, description, difficulty, and muscle groups.
4. Tap 'Save'. The exercise is now available for lesson plans.

#### 3.4.2 Archive an Exercise

1. Open the exercise's detail page.
2. Tap 'Archive'. Any plans already using it continue to work; new plans will no longer see it in the picker.

## INSTRUCTOR GUIDE

### 4.1 Your Dashboard

When you sign in, your dashboard shows the three things you need most often: today's classes, upcoming classes, and any announcements pinned by Admin. Tap any class card to open its detail page.

### 4.2 Working With Classes

#### 4.2.1 See Your Classes for the Week

1. Open 'My classes' from the side navigation.
2. Use the week arrows to move forward or back.
3. Tap any class to see its lesson plan and booked members.

#### 4.2.2 Request a Class Change

1. Open the class detail page.
2. Tap 'Request change'.
3. Choose the type of change (time, substitute, cancellation) and write a short note.
4. Tap 'Send request'. Admin is notified and replies inline.

### 4.3 Marking Attendance

#### 4.3.1 Mark a Class

1. Tap the class you are teaching from 'My classes'.
2. Tap 'Start attendance'. The member list opens.
3. Tap each member as they arrive to cycle their status: Unmarked → Present → No Show → Late.
4. Add an optional note for a late arrival by long-pressing their name.
5. You do not need to tap 'Save' — every tap is saved immediately.

#### 4.3.2 Revert a Mistaken Mark

1. Within seven days of the class end, open the class detail page.
2. Tap the member with the wrong status until it cycles back to Unmarked or the correct status.

### 4.4 Building Lesson Plans

#### 4.4.1 Create a Plan

1. Open the class you want to plan for.
2. Tap 'Add lesson plan'.
3. Tap 'Add exercise' and pick from the library.
4. Enter reps, rest, and any coaching note per exercise.
5. Reorder using the drag handles. Tap 'Save plan'.

#### 4.4.2 Reuse a Plan for Another Class

1. Open any class with an existing plan attached.
2. Tap 'Clone plan'.
3. Pick the target class. The plan is attached to the target and remains editable independently.

## COMMON PROBLEMS & FIXES

| **Problem** | **What to try** |
|---|---|
| Invitation email has not arrived. | Check spam; confirm with Admin that the email is spelled correctly; ask Admin to re-send. |
| Sign-in fails with 'invalid credentials'. | Use the 'Forgot password?' link. If that fails, contact Admin — your account may be deactivated. |
| A class you expected to see is missing. | Make sure you are on 'My classes' and the correct week; if still missing, ask Admin to check the class assignment. |
| Attendance mark will not save. | Confirm your device has a network connection. The tool queues marks but needs to reach the server to persist them. |
| The page will not load in Safari. | Pull down to reload. If it still fails, try Chrome or a private window — a stale edge cache can occasionally catch Safari. |

## GETTING HELP

If the manual does not answer your question, contact the Studio Manager directly. For technical issues that the Studio Manager cannot resolve, the Studio Manager will escalate to the BA and development partner. Every issue you report — no matter how small — is welcome and contributes to making the tool better for the whole team.

## VERSION HISTORY

| **Version** | **Date** | **Change** |
|---|---|---|
| v1.0 | April 14, 2026 | Initial release covering Admin and Instructor roles for the Class Management Tool. |

---

*Portfolio copy, shared with permission of FIIT Co.*
