# Grand Hotel & Suites Management System — Portfolio & Architecture Showcase

> **Source Code Access**: The full source code for this application is hosted in a private repository:
> **Private Repository**: [https://github.com/Uexcel2022/Hotel-Management-System](https://github.com/Uexcel2022/Hotel-Management-System)
> *Hiring managers and technical reviewers may request temporary read access or a live walkthrough during the interview process.*

A full-stack, production-grade **Hotel Management System (HMS)** built with **Java 21, Spring Boot 4, PostgreSQL 16, Redis 7, React 19, React Native (Expo Router), TypeScript, Vite 8, and Tailwind CSS 4**. The platform unifies **Guest Online Booking**, **Customer Self-Service**, **Room-Service Dining**, a **Cross-Platform Android/iOS Guest Mobile App (`/mobile`)**, and a **21-Console Staff Operations Portal & PWA** backed by **1,210+ automated tests** (830 JUnit 5 + 381 Vitest) and **GitHub Actions CI/CD + Docker** containerization.

---

## Key Metrics at a Glance

| Dimension | Scope |
| :--- | :--- |
| **Backend Architecture** | 24 domain packages, 38 REST controllers, 91 services, 536 Java source files |
| **Web & Mobile Architecture** | React 19 + TypeScript Responsive PWA (21 Staff Consoles, Customer Portal, Guest Dining Portal) + React Native (Expo Router) Android/iOS Guest Mobile App |
| **Automated Test Suite** | **1,211+ passing tests** — 830 Backend (JUnit 5 / Spring Boot Test) + 381 Frontend (Vitest / RTL) |
| **Real-Time & Async** | Server-Sent Events (SSE) kitchen order stream, 60s expired hold release scheduler, nightly no-show sweep |
| **Security & Privacy** | JWT Access/Refresh tokens, RBAC (`ADMIN`, `MANAGER`, `RECEPTIONIST`, `HOUSEKEEPING`, `KITCHEN`), HMAC-SHA256 payment webhooks, partial PII/ID masking (`•••• 4556`) |
| **DevOps & CI/CD** | GitHub Actions CI (Java 21 + Node 24), multi-stage Dockerfiles, Nginx SSE reverse proxy, GHCR image publishing |

---

## System Architecture

```mermaid
flowchart TB
    subgraph Clients["Client Applications (React 19 + TypeScript + Vite 8)"]
        G1["Public Online Booking\n(15-min Holds, OTP, Split Deposit)"]
        G2["Customer Self-Service Portal\n(Invoices, Modify, Cancel, Balance)"]
        G3["Guest Dining Portal\n(Room Service, 6-Digit Delivery PIN)"]
        S1["Staff Operations Portal\n(21 Consoles, RBAC Protected)"]
    end

    subgraph Edge["Reverse Proxy & Static Edge (Nginx)"]
        NX["Nginx 1.27\nSPA Serving + /api Reverse Proxy\nUnbuffered SSE Kitchen Stream"]
    end

    subgraph Backend["Spring Boot 4 Modular Monolith (Java 21)"]
        SEC["JWT Auth + Rate Limiting + RBAC"]
        DOM1["Reservations, Holds & Pricing Engine"]
        DOM2["Check-In, Walk-In, Hourly & Room Moves"]
        DOM3["Finance: Folio, Bills, Refunds & Webhooks"]
        DOM4["Restaurant POS, Floor Plan & SSE Broadcaster"]
        DOM5["Housekeeping, Inventory & Audit Telemetry"]
        SCH["Background Schedulers\n(Expired Hold Release + Nightly No-Show)"]
    end

    subgraph Infra["Data & Infrastructure"]
        PG[("PostgreSQL 16\nTransactional Core")]
        RD[("Redis 7\nSessions & Rate Limits")]
    end

    G1 & G2 & G3 & S1 --> NX
    NX --> SEC
    SEC --> DOM1 & DOM2 & DOM3 & DOM4 & DOM5
    DOM1 & DOM2 & DOM3 & DOM4 & DOM5 & SCH --> PG
    SEC --> RD
```

For full sequence diagrams, database domain relationships, and security design, see **[docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)**.

---

## Live Application Screenshots

### 1. Guest-Facing Experiences

| Online Room Search & Booking | Guest Dining & Room-Service Portal |
| :---: | :---: |
| ![Public Online Booking](./screenshots/01-public-booking.png) | ![Guest Dining Portal](./screenshots/02-dining-portal.png) |
| *Real-time room availability, dynamic NGN (`₦`) rates, multi-room cart, and 15-minute inventory hold countdown.* | *Guest phone-verified dining account, room-service menu, and two-proof 6-digit PIN delivery confirmation.* |

---

### 2. Staff Operations & Front Desk

| Staff Executive Dashboard | Master Reservations Ledger |
| :---: | :---: |
| ![Staff Dashboard](./screenshots/03-staff-dashboard.png) | ![Reservations Master](./screenshots/04-reservations-master.png) |
| *Live occupancy KPIs, arrivals/departures, room condition breakdown, and quick operational dispatch.* | *Active confirmed/running reservations, stay extensions, booking modifications, partial ID masking, and folio links.* |

| Past Reservations Archive | Housekeeping & Room Turnover Board |
| :---: | :---: |
| ![Past Reservations](./screenshots/05-past-reservations.png) | ![Housekeeping Board](./screenshots/06-housekeeping-board.png) |
| *Closed stays with final status rules (`COMPLETED`, `NO_SHOW`, `CANCELLED`, refund/cancellation modifiers) and itemized NGN details modal.* | *Step-by-step turnover workflow (`PENDING` → `IN PROGRESS` → `CLEANED` → `INSPECTED`) synchronized with physical room readiness.* |

---

### 3. Restaurant Operations, Service Catalog & Telemetry

| Restaurant Floor Plan & Table Management | Special Requests & Service Catalog Editor |
| :---: | :---: |
| ![Restaurant Floor Plan](./screenshots/07-restaurant-floor-plan.png) | ![Service Catalog Editor](./screenshots/08-service-catalog.png) |
| *Physical dining zones (`Main Dining`, `Terrace`, `Bar`, `VIP Lounge`), seat capacity, live table status, and one-click dine-in order launch.* | *Server-priced amenity catalog with `One-Time` vs `Per-Night` NGN rates and manager CRUD controls.* |

| Financial Reports & Reconciliation | Payment Gateway Webhook & Notification Telemetry |
| :---: | :---: |
| ![Financial Reports](./screenshots/09-financial-reports.png) | ![Webhook Telemetry](./screenshots/10-webhook-telemetry.png) |
| *Daily & all-time NGN collections by category (`Room Booking`, `Special Request`, `Restaurant & Bar`), RevPAR/ADR, and discrepancy alerts.* | *Auditable SMS/Email delivery stream alongside Paystack/Stripe HMAC-SHA256 webhook verification logs.* |

---

## Highlighted Engineering Decisions

1. **Pessimistic Inventory Holds & Auto-Restoration**:
   * Online bookings acquire a 15-minute `TemporaryReservationHold` that immediately decrements `RoomTypeAvailability.currentNumberOfRooms`.
   * `ExpiredReservationHoldScheduler` runs every 60 seconds with row locking (`FOR NO KEY UPDATE`) to expire unpaid holds and atomically restore room availability.
2. **Strict Check-In Loading Guard & Multi-Occupant Register**:
   * Reservations cannot appear on the active check-in register until explicitly prepared/loaded at the front desk.
   * Each assigned room tracks all physical occupants with partially masked government IDs (`NIN: •••• 4556`, `Passport: •••• 3984`) — full ID numbers never leave the backend for staff views.
3. **Two-Proof Room Service & Real-Time Kitchen SSE**:
   * Room-service orders belong to a verified room occupant and require a 6-digit guest PIN to confirm delivery before the charge can post to the room folio.
   * Kitchen and bar consoles subscribe to `/api/restaurant/orders/stream` via authenticated Server-Sent Events (SSE) with automatic exponential-backoff reconnection.
4. **Financial Integrity & 60-Hour Refund Policy**:
   * Unified guest folios aggregate room nights, hourly stay extensions, per-night/one-time special requests, and room-charged dining bills in Nigerian Naira (`₦ / NGN`), with printable HTML invoices.
   * Cancellations enforce the 60-hour non-refundable window, generate `RefundBill` records requiring manager approval, and support gateway reversal or bank disbursement.

---

## Documentation Index

* **[docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)** — Modular monolith architecture, booking/check-in sequence diagrams, domain ERD, and RBAC security model
* **[docs/API_OVERVIEW.md](./docs/API_OVERVIEW.md)** — Complete REST API surface across all 38 Spring Boot controllers
* **[docs/TESTING_AND_DEVOPS.md](./docs/TESTING_AND_DEVOPS.md)** — 1,210-test verification pyramid, multi-stage Docker setup, and GitHub Actions CI/CD pipelines

---

## Technology Stack

* **Backend**: Java 21, Spring Boot 4.1, Spring Security (JWT + RBAC), Spring Data JPA / Hibernate 7, MapStruct, PostgreSQL 16, Redis 7, Maven
* **Frontend**: React 19, TypeScript 6, Vite 8, React Router 7, TanStack Query 5, Tailwind CSS 4, Lucide Icons
* **Testing**: JUnit 5, Mockito, Spring Boot Test, Vitest 5, React Testing Library, jsdom 30
* **DevOps**: Docker (multi-stage builds), Nginx 1.27, Docker Compose, GitHub Actions CI/CD, GitHub Container Registry (`ghcr.io`)
