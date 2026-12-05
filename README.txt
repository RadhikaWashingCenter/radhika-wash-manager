Radhika Wash Manager v3.3.26 — Salary Workflow Update

Changed (Salary & Incentives page only):
- Monthly salary summary and Mark Attendance stay at the top.
- Employee Salary Advances follows the summary.
- Salary Slips & Final Payable comes next.
- Salary Paid Register (separate from Daily Incentive) comes next.
- Daily incentive slabs, Incentive Starting Rules, and Service-wise Incentive Settings are grouped at the bottom inside a collapsible Incentive Configuration panel (collapsed by default).
- The panel keeps its open/closed state when the page refreshes from a saved setting within the same app session.

Unchanged:
- All wash records, vehicle-wise filters and reports in Records, default prices, photo gallery support, salary payment/advance calculation, daily incentive rates, attendance rules, backup and restore, and cloud configuration.
- No database or schema migrations. Existing earned/paid amounts are not recalculated by this visual change.

Deployment:
1. Export Full JSON Backup from your currently installed LIVE app first; store the file outside the app.
2. Extract ZIP and replace the six files in your existing GitHub Pages repository.
3. Online refresh the same installed PWA (the shell cache is now v3.3.26).
4. Check Salary page: Month > Advances > Slips > Salary Paid > Incentive Configuration.
5. Open the incentive configuration panel to reach the old three settings.
6. Do not clear app/browser data. Opening downloaded HTML from file:// uses different storage than your installed PWA.

Test Mode: use '?mode=test' on an HTTP origin for a test-only database.
