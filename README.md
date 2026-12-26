# CataNova — Library Management System

**Catalog. Manage. Discover.**

[![Live App](https://img.shields.io/badge/Live%20App-catanova.vercel.app-C8EE83?style=flat-square&logo=vercel&logoColor=152B29&labelColor=152B29)](https://catanova.vercel.app)
[![CI](https://github.com/asteroidcrib729/catanova-lms/actions/workflows/ci.yml/badge.svg)](https://github.com/asteroidcrib729/catanova-lms/actions/workflows/ci.yml)
[![Security](https://github.com/asteroidcrib729/catanova-lms/actions/workflows/security.yml/badge.svg)](https://github.com/asteroidcrib729/catanova-lms/actions/workflows/security.yml)
[![CodeQL](https://github.com/asteroidcrib729/catanova-lms/actions/workflows/codeql.yml/badge.svg)](https://github.com/asteroidcrib729/catanova-lms/actions/workflows/codeql.yml)
[![Deploy production](https://github.com/asteroidcrib729/catanova-lms/actions/workflows/deploy-production.yml/badge.svg)](https://github.com/asteroidcrib729/catanova-lms/actions/workflows/deploy-production.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=flat-square)](LICENSE)
![Python 3.14](https://img.shields.io/badge/Python-3.14-3776AB?style=flat-square&logo=python&logoColor=white)
![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)

CataNova is a full-stack **Library Management System** (rebuilt from a legacy C++ console app in `legacy/`) for readers and library teams. It pairs a **Next.js 16 App Router** dashboard on Vercel with a **Python 3.14 / FastAPI** API on Render and **Prisma Postgres**, backed by Argon2id authentication, same-origin opaque session/CSRF relaying, transactional circulation and fine accounting, deterministic OpenAPI-generated TypeScript types, and encrypted production backups.

> **[Launch CataNova →](https://catanova.vercel.app)** · Interactive API docs at `https://catanova-api.onrender.com/docs` · Detailed CLI & ops manual in [docs/CLI_AND_OPS.md](docs/CLI_AND_OPS.md)

---

## Screenshots

| Welcome & Sign-In Portal | Staff & Admin Operations Overview | Catalog & Inventory Workspace |
| :---: | :---: | :---: |
| ![CataNova welcome and sign-in portal](docs/images/welcome-portal.png) | ![CataNova overview and operational metrics dashboard](docs/images/admin-operations.png) | ![CataNova catalog browser and staff inventory panel](docs/images/catalog-workspace.png) |

*Dashboard views above are captured from the live CataNova frontend rendered with synthetic sample library data — no real user accounts or production records are shown.*

---

## System Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>(Member / Librarian / Admin)"]

    subgraph Vercel["Vercel (Singapore)"]
        Next["Next.js 16 Dashboard<br/>React 19 · Tailwind 4 · React Compiler"]
        Relay["Same-Origin Relay<br/>/api/v1/* & /health/*"]
    end

    subgraph Render["Render (Singapore)"]
        API["FastAPI (Python 3.14)<br/>Argon2id · CSRF · Idempotency · Rate Limits"]
    end

    subgraph Prisma["Prisma Postgres (ap-southeast-1)"]
        DB[("PostgreSQL 17<br/>lms + catanova_admin schemas<br/>RLS & Checksum-Pinned Migrations")]
    end

    subgraph Ops["GitHub Actions (CI / Release / DR)"]
        CI["ci.yml<br/>Change-aware checks + PG 17 tests"]
        Deploy["deploy-production.yml<br/>Exact-SHA gated release"]
        Backup["backup-production.yml<br/>pg_dump + age encryption"]
    end

    subgraph LocalCLI["Retained Python CLI"]
        CLI["uv run lms<br/>Local SQLite + backups"]
    end

    Browser -->|HTTPS + HttpOnly Cookie| Next
    Next --> Relay
    Relay -->|Server-only HTTPS| API
    API -->|TLS / Psycopg 3 pool| DB
    CI --> Deploy
    Deploy -->|Schema verify| DB
    Deploy -->|Exact ref deploy| API
    Deploy -->|Prebuilt deploy| Next
    Backup -->|Encrypted archive| DB
    CLI -.->|Transitional local mode| LocalCLI
```

**Why this boundary matters:** the browser never talks directly to Render or PostgreSQL. All credentials stay out of Vercel and `NEXT_PUBLIC_*`, session cookies remain host-only `HttpOnly` `SameSite=Lax` (`Secure` in production), and API startup never runs schema migrations.

---

## Role Workflows & Safe Demo Access

| Role | Capabilities |
| --- | --- |
| **Member** | Browse/search catalog & copy availability, reserve titles (FIFO queue), view loans & renew eligible items, inspect fine history, submit acquisition requests & feedback, view personalized recommendations and popular titles. |
| **Librarian** | All Member capabilities plus add/update catalog titles and physical copies, check out and return copies (atomic overdue fine assessment), assess manual fines & record full payments, review/acquire book requests, review/archive feedback, and view the operational dashboard. |
| **Administrator** | All Librarian capabilities plus create librarian accounts, deactivate accounts (with last-active-admin protection and automatic session revocation), and waive outstanding fines with a recorded reason. |

**Safe access note:** Public self-registration at [catanova.vercel.app](https://catanova.vercel.app) creates standard **Member** accounts only. Hosted first-administrator bootstrap is deliberately disabled (`403`) so visitors cannot claim privileged access; production administrators are created privately via `backend.scripts.bootstrap_administrator`. No default or shared admin credentials are published. To explore Librarian and Administrator screens safely, run the local development setup below against an isolated development database.

---

## Engineering Highlights

- **Security & Session Model:** Argon2id password hashing with transparent rehash-on-login; 256-bit opaque sessions and CSRF tokens stored only as SHA-256 digests; database trigger revoking all sessions on account deactivation; exact origin checks, rate limits, and 64 KiB payload caps.
- **Transactional Integrity & Concurrency:** Canonical row-lock ordering (`users → books → copies → reservations → loans → fines → requests → feedback`), bounded Psycopg 3 pool and timeouts, max 2 whole-transaction retries on `40P01`/`40001`, and required `Idempotency-Key` headers for mutations sharing one atomic claim/execute/store transaction.
- **Financial & Circulation Accuracy:** Integer minor-unit PKR fine storage (PKR 10.00 per started overdue day), immutable `fine_settlements`, FIFO reservation queues, and 14-day loan / 5-loan / 2-renewal policies enforced in services and database constraints.
- **Contract-Driven Frontend:** Deterministic OpenAPI export (`contracts/openapi.json`) generating typed TypeScript definitions (`frontend/src/lib/api/generated/schema.d.ts`) verified in CI. Bounded GET-only cold-start retries distinguish `service_warming` from `database_unavailable` without auto-replaying writes.
- **Production Operations:** Change-aware CI with one stable `CI` status job, manual exact-SHA gated releases (`DEPLOY-PRODUCTION`), checksum-pinned migrations (`database/migrations/`), and `age`-encrypted PostgreSQL 17 backups (`BACKUP-PRODUCTION`).

---

## Repository Structure

| Path | Responsibility |
| --- | --- |
| `backend/app/` | Unified Python 3.14 package: FastAPI API (`api/`), domain, services, PostgreSQL & SQLite repositories, migration, security, and CLI (`cli/`) |
| `backend/scripts/` | Schema initializer/verifier, owner admin bootstrap, data migration, OpenAPI export, deployment validator, probes, and CI change classifier |
| `backend/tests/` | Unit/API suite plus disposable PostgreSQL integration, concurrency, and recovery tests |
| `frontend/` | Isolated Next.js 16 App Router dashboard (strict TypeScript, Tailwind CSS 4, React Compiler, Vitest) |
| `contracts/openapi.json` | Deterministic API contract shared across backend and frontend |
| `database/` | Canonical checksum-pinned SQL migrations (`migrations/`), runbooks, and optional isolated test engine (`local/supabase/`) |
| `deploy/` | Non-secret environment, toolchain, Prisma, and hosting resource contracts |
| `docs/` | [CLI & ops guide](docs/CLI_AND_OPS.md), [BRAND.md](docs/BRAND.md), [DEPLOYMENT.md](docs/DEPLOYMENT.md), screenshots (`images/`), and numbered engineering plans (`01`–`22`) |
| `scripts/` | PowerShell developer, check, cloud CLI, and data-migration workflows |
| `legacy/` | Original single-file C++ reference (`LMS_PRJ_ALG.cpp`) |

---

## Quickstart (PowerShell)

Prerequisites: Python 3.14 via [uv](https://docs.astral.sh/uv/getting-started/installation/) and Node.js 24 (`npm.cmd`).

```powershell
# 1. Install backend dependencies & run the CLI
uv sync --locked
uv run --locked lms

# 2. Start FastAPI with a private development Prisma URL (.env.development)
Copy-Item .env.development.example .env.development
uv run --locked --env-file .env.development uvicorn backend.app.main:app --reload --host 127.0.0.1 --port 8000 --no-access-log

# 3. Start Next.js dashboard (in a second terminal)
Set-Location frontend
Copy-Item .env.local.example .env.local
& "C:\Program Files\nodejs\npm.cmd" ci
& "C:\Program Files\nodejs\npm.cmd" run dev -- --hostname 127.0.0.1
```

Visit `http://127.0.0.1:3000`. Run the full quality gate (backend lint/format/types/tests, OpenAPI & deployment contracts, frontend lint/format/types/tests/build):

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\check.ps1
```

For optional disposable PostgreSQL 17 tests, split Windows/WSL commands, full CLI command reference, and migration/recovery steps, see [docs/CLI_AND_OPS.md](docs/CLI_AND_OPS.md).

---

## Documentation & Operations

- **[SECURITY.md](SECURITY.md)** · **[CONTRIBUTING.md](CONTRIBUTING.md)** · **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** — Vulnerability disclosure, contributor workflow, and community guidelines
- **[docs/CLI_AND_OPS.md](docs/CLI_AND_OPS.md)** — Complete interactive CLI reference, PowerShell setup, local PostgreSQL testing, SQLite migration/recovery overview, and dated release notes
- **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)** — Prisma Postgres connections, owner admin bootstrap, Render/Vercel setup, gated releases, and encrypted backup procedures
- **[docs/BRAND.md](docs/BRAND.md)** — Logo, palette, typography, and Tailwind-first styling rules
- **[database/README.md](database/README.md)** · **[MIGRATIONS.md](database/MIGRATIONS.md)** · **[DATA_MIGRATION.md](database/DATA_MIGRATION.md)** — Schema ownership, test engine, and snapshot/restore runbooks
- **[docs/](docs/)** — Numbered engineering history from Python revamp (Plans 01–10) through web architecture, PostgreSQL cutover, accessibility QA, and Apache-2.0 licensing (Plans 11–22)

---

## Status & License

Latest verified production deployment: **2026-10-18**, commit `f658f77` ([PR #4](https://github.com/asteroidcrib729/catanova-lms/pull/4)) — 224 backend and 59 frontend tests passed alongside real-browser functional, security, and accessibility checks ([Plan 21](docs/development-plan-21.md)). Free-tier Render cold starts and Prisma owner-capable credentials are documented accepted limitations.

Original CataNova code and documentation (including `legacy/LMS_PRJ_ALG.cpp`) are released under **[Apache-2.0](LICENSE)** — Copyright 2026 Faraz Hussain ([asteroidcrib729](https://github.com/asteroidcrib729)). See [NOTICE](NOTICE) for attribution and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for retained upstream asset/dependency terms.
