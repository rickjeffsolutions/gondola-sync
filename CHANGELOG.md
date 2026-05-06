# CHANGELOG

All notable changes to GondolaSync are documented here.

---

## [2.4.1] - 2026-04-18

- Hotfix for bull wheel torque log entries getting silently dropped when the timestamp crossed midnight — found this because an auditor called me directly, which was a fun Tuesday (#1337)
- Fixed the certification expiry banner not showing up for aerial tramway cables with multi-segment inspection records
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Operator hour tracking now handles split shifts correctly; the old logic was just wrong and I'm not sure how long it's been wrong (#892)
- Redesigned the incident report export so it actually maps to the OSHA 300A layout instead of the vaguely-OSHA-shaped thing we had before
- Added bulk re-certification reminders — you can now flag a whole cable group instead of going one by one through the dashboard
- Performance improvements

---

## [2.3.2] - 2025-11-14

- Patched a race condition in the audit log writer that would occasionally produce duplicate entries when two inspectors submitted torque readings within the same second; honestly surprised this took this long to surface (#441)
- The shoebox import tool (yes, the literal CSV-from-chaos importer) no longer chokes on date formats from Excel's regional settings
- Minor fixes

---

## [2.3.0] - 2025-08-29

- Overhauled the certification dashboard — expiry timelines for haul rope and track rope inspections are now on the same view instead of buried in separate tabs
- Added support for multi-operator lift configurations; the old data model just kind of assumed one operator per lift which, in retrospect, was a bad assumption
- Improved PDF generation for inspection packets; the old renderer was doing something cursed with page breaks on long torque log tables (#788)
- Performance improvements on initial load for resorts with more than a few years of historical data