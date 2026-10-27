This feature allows compensating participants using different currencies, credit types, or points, depending on the study requirements.

---

## 1. Description

hroot supports defining custom **Payment Types**. Each payment type is linked to a specific currency code and symbol. System budgets and session layouts adapt dynamically to the selected currency.

---

## 2. Configuration

- Navigate to **Site Settings -> Payment Types** (`/admin/options/payment_types` under *Finance*).
- Create a new payment type and configure:
  - **Name Translations**: e.g., "Standard Payout" or "Credit Points".
  - **Category**: Set whether it is cash (`cash`), bank transfer (`bank`), credit-based (`credits`), or voucher-based (`voucher`).
  - **Accumulation Mode**: Direct payout per session (`direct_payout`) or accumulate in account (`accumulate_in_account`).
  - **Unit / Symbol**: e.g., `€`, `$`, or `VP` (Subject participation credit hours). Monetary amounts use standard 2-decimal formatting; credit points support decimal increments.
  - **Default Goal**: Default participation credit goal (e.g. `6.00` VP-hours).
  - **Minimum Payout Threshold**: Minimum accumulated amount required before a user can submit a payout request.

---

## 3. Typical Use Case

A research institute conducts two types of studies:
1. A laboratory decision-making experiment paying participants real cash (using the payment type "Euro Payout" with symbol `€`).
2. A student-only study where psychology students receive course credits (using the payment type "VP-Stunden" with symbol `VP`). Both are managed within the same system without interference.
