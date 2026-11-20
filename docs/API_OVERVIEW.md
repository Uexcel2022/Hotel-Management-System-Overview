# REST API Overview (38 Controllers)

> **Private Source Repository**: [https://github.com/Uexcel2022/Hotel-Management-System](https://github.com/Uexcel2022/Hotel-Management-System)

All endpoints return a consistent `ApiResponse<T>` envelope with standard HTTP status codes and Bean Validation error reporting via `GlobalExceptionHandler`.

---

## 1. Public Booking & Customer Self-Service

| Endpoint Prefix | Controller | Key Capabilities |
| :--- | :--- | :--- |
| `/api/public/booking` | `PublicBookingController` | Availability search, dynamic quotes, 15-min hold initiation, OTP verify/resend, secret lookup, self-cancellation, balance payment, HTML invoice |
| `/api/public/payments` | `PublicPaymentController` | Checkout session creation, card charge simulation (100% / 50% deposit), HMAC-SHA256 webhook receiver, session status |
| `/api/public/customer` | `CustomerAuthController` | Customer registration/login, booking history, voucher details, HTML invoice, self-modify/cancel, special requests |
| `/api/public/dining` | `PublicDiningController` | Guest dining registration, SMS OTP verification, 6-digit order PIN, room-service ordering, PIN delivery confirmation |

---

## 2. Front Desk, Reservations & Stay Operations

| Endpoint Prefix | Controller | Key Capabilities |
| :--- | :--- | :--- |
| `/api/reservations` | `ReservationController` | Create/list/search reservations, status updates, attach special requests |
| `/api/reservations/bookings` | `BookingAdditionController` | Quote & add new rooms/nights to existing reservations |
| `/api/reservations/modifications` | `ReservationModificationController` | Quote & confirm date or room-type shifts |
| `/api/reservations/cancellations` | `ReservationCancellationController` | Granular cancellation (full reservation, single booking, room reduction, special request cancellation/reduction) |
| `/api/check-ins` | `CheckInController`, `HourlyCheckInController` | Prepare check-in, activate, checkout, partial checkout, hourly stay extensions, no-show, manual rollover, desk notes |
| `/api/walk-ins` | `WalkInCheckInController` | Express walk-in check-in (immediate room assignment + future bookings) |
| `/api/room-assignments` | `RoomAssignmentController` | Assign rooms, pre-checkin reassign/release, mid-stay occupied room move, multi-occupant register |
| `/api/special-requests` | `SpecialRequestController` | Front-desk fulfillment queue (`PENDING` → `ACKNOWLEDGED` → `FULFILLED` / `DECLINED`) + Manager Service Catalog CRUD |

---

## 3. Inventory, Housekeeping & Restaurant

| Endpoint Prefix | Controller | Key Capabilities |
| :--- | :--- | :--- |
| `/api/rooms` | `RoomController` | Physical room CRUD, floor/type/status filters, maintenance/cleaning transitions |
| `/api/room-types` | `RoomTypeController` | Room tier specs, base nightly rates, capacity, deactivation |
| `/api/room-type-availabilities` | `RoomTypeAvailabilityController` | Date-range inventory publishing, bulk availability search |
| `/api/pricing` | `PricingController` | Dynamic rate quotes, promo validation, seasonal/weekend pricing rules CRUD, promo campaigns CRUD |
| `/api/housekeeping/tasks` | `HousekeepingController` | Turnover task creation, staff assignment, start/complete cleaning, supervisor inspection, maintenance tickets |
| `/api/restaurant` | `RestaurantController`, `RestaurantOrderStreamController` | Menu CRUD, POS & room-service orders, kitchen fulfillment pipeline, POS settle, room charge, manager void, **SSE live stream** (`/orders/stream`) |
| `/api/restaurant/tables` | `RestaurantTableController` | Physical floor plan table CRUD, section filtering, live seating status toggles |

---

## 4. Finance, Administration & Telemetry

| Endpoint Prefix | Controller | Key Capabilities |
| :--- | :--- | :--- |
| `/api/folios` | `FolioController` | Unified stay folio lookup (by check-in, reservation, or bill code) + printable HTML invoice |
| `/api/reservation-bills`, `/api/reservation-payments`, `/api/restaurant-payments` | Finance Bill/Payment Controllers | Bill generation, payment recording, balance reconciliation |
| `/api/refund-bills`, `/api/refund-payments` | `RefundBillController`, `RefundPaymentController` | Refund review queue, manager approve/reject, gateway reversal & bank disbursement |
| `/api/dashboard` | `DashboardController` | Executive KPIs, room status overview, daily/all-time collections, reconciliation alerts |
| `/api/payments/webhooks/logs` | `PaymentWebhookLogController` | Paginated payment gateway webhook & HMAC verification telemetry |
| `/api/guests`, `/api/staff`, `/api/auth`, `/api/pre-auth` | Identity & Directory Controllers | Guest profiles & blacklist management, staff RBAC directory, JWT auth & refresh |
| `/api/business-activities`, `/api/notifications` | Audit & Notification Controllers | Searchable business activity audit trail, SMS/Email delivery telemetry |
