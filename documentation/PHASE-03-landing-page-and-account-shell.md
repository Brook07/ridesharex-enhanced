# Phase 3 — Landing Page and Account Experience

## Objective

Create a polished public entry page and role-aware account shell that connect discovery, profile, booking, and shop operations.

## Landing Page

The landing page includes branding, marketplace navigation, vehicle discovery calls-to-action, responsive layouts, account actions, and profile menus.

The landing experience has evolved from a historical UI skeleton into a source-backed application surface.

## Customer Account

Customers can view and update personal profile information and use account navigation to reach dashboard, booking, payment, and notification activity.

## Shop-Owner Account

Shop owners use a profile view containing:

- Personal profile details
- Rental-business information
- Registration information
- Shop approval state
- Shop-location controls
- Profile editing actions

Staff users enter the application-review portal.

## Navigation

`frontend/src/App.jsx` uses browser history and pathname matching. Protected account and customer routes redirect to sign-in when no valid session exists. Authenticated users are routed according to role and account state.

## UI Screenshots

- `documentation/ss/landing.png`
- `documentation/ss/signin.png`
- `documentation/ss/signup.png`
- `documentation/ss/forgot-password.png`
- `documentation/ss/customer-profile.png`
- `documentation/ss/shop-owner-profile.png`

## Phase Outcome

The public landing page and authenticated account shell provide consistent navigation between discovery, bookings, shop operations, and profile management.
