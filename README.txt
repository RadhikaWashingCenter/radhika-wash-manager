Radhika Wash Manager v3.3.24 — Vehicle Category Reports

New:
- Home > Vehicle-wise Wash Summary: Today / This Month / All Time.
- Separate counts: Cars, Bikes, Scooty, Tractor, Tractor + Trolley, Bus, Truck, Other Vehicles, Unclassified.
- Billed wash sales, collected to date and pending payments, separated by vehicle group.
- Tap home category cards to filter Records for the same period.
- Records > Vehicle Category filter, comparative category-wise income table, and CSV export.
- Historical Custom Vehicle entries with unknown type remain Unclassified; no guesses or back-filling.
- Read-only reporting: does not alter saved entries, worker incentives, payment history or salary.

Accounting:
- Counts use wash date, collected is linked payments RECEIVED TO DATE (could be paid after wash date).
- Membership sales and other income are NOT allocated to individual wash categories; see Finance.

Installation:
- First export Full JSON Backup; keep a separate copy.
- Replace all six GitHub Pages files with the contents of this ZIP, on the existing app site.
- After deploy, refresh with internet available; service worker replaces the old app cache.
- Test on the actual Android phone (HTML and PWA); no device-side data migration required.
