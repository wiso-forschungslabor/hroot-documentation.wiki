*   [Using the experiment list](#using-the-experiment-list)
*   [General settings on Experiments](#general-settings-on-experiments)
*   [Experimenter privileges](#experimenter-privileges)
*   [Reserving locations for an experiment](#reserving-locations-for-an-experiment)
*   [1. Experiment-Level Settings & Inheritance](#1-experiment-level-settings--inheritance)
*   [2. Procedures & Versions](#2-procedures--versions)
*   [3. Project Steps (Phases & Tasks)](#3-project-steps-phases--tasks)
*   [4. Lab Reports & Reporting](#4-lab-reports--reporting)
*   [5. Session Team Assignment](#5-session-team-assignment)
*   [6. Treatment-Management & Reporting](#6-treatment-management--reporting)
*   [7. Auto-Assignment (Automatch) & Saved Filters](#7-auto-assignment-automatch--saved-filters)
*   [8. Grouped and Coupled Sessions](#8-grouped-and-coupled-sessions)
*   [9. Cancellation](#9-cancellation)
*   [10. Quota Management & Enforcement Modes](#10-quota-management--enforcement-modes)

---

## Using the experiment list

The experiment list is accessible over the menu entry "Experiments". It delivers a complete list of all experiments sorted in two groups. The first group are active experiments with a blue title and the second one are the "closed" experiments with a grey title. The active experiments are sorted by the time of their creation, while the closed experiments are grouped behind them and are sorted by the date of their last session.

The Session list gives a set of key informations about the experiments. These informations include the name and description, the tags assigned to the experiment, as well as the assigned experimenters. In the right section are listed the information whether its possible for participants to register for free places in sessions, the total number of sessions, the date of the first and the last session and the number of currently assigned participants.

### Searching experiments

At the top of the page is a search bar to search for specific experiments. The search catches all occurrences of the states term in the name, the description, the tags and the experimenters of an experiment and reduces the list to all these experiments.

Another option is to just click on a tag of an experiment, and the filter will reduce the list to all experiments with the given tag.

### Creating new experiments

In the list overview it is possible to create a new experiment with the button “New experiment“. First you have to set some general information about the experiment.

#### Copying from existing experiments ("Copy from")
When creating a new experiment, you can use the **"Copy from"** panel at the top of the form:
* **Pre-fill (Vorausfüllen)**: Select an existing experiment and click **"Pre-fill"** to populate the form fields with all settings of the template experiment while allowing further adjustments before saving.
* **Duplicate (Duplizieren)**: Click **"Duplicate"** to immediately create a complete 1:1 copy of the selected experiment including treatments, quotas, milestones, and experimenter permissions.

#### Duplicating existing experiments
Existing experiments can also be duplicated at any time by navigating to the experiment's **Settings > Advanced (`#tab-advanced`)** tab. Under **Technical Details**, click **"Duplicate Experiment"**.

As soon as an experiment is created, sessions can be created as well as participants and experimenters can be assigned.

## General settings on Experiments

The general settings of an existing experiment can be found on the experiments Options->General tab. Experimenters need the access right "edit common data" to access this page.

### Information

The general settings of an experiment include information about the experiment for internal usage.

-	Name (mandatory field!)

	An experiment name must be entered here. This name is only used in the backend accessible to the administrators and other experimenters.

-	Description

	An experiment description can be entered here in free text form. This is used to give a short information about the experiments in the list view, accessible for administrators and experimenters.

-	Contact information

	Experimenters contact information can be entered here. This is only visible in the general tab of an experiment.

-	Experiment is closed

	This option is used to seperate active and completed experiments in the experiments list.

-	Include this experiment in statistics

	This option has currently no function.

### Email sender

There are several emails send in connection with an experiment. (For more Info see [Emails]) Usually the default email address is used to fill the "From" address in all emails. This default address is set by the administrator during installation. When another email shall be used to label the emails it can be entered here. If this field is left empty, the default address will be used.

### Tags

Experiments can be tagged here so that they can be categorized precisely. Every experiment can have any number of tags. Existing tags are suggested during typing.

The tagging system is used to identify and group experiments during assignment of participants. Every lab has to build its own tags. It's advisable to use the experiment type for example "public good" as a tag. But the tags are not limited to this. Nevertheless every lab should create its own ruleset for the tags. Otherwise the tags would become blurred and their value greatly reduced.

### Experiment exclusion

This option can be used to exclude participants of other experiments either by name or by tag. 

**Beware: This option will just be checked when the participant tries to register for a session in this experiment. So neither will this prevent the participant to sign up for the excluded experiments afterwards, nor will this exclusion be documented.**

-	Exclude experiments by tags

	Will prevent sign up by all participants which have participated in experiments with any of the tags.

-	Exclude experiments

	Will prevent sign up by all participants which have participated in any of the named experiments.

## Experimenter privileges

The experimenters subsection of options allows assigning experimenters to an experiment. The experimenters conduct the experiment and need specific permissions to access or edit experiment details. When clicking "add people", a drop-down menu lists all assignable users (experimenters and administrators).

After adding a user, you can configure their specific access rights. An experimenter can be granted multiple rights, and multiple experimenters can be assigned to the same experiment.

### Detailed Privilege Breakdown and System Effects

The system enforces granular access controls based on the following assigned rights:

1. **edit common data (`edit_common_data`)**
   - **Effect**: Allows the experimenter to edit the experiment's name, description, contact details, tags, and settings. They can also access the "Experiment reminders" configuration to schedule automatic email/SMS reminders or edit their subjects and templates.

2. **edit privileges (`edit_privileges`)**
   - **Effect**: Grants the ability to assign other experimenters to this experiment and edit their privileges (including modifying their own rights).

3. **manage sessions (`manage_sessions`)**
   - **Effect**: Allows creating new sessions, duplicating existing sessions, creating location bookings, editing session details (e.g., needed/reserve limits, locations, payouts), and deleting sessions. This right also grants access to export session data (Excel/CSV).

4. **manage participants (`manage_participants`)**
   - **Effect**: Allows researchers to search and assign participants from the subject pool to the experiment, view registration history, and move or remove participants from sessions.

5. **manage showups / attendance (`manage_showups` / `manage_attendance`)**
   - **Effect**: Grants permission to edit the participation status on the session sheet (e.g. marking participants as "showed up", "participated", "usable", or "no-show").

6. **view personal data (`view_personal_data`)**
   - **Effect**: If this right is **granted**, the experimenter can view real-time personal information of participants (first name, last name, email, matriculation number, and custom fields). If this right is **denied**, all table columns with personal identifiers are masked or removed, showing only the internal participant's unique code to preserve anonymity.

7. **send session messages (`send_session_messages`)**
   - **Effect**: Allows sending custom bulk email messages or SMS texts directly to participants registered in a specific session.

8. **manage invitations (`manage_invitations`)**
   - **Effect**: Allows managing the invitation emails configuration, triggering manual invitation runs, setting invitation batch size thresholds, and editing the invitation/confirmation email templates.

9. **manage procedures (`manage_procedures`)**
   - **Effect**: Allows managing procedures, creating new drafts, uploading procedure assets/images, and publishing procedure versions.

The very flexible rights management system ensures that on one hand all needed actions can be performed, while on the other hand protecting participant privacy by restricting access to personal identifying data to only authorized experimenters.

On the site settings page, administrators can configure **default privileges** that are automatically assigned to any new experimenter added to a project.


---

## 1. Experiment-Level Settings & Inheritance

Settings defined at the **Experiment level** act as default configurations that automatically populate ("inherit") into newly created sessions.
- **Inherited Fields**: Session payout, payout increases, round-up parameters, preparation/teardown times, group size, location, waiting room settings, survey parameters, device restrictions, and instructions.
- **Overrides**: Modifying these fields on individual sessions overrides the experiment-level defaults for that specific session without changing the parent experiment's configuration.
- **Duplication & Context-Sensitivity**: Entire experiments can be duplicated with 1-click, and forms dynamically adapt visible fields based on the experiment type. For the complete reference, see **[[Experiment and Session Inheritance]]**.

### Registration Deadline & Auto-Opening
*   **Registration Deadline (`registration_deadline`)**: Specifies how many minutes before session start registrations are accepted (0 = until session start). If left blank, it inherits the global system setting (`Settings.registration_deadline`). Individual sessions can additionally override this value. The field is annotated with an informational tooltip icon (`glyphicon-info-sign`) and an inheritance icon (`glyphicon-retweet`).
*   **Auto-Open Sessions (`auto_open_count`)**: Determines how many upcoming sessions should be open for registration simultaneously (0 = all open). Larger values prevent participants from registering too far in advance for all sessions, as new sessions are only opened once earlier ones are filled. If left blank, it inherits the global setting (`Settings.auto_open_sessions_count`). The field includes an informational tooltip icon (`glyphicon-info-sign`) and an inheritance icon (`glyphicon-retweet`).

### Experiment Auto-Close
Experimenters can automate the closing of experiment registrations:
*   **Enable Auto-Close**: Toggle option in experiment settings.
*   **Threshold (%)**: Specify a threshold percentage. The system will automatically close registrations for all sessions (marking them closed and turning off auto-open queues) once the number of registered/confirmed participants exceeds the required treatment target by the specified threshold percent (e.g. 10% more than needed).

---

## 2. Procedures (Ablaufpläne) & Live Session Protocols

In `hroot`, a **Procedure** (*Ablaufplan*) is the **in-session script and chronological timetable** for experimenters conducting experimental sessions in the lab:

> [!NOTE]
> **Difference: Ablaufplan vs. Project Tasks**:
> * **Procedure (*Ablaufplan*)**: The chronological protocol followed during a live session (e.g. *00:00–00:10 Admission & Seating, 00:10–00:25 Read Instructions, 00:25–00:55 PC Experiment, 00:55–01:05 Cash Payout*).
> * **Project Steps & Buckets (*Phasen & Aufgaben*)**: Administrative to-do checklists across the experiment's lifecycle (e.g. *Ethics approval, recruit subjects, export data*). See [[Staff Management#1-task-management--workflow-buckets]].

### 2.1. Procedure Sections & Features
* **Chronological Sections**: A procedure consists of sequential sections, each specifying duration in minutes, titles, and detailed instructions for experimenters.
* **File Integration**: Sections can directly link to experimental assets (e.g., printed participant instructions, reading scripts, consent forms) uploaded under the experiment's **Files** (*Dateien*) tab.
* **ICS Calendar Integration**: Each section includes an option **"Show in ICS appointment?"** (*In ICS-Termin anzeigen?*). When active, these sections and file links are automatically appended to the exported calendar appointments of assigned experimenters.
* **PDF Export & Clipboard View**: Researchers can generate a printable PDF or clean web view of the Ablaufplan to keep on clipboards in the laboratory.

### 2.2. Procedure Templates & Session Customization
* **Global Templates**: Under **Site Settings -> Procedure Templates** (`/admin/options/procedure_templates`), administrators create standard protocol blueprints.
* **Experiment Attachment**: Applying a template copies the structure to the experiment.
* **Session-Specific Overrides**: Experimenters can tailor the procedure for an individual session without affecting other sessions, or reset back to the parent experiment's standard protocol.
* **Versions & Diff Comparison**: Publishing updates creates immutable version snapshots, allowing researchers to view side-by-side visual diff comparisons between revisions.

* **Dedicated Guide**: See **[[Procedures (Ablaufpläne)]]** for complete step-by-step documentation on protocol authoring, template attachment, and lab clipboards.

---

## 3. Project Steps (Phases & Tasks)

Under the experiment's **Tasks** (*Aufgaben*) tab, researchers manage the administrative checklist through visual phase columns (**Buckets**):

* **Phased Activation Workflow**: Configured buckets (e.g. *Vorbereitung*, *Durchführung*, *Nachbereitung*) start in an **inactive state** (blurred in the Kanban board). When an experiment reaches that milestone, the researcher clicks **Activate** (*Aktivieren*), which automatically instantiates the pre-configured `TaskTemplate` items into active tasks for this experiment.
* **Session-Repeat Phases (`session_phase = true`)**: For tasks that must be performed for each single session (e.g. room preparation, laptop checks), marking a bucket as a Session Phase causes `hroot` to generate tasks per session.
* **Staff Delegation**: Tasks are assigned to specific team members or student assistants (`assigned_to`), with deadlines and priority badges.
* **Full Details**: For global bucket configuration, recurring tasks, and dashboard management, see **[[Staff Management#1-task-management--workflow-buckets]]**.

---

## 4. Lab Reports & Reporting

The **Lab Report** tab aggregates key scientific and execution metrics after a session or experiment is complete.
- **Session Metrics**: Tracks session duration, delays, and remarks.
- **Field Observations**: Allows logging technical problems, payout increases, early payouts, vandalism/graffiti, and meeting points.
- **Team Roles & Verification**: Logs which experimenters were responsible for executing the session (`paid_by`/`counted_by` and `attended_started`), requiring explicit verification.
- **Email Dispatch**: The laboratory report is **not** sent automatically. Instead, experimenters or administrators must manually trigger the dispatch by clicking the **Send Email** button. The report is then compiled and sent directly to the email address of the triggering administrator/experimenter (confirming the payout details, cash transactions, and logged tasks).
- **Usability Status (Usable - "V")**:
  *   Experimenters can mark individual participant data as scientifically **usable**. This is represented by a checkbox on the session participants list.
  *   *Rules*: A participation can only be marked as usable if the user actually showed up and participated (cannot be usable if marked as no-show).
  *   *Metrics*: The user's total count of usable participations is tracked on their profile (`usable_count`).
  *   *Warnings*: If the total number of participated subjects differs from the number of usable subjects, the report displays a warning note indicating the mismatch.
  *   *External Sync*: When syncing hours to external tools like Kimai, researchers can toggle between syncing the absolute participated count ("T") or only the scientifically usable count ("V").
- **Finalization**: Reports can be marked as "packed" (finalized) to prevent further edits.


---

## 5. Session Team Assignment

In addition to global experiment privileges, researchers can assign specific roles to team members on a per-session basis via the **Team Assignment** popup:
- **Roles**: Administrator, Supervisor, Logic Controller, Observer, or custom roles.
- **Anonymization**: For non-admins, experimenter names can be masked in reporting views.

---

## 6. Treatment-Management & Reporting

Each experiment can define multiple **Treatments** (experimental conditions/cells) with specific targeting rules:
- **Participation Split**: Track target required participations against actual participations.
- **Socio-demographic Statistics**: Compute and display pool statistics (such as average age, gender ratios, or custom fields distribution) compared to the eligible pool.
- **Participant Remarks**: Participant feedback or remarks are integrated directly into the experiment's session reports.

---

## 7. Auto-Assignment (Automatch) & Saved Filters

To automate participant recruitment, researchers can use **Automatch**:
- **Match Criteria**: Define specific demographic/filter rules (using custom fields, age, or past participation).
- **Auto-Enrollment**: If enabled, the background scheduler automatically checks for newly registered or confirmed users matching these filters and enrolls them in the experiment.
- **Filter Templates**: Experimenters can save their custom participant search criteria as reusable filter templates.

---

## 8. Grouped and Coupled Sessions

When multiple sessions are grouped together (`SessionGroup`), administrators can set one of three signup modes:
1. **Randomized**: The participant signs up for the group and is randomized to exactly one session that has open slots.
2. **Coupled / All Sessions**: The participant registering for the group must attend all sessions within the group (useful for multi-part studies).
3. **Choose One Per Category (Mix & Match)**: The sessions in the group are split into categories (defined by the `category` attribute on sessions, e.g. "Part 1", "Part 2"). The participant selects exactly one session from each category within the group.

## 9. Cancellation

Another setting in the experiment settings is the value "cancellation hours" - this specifies, how many hours before a session the user is allowed to cancel his/her participation.

---

## 10. Quota Management & Enforcement Modes

`hroot` offers a comprehensive demographic quota system to control participant composition across the whole experiment or within individual sessions.

### 10.1. Defining Quotas
Quotas can be added under the experiment settings (`#tab-quotas`) using the inline row editor:
- **Field Name & Comparison Operator**: Filter by any demographic field (gender, student status, age, custom fields, or survey questions) with operators `=`, `!=`, `>`, `<`, `>=`, `<=`.
- **Quota Type**:
  - **Minimum (Mindestens)**: Guarantees that at least the specified number/percentage of participants possessing this attribute are admitted.
  - **Maximum (Maximal)**: Ensures that no more than the specified number/percentage of participants possessing this attribute are admitted.
- **Value Type**: **Absolute** (fixed number of participants) or **Percent** (percentage of total session/experiment capacity).

### 10.2. Enforcement Modes: Hard (Strikt) vs. Soft (Präferiert)

When creating a quota, experimenters choose between two distinct enforcement modes:

| Feature / Behavior | Hard Enforcement (Strikt) | Soft Enforcement (Präferiert) |
| :--- | :--- | :--- |
| **Concept** | Strict boundary; hard blocking once limit is met. | Preference & prioritization; no hard lockouts. |
| **Portal Visibility** | The session / online survey is **hidden** from participants whose matching quota is full. | The session remains **visible** to all eligible participants. |
| **Direct Registration / Survey Start** | Blocked with an error message when quota is reached. | Allowed; participants can register and start the survey. |
| **Invitation Emails** | Matching participants are **automatically skipped** by the mailer (`load_random_participations`) once the quota is reached. No unnecessary emails are sent. | Participants continue to receive invitations if slots are open. |
| **Admission & Seat Assignment (Draw)** | Candidates violating a hard maximum quota are **never admitted**, even if seats would otherwise remain empty. | Candidates matching open quotas receive **priority scoring**. If Person A has a fulfilled soft quota and Person B has an open quota, Person B is picked first. If seats remain, Person A is still admitted. |

> [!TIP]
> **When to use Soft vs. Hard:**
> * Use **Hard (Strikt)** when your scientific design strictly forbids exceeding a demographic cell (e.g., exactly or at most 50% students) and you prefer leaving seats empty over accepting over-quota participants.
> * Use **Soft (Präferiert)** when you want to steer the demographic distribution as best as possible (favoring underrepresented groups during admission and lotteries), but want to avoid unfilled lab seats or incomplete sample sizes when underrepresented groups do not show up.


