---
trigger: always_on
description: Production deployment workflow using pre-production branch, PR to main, CI gate, and merge to main.
---

# Production Deployment Workflow

This directive supersedes any earlier rule requiring agents to stop before
merging PRs into `main`. Use this workflow for every change intended for
production in `catanova-lms`:

1. **Work on `pre-production`:** Never commit or push directly to `main`. Ensure
   local `pre-production` is synced with `origin/main` before starting work.
2. **Verify locally:** Run the relevant backend/frontend/contract checks and
   confirm no secrets, credentials, or unintended files are staged.
3. **Commit and push:** Commit the verified changes to `pre-production` and push
   to `origin/pre-production`.
4. **Open a PR to `main`:** Create a clear pull request from `pre-production`
   into `main` summarizing the changes and verification results.
5. **Wait for CI:** Confirm all required checks pass on the PR (including the
   stable `CI` summary check). Do not bypass failing checks.
6. **Merge into `main`:** Merge the PR into `main` using a merge commit so the
   changes go into production.
7. **Sync branches:** Run `git fetch origin --prune`, fast-forward local `main`
   and `pre-production` (and push `pre-production`) to the merge commit, and
   verify the post-merge `main` CI run passes.

## Current Hosting Note

In this repository's current deployment configuration, `render.yaml` sets
`autoDeployTrigger: off`, Vercel sets `git_build_ignore_command: exit 0`, and
`.github/workflows/deploy-production.yml` is `workflow_dispatch` only. Until
automated deployment on `main` is explicitly enabled, do not claim a PR merge
alone updated the live Render/Vercel deployment—trigger `Deploy production`
with the merged `main` commit SHA and `DEPLOY-PRODUCTION` (or confirm whether
the user wants automated post-merge deployment enabled in the workflow).
