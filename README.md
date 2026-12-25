# Borrowly

**Borrow More. Buy Less.**

Borrowly is a peer-to-peer neighbourhood borrowing and lending marketplace supporting both **free borrowing** and **paid rentals**. Built with a modular **Rust (Axum)** backend, **PostgreSQL (Supabase)** database, **Android (Kotlin + Jetpack Compose)** mobile app, and **React + TypeScript** admin dashboard.

> **Project status:** Phase 1 — Foundation & Architecture. The minimal end-to-end skeleton (backend health/meta API, Android client shell, Admin shell, Docker config, and architecture docs) is in place. Authentication, listings, bookings, payments, AI, and community modules arrive in Phases 2–10.

## Repository Layout

```text
borrowly/
├── web/           Zero-dependency runnable full-stack web app (Node.js 24 + SQLite)
├── backend/       Rust + Axum REST API, SQLx migrations, Dockerfile, integration tests
├── android/       Kotlin + Jetpack Compose (Material 3, MVVM) Android application
├── admin/         React + TypeScript + Vite web admin dashboard
├── docs/          Architecture, API docs, database schema, and setup guide
└── docker-compose.yml
```

## Quick Start (Once Prerequisites Are Installed)

> **Want to run Borrowly right now without installing Rust or Docker?** Use the zero-dependency full-stack web app in `web/` (see [web/README.md](web/README.md)):
> ```powershell
> cd web
> node server.mjs
> ```
> Open `http://127.0.0.1:3000`.

See [docs/setup-guide.md](docs/setup-guide.md) for the exact Windows installation instructions tailored to this environment.

### 1. Backend (Rust)

```powershell
cd backend
Copy-Item .env.example .env
cargo run
```

The API listens on `http://127.0.0.1:8080`. Test it with:

```powershell
Invoke-RestMethod http://127.0.0.1:8080/api/v1/health
Invoke-RestMethod http://127.0.0.1:8080/api/v1/meta
```

Run backend tests:

```powershell
cargo test
```

### 2. Admin Dashboard (React + Vite)

```powershell
cd admin
Copy-Item .env.example .env
npm.cmd install
npm.cmd run dev
```

### 3. Android App (Android Studio)

Open the `android/` directory in Android Studio. Let Gradle sync, ensure the Rust backend is running on your host machine (`127.0.0.1:8080`), and launch on an emulator. The emulator connects to the backend at `http://10.0.2.2:8080`.

## Documentation

- [Architecture](docs/architecture.md)
- [API Documentation](docs/api-documentation.md)
- [Database Schema](docs/database-schema.md)
- [Setup Guide](docs/setup-guide.md)

## Roadmap

| Phase | Scope | Status |
|-------|-------|--------|
| 1 | Environment audit, project structure, minimal end-to-end foundation | Completed |
| 2 | Database connection, SQLx migrations, seed categories | Next |
| 3 | Authentication (Argon2 + JWT/refresh), user profiles, account deletion | Planned |
| 4 | Item marketplace, image uploads, search/filter/favourites | Planned |
| 5 | Booking engine, double-booking prevention, handover/return condition logs | Planned |
| 6 | Android UI integration across core marketplace & booking flows | Planned |
| 7 | Push/in-app notifications (FCM) & neighbourhood communities | Planned |
| 8 | Sandbox payment integration (India) & refundable deposit ledger | Planned |
| 9 | Backend-proxied AI listing assistant, NL search & condition diff flags | Planned |
| 10 | Full admin console, hardening, audit logging & deployment | Planned |
