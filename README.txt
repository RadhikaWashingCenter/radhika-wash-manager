Radhika Wash Manager v3.3.28 — Compact Home Dashboard

Home-only layout update:
- Six KPIs: Today's Washes, Today's Collection, Monthly Washes, Monthly Collection,
  Total Pending Payments, and Estimated Monthly Profit/Loss (sales basis).
- A single prominent New Wash shortcut.
- Exactly the three latest wash entries, with a View all records route.
- Collections over 7 days shown only when expanded.
- Expenses & Profit, Daily Cash Closing, Customers, Wash Queue, Stock,
  Memberships, Reports, Attendance and Salary available under More Business Tools.
- Existing low-stock and live demo-data warnings preserved.

No changes to saved records, salaries, incentives, prices, receipts, reports,
backups, Google Drive configuration, or financial-calculation functions.
The former repeated dashboard KPI sections and the long 'Staff incentives today'
block are no longer rendered on Home; staff information remains on Salary.

Deployment:
1. Export Full JSON Backup from the existing installed live app before updating.
2. Replace the six files in your CURRENT GitHub Pages repository with this zip.
3. Refresh online and verify Home heading v3.3.28.
4. Check New Wash, Records, Salary, and More Business Tools.
5. Do not clear browser/app data; direct file:// HTML may use different storage.

Note: Estimated profit/loss uses month work-date sales minus operating expenses
and estimated payroll; it is NOT cash balance. Monthly collection uses received
payments plus membership/other income.
