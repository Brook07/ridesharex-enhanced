# Phase 7 — Payment Foundation and Booking-Payment Lifecycle

## Objective

Introduce protected payment-attempt records and separate payment success from booking confirmation.

## Payment Model

Payment attempts preserve exact decimal amounts in NPR and store booking, provider, transaction UUID, amount, currency, status, gateway reference/status, expiry, verification timestamp, and audit timestamps.

Statuses include `PENDING`, `SUCCESS`, `FAILED`, `EXPIRED`, and `VERIFICATION_REQUIRED`.

## Database Integrity

Conditional uniqueness allows historical attempts while limiting a booking to one active attempt and one successful payment. An active attempt is `PENDING` or `VERIFICATION_REQUIRED`.

An additional migration constrains allowed status values and requires `verified_at` for `SUCCESS`.

## Booking and Payment Split

Owner approval:

1. Moves the booking to `approved`.
2. Sets a fifteen-minute payment deadline.
3. Keeps the booking unconfirmed until verified payment succeeds.

## Confirmation Service

`confirm_booking_after_payment()` uses a row-locking transaction and requires successful payment, verification timestamp, quote consistency, open payment window, eligible booking state, and no conflicting rental.

Repeated calls are idempotent through booking/payment state and deduplicated notifications.

## Expiry and Cancellation

Query-time reconciliation expires approved bookings after the payment deadline or pickup boundary and marks active attempts expired.

Cancellation changes active approved-payment attempts to `VERIFICATION_REQUIRED` so successful history remains preserved.

Cancellation does not issue a refund. There is no refund API.

## Signature Foundation

The backend generates ordered eSewa form fields and an HMAC-SHA256/Base64 signature. The merchant key remains server-only.

## Known Signature Issue

The official eSewa published example and an independent standard-library calculation do not agree in the available project evidence. The implementation follows the documented algorithm and field order; live sandbox validation is still required.

## Phase Outcome

Payment state, booking state, expiry, cancellation, integrity constraints, and quote verification are implemented separately and defensively.
