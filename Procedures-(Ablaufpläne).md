In `hroot`, a **Procedure** (*Ablaufplan*) is the **in-session script and chronological timetable** for experimenters executing experimental sessions in the laboratory.

> [!NOTE]
> **Difference: Ablaufplan vs. Project Tasks**:
> * **Procedure (*Ablaufplan*)**: The in-session script and minute-by-minute protocol followed during a live session (e.g. *00:00–00:10 Admission & Seating, 00:10–00:25 Read Instructions, 00:25–00:55 PC Experiment, 00:55–01:05 Cash Payout*).
> * **Project Steps & Buckets (*Phasen & Aufgaben*)**: Administrative to-do checklists across the experiment's lifecycle (e.g. *Ethics approval, recruit subjects, export data*). See [[Task Management and Workflow Buckets]].

---

## 1. Procedure Structure & Core Features

A procedure organizes a session into clearly structured, chronological sections:

* **Chronological Sections & Timing**: Each section defines a title, sequential order, duration in minutes, and detailed procedural instructions for the experimenter.
* **File Integration**: Sections can link directly to experiment assets uploaded under the experiment's **Files** (*Dateien*) tab (e.g. printed participant instructions, reading scripts, paper questionnaires, or consent forms). Experimenters can open or print these files directly from the procedure view.
* **ICS Calendar Integration**: Each section includes a toggle **"Show in ICS appointment?"** (*In ICS-Termin anzeigen?*). When active, these instructions, timelines, and file links are automatically appended to the exported calendar appointments (Outlook, Google Calendar, Apple Calendar) of assigned experimenters.
* **PDF Export & Clipboard View**: Researchers can generate a clean, printable PDF or web view of the Ablaufplan to keep on clipboards at the experimenter desk in the laboratory.

---

## 2. Global Templates vs. Experiment Procedures

To avoid recreating standard procedures for every experiment, hroot supports global blueprints:

### 2.1. Global Procedure Templates
* **Configuration Location**: Under **Site Settings -> Procedure Templates** (`/admin/options/procedure_templates`).
* Administrators can create standard templates for recurring study formats (e.g. *"Standard 60-min Laboratory Session"*, *"Eye-Tracking Protocol with Calibration"*, *"Two-Stage Decision Experiment"*).
* Templates define the default sections, standard timings, and boilerplate instructions.

### 2.2. Attaching Templates to Experiments
* When creating or configuring an experiment, experimenters can select a global procedure template.
* Applying a template creates an editable copy of the sections for that experiment, which can then be customized without altering the global blueprint.

---

## 3. Session-Specific Overrides

While all sessions in an experiment share the experiment's master procedure by default, special session requirements can be accommodated:

* **Session Override**: Experimenters can modify sections, adjust durations, or add notes for a single, specific session.
* **Independent Execution**: Changes to an individual session's procedure do not affect other sessions of the study.
* **Reset to Experiment Default**: At any point, a modified session procedure can be reverted back to the experiment's master protocol with a single click.

---

## 4. Versioning & Side-by-Side Diff Comparison

To ensure scientific reproducibility and traceability:
* **Version Snapshots**: Publishing updates to an experiment procedure creates immutable version snapshots.
* **Diff Comparison**: Experimenters and principal investigators can view visual side-by-side diff comparisons between revisions, showing exactly which steps, durations, or instructions were adjusted over time.
