Radhika Wash Manager v3.3.25 — Clean Home Dashboard

Changed:
- Removed the Vehicle-wise Wash Summary panel from Home Dashboard.
- Home retains its existing overall KPIs, navigation shortcuts, and other business features.
- Records retains Vehicle Category filter, Vehicle-wise Income report, detailed wash list, and Category CSV export from v3.3.24.
- No changes to saved wash records, payment data, salary, incentives, prices or category calculations.

Deployment:
1. In the currently installed app, export Full JSON Backup and retain an external copy.
2. Extract this ZIP and replace the six files in your existing GitHub Pages PWA repository.
3. Connect to the internet and refresh/reopen the PWA to receive updated cache v3.3.25.
4. Confirm the Home summary panel is gone and Records still shows category reports.
5. Do not clear browser/app storage; doing so can remove locally stored business records.

Note: The HTML file alone works as a local standalone app but local-file storage is separate from the installed PWA origin. Use the same existing PWA URL for real work.
