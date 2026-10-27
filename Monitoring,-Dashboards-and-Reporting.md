`hroot` provides comprehensive real-time monitoring and reporting capabilities across all stages of experimental research: from participant pool statistics and session filling status to live survey tracking, quality-control alerts, and scientific lab reports.

---

## 1. Central Admin Dashboard & Modular Tiles

The administrative home screen (`/admin` or `/dashboard`) is built as a flexible widget dashboard. Administrators can arrange, show, or hide tiles via **Site Settings -> Dashboard Layout** (`/admin/options/dashboard_layout`).

### 1.1. Running Experiments Tile (*Laufende Experimente*)
The **Running Experiments** tile (also accessible as a full-page view under `/experiments/running`) is the core operational cockpit for active studies:

* **Filling Status (*Füllung*)**:
  * Displays a live progress bar showing participated subjects vs. required treatment target (`part_count / target_count`).
  * Color-coded progress indicators: Grey/Default (<70%), Blue/Info (70–99%), Green/Success (100%+ target reached).
* **Project Phases & Deadlines (*Status / Phasen*)**:
  * Displays status badges for all active task buckets (*Vorbereitung*, *Durchführung*, *Nachbereitung*).
  * Color indicators: Green checkmark (Completed), Blue glowing (Ongoing), Grey dashed (Not started).
  * Highlighted red border and alert badge for **overdue phase deadlines** (*Überfällig*).
* **Assigned Pool Members (*Zugeordnete*)**: Direct count and link to the experiment's participant filter and invitation queue.
* **Session Counts (*Sessions*)**: Displays past completed sessions versus upcoming scheduled sessions (`Past / Upcoming`).
* **Financial & Budget Monitoring**:
  * Displays total accumulated participant payouts.
  * If Kimai integration is enabled: Live synchronization bar showing spent vs. allocated project grant budget.
* **Last Invitation & Deadlines**: Tracks date of the last dispatched invitation batch and overall experiment registration deadline.
* **Customizable Columns**: Click the **Columns** icon in the tile header to show or hide specific columns (Type, Status, Filling, Assigned, Sessions, Budget, Payout, Deadline, Tasks) and scroll horizontally.

### 1.2. Next Sessions Tile (*Nächste Sessions*)
Provides a quick-glance chronological agenda of imminent laboratory and online sessions:
* Displays session date, start/end time, laboratory room, and assigned experimenters.
* **Registration & Filling State**: Live indicator of registered participants vs. required participants vs. overbooking buffer (`Registered / Needed [Max Seats]`).
* **Session Status**: Badges indicating whether a session is Open, Full, Overbooked, or Closed.

### 1.3. Online Survey Monitoring Tile (*Survey Monitoring*)
For asynchronous questionnaire studies, this tile provides real-time progress tracking:
* **Active vs. Completed**: Real-time counter of total clicks, active respondents in progress, completed submissions, and quota reach.
* **Completion Rate & Dropout Monitoring**: Highlights drop-off rates and completion percentages.
* **Token Exhaustion Alerts**: Monitors external link pools and warns administrators when available survey completion tokens run low.
* **Unpaid Surveys Widget**: Flags completed survey submissions that require manual payment or voucher dispatch.

### 1.4. Subject Pool Statistics Tile (*Pool-Statistik*)
Aggregates high-level laboratory demographics:
* Total number of registered subjects in the database.
* Active vs. paused accounts.
* Unconfirmed emails or pending matriculation/Shibboleth verifications.
* Total historical experiments and sessions conducted by the facility.

---

## 2. Quality Control & Exception Monitoring

`hroot` proactively surfaces operational discrepancies through dedicated alert widgets:

* **Incomplete Sessions (*Unvollständige Sessions*)**: Flags past sessions that have passed their scheduled end time but have not been finalized or checked in by experimenters.
* **Sessions Without Postprocessing (*Sessions ohne Nachbereitung*)**: Identifies completed sessions where participant usability statuses (the scientific "V"-status) or execution remarks have not yet been logged.
* **Sessions Without Payment (*Sessions ohne Auszahlung*)**: Surfaces sessions where participant compensation or credit grants remain unconfirmed.
* **Unsettled Cash Advances (*Offene Vorschüsse*)**: Warns administrators if cash advances issued to experimenters have not been reconciled with session receipt reports.
* **Cash Register Deviations (*Kassenabweichungen*)**: Highlights lab registers where physical end-of-day counts deviated from expected book values.

---

## 3. Laboratory Reports (*Lab Reports*)

After each experimental session, experimenters or lab assistants generate a standardized **Lab Report** directly within the session interface:

* **Execution Protocols**: Records actual start and end times, session delays, room temperature, technical issues, or software interruptions.
* **Team Responsibilities**: Explicitly logs and validates which experimenters conducted admission, counted cash, and supervised participants.
* **Scientific Usability (V-Status)**:
  * Individual participants can be flagged as scientifically **usable** (*V-Status*).
  * If non-usable participants occurred (e.g. equipment malfunction, color blindness, language barrier), the report logs the discrepancy and adjusts scientific data export indicators.
* **Manual Email Trigger**: The laboratory report can be emailed to lab managers or lead researchers with a single click, summarizing payouts, attendance counts, and remarks in an official audit document.
* **Report Finalization ("Packing")**: Once verified, the report can be marked as finalized ("packed") to freeze logs and prevent subsequent alterations.

---

## 4. Analytical Exports & Cohort Reporting

* **Live & Historical Exports**: As described in [[Exporting data]], export tables capture not only current lifetime metrics but also historical participant statistics *at the exact moment of each session* (`#T`, `#E`, `#N`, `#V`).
* **Course Credit Reports (VP-Stunden)**: For academic pools, cohort reports summarize accumulated research participation credits against academic degree requirements (see [[Course Credits and Subject Pools]]).
* **Financial & Grant Reporting**: Automated summaries for university finance departments and third-party grant sponsors (see [[Finance]]).
