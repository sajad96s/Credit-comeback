# Credit Comeback: known issues

No bug reports are recorded in the repo and no pull requests are open (2026-12-03). The app loads without JavaScript errors in a smoke check.

## Risks and limitations

- **No automated tests.** The report parser is regex-heavy and easy to break; letter text has legal wording that should not change by accident.
- **Data lives in one browser's `localStorage`.** Clearing site data or deleting the Home Screen app erases it. Backups are manual (Learn → Backup → Save backup file), and restoring replaces all current data.
- **No web app manifest;** Home Screen install relies on Apple meta tags.
- **Report reading is heuristic** and tuned to the layouts the owner tested (Equifax, Experian, TransUnion). Other layouts may be misread; the item form can be corrected.
- **Not legal advice.** The app says so; keep the disclaimer.

## Cannot be verified from the repo

- Where the app is hosted and whether it serves the latest `main`.
