# System Design Document (SDD), Architecture, ERD & UML — UPSI FFBS (v1.0.0)
- **CI IDs:** `CI-DES-ARC-002`, `CI-DES-ERD-003`, `CI-DES-UML-004`
- **Owner:** System / Security Architect (Muhammad Aiman Hafiz bin Rosli)

## System Architecture
- **Three-Tier System Library:** Dynamic (`feature/*`, `hotfix/*`), Controlled (`develop`), Static (`main`).
- **Application Stack:** PHP CodeIgniter 4 + MySQL (`users`, `facilities`, `facility_bookings`) alongside the HTML/JS prototype (`docs/old_website/upsi_faculty_booking_portal.html`).
- **Core Entities (ERD):** `users (user_id, username, role)`, `facilities (facility_id, code, name, capacity)`, `facility_bookings (booking_id, user_id, facility_id, date, time_slot, status)`.
- **UML Use Cases:** Login/Logout (FR1), Create Booking (FR2), Update/Delete Pending Booking (FR3–FR4), Admin Approval & Rule 7 Record Locking (FR5).
