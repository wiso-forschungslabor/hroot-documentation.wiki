# Staff Scheduling (Einsatzplanung & Aufgaben)

This page describes the **Staff Scheduling** module in `hroot`, including staff availability management and the project/task template system.

> [!NOTE]
> Staff scheduling and availability tracking features can be enabled or disabled via Site Settings (under Feature switches).

## 1. Staff Availabilities (Einsatzbereitschaft / Teamverfügbarkeiten)

Staff members (experimenters, administrators, observers) can input their weekly availability directly through their accounts (`account/staff_availabilities`).

- **Availability Types**:
  *   **Recurring Availabilities**: Standard weekly availability slots (e.g., every Monday from 9:00 to 12:00).
  *   **One-Time Availabilities**: Specific date/time slots override or supplement recurring slots for a particular week.
  *   **Exceptions**: Mark specific days or periods as unavailable, preventing scheduling.
- **Grids and Overviews**: Administrators can see the aggregate availabilities of all staff members in a grid format to assign duties to sessions.
- **Confirmation Flow**:
  *   Staff can confirm their availability week-by-week.
  *   The setting **Wochen für Einsatzplanung bestätigen / Weeks to confirm for staff scheduling** under Site Settings sets how many weeks in advance staff must confirm their schedules.
  *   If a staff member has unconfirmed weeks within this required window, a red exclamation mark warning icon (`glyphicon-exclamation-sign`) is displayed next to their account's "Staff Availabilities" tab.
- **Calendar Overlay**: In the calendar view (`calendar/index`), admins and banking administrators can toggle **Show availabilities** (`show_availabilities=true`) to overlay available staff members over the scheduled sessions for easy shift assignment.

---

## 2. Tasks & Project Templates System (Aufgaben & Projekttemplates)

`hroot` introduces a comprehensive task management workflow to automate routine checklists before, during, and after experiments.

### Task Buckets (Aufgabenbereiche)
Task Buckets are categories or phases that group tasks together (e.g., "Preparation", "Execution", "Post-processing").
- Buckets can be flag-marked as `session_phase` tasks.
- A sorted list order handles the visual flow of these buckets.

### Task Templates (Aufgaben-Vorlagen)
Templates represent standard, reusable tasks containing:
- **Title and Description**: Clear instructions on what is to be done.
- **Default Assignee**: The default user responsible for this task.
- **Default Priority** (Low, Medium, High).
- **Recurrence Settings** (Daily, Weekly, Monthly) with configurable intervals.

### Project Templates (Projekt-Vorlagen)
Project Templates group multiple Task Buckets and Task Templates together.
- When creating an experiment, experimenters can select a **Project Template** (e.g., "Standard Lab Experiment", "Online Survey Study").
- Selecting the template automatically copies the associated task buckets and schedules concrete tasks for that experiment.

---

## 3. Concrete Staff Tasks & Dashboards

Concrete tasks (`StaffTask`) represent actual duties assigned to laboratory personnel for an experiment/session.

- **Task Progression**: Tasks have states: `open`, `in_progress`, `completed`, `cancelled`.
- **Sequential Processing**: For recurring series, only the oldest open task is shown to keep lists uncluttered.
- **Auto-completion**: When a child task is marked completed, the system automatically checks off any preceding/overdue virtual tasks in that series.
- **Multiple Assignees**: The `StaffTaskAssignment` model enables assigning multiple team members to a single task simultaneously.

### Kanban Board
The staff scheduling dashboard features an interactive **Kanban Board** where team members can manage tasks:
- **Drag & Drop**: Easily move tasks between status columns (Open, In Progress, Completed, Cancelled).
- **Assignee & Phase Filters**: Filter the Kanban board by assignees or specific task phases/buckets.
- **Timeline Row**: An experiment-specific timeline row is embedded directly above the Kanban buckets for easy context mapping.

### Gantt / Timeline View
A comprehensive **Gantt/Timeline view** is available to visualize project deadlines:
- Displays experiment session ranges alongside phase deadlines.
- Highlights overdue tasks with warnings.
- Features assignee filtering and task completion/deletion quick-actions that reload the dashboard dynamically.

---

## 4. Shift & Task Plans Dispatch (Versand von Einsatz- und Aufgabenplan)

Administrators can compile and distribute comprehensive shift plans and task lists directly to staff members via email.

### Sending the Plan
Through the shift planning view (`calendar/shift_plan`), administrators can:
1.  Define a specific date range (Start Date and End Date).
2.  Review the list of automatic recipients. The system automatically includes all staff members scheduled for a session or task within the selected timeframe, plus users configured to always receive plans.
3.  Configure the **Subject** and **Body Text** (uses standard email templates with dynamic placeholders like `#team_assignments`, `#session_details`, and `#task_list`).
4.  Send the plan. Each recipient receives a personalized email detailing their scheduled sessions, assigned roles (observer, supervisor, etc.), and concrete tasks.

### Email Templates & Updates
*   **Initial Plan**: Dispatched using custom settings `shift_plan_subject` and `shift_plan_text`.
*   **Real-time Updates**: If an administrator modifies, adds, or cancels a session assignment or task after the initial plan has been sent, the system automatically triggers an update notification using `shift_plan_update_subject` and `shift_plan_update_text`.
*   **Always-Receive List**: In the Staff Settings under options (`options/shift_plan`), administrators can maintain a list of users who should always receive a copy of every generated shift plan, regardless of whether they have active assignments during that period.

