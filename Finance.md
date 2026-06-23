*   [Currency System & Payment Types (Währungen & Zahlarten)](#1-currency-system--payment-types-waehrungen--zahlarten)
*   [Cash Advances (Vorschüsse)](#2-cash-advances-vorschuesse)
*   [Cash Registers & Petty Cash (Barkasse)](#3-cash-registers--petty-cash-barkasse)
*   [Kimai Financial Integration (Kimai-Finanzintegration)](#4-kimai-financial-integration-kimai-finanzintegration)
*   [Banking & Payout Workflows (Bankdaten & Auszahlungs-Workflows)](#5-banking--payout-workflows-bankdaten--auszahlungs-workflows)
*   [Course Credits & VP-Stunden (Subject Pools & Cohorts)](#6-course-credits--vp-stunden-subject-pools--cohorts)

---

## 1. Currency System & Payment Types (Währungen & Zahlarten)

hroot supports custom **Payment Types (Zahlarten)** that define how participants are compensated:
- **Multi-Currency Support**: Different payment types can use different currencies and symbols (e.g. €, $, £, or points). Budgets and cash registers also support these adjustable currencies, allowing accounting in different currencies across experiments.
- **Form Fields Tooltips**: Explanatory tooltips in the payment type forms guide administrators on the impact and purpose of each configuration field.
- **Donation Payment Type**: Experiments and sessions can configure default donation payment modes. If selected, participants can choose to donate their rewards directly.
- **Voucher Pools (Gutscheine)**: Payment types can be linked to automation pools that automatically issue voucher codes upon successful participation.

---

## 2. Cash Advances (Vorschüsse)

For experiments requiring cash payments, administrators or experimenters can request cash advances before sessions take place:
- **Advance Request**: Experimenters can submit advance requests for scheduled sessions.
- **Payout & Settlement**: Payouts are made to the experimenter, who conducts the session and pays participants in cash. After the session, the experimenter settles the advance (balancing paid amounts, returned cash, and deviations).
- **Dashboard Widget**: The central dashboard includes a widget showing **unprocessed sessions (nicht verarbeitete Sessions)** for which cash advances are outstanding, notifying administrators of pending settlements.

---

## 3. Cash Registers & Petty Cash (Barkasse)

The **Cash Registers** module allows tracking physical cash transactions in the lab:
- **Multiple Cash Registers**: Administrators can manage and configure multiple cash registers in the global Site Settings (e.g. "Lab A Cash Register", "Lab B Cash Register").
- **Denominations Tracking (Stückelung)**: Standard bill (Scheine), coin (Münzen), and roll (Rollen) values can be customized in the Site Settings. During opening or closing, experimenters enter counts of each denomination to calculate the exact start and end balance.
- **Deviation Logs**: Discrepancies between the computed cash balance (based on recorded participant payouts) and the actual physical count are logged and flagged as deviations.

---

## 4. Kimai Financial Integration (Kimai-Finanzintegration)

hroot integrates with Kimai to sync budget and expense tracking:
- **Budget Sync**: Experiment budgets configured in hroot can be synced with corresponding projects in Kimai, ensuring financial consistency.
- **Expense Tracking**: Payout amounts and participant hours from session reports can be synced directly to Kimai as expenses or timesheet entries under the respective projects.

---

## 5. Banking & Payout Workflows (Bankdaten & Auszahlungs-Workflows)

For cashless payouts, hroot provides a secure bank transfer workflow:
- **Activation/Deactivation**: The bank data collection fields (IBAN, BIC, Bank Name) can be enabled or disabled globally in the site configuration.
- **Mandatory Requirements**: Bank data entry is optional by default, but can be configured as **mandatory** for participants enrolled in specific Subject Pools (e.g. payout pools requiring bank transfers).
- **SEPA Export**: Administrators can export pending payouts from the queue as SEPA XML files or other banking formats. These files can be uploaded directly to the bank's portal to execute bulk wire transfers to participants.

---

## 6. Course Credits & VP-Stunden (Subject Pools & Cohorts)

For academic labs where students collect research participation credits (VP-Stunden):
- **Credit Currencies**: You can define custom credit types (e.g., symbol "VP", "VP-Stunden", or "Credits").
- **Individual Goals**: Participants can be assigned a target credit goal (e.g. 4.0 VP-Hours) via user payment type goals.
- **Cohort Management**: Participants in a subject pool can be grouped into Cohorts (e.g. "WS 2026/27 Intro to Psychology").
- **Exporting Cohort Credits**: From the main user list, administrators can filter by cohort and export a credit summary listing all accumulated credits per student.
