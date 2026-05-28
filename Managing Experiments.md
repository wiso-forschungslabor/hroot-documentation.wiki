# Managing Experiment

## Using the experiment list

The experiment list is accessible over the menu entry "Experiments". It delivers a complete list of all experiments sorted in two groups. The first group are active experiments with a blue title and the second one are the "closed" experiments with a grey title. The active experiments are sorted by the time of their creation, while the closed experiments are grouped behind them and are sorted by the date of their last session.

The Session list gives a set of key informations about the experiments. These informations include the name and description, the tags assigned to the experiment, as well as the assigned experimenters. In the right section are listed the information whether its possible for participants to register for free places in sessions, the total number of sessions, the date of the first and the last session and the number of currently assigned participants.

### Searching experiments

At the top of the page is a search bar to search for specific experiments. The search catches all occurrences of the states term in the name, the description, the tags and the experimenters of an experiment and reduces the list to all these experiments.

Another option is to just click on a tag of an experiment, and the filter will reduce the list to all experiments with the given tag.

### Creating new experiments

In the list overview it is possible to create a new experiment, with the button “New experiment“. First you have to set some general informations about the experiment. 

As soon as an experiment is created, sessions can be crated as well as participants and experimenters can be assigned.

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

The experimenters subsection of options allows assigning experimenters to an experiment. The experimenters conduct the experiment and may need some special rights in hroot. The special rights are explained separately. When clicking "add people", a drop-down menu is presented, where all possible assignable users are listed – these are all experimenters and administrators. Additionally there is a text field to search for the user one wants to assign.

After adding a user there will be a field to select the access rights for the experimenters. Experimenters need the access right "edit privileges" to access these settings. An experimenter can have more than one access right and more than one experimenter can be assigned to one experiment.

The rights for the experimenters are:

-	edit common data

	The access right "edit common data" allows experimenters revisiting and editing the general data of the experiment. The data submitted when creating the experiment. They can also access the experiment reminder tab and edit the time and text for the automatic reminder as well as deactivate it.

-	edit privileges

	The "edit privileges" enables an experimenter to add experimenters and change the privileges for himself and other experimenters in this experiment. 

-	manage sessions

	An Experimenter need the access right "manage sessions" to edit the session options and the session reminders. This right is also necessary for the export of the participants list.

-	manage participants

	Experimenters need the access right "manage participants" in order to assign participants, access the assigned participants tab, (re)move participants from sessions and remove them from the experiments. With this right it is also possible to see the History of assigned participants. 

-	manage showups

	Experimenters need the access right "manage showups" to edit the show up status in the sessions participants list.

-	send session messages

	The access right "send session messages” enables the experimenter to send messages to participants registered in a session.

-	manage invitations

	To edit the email texts for invitations and confirmation mails and to send invitations experimenters need the access right "manage invitations". With this right it is not possible to access the message history and the public link. 

-	receive status mails (This function has been deactivated)

The very flexible right management system allows to give individual rights to ensure that on one hand all needed actions can be performed on the other hand the experimenters have no access to data they do not need to know.

On the [options] page you can set default privileges, which will be set after adding an experimenter to an experiment.

## Reserving locations for an experiment

Often one wishes to reserve time in a location before actually creating the sessions. The "Booking" feature was introduced for this. After creating an experiment in the tab "Booking" bookings can be created which are not available to sign up for and are more flexible in their time and date settings. The reservation is not enforced, but they are displayed in the calendar and included in the check for overlapping sessions.

A booking consists of at least a start date, an end date and a location. If the box for "full day" is checked. Then all days from the start date to the end date are reserved. If the box is left unchecked a start time and end time can be set. In addition a description can be set to provide more information. The description is displayed in the info pop up in the calendar.

The booking tab provides a list with all reservations for this experiment. Stating the time and date for the reservation and the location. There are buttons to edit and delete the bookings.

---

## 1. Experiment-Level Settings & Inheritance

Settings defined at the **Experiment level** act as default configurations that automatically populate ("inherit") into newly created sessions.
- **Inherited Fields**: Session payout, payout increases, round-up parameters, preparation/teardown times, group size, and location.
- **Overrides**: Modifying these fields on individual sessions overrides the experiment-level defaults for that specific session without changing the parent experiment's configuration.

---

## 2. Ablaufpläne (Procedures & Versions)

Experimenters can define **Procedures (Ablaufpläne)** detailing exact steps or protocols to follow during session execution.
- **Procedure Versions**: Every publish action creates a new immutable version of the procedure.
- **Diff Comparison**: Experimenters can view a line-by-line diff comparison between different procedure versions to track changes.
- **Session Cloning**: Procedures can be cloned/copied to specific sessions and reset if needed.

---

## 3. Task Buckets & Experiment Füllungsstatus

Under the **Laufende Experimente (Running Experiments)** dashboard, researchers can track task progression and the recruitment status:
- **Task Buckets & Project Templates**: Selecting a project template filters the visible task buckets to only show relevant phases (e.g. preparation vs. post-processing). If a template is changed, the system ensures that buckets containing active tasks remain visible.
- **Füllungsstatus (Recruitment Progress)**: Displays real-time metrics showing the number of enrolled subjects versus the target capacity, the number of future sessions, and completed sessions.

---

## 4. Laborbericht (Labreport / Experiment Reporting)

The **Laborbericht (Labreport)** tab aggregates key scientific and execution metrics after a session or experiment is complete.
- **Session Metrics**: Tracks session duration, delays, and remarks.
- **Field Observations**: Allows logging technical problems, payout increases, early payouts, vandalism (Schmierereien), and meeting points.
- **Team Roles & Verification**: Logs which experimenters were responsible for executing the session (`paid_by`/`counted_by` and `attended_started`), requiring explicit verification.
- **Finalization**: Reports can be marked as "packed" (finalized) to prevent further edits.

---

## 5. Team Assignment (Sitzungs-Experimentatoren)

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

## 8. Grouped and Coupled Sessions (Sitzungsgruppen)

When multiple sessions are grouped together (`SessionGroup`), administrators can set one of three signup modes:
1. **Randomized (Zufallszuordnung)**: The participant signs up for the group and is randomized to exactly one session that has open slots.
2. **All (Kopplung / Gekoppelte Sitzungen)**: The participant registering for the group must attend all sessions within the group (useful for multi-part studies).
3. **Choose One Per Category (Mix & Match)**: The sessions in the group are split into categories (defined by the `category` attribute on sessions, e.g. "Part 1", "Part 2"). The participant selects exactly one session from each category within the group.