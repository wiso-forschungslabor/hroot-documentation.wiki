To coordinate session staffing and lab supervision (experimenters, lab assistants, HiWis), `hroot` combines **individual availability tracking** with an **automated shift planning and dispatch system**.

* **Module Activation**: Enabled under **Site Settings -> Plugins / Features** (`/admin/options/features`) via **Staff Availabilities** (*Mitarbeiter-Verfügbarkeiten*).

---

## 1. Recurring & One-Time Availabilities

Staff members maintain their availability directly in their profile settings:
* **Recurring Slots**: Weekly repeating working time slots (e.g. *Every Wednesday 10:00 – 14:00*), with support for bi-weekly intervals and validity date ranges (e.g. valid for the current semester).
* **One-Time Slots & Exceptions**: Specific date-and-time overrides or blocked days (e.g. exam periods, sickness, or vacation).
* **Weekly Confirmation Flow**: Staff can confirm their availability week-by-week. If an upcoming week is unconfirmed, warning flags alert administrators.
* **Permissions**: Standard staff can view and edit their **own** working times. Banking-Administrators have full access to view, edit, and configure availabilities for **all** staff members.

---

## 2. Calendar Integration & Staffing Matching

* **Availabilities Overlay**: In the calendar view (`/calendar`), administrators can toggle **"Show availabilities"** (*Verfügbarkeiten anzeigen*).
* **Visual Staff Matching**: Beside each scheduled session, available staff members are highlighted based on their configured working times. This allows administrators to assign qualified experimenters and student assistants without scheduling conflicts.

---

## 3. Generating & Dispatching Shift Plans (`/calendar/shift_plan`)

Once sessions and tasks have been assigned, administrators can generate and distribute an official **Shift Plan** (*Einsatzplan*):

1. **Accessing Shift Plan Generation**: Navigate to **Calendar -> Shift Plan** (`/calendar/shift_plan`).
2. **Selecting Timeframe**: Choose a start and end date (e.g., the upcoming week or two weeks).
3. **Preview & Recipient List**: `hroot` compiles all sessions, assigned experimenters, and active staff tasks within the period. The recipient list automatically includes:
   * All experimenters assigned to sessions in the timeframe.
   * All staff members assigned to tasks in the timeframe.
   * Any team members configured to permanently receive shift plans (`always_receive_shift_plan`).
4. **Sending the Plan**: Clicking **Send Shift Plan** generates individualized emails for each recipient containing a clean, formatted schedule table (`#shift_plan_table`).

---

## 4. Automatic Schedule Change Notifications

`hroot` prevents miscommunication through proactive change tracking:
* **Immediate Alerts for Active Plans**: If a session, experimenter assignment, or staff task is rescheduled, reassigned, or deleted within an already dispatched shift plan period, `hroot` immediately sends a targeted change notification (`ShiftPlanMailer.assignment_changed`) to the affected staff member.
* **Batched Evening Digest**: For schedule adjustments outside active periods, notifications are queued and dispatched in an evening batch (at 18:00) to keep staff informed without flooding their inboxes.

---

## 5. Shift Plan Settings & Permanent Recipients

Under **Site Settings -> Shift Plan** (`/admin/options/shift_plan`), administrators can:
* **Customize Email Templates**: Define the default email subject and body for initial shift plans as well as update notices, using placeholders such as `#shift_plan_table`, `#start_date`, and `#end_date`.
* **Manage Permanent Recipients**: Add or remove staff members (such as lab coordinators or lead investigators) who should always receive a copy of every distributed shift plan.
