
This page describes how `hroot` integrates with external survey platforms (like Qualtrics, oTree, LimeSurvey, SoSci Survey, etc.) using tracking tokens, completion links, and automatic slot management.

---

## Table of Contents

1. [Setup Overview](#1-setup-overview)
2. [Integration Examples (Redirects)](#2-integration-examples-redirects)
3. [Survey Sets & Participant Surveys](#3-survey-sets--participant-surveys)


---

## 1. Setup Overview

For online surveys, instead of conducting them in a physical laboratory, participants can click a customized external link to start. To track whether participants actually complete the survey and reward them accordingly, `hroot` uses **Completion Links (Callbacks)**.

Information on the current status of the survey are shown in **Monitoring / Admission**:

<p align="center">
  <img src="images/05_experiment_management/admission/survey/survey_status.png" alt="An image of an example survey status.">
</p>


### Admission Type

To use Online Surveys, your Experiment or Session must have the Admission Type set to **Online-Survey (`survey`)**. For an overview of other admission procedures in `hroot`, see [[Admission]].

### How it Works

1. **Start Survey Link** (`/s/:experiment_id/:token`):
   When a participant is invited to an online experiment, they receive a unique URL containing their `sessiontoken`. When clicked:
   - `hroot` checks whether the experiment deadline is active.
   - For asynchronous sessions, `hroot` dynamically checks slot capacity and reserves a slot (`reserve_slot!`).
   - If slot check passes, the participant is redirected to the external survey platform.

2. **Redirect URL with Placeholders**:
   The external survey URL set in the experiment can include dynamic placeholders which `hroot` replaces before redirecting. Available placeholders include:
   - `#participant_id` or `#token`: The unique `sessiontoken` representing the participant's slot.
   - `#return_url`: The URL the participant must be redirected to when completing/exiting the survey.

3. **Completion Callbacks** (`/c/:completion_code/:status`):
   At the end of the external survey, the participant is redirected back to the `hroot` callback URL. The status is sent in the URL path (or passed as a parameter `p` / `participant_id` / `pid`):
   - **Completed** (`completed`): The participant successfully finished the survey. The slot is finalized (`complete_slot!`), the participant is marked as `participated = true` (`#T` checked), `usable = true` (`#V` checked), and their payment is set to the experiment's default session payout.
   - **Timeout** (`timeout`), **Failed Attention Check** (`failed`), or **Screened Out** (`screened`): Since the participant did not complete or see the experiment, they receive a "Showup only" status:
     - **Showup** (`#E`) is **checked**
     - **Allow Reparticipate** (`#R`) is **checked**
     - **Participated** (`#T`) is **not checked**
     - Slot is released (`release_slot!`) and payment is set to `0`. This allows them to register for other sessions of the same experiment.
   - **Re-participation Allowed** (`re-participation`): Participant did not complete but is allowed to sign up for other sessions in the same experiment (`#E` checked, `#R` checked, `#T` unchecked).

Information on show-up, completion status and whether the participant is online, as well as the live chat may be accessed in **Monitoring/Admission**:

<p align="center">
  <img src="images/05_experiment_management/admission/survey/participant_list.png" alt="An image of an example participant list, with each of th epossible information.">
</p>

### Slot Management & Circuit Breaker

To prevent online studies from running out of control, `hroot` features built-in guardrails:
- **Slot Reservation**: For asynchronous/online sessions, slots are reserved during participation. If a participant exits without completing, the slot is eventually timed out and released.
- **Circuit Breaker**: If `hroot` detects anomalies (like too many failed callbacks or system issues), the built-in circuit breaker triggers automatically. While triggered, no new participants can start the survey (`circuit_breaker_triggered?` returns true), protecting the research budget from automated bots or script errors.

---

## 2. Integration Examples (Redirects)

  <img src="images/05_experiment_management/admission/survey/participant-survey-links.png" alt="An image of an example survey status." align="right" width="40%">

Below are detailed configuration examples for popular survey and experiment engines. 

In `hroot`, you can define these settings under the **Participation & Survey Links** section of your experiment. Use the placeholder chips to inject variables dynamically.


### I. oTree
oTree uses a built-in room feature to assign incoming participants.
- **External Survey Link (in hroot)**:
  `https://your-otree-server.org/room/my_room?participant_label={{sessiontoken}}`
- **Retrieving the Token in oTree**:
  The `participant_label` is automatically mapped by oTree. In your Python code, you can access the token using:
  `self.participant.label`
- **Completion Redirect (in oTree)**:
  At the end of your oTree app, direct participants to the return link using a HTML button or redirect script:
  `https://hroot-server.de/completion/ABCDEF?status=complete`
  *(Where `ABCDEF` is your experiment's unique completion code, and `complete` is the completion status token).*

### II. LimeSurvey
- **External Survey Link (in hroot)**:
  `https://your-limesurvey-server.de/index.php/123456?hroot_token={{sessiontoken}}`
- **Retrieving the Token in LimeSurvey**:
  1. Go to the survey's **Panel Integration** settings.
  2. Create a new parameter named `hroot_token` to capture it from the URL.
  3. You can reference this token in your survey using the expression `{PASSTHRU:hroot_token}`.
- **Completion Redirect (in LimeSurvey)**:
  Under **Text Elements** -> **End URL**, enter your hroot completion URL:
  `https://hroot-server.de/completion/ABCDEF?status=complete`
  Enable the option **Automatically load URL when survey complete** so participants are redirected without clicking.

### III. Qualtrics
- **External Survey Link (in hroot)**:
  `https://your-qualtrics-domain.qualtrics.com/jfe/form/SV_abc123?hroot_token={{sessiontoken}}`
- **Retrieving the Token in Qualtrics**:
  1. Open your survey in Qualtrics and go to **Survey Flow**.
  2. Add a new element of type **Embedded Data** at the very beginning.
  3. Set its name to `hroot_token` (leave value empty; Qualtrics will capture it from the URL parameter automatically).
- **Completion Redirect (in Qualtrics)**:
  1. Go to the **End of Survey** element in your Survey Flow (or edit the block).
  2. Under options, select **Redirect to a URL...**
  3. Enter your return link: `https://hroot-server.de/completion/ABCDEF?status=complete`

### IV. Gorilla.sc
- **External Survey Link (in hroot)**:
  `https://gorilla.sc/admin/project/12345?hroot_token={{sessiontoken}}`
- **Retrieving the Token in Gorilla**:
  Gorilla captures URL parameters as fields. In your task, you can access the variable `hroot_token`.
- **Completion Redirect (in Gorilla)**:
  In the Gorilla Experiment Tree:
  1. Add a **Redirect** node at the end of your protocol.
  2. Configure the Redirect node URL to point to: `https://hroot-server.de/completion/ABCDEF?status=complete`

---

## 3. Survey Sets & Participant Surveys

`hroot` features an integrated **Survey System** to administer profiles, registration, and screening surveys directly inside the application, reducing the need for external platforms for basic participant screening.

### I. Survey Questions & Sets
- **Survey Questions**: Admins can define custom survey questions under the admin menu. Questions support various input formats and can be paired with pools.
- **Survey Sets**: Group questions together into a `SurveySet`. Sets can be configured as administrative views, screening sets, or profile surveys.

### II. Integration & Flows
- **Profile Surveys**: Automatically prompted on the user's dashboard or account settings.
- **Screening Surveys**: Prompted during enrollment to screen eligible participants before allowing them to sign up for specific sessions.
- **Token Lists & Resolved URLs**: Administrators and experimenters can review the generated survey tokens and resolved redirect URLs within enrollment details and completion views for troubleshooting and auditing.
- **Active/Inactive Labels**: Displays active or inactive survey labels under the session management dashboard to easily track which sessions require surveys.

---

## 4. Multi-Wave & Grouped Surveys (Coupled Online Studies)

For multi-part online studies (e.g. Wave 1, Wave 2, and Wave 3) where participants must participate across multiple waves before receiving compensation or qualifying for payouts, `hroot` provides specialized workflow automation:

### I. Grouped Survey Sessions
- Multiple survey sessions can be combined into a **Session Group** (under Session Management -> Session Groups, set to *User visits all sessions of group*).
- Participants register once for the entire series or are booked into the group waves.

### II. Sequential Gatekeeper
- **Automated Entry Guard**: If a participant attempts to open Wave 2 before successfully completing Wave 1, access is blocked and they are redirected with an explanatory notice (`completion.must_complete_previous_part_first`).
- **Participant Dashboard State**: If Wave 2 has opened while Wave 1 evaluation is still incomplete or not finished, the participant's dashboard displays a locked button with an amber indicator badge (*Teil 1 ausstehend* / *Part 1 pending*), preventing premature or unauthorized entry.

### III. Cleaning Follow-Up Waves ("Folgetermine bereinigen")
- **Where to Clean**:
  - **From Wave 1 (Forward Cleanup)**: In Wave 1's participant table, click **Folgetermine bereinigen** to drop participants without completed participation from all subsequent waves.
  - **From Wave 2 (Direct Cleanup of Pending Prior Participations)**: If prior sessions were not cleaned prior to Wave 2's start, Wave 2 automatically displays a planning warning on the dashboard (*"X Teilnehmer mit noch offener Vor-Teilnahme eingetragen"*) and an alert banner at the top of Wave 2's participant table with an immediate **Offene Vor-Teilnahmen bereinigen** action button.
- **Preview & Filter Modal**:
  - Identifies participants who did not participate or whose completion is not yet confirmed.
  - Highlights participants marked as "Nicht verwendbar" (`usable: false`, e.g. due to failed attention checks or speeder detection).
- An optional checkbox allows researchers to also exclude "Nicht verwendbar" participants from future waves if desired.
- Clicking confirmation immediately unenrolls all selected non-completing participants from subsequent waves in that session group, avoiding accidental survey invites or follow-up processing.

### IV. Survey Timeframes & Overlaps
- **Fixed Waves (Sequentiell mit Puffer)**: Wave 1 ends before Wave 2 starts (e.g. 24–48h review window). This gives researchers ample time to review attention checks, filter data quality (`usable`), and clean future sessions before Wave 2 opens.
- **Self-Paced / Rolling Waves (Fließender Übergang)**: If survey collection periods overlap, the automated gatekeeper ensures that individual participants can only start Wave 2 after completing Wave 1. Note that manual cleanup of incomplete respondents should be performed after Wave 1's deadline has expired to avoid dropping participants who are still within their participation window.

### V. Reminder Emails & Monitoring
- **Default Reminder Lead Time**: Initialized to **0 hours** for online surveys, ensuring reminders are sent when the survey start window actually begins.
- **Entry Link Resolution**: The `#link` and `#survey_link` placeholders resolve automatically to the participant's secure entrance URL (`/s/:experiment_id/:token`).
- **Dashboard Monitoring**: Scheduled upcoming surveys appear on the administrator and experimenter dashboards with start countdowns, release mode indicators (Auto vs. Manual link send), and direct integration with session planning warnings.

### VI. Mixed Coupled Sessions (Lab & Survey Combinations) & Participant Experience
`hroot` seamlessly harmonizes mixed-mode studies combining physical in-person lab sessions with online survey waves across arbitrary chain lengths:
- **Experiment followed by Survey (e.g. Lab Experiment -> Follow-Up Survey)**:
  - Participants are registered for both parts simultaneously upon group enrollment.
  - Because lab participation is recorded by the experimenter, the follow-up survey remains locked on the participant's dashboard (`Vorheriger Teil ausstehend` / `Previous part pending`) until attendance at the lab is confirmed.
- **Survey followed by Experiment (e.g. Pre-Screening Questionnaire -> Lab Experiment)**:
  - Participants take the online pre-survey asynchronously.
  - If a participant does not complete the pre-survey before the lab session, the lab session dashboard alerts the experimenter with an immediate cleanup action to remove non-completers prior to the lab session.
- **Participant Portal & Dashboard Presentation**:
  - Enrollment cards clearly highlight mixed groups with a distinct badge: **`Kombistudie (Präsenz & Online)`** (or **`Mehrteilige Online-Studie`** for multi-wave surveys).
  - Each session part explicitly displays its format and time requirements: `[Präsenztermin]` with room and exact time slot vs. `[Online-Studie]` with flexible collection time window.
  - On the participant dashboard, booked sessions reflect their chain context with badges like `Teil 1 von 2 (Präsenztermin)` and `Teil 2 von 2 (Online-Studie)`.



