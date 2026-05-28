# Online Surveys and Completion Links

This page describes how `hroot` integrates with external survey platforms (like Qualtrics, oTree, LimeSurvey, SoSci Survey, etc.) using tracking tokens, completion links, and automatic slot management.

## Setup Overview

For online experiments, instead of conducting them in a physical laboratory, participants can click a customized external link to start. To track whether participants actually complete the survey and reward them accordingly, `hroot` uses **Completion Links (Callbacks)**.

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
   - **Completed** (`completed`): The participant successfully finished the survey. The slot is finalized (`complete_slot!`), the participant is marked as `participated = true`, and their payment is set to the experiment's default session payout.
   - **Timeout** (`timeout`): Slot reservation expired. The slot is released (`release_slot!`) so other participants can register.
   - **Failed Attention Check** (`failed`): The participant failed validation. Slot is released, payment is set to `0`.
   - **Screened Out** (`screened`): The participant was filtered out. Slot is released, payment set to `0`.
   - **Re-participation Allowed** (`re-participation`): Participant did not complete but is allowed to sign up for other sessions in the same experiment.

## Slot Management & Circuit Breaker

To prevent online studies from running out of control, `hroot` features built-in guardrails:
- **Slot Reservation**: For asynchronous/online sessions, slots are reserved during participation. If a participant exits without completing, the slot is eventually timed out and released.
- **Circuit Breaker**: If `hroot` detects anomalies (like too many failed callbacks or system issues), the built-in circuit breaker triggers automatically. While triggered, no new participants can start the survey (`circuit_breaker_triggered?` returns true), protecting the research budget from automated bots or script errors.
