## Summary

<!-- Briefly describe what changed and why. -->

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Refactor / cleanup
- [ ] Documentation
- [ ] Dependencies / CI / security

## Checklist

- [ ] Changes target `main` from `pre-production` (or a feature branch) with no secrets, `.env*`, or local recovery files staged.
- [ ] Relevant local checks passed (`scripts/check.ps1`, backend `ruff`/`pyrefly`/`pytest`, frontend `npm run check`).
- [ ] If API schemas/routes changed, `contracts/openapi.json` and `frontend/src/lib/api/generated/schema.d.ts` were regenerated (not hand-edited).
- [ ] If database behavior changed, no historical file in `database/migrations/` was altered.
- [ ] Required GitHub CI and security checks are green.
