# 🚗 RideShareX V2

### A vehicle rental marketplace for customers and local rental businesses

[![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Django REST Framework](https://img.shields.io/badge/Django_REST-A30000?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)](https://leafletjs.com/)

RideShareX connects customers with rental shops and their vehicle fleets. Customers can find vehicles, check availability, send booking requests, and follow payment status. Rental businesses can apply to join, manage their listings, and respond to bookings. Administrators review shop applications.

The current V2 is built with Django REST Framework, React, and PostgreSQL. It replaces the older MERN-based prototype described in earlier project material.

**Project focus:** vehicle discovery · rental-shop operations · booking lifecycle · location discovery · payment verification

---

## 📸 Screenshots

| Landing page | Vehicle marketplace |
| --- | --- |
| ![RideShareX landing page](documentation/ss/landing.png) | ![RideShareX vehicle marketplace](documentation/ss/vehicles.png) |

| Sign in | Create an account |
| --- | --- |
| ![RideShareX sign-in page](documentation/ss/signin.png) | ![RideShareX sign-up page](documentation/ss/signup.png) |

| Forgot password | Customer profile |
| --- | --- |
| ![RideShareX password reset](documentation/ss/forgot-password.png) | ![RideShareX customer profile](documentation/ss/customer-profile.png) |

| Shop-owner profile | Manage vehicles |
| --- | --- |
| ![RideShareX shop-owner profile](documentation/ss/shop-owner-profile.png) | ![RideShareX manage vehicles](documentation/ss/manage-vehicles.png) |

| Add vehicle | |
| --- | --- |
| ![RideShareX add vehicle](documentation/ss/add-vehicle.png) | |

For complete project architecture and implementation information, use the [ten-phase documentation index](documentation/README.md).

## ✨ Features

### Customer experience

- Browse active vehicles from approved rental shops.
- Search and filter by vehicle details, category, price, and availability.
- Explore rental shops on a map, view shop details, and open directions.
- Use browser location or search for an address to find nearby options. Customer coordinates are temporary marketplace state and are not saved to the account.
- Check availability for a requested time range and create a booking request.
- Track booking status, notifications, payment status, and payment history.
- Start eSewa sandbox checkout for an owner-approved booking.

### Rental-shop operations

- Apply to register a rental shop and submit business details and supporting documentation.
- Set or update a shop location and manage vehicle listings, specifications, and images.
- Review, accept, or reject customer booking requests.
- See booking and shop notifications and track bookings awaiting payment or already paid.
- Shop-owner access to listing and booking operations is controlled by account and shop approval state.

### Accounts and administration

- Register and sign in with email and password; email OTP is used for registration and password reset flows.
- Google sign-in and Google registration are available when OAuth is configured.
- Access and refresh tokens are used for API authentication.
- Staff users can review rental-shop applications and approve or reject them.

## 🔁 Booking and payment flow

1. A customer submits a booking request for a vehicle and date range.
2. The shop owner accepts or rejects the request. Acceptance moves it to **approved — awaiting payment** and opens a separate 15-minute payment window.
3. The customer starts eSewa ePay checkout in sandbox mode.
4. A browser return alone does not confirm payment. Django checks the signed gateway response and verifies the transaction status directly with eSewa.
5. The booking is confirmed only when a matching successful payment has been verified by the backend.

Booking and payment statuses are stored separately. Expired or cancelled bookings release their dates. Cancellation does not issue a refund; refunds are not implemented. Expiry reconciliation currently runs when booking APIs are accessed, and there is no background scheduler configured.

## 🧰 Technology

| Area | Tools |
| --- | --- |
| Frontend | React 19, Vite, JavaScript, CSS, React Testing Library, Vitest |
| Backend | Python, Django, Django REST Framework, Simple JWT |
| Database | PostgreSQL |
| Authentication | Django authentication, email OTP over Gmail SMTP, Google OAuth 2.0 |
| Maps | Leaflet, React Leaflet, OpenStreetMap tiles, configurable geocoding endpoints |
| Payments | eSewa ePay Web Checkout integration foundation for sandbox |

## 🏗️ Repository layout

```text
RideShareX-V2/
├── backend/
│   ├── apps/
│   │   ├── accounts/       # Authentication, rental shops, shop notifications, geocoding
│   │   ├── bookings/       # Booking lifecycle and booking notifications
│   │   ├── payments/       # eSewa checkout and payment verification/history
│   │   ├── reviews/        # Placeholder app; reviews are not implemented
│   │   └── vehicles/       # Vehicle listings, images, discovery and availability
│   ├── config/             # Django settings and root URL configuration
│   ├── .env.example        # Backend environment variable template
│   ├── manage.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/     # Maps, shop location tools and notifications
│   │   ├── pages/          # Marketplace, customer, shop and booking screens
│   │   ├── App.jsx         # Application shell and authentication state
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
└── documentation/          # Project history, feature guides and screenshots
```

## 🚀 Run locally

### Requirements

- Python and `pip`
- Node.js and npm
- PostgreSQL

### 1. Configure the backend

From the repository root:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`.

Copy `backend/.env.example` to `backend/.env` and set the PostgreSQL database values. Configure Gmail and Google OAuth if you want those features locally. Keep credentials out of Git.

Create the configured PostgreSQL database and user, then run:

```bash
python manage.py migrate
python manage.py runserver
```

The Django API is available at `http://127.0.0.1:8000`.

### 2. Configure and start the frontend

In a second terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Vite serves the frontend at `http://localhost:5173` and proxies `/api` requests to Django at `http://127.0.0.1:8000`. Google sign-in requires `VITE_GOOGLE_CLIENT_ID` in the frontend environment. The email/password flows remain available without it.

For local eSewa work, use sandbox credentials only. eSewa must be able to reach the configured public HTTPS callback URL, which generally means using a public tunnel during local development. Keep the eSewa signing secret in the backend environment.

## ⚙️ Environment configuration

The backend reads `backend/.env` and then `backend/.env.local`; process environment variables take precedence. See [`backend/.env.example`](backend/.env.example) for the complete template. The frontend uses Vite environment variables, which must use the `VITE_` prefix to be exposed to browser code.

| Variable(s) | Used for |
| --- | --- |
| `DJANGO_SECRET_KEY` or `SECRET_KEY` | Django signing key |
| `DEBUG`, `ALLOWED_HOSTS` | Django runtime and host configuration |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | PostgreSQL connection |
| `CORS_ALLOWED_ORIGINS` | Allowed browser origins and trusted CSRF origins |
| `GOOGLE_OAUTH_CLIENT_ID` or `GOOGLE_CLIENT_ID` | Backend Google ID-token validation |
| `VITE_GOOGLE_CLIENT_ID` | Frontend Google sign-in button |
| `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | Gmail SMTP account and app password for OTP/email |
| `GEOCODING_SEARCH_URL`, `GEOCODING_REVERSE_URL`, `GEOCODING_USER_AGENT` | Backend address lookup provider configuration |
| `VITE_OSM_TILE_URL`, `VITE_MAP_ATTRIBUTION` | Frontend map tiles and attribution |
| `REDIS_URL` | Optional shared cache/rate limiter for multi-worker geocoding |
| `ESEWA_PRODUCT_CODE`, `ESEWA_SECRET_KEY` | Backend-only eSewa sandbox merchant configuration |
| `ESEWA_FORM_URL`, `ESEWA_STATUS_URL`, `ESEWA_STATUS_TIMEOUT` | eSewa checkout and status verification endpoints |
| `BACKEND_PUBLIC_URL`, `FRONTEND_BASE_URL` | eSewa callback and frontend return URLs |

## 🔌 API overview

The API is rooted at `/api/`. Common route groups include:

| Route group | Purpose |
| --- | --- |
| `/api/auth/` | Registration, OTP verification, login, Google auth, profiles, shop applications and locations |
| `/api/vehicles/` | Public vehicle discovery and owner vehicle management |
| `/api/bookings/` | Booking requests, availability, customer/owner views, actions and notifications |
| `/api/payments/` | eSewa checkout, callback handling, payment verification and customer payment history |

Most account, booking, owner, and payment operations require a bearer access token. See the backend URL modules and feature guides for the specific routes and request formats.

## 🧭 Project status and scope

The repository contains the core marketplace, authentication, shop approval, vehicle management, booking, notification, location discovery, and payment verification code. The following limits are important when describing the project:

- eSewa integration is configured for sandbox use; a complete live or end-to-end sandbox transaction has not been verified in this workspace.
- Reviews are scaffolding only. There is no review experience or review API.
- Refunds are not implemented, including for cancelled bookings.
- Booking/payment expiry is reconciled during API requests; there is no configured scheduled worker.
- Notifications refresh periodically in the browser and are not delivered over WebSockets or another push channel.
- No production deployment is configured or verified in this repository.

## 🧪 Verification

The codebase includes Django tests for account, shop, vehicle, booking, and payment behavior, plus Vitest/React Testing Library coverage. The latest recorded verification in the project documentation reports passing focused location tests and a passing production frontend build. It also records an existing failing `OwnerBookingManager` frontend test and an unavailable PostgreSQL test database in that environment. Review the relevant phase guides for exact scope and limits before treating these results as a current clean full-suite run.

To run checks locally, configure PostgreSQL and the backend environment first:

```bash
cd backend
python manage.py check
python manage.py test
```

In another terminal:

```bash
npm --prefix frontend test
npm --prefix frontend run lint
npm --prefix frontend run build
```

## 📚 Documentation

- [Documentation index](documentation/README.md)
- [Phase 1 — Project foundation and architecture](documentation/PHASE-01-project-foundation.md)
- [Phase 2 — Authentication and account security](documentation/PHASE-02-authentication-and-account-security.md)
- [Phase 3 — Landing page and account experience](documentation/PHASE-03-landing-page-and-account-shell.md)
- [Phase 4 — Shop approval, marketplace, and location discovery](documentation/PHASE-04-shop-approval-vehicle-marketplace-and-location.md)
- [Phase 5 — Booking and shop-owner operations](documentation/PHASE-05-booking-and-shop-owner-operations.md)
- [Phase 6 — Notifications, dashboards, and account switching](documentation/PHASE-06-notifications-dashboards-and-account-switching.md)
- [Phase 7 — Payment foundation and booking lifecycle](documentation/PHASE-07-payment-foundation-and-booking-lifecycle.md)
- [Phase 8 — eSewa checkout and verification](documentation/PHASE-08-esewa-checkout-and-verification.md)
- [Phase 9 — Payment UI, security, and quality](documentation/PHASE-09-payment-ui-security-integrity-and-quality.md)
- [Phase 10 — Testing, deployment, and screenshots](documentation/PHASE-10-testing-deployment-readiness-and-screenshots.md)
- [Authentication and Gmail OTP](documentation/01_GOOGLE_AUTHENTICATION_AND_GMAIL_OTP.md)
- [Deployment guide](documentation/DEPLOYMENT-GUIDE.md)

---

RideShareX V2 is an educational project. Contributions, suggestions, and feedback are welcome.
