# Phase 5 — Booking Requests and Shop-Owner Operations

## Objective

Implement customer booking requests and the operational tools required by shop owners.

## Booking Request

A customer selects a vehicle and future rental interval. Django calculates a server-side quote using the vehicle's pricing unit and validates authentication, vehicle state, date range, and overlapping bookings.

The original pending request expires after five minutes if no owner decision is made.

## Booking States

- `pending`
- `approved`
- `confirmed`
- `ongoing`
- `completed`
- `rejected`
- `cancelled`
- `expired`

Owner approval reserves the date range and starts a separate fifteen-minute payment deadline.

## Availability and Concurrency

Approved and confirmed bookings block overlapping intervals. Confirmed and ongoing bookings also affect vehicle availability. Booking and vehicle writes use transactions and relevant row locking to reduce competing changes.

Expired, ongoing, and completed states are reconciled when relevant APIs are queried. No background scheduler is configured.

## Customer Actions

Customers can request bookings, quote availability and price, view history/details, cancel eligible future bookings, and track payment/notification state.

## Owner Actions

Approved owners can review, accept, or reject pending requests and view awaiting-payment, active, upcoming, and historical rentals.

## Booking API

- `POST /api/bookings/`
- `GET /api/bookings/mine/`
- `GET /api/bookings/owner/`
- `GET /api/bookings/dashboard/`
- `GET /api/bookings/availability/`
- `POST /api/bookings/{id}/accept/`
- `POST /api/bookings/{id}/reject/`
- `POST /api/bookings/{id}/cancel/`

## Phase Outcome

Booking requests are persistent, validated, owner-managed, customer-visible, overlap-aware, and separated from payment success.
