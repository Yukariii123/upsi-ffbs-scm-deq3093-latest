# System Test Cases & Results — UPSI FFBS (v1.0.0)
- **CI ID:** `CI-TST-PLN-011`
- **Owner:** QA Lead (Nurliyana Syamimi binti Othman)

| Test ID | Requirement / CR | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-FR1 | FR1 Login / Logout | Valid credentials authenticate; invalid rejected | Verified | Pass |
| TC-FR2 | FR2 Create Booking | Booking saved with Pending status | Verified | Pass |
| TC-FR3 | FR3 Update Booking | Pending booking editable by owner | Verified | Pass |
| TC-FR4 | FR4 Delete Booking | Pending booking cancellable by owner | Verified | Pass |
| TC-FR5 | FR5 Admin Approval & Rule 7 | Approved/Rejected bookings locked from edits | Verified | Pass |
| TC-CR01 | CR-001 Hotfix | Trims spaces, preserves password case-sensitivity | Verified (PR #2) | Pass |
| TC-CR02 | CR-002 QR Slip | Client-side QR rendered inside `#recordModal` | Verified (PR #3) | Pass |
| TC-CR03 | CR-003 Debounce | 250ms search debounce (<100ms UI lag) | Verified (PR #4) | Pass |
