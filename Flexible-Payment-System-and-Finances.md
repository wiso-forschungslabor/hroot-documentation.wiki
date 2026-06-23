# Flexible Payment System and Finances

This page describes the **Flexible Payment and Finance System** in `hroot`, which allows managing experimenter budgets, handling cash transactions (Barkasse), configuring different payment/currency types, and managing participant payout requests.

> [!NOTE]
> All finance features (including Cash Registers, Banking exports, and Payout Advances) can be selectively enabled or disabled in the **Finance Settings** under Site Settings.

---

## 1. Currency System & Payment Types (Zahlarten)

`hroot` supports custom **Payment Types (Zahlarten)** that define how participants are compensated:
- **Multi-Currency Support**: Different payment types can use different currencies and symbols (e.g. €, $, £, or points). Budgets and cash registers/cashboxes also support these adjustable currencies, allowing accounting in different currencies across experiments.
- **Form Fields Tooltips**: Explanatory tooltips have been added to the payment type creation and edit form fields to guide administrators on the impact and purpose of each configuration field.
- **Donation Payment Type**: Experiments and sessions can configure default donation payment modes. If selected, participants can choose to donate their rewards directly.
- **Voucher Pools (Gutscheine)**: Payment types can be linked to automation pools that automatically issue voucher codes upon successful participation.

---

## 2. Cash Registers (Barkasse / Cash Boxes)

The **Cash Registers** module allows tracking physical cash transactions in the lab.
- **Cash Boxes**: Administrative settings allow defining multiple cash boxes (e.g., "Lab A Register", "Mobile Register").
- **Denominations Tracking**: System parameters allow configuring standard bill (Scheine), coin (Münzen), and roll (Rollen) values for quick cash verification.
- **Transactions log**: Transactions can be recorded directly against sessions, tracking deposits, payouts, and adjustments, with full audit trail history.

---

## 3. Budget Management (Budgets)

Budgets allow tracking research grants and checking financial limits before sessions run.
- **Allocation**: Budgets are created with a set amount and allocated to specific sessions. The system validates that the session's estimated payouts do not exceed the remaining budget limit.
- **Approval Workflow**: Budgets can be approved, activated, closed, or reopened.
- **Invoice Exports**: The interface provides dedicated exports for financial departments:
  - **Internal Export**: For university internal accounting.
  - **External Export**: For third-party funded projects.
  - **Invoice Export**: Excel/CSV summaries of session-allocated expenses.

---

## 4. Banking & Participant Payout Workflow

For cashless labs, `hroot` provides a secure participant bank transfer queue:
- **Banking details**: Participants can input their bank details (IBAN, BIC, and Bank name) securely in their profile (`account/banking`).
- **Validation**: IBANs are verified automatically using a built-in `IbanValidator`, and BICs are validated against official SWIFT formats. Spaces are stripped and inputs are capitalized automatically on save.
- **Pool-based Requirements**: Entering banking details is optional by default, but becomes **mandatory** for participants if they are enrolled in any Subject Pool that is configured with the `requires_banking` attribute (e.g. payout-only pools).
- **Payout Request Dashboard**: Participants can request payout of their earned rewards through their dashboard.
- **SEPA Export (Banking / Star Banking)**: Admins can export the payout queue directly as SEPA XML files or specialized banking transfer formats to execute bulk bank transfers.

---

## 5. Course Credits & VP-Stunden (Subject Pools & Cohorts)

For academic labs where students are required to collect research participation credits (VP-Stunden or Course Credits), `hroot` integrates payment types with cohort tracking:
- **Credit Currencies**: You can define custom currencies/payment types for credits (e.g. symbol "VP", "VP-Stunden" or "Credits").
- **Individual Goals**: Participants can be assigned a target goal of credits they need to collect (e.g. 4.0 VP-Hours) via user payment type goals.
- **Cohort Management**: Participants in a subject pool can be grouped into **Cohorts** (e.g., "WS 2026/27 Intro to Economics").
- **Exporting Cohort Credits**: From the main user management dashboard (`users/index`), admins can filter participants by a specific cohort and export a credit summary. This export lists the total accumulated credits for each student, allowing coordinators to easily check who has completed their requirements.

