# Release Notes - UPSI Faculty Facility Booking System (FFBS)

## v1.0.0 (Product Baseline)
- Features: login/logout (FR1), create booking (FR2), update and delete pending booking (FR3, FR4), admin approval with Rule 7 record locking (FR5).
- Database: migrations and seeder for users, facilities, bookings.
- Tests: TC-FR1 to TC-FR5 passed (`docs/testing/FFBS_Test_Cases.md`).

## v1.1.0 (Change Control Release)
- **CR-001:** Login trims trailing/leading spaces while keeping passwords case-sensitive (PR #2, hotfix).
- **CR-002:** Dynamic client-side QR code embedded in requisition slip modal `#recordModal` (PR #3).
- **CR-003:** 250ms input debouncing for table search optimization + GitHub Actions CI workflow (PR #4).
- **CR-004:** Real-time cross-faculty conflict detection engine rejected/deferred to v2.0.0 (retained permanently in CSA log, Issue #5).
- Tests: TC-CR01 to TC-CR03 passed; `UPSI FFBS CI Pipeline` green on `develop` and `main`.
