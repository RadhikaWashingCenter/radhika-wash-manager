Radhika Wash Manager v3.3.23 - Editable Default Prices + Bike/Scooty

Deploy the six ZIP contents into the EXISTING GitHub Pages directory/repository.
Do not upload this ZIP itself as a single file. Replace index.html, sw.js,
manifest.webmanifest, icons, README.txt. Refresh while online once after upload.

WHAT'S NEW
- Change Small, Medium, Large Car default prices from Business Info or Settings.
- Bike and Scooty added under Custom Vehicle dropdown; editable defaults (₹50 each initially).
- Selecting Bike/Scooty auto-fills the current default; other custom vehicle types still use manual pricing.
- New Wash, returning customers, existing-vehicle selection, Business Info and WhatsApp price text use saved current defaults.
- Each individual wash Base Service Price remains independently editable.
- Saved prices included in Full JSON and existing Drive backup settings.
- Old records, customer payments, workers' incentives, receipts and their prices are untouched.

BEFORE DEPLOY
1. Export Full JSON Backup from live app and store it outside phone browser storage.
2. Back up your current GitHub repo files.
3. Copy all six ZIP files into the existing project, then open online and refresh.
4. Check version v3.3.23 and change defaults using Business Info or Drive & Settings.
5. Test a Bike/Scooty entry in Test Mode before use with real payments.

TESTS
- 37 isolated pricing/validation/source checks passed; JavaScript parse check passed.
- In-browser navigation was unavailable in the testing environment, so actual Android PWA/Google Drive syncing not verified.
- The Custom Vehicle worker incentive remains independent of Car Incentive Slab Count.
