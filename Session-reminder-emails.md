In the session reminder emails, the email is sent in the context of one specific session - you can use the regular session variables there without any block format (#date, #time, #location). Here's a little template as a demo:

    Hello #firstname #lastname,

    don't forget the session:
    #date #time - #until, #location 

    Cheers, your lab.

### Online Surveys & Study Links
For **Online-Surveys (`survey`)**, reminder emails behave slightly differently:
- **Default Lead Time**: While laboratory experiments default to sending reminders 48 hours in advance, surveys default to **0 hours** (sending the reminder exactly when the survey launches / start window opens).
- **Direct Entry Placeholders**: You can use `#link` or `#survey_link` in your reminder text. For survey sessions, `hroot` automatically resolves this placeholder to the participant's individual entry link (`/s/:experiment_id/:token`), ensuring consent logging and timestamp tracking.
- **Payout Placeholder**: You can use `#session_payout` to display the planned compensation.
- **Multilingual Templates**: Experiment reminder templates can be customized per language (e.g. English and German). When background reminders are dispatched, `hroot` automatically chooses the template matching each participant's preferred profile language.
- **First-Come-First-Serve (FCFS / Direct Participation)**: Sessions configured with `direct_play` do not send scheduled start reminders, as participants start immediately upon registration.

