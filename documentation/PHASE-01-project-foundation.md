# Phase 1 — Project Foundation and Architecture

## Objective

Establish a two-part Django and React vehicle-rental marketplace with clear backend, frontend, database, and documentation boundaries.

## Repository Structure

- `backend/manage.py` — Django management entry point.
- `backend/config/` — settings, root routes, ASGI, and WSGI configuration.
- `backend/apps/accounts/` — users, authentication challenges, shop applications, permissions, and geocoding.
- `backend/apps/vehicles/` — vehicle listings, images, availability, and public/owner APIs.
- `backend/apps/bookings/` — booking lifecycle, quotes, notifications, and role-based operations.
- `backend/apps/payments/` — payment attempts, eSewa services, verification, and payment history.
- `backend/apps/reviews/` — placeholder app; review functionality is not implemented.
- `frontend/src/App.jsx` — session and pathname-based application coordinator.
- `frontend/src/pages/` — public, account, marketplace, shop, and dashboard screens.
- `documentation/` — project reports and UI screenshots.

## Backend Architecture

Django REST Framework provides JSON APIs. PostgreSQL stores application data. Simple JWT supplies access/refresh authentication. Environment variables control database, email, OAuth, maps, Redis, and payment providers.

Protected endpoints require authentication and relevant role or ownership checks. Public vehicle browsing is limited to active listings from approved shops.

## Frontend Architecture

React 19 and Vite implement the browser application. The app uses browser history and pathname matching instead of a separate router package. Access tokens remain in React memory, while refresh credentials use an HTTP-only cookie.

Vite proxies `/api` requests to the Django development server.

## Phase Outcome

The project has separate application surfaces, centralized API routing, role-aware source organization, environment-based configuration, and a responsive React entry point.
