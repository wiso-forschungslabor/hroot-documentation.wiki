This feature allows detailed auditing and denomination tracking for physical cash drawers kept in the laboratory.

---

## 1. Description

For compliance and fraud prevention, labs must balance cash registers daily. The petty cash module tracks exactly which cash drawer is used, counts the physical starting and ending denominations (bills, coins, and rolls), and logs any deviations between calculated book values and actual cash counts.

---

## 2. Configuration

- Enable **Kassenbuch aktivieren** (`feature_cash_registers`) under **Site Settings -> Finance** (`/admin/options/finance_settings`).
- Configure the allowed **Denominations** list (bills, coins, and roll counts JSON format).
- Set up one or more cash registers (e.g., "Lab Room 1 Register", "Lab Room 2 Register") under *Kassen-Verwaltung*.
- When starting a laboratory day, the experimenter must open the cash register by entering the count of all bills and coins (starting balance).
- At the end of the sessions, they count the physical cash drawer again to close the register (ending balance).
- If the register is configured in the site settings, the system will prevent closing if the deviation exceeds a defined threshold unless a remark is provided.

---

## 3. Typical Use Case

An institute operates two computer labs. Each lab has its own lockable cash box.
- The administrator configures two registers in the Site Settings: "Box Lab A" and "Box Lab B".
- On Tuesday morning, the experimenter opens "Box Lab A" and enters the denominations (e.g. 5x 20€ bills, 10x 10€ bills, and some coins = 205.50€).
- During the day, three sessions are paid out of "Box Lab A", totaling 180€ in payouts.
- In the evening, the experimenter closes the register. The system expects 25.50€ remaining. The experimenter counts the cash drawer and inputs the denominations. If the physical count is exactly 25.50€, the register closes cleanly. If a 10€ bill is missing (e.g. count is 15.50€), the system logs a deviation of -10.00€ and requires the experimenter to write a justification comment before closing.
