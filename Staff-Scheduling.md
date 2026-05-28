# Staff Scheduling (Einsatzplanung & Aufgaben)

This page describes the **Staff Scheduling** module in `hroot`, including staff availability management and the project/task template system.

> [!NOTE]
> Staff scheduling and availability tracking features can be enabled or disabled via Site Settings (under Feature switches).

## 1. Staff Availabilities (Einsatzbereitschaft)

Staff members (experimenters, administrators, observers) can input their weekly availability directly through their accounts (`account/staff_availabilities`).

- **Weekly Configurations**: Staff can select the weeks for which they want to submit availabilities.
- **Grids and Overviews**: Administrators can see the aggregate availabilities of all staff members in a grid format to assign duties to sessions.
- **Confirmation Flow**: The system allows confirming availability for specific weeks. The number of weeks ahead required for confirmation is configurable in Site Settings (Default is 2–4 weeks).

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

## 3. Concrete Staff Tasks

Concrete tasks (`StaffTask`) represent actual duties assigned to a specific person for an experiment/session.
- **Task Progression**: Tasks have states: `open`, `in_progress`, `completed`, `cancelled`.
- **Sequential Processing**: For recurring series, only the oldest open task is shown to keep lists uncluttered.
- **Auto-completion**: When a child task is marked completed, the system automatically checks off any preceding/overdue virtual tasks in that series.
