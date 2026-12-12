Washing Center Manager v3.3.34 - Employee & Attendance UX Update

New in v3.3.34:
- Employees: compact cards with Role, Status, current Basic Salary, monthly assigned washes,
  Incentive Payout; tap View Employee Details to see bonus rates, contact/address,
  work notes, salary-rate history count and Delete Unused Employee.
- Mark as Left / Rejoin: archived worker history is retained. Archive blocks if
  earned salary would fall below previous payments for the current month.
- Attendance: compact daily worker rows and clear 5-status counts for selected date.
- Monthly calendar: horizontally scrollable with sticky employee name column.
- Settings -> Attendance & Leave Rules: editable paid-leave allowance (default 4),
  reference working days (default 26), and configurable assignment eligibility.
- Owner overrides for Absent/Paid Leave: OFF by default, explicit confirmation
  for each new assignment if enabled; never auto-select override-only workers.
- Salary Impact Preview: illustrative base salary deduction for marked Absent,
  half-day and excess paid leave. No automatic salary deduction or changes to paid
  or earned incentives. Salary owner approval is still required.
- Existing saved wash assignments and paid wages remain unchanged.

Earlier v3.3.33 Employee features remain: optional address, notes, emergency contact,
role, status, new-worker salary defaults, safe salary history and Add/Edit form.

Existing local data/Drive compatibility:
- IndexedDB, local-storage and Google Drive internal identifiers are unchanged.
- Previous records, salary history, saved incentive/payment amounts and business
  name should be retained; verify after deploying.
- App display defaults to Washing Center unless the business has saved its own name.

Install: export and verify a Full JSON Backup, then replace all SIX files in the
SAME GitHub Pages repo. Refresh online. Do not clear browser storage or uninstall.
Test: in Test Mode, check attendance rules, assignment warnings and Salary preview.
Actual Android install and Google Drive cloud sync require separate device testing.


v3.3.35 NOTES VISIBILITY FIX
- Saved Wash Notes now appear in expanded Records cards.
- Saved Salary Advance notes now appear under the Worker in the advance history table.
- No storage migration, salary/incentive/payment calculation changes or automatic note editing.
- Back up Live records before installing.


v3.3.36 NOTES HISTORY VISIBILITY
- Salary Paid Register: show saved salary payment note.
- Customer Payments/Refunds: show payment note or refund reason.
- Stock Transaction History: show saved buy/use note.
- Recent Cash Closings + Reconciliation Audit: show saved closing note.
- Notes display is private/internal, escaped, and hidden if empty.
- Existing source data, calculations and stable storage keys remain unchanged.
- Take Full JSON Backup before deploying.
