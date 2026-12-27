# Phase 10 — Testing, Deployment Readiness, and Screenshots

## Objective

Record verification evidence honestly, define release prerequisites, and organize visual documentation.

## Verification Summary

| Area | Evidence or status |
| --- | --- |
| Django source | Configuration/source checks exist; later migrations and tests require a usable PostgreSQL environment. |
| Migrations | Payment and booking migration review exists; payment integrity migration needs live database validation. |
| Frontend build | Vite production build completed. |
| Frontend tests | Focused Vitest suites passed across booking, payment, location, and owner/customer UI areas. |
| Backend tests | Source suites exist but full execution was blocked by PostgreSQL/test-database availability or privileges. |
| eSewa | No real sandbox checkout or public callback was completed. |
| Location discovery | Database-free and focused UI checks passed; live map tiles, external directions, and mobile rendering require browser verification. |
| Authentication delivery | Google and Gmail require real external configuration and delivery tests. |

## Known Limitations

- Locking code does not prove PostgreSQL concurrency behavior was tested.
- Source tests do not prove external Gmail or Google delivery.
- eSewa implementation is not sandbox-validated until a real signed transaction and callback/status check are completed.
- Screenshots document UI state but do not prove every provider or responsive viewport.

## Deployment Prerequisites

### Backend

- Set production secret and host settings.
- Configure PostgreSQL credentials and restricted roles.
- Configure CORS/CSRF origins.
- Set Gmail, Google, geocoding, Redis, and eSewa values as needed.
- Inspect existing successful payments before applying integrity constraints.
- Run Django checks and the full backend suite.
- Use a test role with `CREATEDB`, not superuser privileges.
- Add scheduled or worker-based expiry reconciliation if API-triggered reconciliation is insufficient.

### Frontend

- Set `VITE_GOOGLE_CLIENT_ID` if Google sign-in is enabled.
- Configure production API routing and allowed API origin.
- Configure OpenStreetMap tile URL and attribution.
- Build with `npm run build` and serve over HTTPS.

### eSewa

- Use sandbox credentials during development.
- Configure public HTTPS callback URLs.
- Keep merchant secret server-only.
- Test success, failure, cancellation, pending, timeout, mismatched amount, duplicate callback, and late/cancelled scenarios.

## UI Screenshots

| Screenshot | Description | File |
| --- | --- | --- |
| Landing page | Public RideShareX landing page | [landing.png](ss/landing.png) |
| Vehicle marketplace | Public vehicle discovery | [vehicles.png](ss/vehicles.png) |
| Sign in | Sign-in screen | [signin.png](ss/signin.png) |
| Sign up | Account registration screen | [signup.png](ss/signup.png) |
| Forgot password | Password-reset request screen | [forgot-password.png](ss/forgot-password.png) |
| Customer profile | Authenticated customer profile | [customer-profile.png](ss/customer-profile.png) |
| Shop-owner profile | Authenticated owner/business profile | [shop-owner-profile.png](ss/shop-owner-profile.png) |
| Manage vehicles | Owner fleet inventory | [manage-vehicles.png](ss/manage-vehicles.png) |
| Add vehicle | Owner vehicle creation form | [add-vehicle.png](ss/add-vehicle.png) |

## Final Status

The repository contains source for authentication, shop approval, vehicle marketplace, location discovery, bookings, notifications, payment-attempt lifecycle, eSewa checkout, and role-aware UI.

Production or sandbox-complete claims require a live PostgreSQL test environment, complete backend suite, Gmail and Google delivery tests, real eSewa sandbox transaction, public callback deployment, migration validation, and live map browser verification.
