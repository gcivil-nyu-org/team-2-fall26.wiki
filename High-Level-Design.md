
## Overview

This page describes the high-level design for **E2 — Manage Coursework** in SemesterPilot. Students can organize courses, manage assignments, and view outstanding work.

The design focuses on the seven stories selected for the next sprint. Students enter coursework manually. Albert/Brightspace integration remains a **nice-to-have** capability in the Product Backlog.

## System Components

| Component | Responsibility |
|---|---|
| **Browser interface** | Provides course and assignment forms and coursework lists. Displays confirmations and errors. |
| **Django backend** | Processes requests, validates details, and checks that students access only their own coursework. |
| **Database** | Stores courses, course ownership, assignments, deadlines, and completion status. |

Students must be signed in before using these workflows. Authentication supplies the student’s identity for ownership checks.

## Coursework Sequence Diagram

![E2 — Manage Coursework sequence diagram](https://github.com/user-attachments/assets/a6d7b3e0-f1e9-4780-9e5d-99a5201e6bb8

Read each section from top to bottom. Each section represents an independent workflow the student can choose, rather than a required sequence of actions.

### 1. Manage Course Information

**Stories: #9 — Add a course; #14 — Edit a course**

The student enters or updates course information in the browser. The browser submits the details to the backend, which validates them and checks ownership when editing an existing course. The database saves the course, and the browser displays the updated information.

### 2. Manage Assignment Information

**Stories: #13 — Add an assignment; #15 — Edit an assignment**

The student adds an assignment to a course or edits an existing assignment. The browser submits the assignment details and deadline. The backend validates the information and checks access to the associated course before saving the assignment. The browser then displays the result.

### 3. Change Assignment Status or Delete an Assignment

**Stories: #11 — Complete or reopen an assignment; #10 — Delete an assignment**

The student marks an assignment complete, reopens it, or deletes it. The backend checks ownership before updating its completion status or deleting the record. The browser refreshes the assignment list after the database confirms the change.

### 4. View Outstanding Coursework

**Story: #12 — View outstanding assignments**

The student requests outstanding coursework across their courses. The backend retrieves the student’s incomplete assignments and deadlines from the database. The browser displays overdue work and upcoming deadlines.

## Why We Use UML

We use UML sequence diagrams to show how system components interact and in what order. This connects each user story to the requests, checks, and database operations needed to implement it.

### Diagram Notation

- **Stick figure:** the student using SemesterPilot.
- **Dashed vertical lines:** participant lifelines.
- **Narrow rectangles:** periods of active processing.
- **Solid arrows:** requests or calls.
- **Dashed arrows:** responses.

The overview shows the main successful flows. Invalid input produces validation errors. Unauthorized changes are rejected without saving.

## Later Coursework Capabilities

These stories remain in the Product Backlog and are separate from the seven selected sprint stories.

| Story | Capability |
|---|---|
| **#63** | Delete a course that is no longer needed. |
| **#64** | Add an exam with a date, time, and location, separately from assignments. |
| **#65** | Set priority and estimated workload for an assignment or exam. |
| **#66** | Import and sync courses and deadlines from Albert/Brightspace. **Nice to have.** |

Manual coursework management works independently of external integration. Provider access, data mapping, and synchronization behavior require further design before implementing #66.