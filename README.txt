Washing Center Manager v3.3.33 — Generic branding + editable business name

New installation / no saved businessName:
- Display name defaults to 'Washing Center' throughout app screens and new documents.
- No fixed city, Meerut address or old Radhika business branding in the user-facing app.
- Installed PWA app title: 'Washing Center Manager' with neutral car-wash icon.

Settings -> Business Information:
- Save any business name (2-70 characters). The saved name appears in the Header,
  navigation, About App, Business Info, receipt images/QR codes, salary slips,
  printed reports, customer messages and new export filenames.
- Existing saved custom businessName is preserved. New default applies only if
  no saved name exists. Old generated/downloaded receipts cannot be retroactively changed.
- App launcher title is generic PWA identity, not the editable in-app business name.

IMPORTANT compatibility:
- IndexedDB and local storage keys, Google Drive backup file names,
  schema format, PIN hashing and internal recovery IDs remain unchanged.
  These may still contain legacy 'Radhika' strings internally by design.
- Do NOT clear app/browser data, uninstall, or change GitHub Pages URL.

Installation:
1. Make a verified Full JSON Backup in the existing live app.
2. Replace the six PWA files in the same GitHub Pages deployment.
3. Refresh online and check Settings -> About App says v3.3.33.
4. Confirm existing records, set the business name and regenerate a receipt.
5. On previously installed phones, the home-screen PWA icon/title may require
   an Android shortcut refresh; NEVER uninstall before the backup is verified.


v3.3.33 Employee Management:
- New/Edit form UI corrected, duplicate labels fixed, Add vs Edit descriptions.
- Employee Role and Status (Active/Inactive/Left) with optional leaving date.
- Optional Address, Notes, Emergency Contact and expandable employee profile.
- Live potential monthly salary preview; Salary Effective Month only on Edit.
- Settings: configurable defaults for new employees (does not change existing workers).
- Existing salary history, payments, incentives and backup identifiers preserved.
