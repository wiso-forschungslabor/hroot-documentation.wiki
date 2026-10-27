This feature handles cashless payouts via bank transfers, collecting participant bank details securely and processing payout requests.

---

## 1. Description

For security and convenience, many laboratories transfer rewards directly to participants' bank accounts. hroot securely collects bank credentials (IBAN/BIC), restricts access to authorized financial personnel, and facilitates bulk payouts and exports.

---

## 2. Configuration

- **Enable Bank Data Collection**: In **Site Settings -> Finance** (`/admin/options/finance_settings`), check **Banking-Daten erfassen** (`feature_banking`) and optionally enable **BIC abfragen** (`ask_bic`) and **Banknamen abfragen** (`ask_bank`).
- **Enforce per Pool**: In **Site Settings -> Participant Pools** (`/admin/options/pools`), check **Auszahlungsdaten (IBAN/BIC) erforderlich** (`requires_banking`) for pools that require bank details for study participation.
- **Privacy & Permissions**: Bank details (`IBAN`, `BIC`, `Bank Name`, `Account Holder`) are protected and only visible to administrators with the `banking_admin` role. Standard admins and experimenters cannot see participant bank details.
- **Payout Processing**: 
  - If a payment type is configured for account accumulation, participants can submit payout requests from their dashboard once the balance reaches the minimum payout threshold.
  - Financial administrators review and approve requests under **Site Settings -> Payout Requests** (`/admin/options/payout_requests`).
  - Data can be exported using customized banking export profiles under **Site Settings -> Exports & Reports** (`/admin/options/export_profiles`).

---

## 3. Typical Use Case

A university lab operates cashless payouts:
- Banking data collection is enabled and a subject pool named "Paid Online Studies" is configured with `requires_banking=true`.
- A participant registering for this pool provides their IBAN and account holder name.
- After completing sessions, earnings accumulate in the participant's account or are recorded per session.
- The participant submits a payout request via their profile dashboard.
- The Banking-Administrator goes to **Site Settings -> Payout Requests**, reviews the pending transfers, marks them as processed, and downloads the export file to execute the wire transfers via the university banking portal.
