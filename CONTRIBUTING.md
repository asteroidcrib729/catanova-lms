# Contributing to CataNova

Thank you for helping improve CataNova — a full-stack **Library Management
System** built with Python 3.14 / FastAPI, Next.js 16, and Prisma Postgres.

## Branch & Pull Request Workflow

1. Never commit or push directly to `main`.
2. Branch from `pre-production` (or work on `pre-production`) and keep changes
   focused and reviewable.
3. Run local quality gates before pushing:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\check.ps1
   ```
   (See [docs/CLI_AND_OPS.md](docs/CLI_AND_OPS.md) for individual backend,
   frontend, and optional disposable PostgreSQL 17 test commands.)
4. If you change FastAPI request/response models or routes:
   - Re-export `contracts/openapi.json`:
     `uv run --locked python -m backend.scripts.export_openapi`
   - Regenerate frontend types in `frontend/`:
     `npm.cmd run generate:api`
   - Never hand-edit `frontend/src/lib/api/generated/schema.d.ts`.
5. Open a pull request targeting `main` and wait for **all** required checks
   (including the stable `CI` summary check and security workflows) to pass.

## Repository Conventions

- **Formatting & line endings:** Follow [.editorconfig](.editorconfig) and
  [.gitattributes](.gitattributes) (LF for source/SQL/YAML/JSON/MD; CRLF for
  `.ps1`/`.cmd`).
- **Migrations:** Applied SQL files in `database/migrations/` are immutable
  and checksum-pinned in `backend/app/postgres/migrations.py`. Never rewrite
  historical migration bytes; propose a new timestamped migration instead.
- **Secrets & data:** Never commit `.env.development`, `.env.production`,
  `frontend/.env.local`, `.local/`, database dumps, or real user records.
- **Documentation:** Store all guides, brand specs, and sequential plans
  (`development-plan-xx.md`) under `docs/`.

## Security Reports

Do not open public issues for security vulnerabilities. Follow
[SECURITY.md](SECURITY.md) to report them privately.

## License

By contributing, you agree that your contributions will be licensed under the
[Apache-2.0 License](LICENSE).
