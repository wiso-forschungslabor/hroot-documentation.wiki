The `hroot` calendar provides a centralized, interactive timetable for laboratory rooms, session schedules, experimenter assignments, and facility bookings.

---

## 1. Calendar Overview & Navigation

In the main calendar view (`/calendar`):
* **Sign-Up Status Coding**: Each session is displayed with the experiment name and start time. An indicator square signals registration progress:
  * **Red**: Less than the required minimum number of participants signed up.
  * **Orange**: Required participant target reached.
  * **Green**: Full capacity reached (including overbooking reserve seats).
* **Week & Month Modes**:
  * **Month View**: Condensed calendar overview of all scheduled sessions.
  * **Week View**: Detailed time-slot display (configurable to 15 or 30-minute intervals) displaying exact start/end times, room locations, and assigned experimenters.
* **Collision & Conflict Detection**: If sessions at the same location overlap in time (including configured setup and teardown buffers), `hroot` automatically flags them with a warning icon. Hovering over a conflicting session dynamically highlights all overlapping sessions in red.
* **Location Filtering**: Use the dropdown filter to view a specific laboratory room or inspect all locations simultaneously.
* **Session Details Modal**: Clicking any session opens a detailed pop-up showing participant counts (confirmed, required, reserve), setup/teardown durations, room notes, assigned team members, and direct shortcuts to the session participants list.

---

## 2. Personal Display Preferences

At the bottom of the calendar, each user can customize their personal view preferences:
* **Day Start & End**: Define the visible hours of the day (e.g. 08:00 to 20:00).
* **Weekdays & Start Day**: Select which weekdays to display and whether the week begins on Monday or Sunday.
* **Slot Granularity**: Choose 15-minute or 30-minute time grid slots.
* **Color Schemes**: Toggle between auto-colorizing sessions by experiment or rendering them uniformly.

---

## 3. Reserving Locations & Blocking Rooms (*Buchungen*)

Often researchers need to reserve physical laboratory facilities before individual sessions are finalized (e.g., for equipment calibration, pilot testing, or full-day blockings):

* **Experiment Booking Tab**: Under **Experiments -> [Experiment] -> Booking** (*Buchung*), researchers can create flexible room reservations.
* **Full-Day or Timed Reservations**: Bookings can span multiple full days or specific hours.
* **Calendar Integration**: Bookings appear in the calendar as distinctive grey blocks. They are automatically included in collision detection algorithms to prevent other researchers from double-booking the facility.
* **Management**: Existing bookings can be edited, extended, or cancelled directly from the experiment's booking list.

---

## 4. External Calendar Integration & ICS Feeds

`hroot` enables seamless synchronization with external calendar clients (Microsoft Outlook, Apple Calendar, Google Calendar):

* **Global Administrative ICS Feed**: Real-time calendar subscription feed of all lab sessions for lab coordinators and facility managers.
* **Experiment-Specific ICS Feed**: Dedicated subscription URL providing live updates for a single study.
* **Personalized Staff Calendar**: Each researcher and assistant can generate a tokenized personal feed URL (`/home/personal_calendar/:key`) to sync only their own assigned sessions and staff tasks into their mobile or desktop calendar.
* **Custom ICS Templates**: Administrators can format the appointment titles, locations, and descriptions using placeholders (such as `#experiment_name`, `#session_info`, `#location`) under **Site Settings -> Appointment Emails (ICS)** (`/admin/options/calendar_templates`).

---

## 5. Staff Availabilities Overlay & Shift Plans

The calendar integrates directly with internal staffing tools:

* **Availabilities Overlay (*Verfügbarkeiten anzeigen*)**: Clicking the toggle above the calendar overlays the working hours and exception slots submitted by student assistants and experimenters. Available helpers are highlighted beside scheduled sessions for frictionless staffing.
* **Shift Plan Dispatch (*Einsatzplan versenden*)**: Navigate to **Calendar -> Shift Plan** (`/calendar/shift_plan`) to compile and dispatch official weekly or bi-weekly work schedules (`#shift_plan_table`) to all assigned staff members. See [[Staff Availabilities and Shift Plans]] for full details.
