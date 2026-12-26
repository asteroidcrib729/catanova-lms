# CataNova CLI, Local Setup, and Operations Reference

This reference retains the detailed developer workflows, interactive CLI command
guide, database testing instructions, and dated release notes moved out of the
top-level [README](../README.md) to keep the repository overview concise.

For deployment, Prisma Postgres configuration, and production releases, see
[DEPLOYMENT.md](../development-plans/DEPLOYMENT.md). For visual identity rules,
see [BRAND.md](../development-plans/BRAND.md).

---

## Local setup (PowerShell)

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and run
this from the repository root. uv uses the pinned Python 3.14 patch in
`.python-version`, creates `.venv`, and installs the locked runtime and
development dependencies:

```powershell
uv sync --locked
uv run --locked python --version
```

### Interactive CLI

```powershell
uv run --locked lms
```

Inside the shell, run `help` to list commands. Start a new installation with
`bootstrap-admin`; that command is disabled permanently after the first
administrator is created. Use `register` for ordinary member accounts and
`login` to begin a session. Passwords are collected through masked prompts and
are not written to command history.

It can also be started as a module:

```powershell
uv run --locked python -m backend.app
```

> **Terminal appearance:** The CLI provides its own Rich/Prompt Toolkit theme,
> styled output, and interactive history. Use Windows Terminal with a monospace
> font such as Cascadia Mono or Cascadia Code; the CLI remains usable when color
> or Unicode support is unavailable.

### FastAPI backend (development)

With `DATABASE_URL` set, lifespan opens a bounded Psycopg pool and
`/health/ready` verifies schema version 3. Without that setting, `/health/live`
works and `/health/ready` returns 503. The browser API uses PostgreSQL; the
separate legacy-style CLI continues to use local SQLite.

```powershell
uv run --locked --env-file .env.development uvicorn backend.app.main:app --reload --host 127.0.0.1 --port 8000 --no-access-log
```

The API listens at `http://127.0.0.1:8000` (interactive docs at `/docs`).
`backend.app.main:app` is the canonical ASGI entry point.

### Next.js dashboard

The isolated frontend requires the Node/npm versions declared in
`frontend/package.json` and `frontend/.nvmrc`. Use `npm.cmd` when PowerShell's
execution policy blocks `npm.ps1`:

```powershell
Set-Location frontend
Copy-Item .env.local.example .env.local
& "C:\Program Files\nodejs\npm.cmd" ci
& "C:\Program Files\nodejs\npm.cmd" run dev -- --hostname 127.0.0.1
```

The browser calls same-origin Next.js API routes (`/api/v1/...`). Server-only
`BACKEND_API_URL` selects FastAPI, and `APP_ORIGIN` selects the canonical
dashboard origin; production requires both. Leave `NEXT_PUBLIC_API_BASE_URL`
empty. Database credentials never belong in Vercel or `NEXT_PUBLIC_*` variables.

Keep browser and API on the same hostname (for example `127.0.0.1`) during
local HTTP preview, then visit `http://127.0.0.1:3000`.

---

## Local PostgreSQL and Prisma development

### Prisma hosted development

[Plan 19](../development-plans/development-plan-19.md) migrated hosting to
Prisma Postgres, retaining FastAPI and Psycopg. Production and development
databases remain separate. Copy `.env.development.example` to the ignored
`.env.development` and set its private **development** direct database URL.

Use `LMS_ENVIRONMENT=development` (not `preview`) for local HTTP with a hosted
database. This mode requires TLS for PostgreSQL and loopback API/browser
settings; `local` and `test` still reject remote databases. Production keeps
HTTPS and secure cookies.

Pinned cloud CLIs are available through `scripts/cloud.ps1`, for example:

```powershell
.\scripts\cloud.ps1 prisma auth whoami --json
```

Versions live in `deploy/cloud-toolchain.json`; this tooling does not add cloud
SDKs to backend or frontend dependencies.

Run `.\scripts\dev.ps1` to print both preview commands with `.env.development`.
Prisma development does not need Docker, Supabase CLI, or Prisma ORM.

### Disposable PostgreSQL testing

Docker Engine in **WSL 2 Ubuntu** is sufficient; Docker Desktop is not
required. Start the optional isolated `catanova-test` stack inside Ubuntu from
the repository root:

```bash
sudo supabase start --workdir database/local
```

Keep FastAPI and its Python 3.14 `.venv` in Windows and connect at
`127.0.0.1:55432`. See [database/README.md](../database/README.md) for split
Windows/Linux test commands and [database/MIGRATIONS.md](../database/MIGRATIONS.md)
for ownership and compatibility rules.

The default application pool has zero minimum and five maximum connections
(three in production `render.yaml`), at most ten waiting callers, and bounded
connection/query/lock timeouts (`.env.example` lists `LMS_DB_*` settings).

---

## Developer workflows and quality checks

Validate prerequisites and print the API/dashboard commands:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\dev.ps1
```

Run the complete backend, contract, frontend, and production-build gate:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\check.ps1
```

To include the real PostgreSQL suite after starting the optional local test
stack:

```powershell
$env:LMS_TEST_POSTGRES_ADMIN_URL = 'postgresql://postgres:postgres@127.0.0.1:55432/postgres'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\check.ps1 -Postgres
```

The process-scoped bypass does not alter machine or user execution policy. Use
`-SkipFrontendBuild` only for quick local iteration; the production build is
mandatory before completion.

### Individual quality checks

```powershell
uv run --locked python -m pytest
uv run --locked pyrefly check
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked python -m backend.scripts.export_openapi --check
uv run --locked python -m backend.scripts.validate_deployment

Set-Location frontend
& "C:\Program Files\nodejs\npm.cmd" run check
```

`uv.lock` is the authoritative Python dependency lock; there is no
`requirements.txt`. In `frontend/`, run `npm.cmd run format` to apply Prettier
or `npm.cmd run format:check` to verify formatting.

---

## SQLite migration and PostgreSQL recovery

[Plan 15](../development-plans/development-plan-15.md) provides
`scripts/data-migration.ps1` for validated snapshot creation, inspection,
dry-run or committed fresh-target import, custom-format logical backup
verification, and guarded restore. Import is dry-run by default and `--commit`
is explicit. It preserves identifiers, repairs PostgreSQL sequences, compares
every table using canonical row digests, and reconciles circulation and
minor-unit financial totals before commit.

The hosted cutover is complete; do not repeat it or import records into
populated targets. Follow [`database/DATA_MIGRATION.md`](../database/DATA_MIGRATION.md)
for preconditions, credential handling, off-provider storage, rollback
contracts, and restore checks.

---

## Interactive CLI command reference

### Accounts and authentication

- `bootstrap-admin`: create the initial administrator (permanently disabled afterward)
- `register`: create a member account
- `login` / `logout` / `whoami`: manage authenticated CLI sessions
- `create-librarian`: administrator-only librarian creation
- `deactivate-account` / `deactivate-user [username]`: safe account deactivation

Passwords are hashed with Argon2id via `argon2-cffi`, prompted with masking, and
excluded from command history. Outdated hashes are upgraded transparently on
successful authentication.

### Catalog and inventory

- `books [query]`, `book <id>`, `copies <book-id>` — browse and inspect titles/copies
- `add-book`, `update-book <id>`, `add-copy <book-id> [barcode]`, `copy-status <barcode> <status>` — staff inventory management

### Circulation

- `reserve <book-id>`, `reservations`, `cancel-reservation <id>`, `loans [username]`, `renew <loan-id>` — reservations and loans
- `checkout <username> <barcode>`, `return-copy <barcode>` — staff checkout/return

Reservation queues are FIFO; checkout, renewal, and return policies are
enforced transactionally (14-day loan, max 5 active loans, max 2 renewals).

### Financial

- `fines [username]`, `fine <id>` — inspect fine history and outstanding balance
- `assess-fine <username> <amount>`, `pay-fine <id>` — staff charge and full payment
- `waive-fine <id>` — administrator waiver with recorded reason

Overdue rate: PKR 10.00 per started day, persisted as integer minor units with
immutable settlement records. Returning an overdue copy assesses the fine in
the same transaction.

### Engagement

- `request-book`, `requests [status]`, `submit-feedback`, `feedbacks [status]` — member submissions
- `review-request <id> <approved|rejected>`, `acquire-request <request-id> <book-id>`, `review-feedback <id>`, `archive-feedback <id>` — staff review

Duplicate pending requests from the same member are rejected
case-insensitively. Feedback follows a retained `new` → `reviewed` → `archived`
lifecycle.

### Insights

- `recommend [limit]`, `popular [limit]` — explainable personalized recommendations and popular available titles
- `dashboard` — staff read-only operational snapshot

### Maintenance (Administrator only)

- `db-health` — SQLite integrity, foreign keys, schema, circulation, and financial consistency checks
- `backup` / `backups` — online validated snapshots and health inventory
- `restore-backup <filename>` — staged atomic restore with explicit `RESTORE` confirmation and automatic `pre-restore` safety backup

---

## Historical release status and administrator access

- **Latest verified production release:** **2026-10-18**, commit `f658f77`
  ([PR #4](https://github.com/asteroidcrib729/catanova-lms/pull/4)).
  [Main CI run `39147084344`](https://github.com/asteroidcrib729/catanova-lms/actions/runs/39147084344)
  and [Deploy production run `39147255023`](https://github.com/asteroidcrib729/catanova-lms/actions/runs/39147255023)
  passed. See [Plan 21](../development-plans/development-plan-21.md) for
  verification scope and known limits.
- **Administrator access:** Sign in at <https://catanova.vercel.app> with your
  production administrator credentials; `/dashboard` unlocks **Accounts** and
  staff controls for that role. There is no separate `/admin` login or default
  password.
- **Legacy retirement:** The empty Supabase source project was deleted on
  2026-10-18 after verified Prisma Postgres cutover; obsolete WSL/SQLite/text
  data and old backups were removed while retaining an encrypted current
  production backup ([Plan 19](../development-plans/development-plan-19.md)).
- **Accepted limitations:** Owner-capable Prisma credentials do not provide
  isolated runtime SQL roles; free-tier Render cold starts still apply;
  automated checks are not a sustained load test.
