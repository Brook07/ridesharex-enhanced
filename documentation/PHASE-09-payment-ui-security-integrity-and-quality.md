# Phase 9 — Payment UI, Security, Integrity, and Quality

## Objective

Integrate payment state into React dashboards and review security, integrity, and test evidence.

## Customer Payment UI

`frontend/src/pages/CustomerHub.jsx` displays approved bookings awaiting payment, deadlines, attempt state, manual verification, payment history, and signed checkout submission.

A checkout button appears only for a live approved window and an absent or terminal attempt. URL query parameters trigger refresh only; they never mark payment successful.

## Owner Payment UI

The owner portal separates pending approval, awaiting customer payment, paid active rentals, upcoming confirmed rentals, and history.

Owners see payment status, amount, deadline, and reference. They have no payment mutation or manual-confirm endpoint.

## Security Controls

- Customer ownership is checked.
- Booking approval and deadline are checked.
- Server quote and exact amount are checked.
- UUID, product code, and signed callback fields are checked.
- Provider status is queried directly.
- External HTTP calls do not occur while database row locks are held.
- Verification is rate-limited per customer.
- Database constraints protect active/successful attempt counts and status values.
- Django rejects the development fallback secret in production mode.

## Callback Integrity

Callback parsing accepts valid comma-grouped numeric examples and compares the exact decimal amount with the server quote.

## Migration Integrity

Before applying `payments.0002_payment_integrity_checks` to populated data, verify that no `SUCCESS` payment lacks `verified_at`. Historical unresolved records must be reconciled rather than silently rewritten.

## Test Evidence

Available evidence includes database-free signature tests, focused frontend Vitest suites, frontend production build validation, Python syntax validation, migration review, and lint reporting.

Backend database/API tests could not be completed when PostgreSQL/test-database setup was unavailable.

## Phase Outcome

UI status is separated from provider truth and includes payment-specific integrity and access controls. Live provider and database concurrency verification remain required.
