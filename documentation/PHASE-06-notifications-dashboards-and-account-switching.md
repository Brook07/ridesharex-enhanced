# Phase 6 — Notifications, Dashboards, and Account Switching

## Objective

Surface booking activity, payment-required actions, account information, and account switching in customer and shop-owner interfaces.

## Persisted Notifications

Booking events create recipient-specific records for the relevant customer or owner. Event types include request, approval, rejection, cancellation, payment expiry, and completion activity.

Notification routes return only the user's records and only permit owned notifications to be marked read.

## Email Notifications

Booking events attempt to send a Django email through the configured mail backend. Delivery is best-effort and is not treated as proof of booking or payment success.

## Notification Bell

The reusable bell:

- Loads unread counts
- Refreshes periodically and on window focus
- Marks notifications read
- Routes to relevant booking activity
- Shows loading, empty, and error states

The implementation uses polling, not websocket or push delivery.

## Customer Dashboard

The customer dashboard includes counts, upcoming rentals, booking history/detail, cancellation, awaiting-payment state, notifications, and payment history.

## Owner Dashboard

The owner dashboard separates pending approval, awaiting customer payment, active rentals, upcoming paid rentals, and history.

## Account Switching

Switch-account requests server logout, clears React session state, and opens sign-in. The in-memory access token is cleared after logout or reload.

## Phase Outcome

Operational state is exposed through notifications and role-aware dashboards rather than requiring users to inspect raw APIs.
