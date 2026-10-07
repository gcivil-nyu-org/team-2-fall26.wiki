## Overview

SemesterPilot helps NYU students manage coursework, plan study time, discover campus events, and coordinate with friends. The diagram shows the platform boundary, its main epics, and the people and external systems that interact with it.

## Users

- **First-year students:** organize deadlines and build campus connections.
- **Working or commuting students:** fit study time around limited availability.
- **Campus-involved students:** balance coursework, events, and social plans.
- **Budget-conscious students:** share and discover affordable food recommendations.
- **Administrators:** manage accounts and moderate public content.

The student personas represent different needs within the same student role.

## Epics

| ID | Epic | Main responsibility |
|---|---|---|
| E1 | Manage Account & Profile | Registration, sign-in, profiles, interests, and account settings |
| E2 | Manage Coursework | Courses, assignments, exams, deadlines, workload, and completion status |
| E3 | Plan Study Schedule & Calendar | Availability, study scheduling, and calendar adjustments |
| E4 | Discover NYU Events | Event discovery, saved events, invitations, and attendance |
| E5 | Browse Community Feed | Food recommendations, posts, and comments |
| E6 | Connect & Message Friends | Friend requests, direct messages, and coordination |
| E7 | Administer Platform | Account management and public-content moderation |

E2 records **what students need to complete and by when**. E3 uses that information to determine **when they can study**.

## External Systems

- **NYU Engage:** the selected source for NYU event information.
- **Albert / Brightspace:** proposed sources for academic information; import feasibility remains under investigation.

## First Epic for Detailed User Stories

**E2 — Manage Coursework** is the proposed starting epic. Students need to record their courses and academic tasks before the study scheduler can generate a useful plan.

## Reading the Diagram

Plain lines show which epics a user interacts with. Arrows show external data flowing into SemesterPilot. The highlighted epic identifies the proposed starting point for detailed requirements.

![SemesterPilot high-level context diagram](https://github.com/user-attachments/assets/cd52baf4-901a-477d-a93e-c9ddba69388b)
