# Finding Duplicate Users

In `hroot`, administrators can identify and manage duplicate participant profiles using built-in duplicate detection rules. This helps prevent participants from creating multiple accounts to bypass recruitment limits or restrictions.

---

## 1. Where to Access Duplicate Search

There are two primary locations in `hroot` to manage duplicates:
1.  **Duplicate Accounts Tab:** Navigate to **Site Settings > Duplicate Accounts (Doubletten-Prüfung)** in the administration menu. This displays a list of active accounts matching the primary duplicate parameters.
2.  **User Search Filters:** Go to **User Management (Teilnehmerverwaltung)**. In the filter sidebar under the **Duplicates (Doubletten)** section, check the respective options to filter the user list directly.

---

## 2. Types of Duplicate Checks

The system performs two distinct automated matching queries:

### Match Type A: Identical First & Last Names (`duplicates`)
*   **Query Condition:** Matches accounts where the **First Name** AND the **Last Name** are exactly identical (`firstname` and `lastname`).
*   **Use Case:** Catching simple re-registrations under the same name but using a different email address.

### Match Type B: Identical Last Name & Date of Birth (`duplicates_birthdate`)
*   **Query Condition:** Matches accounts where the **Last Name** AND the **Date of Birth** (custom birthday) are exactly identical (`lastname` and `custom_birthday`).
*   **Use Case:** Catching users who register with a slightly different first name (e.g., "John" vs. "Johnny" or "Jon") but share the same family name and birth date.

---

## 3. Managing Duplicate Accounts

When duplicates are listed:
*   **Displayed Fields:** The interface shows the role, email address, course of study, number of no-shows (#N), number of participations (#P), and the registration date.
*   **Exclusion:** Users who are marked as deleted (anonymized/inactive) are automatically excluded from the duplicate search queries.
*   **Resolution:** Administrators can click through to the individual profiles to merge or delete duplicate entries as needed.
 