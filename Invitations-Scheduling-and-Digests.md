
This page describes **Scheduled Invitations**, the global invitation queue (`/admin/invitations`), **Digest Invitations**, and **Weekly Digests** in HROOT.

---

## Table of Contents

1. [Scheduled Invitations (Geplante Einladungen)](#1-scheduled-invitations-geplante-einladungen)
   * [1.1 Direct Scheduling via Modal (Within Experiment)](#11-direct-scheduling-via-modal-within-experiment)
   * [1.2 Global Invitations Management (/admin/invitations)](#12-global-invitations-management-admininvitations)
   * [1.3 Background Processing & Cronjob](#13-background-processing--cronjob)
2. [Digest Invitations (Sammel-Einladungen)](#2-digest-invitations-sammel-einladungen)
   * [2.1 Opting In at Experiment Level](#21-opting-in-at-experiment-level)
   * [2.2 Managing Digest Dispatch Queues](#22-managing-digest-dispatch-queues)
3. [Weekly Digests for Experimenters](#3-weekly-digests-for-experimenters)

---

## 1. Scheduled Invitations (Geplante Einladungen)

Instead of triggering invitation emails immediately, experimenters can schedule recruitment waves in advance. This allows preparing studies ahead of time (e.g. on Friday afternoon) while dispatching invitations at peak responsiveness times (e.g. Monday at 09:00).

### 1.1 Direct Scheduling via Modal (Within Experiment)

On the experiment invitation page (**Experiments -> [Select Experiment] -> Invitations & Booking -> Tab: Invitations**):
1. Below the immediate sending buttons (*Sofort senden*), click the **"Einladung zeitgesteuert planen"** (Schedule Invitation) button.
2. A modal dialog opens with pre-filled defaults from the experiment:
   - **Start-Zeitpunkt (Start time):** Date and time when the first wave should begin.
   - **Batch-Größe (Batch size):** Number of invitation emails sent per wave (e.g. 100, 200, 500).
   - **Intervall (Interval):** Hours between consecutive waves (e.g. 4 hours, 12 hours, 24 hours).
   - **Einladungsmodus (Mode):** Choose between *All assigned participants* or *Prioritize participants with few participations*.
   - **Nur offene Quoten (Only unfilled quotas):** If quotas are defined on the experiment, restricts dispatch strictly to participants whose demographic characteristics contribute to currently unfilled quota buckets.
3. Clicking **In Warteschlange einplanen** registers the job into the background queue. A status alert with details and direct controls appears directly on the experiment page.

### 1.2 Global Invitations Management (`/admin/invitations`)

Administrators and experimenters can access the global overview via **Invitations** in the main top navigation bar (`/admin/invitations`):
- **Tab 1: Geplante Einladungen (Scheduled Invitations):**
  - Lists all active and pending scheduled invitation jobs across all experiments.
  - Displays target experiment, scheduled start time, batch size, interval, mode, quota filtering, and current status (*Pending*, *Running*, *Finished*).
  - **Quick Actions:**
    - **Jetzt starten (Send Now):** Triggers immediate dispatch of the next wave without waiting for the scheduled time.
    - **Bearbeiten (Edit):** Modifies wave size, timing intervals, or target constraints.
    - **Löschen (Delete):** Cancels the job and removes it from the dispatch queue.
  - **New Job Button (+ Neue Einladung planen):** Allows scheduling an invitation job for any experiment from a single central screen.

### 1.3 Background Processing & Cronjob

Scheduled invitations are processed automatically by the application's background worker:
- Every 5 minutes, `ScheduledInvitation.process_queue` checks for jobs whose `start_at` is in the past and sends the next batch according to quota constraints and wave intervals.
- The schedule is defined in `config/schedule.rb`:
  ```ruby
  every 5.minutes do
    runner 'ScheduledInvitation.process_queue'
    runner 'DigestInvitation.process_queue'
    ...
  end
  ```

---

## 2. Digest Invitations (Sammel-Einladungen)

When multiple experiments are actively recruiting simultaneously, sending individual invitation emails for each experiment can clutter participants' inboxes. **Digest Invitations** bundle all studies a participant is eligible for into a single, consolidated email.

### 2.1 Opting In at Experiment Level

On each experiment's **Invitations** page, researchers can toggle:
- **In Sammel-Einladungen aufnehmen (Include in Digest):** Enabled by default. When enabled, the experiment and its open sessions will be included whenever a digest invitation wave is generated.

### 2.2 Managing Digest Dispatch Queues

On `/admin/invitations` under the **Sammel-Einladungen (Digests)** tab:
- Administrators can configure and trigger digest email dispatches across all eligible experiments.
- The background runner `DigestInvitation.process_queue` executes every 5 minutes to deliver consolidated digest messages.
- The digest email template and subject can be customized globally under **Site Settings -> Communication & Texts -> Participant Texts** (`options_emails_participants_path`).

---

## 3. Weekly Digests for Experimenters

To keep researchers up to date on running studies, HROOT sends an automatic **Weekly Digest** email summarizing past activity and upcoming events.

- **Content**:
  - Total participations and attendance rates.
  - Active and upcoming sessions for the next 7 days.
  - Newly recruited subjects.
  - Remaining budget status and Kimai synchronization notes.
- **Settings**:
  - The delivery schedule (weekday, e.g. Monday morning at 08:00) can be configured under **Site Settings -> Staff & Permissions -> Experimentatoreinstellungen** (`options_staff_settings_path`).
