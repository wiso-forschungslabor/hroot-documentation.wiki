In `hroot`, lab administration, facility coordination, internal staff management, and financial accounting are centralized under **Managing your lab**.

This section provides laboratory directors, coordinators, and administrators with all the tools needed to operate research facilities, supervise staff, schedule rooms, and process payouts.

---

## Overview of Lab Management Modules

| Module | Core Functionality | Documentation |
| :--- | :--- | :--- |
| **Calendar & Room Booking** | Interactive multi-room schedule, collision alerts, experiment room blocking, external ICS feeds, staff availability overlays, and shift plan distribution. | [[Calendar and Room Booking]] |
| **Staff Management** | Lifecycle task management (Kanban checklists & phase buckets), student assistant working hours, TOTP two-factor authentication, and Kimai absence sync. | [[Staff Management]] |
| **Finance & Budgets** | Flexible compensation currencies (EUR, USD, credit points, vouchers), cash advances for experimenters, cash drawer auditing, Kimai grant sync, and SEPA banking exports. | [[Finance]] |

---

## Detailed Chapters

### 1. [[Calendar and Room Booking]]
* **Session Scheduling & Calendar Navigation**: Month and week views, color-coding by experiment or sign-up progress, and collision detection.
* **Room Bookings (*Blockierungen*)**: Reserve lab rooms for setup, maintenance, or entire study blocks before creating individual sessions.
* **External ICS Sync**: Synchronize personal calendars and experiment schedules with Outlook, Apple Calendar, or Google Calendar.
* **Staff Availabilities & Shift Plan Dispatch**: Match available helpers to sessions and email official shift schedules (`/calendar/shift_plan`).

### 2. [[Staff Management]]
* [[Task Management and Workflow Buckets]]: Set up project steps, bucket blueprints, task templates, session-phase repetitions, and task delegation.
* [[Staff Availabilities and Shift Plans]]: Manage recurring working hours, match staff to lab sessions, generate official shift plans, and configure permanent recipients.
* [[Two-Factor Authentication (2FA)]]: Enforce TOTP multi-factor login for administrative roles and manage token resets.
* [[Kimai Absence and Vacation Synchronization]]: Connect to external time tracking to visualize absences as blocked periods in the lab schedule.

### 3. [[Finance]]
* [[Currency System and Payment Types]]: Define and customize payout currencies, credits, and vouchers.
* [[Cash Advances]]: Hand out cash advances to experimenters and reconcile remaining funds after sessions.
* [[Cash Registers and Petty Cash]]: Track starting and closing balances of physical lab cash drawers.
* [[Kimai Financial Integration]]: Sync participant payouts and assistant costs with external project budgets.
* [[Banking and Payout Workflows]]: Securely handle bank details and process participant payout requests.
* [[Course Credits and Subject Pools]]: Monitor student participation credit quotas and export cohort credit reports.
