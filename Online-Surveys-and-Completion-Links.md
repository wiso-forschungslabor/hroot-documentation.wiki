# Online Surveys and Completion Links

This page describes how `hroot` integrates with external survey platforms (like Qualtrics, oTree, LimeSurvey, SoSci Survey, etc.) using tracking tokens, completion links, and automatic slot management.

## Setup Overview

For online experiments, instead of conducting them in a physical laboratory, participants can click a customized external link to start. To track whether participants actually complete the survey and reward them accordingly, `hroot` uses **Completion Links (Callbacks)**.

## Admission Types

hroot supports four unified admission types (`admission_type`) configured at the Experiment or Session level:

1. **Classic / Manual (`classic`)**: Default mode. Participants check in via standard listings. The "Admission" tab is hidden.
2. **QR-Code Scanner (`qr_code`)**: Offline check-in using QR code scans.
3. **Online-Warteraum (`waiting_room`)**: Participants check in online in a waiting lobby. A stratified draw (based on treatments or experiment quotas) selects players.
   - Participants not drawn automatically receive `#E` (showup) and `#R` (allow_reparticipate) flags set to `true`, along with the show-up fee.
4. **Online-Survey (`survey`)**: Direct or reservation play. Active player dashboard with live timers.
   - Access to surveys checks both experiment-wide and session-specific quotas dynamically. If a maximum quota target is full, matching participants are blocked early via `can_start_survey?` and hidden from lists.

## How it Works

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

## Slot Management & Circuit Breaker

To prevent online studies from running out of control, `hroot` features built-in guardrails:
- **Slot Reservation**: For asynchronous/online sessions, slots are reserved during participation. If a participant exits without completing, the slot is eventually timed out and released.
- **Circuit Breaker**: If `hroot` detects anomalies (like too many failed callbacks or system issues), the built-in circuit breaker triggers automatically. While triggered, no new participants can start the survey (`circuit_breaker_triggered?` returns true), protecting the research budget from automated bots or script errors.

