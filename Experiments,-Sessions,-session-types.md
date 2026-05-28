When you are logged in with the role 'admin', you can browse all experiments of the database using the user management page (3rd link "Experiments" in the main menu).

In the list overview it is possible to create a new experiment, via the menu item “new experiment“. Moreover in a typical installation you will see 

* the name of the experiment in blue, if the experiment is active
* the name of the experiment in gray, if the experiment is done
* on the right side: information "Registration is inactive", if users cannot register for the experiment
* on the right side: information "Registration is active", if users can register for the experiment;
* on the right side: information if currently sending invitations.

If you select an experiment, an overview of all sessions (grouped and ungrouped) for the selected experiment will be shown.

In the overview you can create a new session, edit already existing sessions, browse the list of registered participants of each session, group and ungroup sessions, duplicate sessions and delete sessions.

New sessions can be created with the button "create new session". You need to enter all relevant session data for the session, such as date and time (start and duration of the session), participants needed, reserve participants, setup time, etc.

---

## Releasing Sessions & Auto-Opening

When an experiment has multiple sessions, administrators can manage participant registration behavior on a per-session basis and automate the opening of sessions as they fill up.

### 1. Releasing Individual Sessions for Registration
In the sessions list of an experiment, each session has a color-coded registration status button. Clicking this button cycles through three states:
*   **Offen / Open (Green, Unlock Icon)**: Registration is active. Participants can register directly. Auto-opening logic is inactive for this session.
*   **Auto (Blue, Magic/Wand Icon)**: Registration is active and the session is subject to the **Auto-Open** system. If the session is within the auto-open limit, participants can register. Otherwise, it is placed in the auto-open queue (status: **Warteschlange / In queue**).
*   **Geschlossen / Closed (Red, Lock Icon)**: Registration is inactive. No sign-ups are allowed.

### 2. Auto-Opening Sessions Automatically
The Auto-Open system is designed to keep only a specific number of sessions open for registration at any given time. As soon as the currently open sessions fill up (or are completed/closed), the system automatically unlocks and opens the next chronological session in the queue.

*   **Global Setting**: Set via the feature toggle **Sitzungen automatisch öffnen (Anzahl) / Auto-Open Sessions (count)**. This defines the default number of sessions that should be open simultaneously. Setting it to `0` disables queueing (all sessions with the "Auto" state will be open immediately).
*   **Experiment Override**: Configured per experiment via **Sitzungen automatisch öffnen (Anzahl) / Auto-Open Sessions (count)** in the experiment settings form. This value overrides the global setting for this specific experiment.
*   **Warteschlange (In queue / Session opening planned)**: Sessions that are set to "Auto" but exceed the limit are marked as "Warteschlange" and will automatically activate once earlier sessions are filled.