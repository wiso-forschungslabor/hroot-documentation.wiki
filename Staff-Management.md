> [!NOTE]
> **Who is "Staff"?** In `hroot`, the term **Staff** (*Personal*) refers collectively to all internal team members involved in lab operations (Administrators, Banking-Administrators, and Experimenters / Student Assistants / HiWis) who execute tasks, run sessions, or submit working time availabilities.

This chapter covers the coordination, task automation, availability scheduling, and security configurations for all internal team members in `hroot`.

---

## Overview of Staff Management Modules

| Topic | Description | Documentation |
| :--- | :--- | :--- |
| **Task Management & Workflow Buckets** | Administrative checklists, phase buckets (*Vorbereitung*, *Durchführung*, *Nachbereitung*), session-repeat phases, and Kanban dashboard. | [[Task Management and Workflow Buckets]] |
| **Staff Availabilities & Shift Plans** | Weekly working hours, calendar staffing matching, automated shift plan dispatching (`/calendar/shift_plan`), and schedule change notifications. | [[Staff Availabilities and Shift Plans]] |
| **Two-Factor Authentication (2FA)** | Administrative account security using TOTP authenticators, device remembering, and reset procedures. | [[Two-Factor Authentication (2FA)]] |
| **Kimai Absence & Vacation Synchronization** | Automated integration with Kimai to sync staff holidays and sick leave directly into the lab calendar. | [[Kimai Absence and Vacation Synchronization]] |

---

## Detailed Sections

* [[Task Management and Workflow Buckets]]: Set up project steps, bucket blueprints, task templates, session-phase repetitions, and task delegation.
* [[Staff Availabilities and Shift Plans]]: Manage recurring time slots, match staff to lab sessions, generate official shift plans, and configure permanent recipients.
* [[Two-Factor Authentication (2FA)]]: Enforce TOTP multi-factor login for administrative roles and manage token resets.
* [[Kimai Absence and Vacation Synchronization]]: Connect to external time tracking to visualize absences as blocked periods in the lab schedule.
