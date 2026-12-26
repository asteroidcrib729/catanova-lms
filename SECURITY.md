# Security Policy

CataNova takes authentication, authorization, session security, and database
integrity seriously.

## Supported Versions

Security fixes are applied to the latest revision on the default branch
(`main`). Historical releases and the retained legacy C++ reference
(`legacy/LMS_PRJ_ALG.cpp`) are not actively patched.

| Target | Supported |
| --- | --- |
| `main` (production deployment at `https://catanova.vercel.app`) | Yes |
| `pre-production` | Yes (staging/integration branch) |
| `legacy/` C++ reference source | No |

## Reporting a Vulnerability

**Please do not report security vulnerabilities in public GitHub issues, pull
requests, or discussions.**

Report suspected vulnerabilities privately using **GitHub Private Vulnerability
Reporting** (preferred):

1. Open the repository's **Security** tab on GitHub.
2. Select **Advisories → Report a vulnerability**.
3. Include a clear description, affected component/route, reproduction steps,
   and potential impact. **Do not include real user passwords, session tokens,
   or production database credentials.**

We aim to acknowledge reports within **72 hours**, provide an initial triage
assessment within **7 days**, and coordinate remediation and disclosure once a
fix is verified.

## Security Architecture & Boundaries

- **Authentication & sessions:** Argon2id password hashing (`argon2-cffi`) with
  transparent rehash-on-login; 256-bit opaque session and CSRF tokens stored
  only as SHA-256 digests in PostgreSQL; automatic session revocation via
  database trigger on account deactivation.
- **Same-origin browser boundary:** The Next.js dashboard relays `/api/v1/*`
  and `/health/*` server-side to FastAPI. Host-only `HttpOnly`, `SameSite=Lax`
  (`Secure` in production) cookies stay on the dashboard origin; database
  credentials never enter Vercel or `NEXT_PUBLIC_*`.
- **Hosted bootstrap protection:** Public first-administrator setup is
  disabled (`403`) in hosted environments; production administrators are
  provisioned only via the masked owner CLI
  (`backend.scripts.bootstrap_administrator`).
- **Concurrency & replay safety:** Mutating endpoints require
  `Idempotency-Key`, exact `Origin`, and `X-CSRF-Token`, with bounded payload
  sizes (64 KiB) and rate limits.
- **Database isolation:** Private `lms` and `catanova_admin` schemas with RLS
  enabled and checksum-pinned migrations (`database/migrations/`). API startup
  never migrates the schema.
- **Automated scanning:** CodeQL (`python`, `javascript-typescript`, `actions`),
  secret scanning (`gitleaks` + GitHub Secret Scanning with push protection),
  dependency audits (`pip-audit`, `npm audit`, Dependabot, Dependency Review),
  and workflow linting (`actionlint`).

## Accepted Operational Limitations

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for documented provider-tier
constraints, including Prisma Postgres's owner-capable runtime credential (no
isolated DML-only SQL roles) and Render Free cold starts.
