# Technical Architecture

> **Private Source Repository**: [https://github.com/Uexcel2022/Hotel-Management-System](https://github.com/Uexcel2022/Hotel-Management-System)

## 1. Modular Monolith Design (24 Domain Packages)

The Spring Boot backend is structured by **business domain** rather than technical layer, keeping each domain's controllers, DTOs, entities, repositories, mappers, and services cohesive and independently testable:

| Operational Area | Backend Domain Packages |
| :--- | :--- |
| **Booking & Guest Self-Service** | `onlinebooking`, `customer`, `pricing`, `paymentgateway` |
| **Front Desk & Stay Lifecycle** | `reservation`, `checkin` (incl. `walkin` & `hourlycheckin`), `guest`, `specialrequest` |
| **Inventory & Property Operations** | `room`, `roomtype`, `roomtypeavailability`, `housekeeping` |
| **Food & Beverage** | `restaurant` (incl. SSE `stream`, physical floor plan `table`, & `dining` portal security) |
| **Finance & Accounting** | `folio`, `finance` (`reservationbill`, `reservationpayment`, `restaurantbill`, `refundbill`, `refundpayment`), `dashboard` |
| **Platform, Security & Audit** | `authentication`, `staff`, `businessactivity`, `audit`, `notification`, `sequence`, `common`, `shared` |

---

## 2. End-to-End Booking, Check-In & Checkout Lifecycle

```mermaid
sequenceDiagram
    actor Guest
    participant UI as React Frontend
    participant API as Spring Boot API
    participant SCH as Hold Expiry Scheduler
    participant DB as PostgreSQL 16

    Guest->>UI: Search dates & select rooms
    UI->>API: POST /api/public/booking/initiate
    API->>DB: Decrement RoomTypeAvailability & create 15-min Hold
    API-->>Guest: Dispatch 6-digit Email/SMS OTP

    alt Unpaid after 15 minutes
        SCH->>DB: Lock expired holds (FOR NO KEY UPDATE)
        SCH->>DB: Mark EXPIRED & restore room availability
    else Guest completes OTP + Payment
        Guest->>UI: Verify OTP & pay (100% or 50% deposit)
        UI->>API: POST /api/public/payments/simulate-charge
        API->>DB: Confirm Reservation + Bill + Payment + Access Secret
        API-->>Guest: Send voucher & printable HTML invoice
    end

    Note over Guest,DB: On Arrival Day (Front Desk)
    UI->>API: POST /api/check-ins/prepare (Loading Guard)
    UI->>API: POST /api/room-assignments/check-in + /occupants
    UI->>API: POST /api/check-ins/activate
    API->>DB: Mark Booking RUNNING & Room OCCUPIED

    Note over Guest,DB: On Departure
    UI->>API: POST /api/check-ins/checkout (requires ₦0 balance)
    API->>DB: Mark CheckIn COMPLETED, Room CLEANING, create HousekeepingTask
```

---

## 3. Core Domain Relationships (Simplified ERD)

```mermaid
erDiagram
    GUEST ||--o{ RESERVATION : places
    RESERVATION ||--|{ BOOKING : contains
    RESERVATION ||--o{ SPECIAL_REQUEST : includes
    RESERVATION ||--|| RESERVATION_BILL : billed_by
    RESERVATION_BILL ||--o{ RESERVATION_PAYMENT : settled_by
    RESERVATION_BILL ||--o{ REFUND_BILL : triggers
    REFUND_BILL ||--o{ REFUND_PAYMENT : disbursed_via
    RESERVATION ||--o| CHECK_IN : activates
    CHECK_IN ||--o{ ROOM_ASSIGNMENT : assigns
    ROOM_ASSIGNMENT ||--o{ ROOM_OCCUPANT : registers
    ROOM_TYPE ||--|{ ROOM : defines
    ROOM_TYPE ||--o{ ROOM_TYPE_AVAILABILITY : publishes
    ROOM ||--o{ HOUSEKEEPING_TASK : queues
    CHECK_IN ||--o{ RESTAURANT_ORDER : charges
    RESTAURANT_TABLE ||--o{ RESTAURANT_ORDER : seats
```

---

## 4. Security, RBAC & Data Privacy

* **Three Isolated Authentication Domains**:
  * **Staff JWT**: Stateless Bearer access tokens (15m) + refresh token rotation (7d) with role-based `@PreAuthorize` guards (`ADMIN`, `MANAGER`, `RECEPTIONIST`, `HOUSEKEEPING`, `KITCHEN`).
  * **Customer Self-Service Tokens**: Dedicated `ROLE_CUSTOMER` tokens isolated to `/api/public/customer/**`.
  * **Guest Dining Sessions**: Phone-verified `ROLE_DINING_GUEST` tokens isolated to `/api/public/dining/**`.
* **PII Protection & Partial ID Masking**:
  * Government ID numbers (NIN, Passport, Driver's License, Voter's Card) never leave the backend in full for staff views.
  * `IdentificationMask` projects only the last 4 characters, rendered across all UI consoles as `NIN: •••• 4556` or `Passport: •••• 3984`.
* **Webhook Integrity**:
  * `/api/public/payments/webhook` validates `X-Webhook-Signature` using constant-time **HMAC-SHA256** (`MessageDigest.isEqual`) and enforces idempotency via `payment_webhook_event_logs`.
* **Immutable Business Activity Audit Trail**:
  * Every financial, cancellation, room-move, and status mutation writes a structured `BusinessActivityLog` record across **38 event types** and **11 entity domains** with actor attribution (`STAFF`, `GUEST`, `SYSTEM`), severity tier (`INFO`, `WARN`, `CRITICAL`), and IP/User-Agent metadata.
