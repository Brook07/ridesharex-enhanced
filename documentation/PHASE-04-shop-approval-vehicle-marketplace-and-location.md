# Phase 4 — Shop Approval, Vehicle Marketplace, and Location Discovery

## Objective

Implement the rental-business trust model, approved vehicle inventory, public marketplace filtering, and location-based discovery.

## Rental-Shop Workflow

Customers can submit a rental-shop application containing shop name, contact number, address, registration number, details, and supporting document.

Applications use `pending`, `approved`, and `rejected` states. Staff can approve or reject applications and add review notes. Approval promotes the owner account to `SHOP_OWNER`; rejected applications can be updated and resubmitted.

## Vehicle Inventory

Approved owners can create, edit, and delete their own listings. Platform administrators receive broader review access.

A vehicle includes name, brand/model, category, registration number, price, pricing unit, fuel type, transmission, seating, description, specifications, public/activity state, availability, and uploaded images.

Public APIs expose active vehicles from approved shops. Owner APIs are scoped to the owning shop.

## Marketplace Discovery

The marketplace supports text search, categories, minimum/maximum price, availability, rental dates, vehicle details, and owner management.

## Location Foundation

`RentalShop` stores optional latitude and longitude values. A composite coordinate index supports nearby-shop queries.

The backend validates coordinates and radius, applies a bounding-box prefilter, then calculates exact Haversine distance using a mean Earth radius of 6,371.0088 km.

## Location API

Vehicle discovery accepts `latitude`, `longitude`, `radius_km`, `sort`, `starts_at`, `ends_at`, and existing search/category/price/availability parameters.

The shop-location endpoint accepts customer coordinates, radius, and optional vehicle shop IDs. Vehicle responses include `distance_km` only when coordinates are supplied.

## Map Experience

The frontend uses Leaflet and React Leaflet. Browser geolocation is user initiated. Address lookup is explicit-submit rather than keystroke-driven. Map markers and vehicle cards remain synchronized.

Customer coordinates remain temporary React state. Directions contain only the public shop destination. Owner-supplied coordinates are not represented as independently verified.

## UI Screenshots

- `documentation/ss/vehicles.png`
- `documentation/ss/manage-vehicles.png`
- `documentation/ss/add-vehicle.png`

## Phase Outcome

The application supports role-based publication, public vehicle filtering, owner inventory management, map discovery, address lookup, and privacy-conscious temporary location state.
