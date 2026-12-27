# Phase 8 — eSewa Checkout and Transaction Verification

## Objective

Connect the application to eSewa sandbox checkout while ensuring browser redirects never act as payment proof.

## Checkout API

`POST /api/payments/bookings/{booking_id}/esewa/checkout/` is available to the owning authenticated customer.

The backend verifies approved state and live deadline, uses the server-stored quote, reuses or creates one active attempt, and returns signed eSewa form fields.

## Browser Return Routes

- `/api/payments/esewa/success/`
- `/api/payments/esewa/failure/`

Browser return values are hints only. Django validates signed callback fields and queries eSewa's status API.

## Status Verification

Provider status must match the configured product code, stored transaction UUID, exact decimal amount, and provider status.

No database success or booking confirmation is accepted merely because the browser reaches a success URL.

## Manual Verification

`POST /api/payments/{payment_id}/verify/` allows the owning customer to reconcile a payment. Manual verification is limited to twelve requests per hour per customer.

## Payment History

`GET /api/payments/mine/` returns only the authenticated customer's payment history and related references.

## Provider Failure Behavior

- `COMPLETE` with a full match becomes successful payment.
- `CANCELED` is definitive failure.
- `PENDING`, `NOT_FOUND`, mismatches, timeouts, and transport errors remain unresolved.
- Stale verification cannot downgrade newer terminal state.

## Late Payments

If payment succeeds after cancellation or expiry, the successful payment is preserved and tagged for manual review. The booking is not resurrected and no refund is inferred.

## Public Callback Requirement

Real sandbox testing requires a publicly reachable HTTPS callback. Localhost callbacks are not usable by the external provider. Callback and frontend return URLs must match provider configuration.

## Phase Outcome

Checkout and server-side status reconciliation are implemented, but live sandbox completion and public callback testing remain pending.
