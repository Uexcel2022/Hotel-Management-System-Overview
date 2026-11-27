# Testing, Containerization & CI/CD

> **Private Source Repository**: [https://github.com/Uexcel2022/Hotel-Management-System](https://github.com/Uexcel2022/Hotel-Management-System)

---

## 1. Automated Verification Pyramid (1,210 Passing Tests)

| Suite | Runner & Stack | Coverage | Status |
| :--- | :--- | :--- | :---: |
| **Backend Unit & Integration** | JUnit 5, Mockito, Spring Boot Test (`./mvnw test`) | **830 tests** across 82 test classes (controllers, services, mappers, schedulers, security, finance, RBAC) | Passing |
| **Frontend Unit & Component** | Vitest 5, React Testing Library, jsdom 30 (`npm test`) | **380 tests** across 46 test files (all staff consoles, customer portal, dining portal, routing, API safety, currency & ID masking) | Passing |
| **Production Type-Check & Bundle** | TypeScript 6 + Vite 8 (`tsc -b && vite build`) | Strict type checking + code-split production chunks | Passing |

---

## 2. CI/CD Pipeline Architecture

```mermaid
flowchart LR
    PUSH["Push / PR to master"] --> CI_BE["CI: Backend Job\nJava 21 + Maven Cache\n./mvnw test (830 tests)\n./mvnw package"]
    PUSH --> CI_FE["CI: Frontend Job\nNode 24 + npm Cache\nnpm ci -> npm test (380 tests)\nnpm run build"]
    PUSH --> CD["CD: Build & Push Images\nMulti-Stage Docker Buildx\nPush to ghcr.io\n(backend + frontend)"]
```

### Continuous Integration (`.github/workflows/ci.yml`)
* Runs on every push and Pull Request to `master`/`main` with concurrency cancellation.
* **Backend Job**: Temurin JDK 21, cached Maven dependencies, full JUnit 5 suite (`830` tests), JAR packaging.
* **Frontend Job**: Node 24, cached `npm ci`, full Vitest suite (`380` tests, timezone-independent UTC verification), TypeScript + Vite production build.

### Continuous Delivery (`.github/workflows/cd.yml`)
* Builds and publishes multi-stage Docker images to **GitHub Container Registry (`ghcr.io`)** tagged by branch, semver release tag (`v*`), commit SHA, and `latest`.
* Uses GitHub Actions layer caching (`cache-from: type=gha`) for fast incremental builds.

---

## 3. Container & Security Architecture

* **Backend (`Dockerfile`)**:
  * Build stage: `eclipse-temurin:21-jdk-alpine`
  * Runtime stage: `eclipse-temurin:21-jre-alpine` running as non-root `appuser` with container-aware JVM flags (`-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0`).
* **Frontend (`frontend/Dockerfile` + `frontend/nginx.conf`)**:
  * Build stage: `node:24-alpine` (`npm ci && npm run build`)
  * Runtime stage: `nginx:1.27-alpine` serving the SPA with React Router fallback, `/api/` reverse proxy to `backend:8080`, dedicated unbuffered Server-Sent Events (`proxy_buffering off`) on `/api/restaurant/orders/stream`, anti-spoofing `X-Forwarded-For $remote_addr`, and hardened HTTP security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`).
* **Full-Stack Production Compose (`docker-compose.prod.yml`)**:
  * Wires `postgres:16`, `redis:7-alpine`, `backend` (internal network exposure only via `expose: ["8080"]`), and `frontend` (`80:80`) with healthchecks and required environment variables (`DB_PASSWORD`, `JWT_SECRET`, `CORS_ALLOWED_ORIGINS`).
