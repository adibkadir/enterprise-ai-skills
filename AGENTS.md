# Repository guide

This repository contains downloadable Claude skills, not a server application.

## Commands

Run the check from the repository root. It runs offline and requires Bash and
Python 3 (standard library only).

| Task | Command or instructions |
|---|---|
| Install / sandbox setup | None. No dependencies need to be installed in a sandbox with Bash and Python 3. To install a skill in Claude, follow the [README](README.md#install). |
| Test / lint | `bash scripts/check.sh` validates the skill files and checks that the shipped archives match. There are no separate typecheck or unit-test commands. |
| Build | None. The `.skill` archives in `dist/` are checked in. |
| Start | None. There is no server to start. |

## In a factory sandbox

- Test logins: none. There is no authentication, database, or seed data.
- No environment settings, keys, or outside services are needed.
- The factory runs in PR-only mode. There is no preview, port, or health route.

## Scope and done

Edit skill source in `skills/`; do not edit built `.skill` archives in `dist/`
by hand. Keep the check offline, and do not add server, preview, or database
infrastructure.

Done means `bash scripts/check.sh` passes.

<!-- portfolio-policy:start -->
## Continuous integration

- CI is off by default. Never create, configure, enable, trigger or require CI without the owner's explicit request for this project. This includes GitHub Actions, GitLab CI, CircleCI and equivalents. Never suggest CI as routine practice. Project size, complexity, maturity or production use changes nothing.
- Shipping, deploying, merging, testing or validating grants no CI permission. Approval never carries across projects. One run means one run. Automatic runs on pushes, pull requests or schedules need separate explicit approval.
- Never require remote checks, wait for CI to merge or add protections requiring CI without separate explicit approval. Record each approved exception, its scope and duration outside this section in this project's `AGENTS.md`. Existing automation alone is not approval.
- Check triggers before publishing. If an action would start unapproved CI or protections block it, stop and report it. Never bypass protections. Preserve deployment, preview, release, backup and operational automation unless explicitly instructed otherwise.

## Targeted local validation

- Validate every change locally. Run affected unit and integration tests, lint changed files where applicable and typecheck when warranted. Verify changed flows with appropriate test data. For UI work, check desktop, mobile and relevant visual states. For documentation, read the diff and run `git diff --check`.
- Fix failures, rerun affected checks and record the checks and results in the pull request. Reserve full builds, entire test or end-to-end suites, repository-wide lint and broader regression checks for risks that warrant them or an explicit owner request.

## Independent review and merging

- After validation, a second agent must review the entire pull request diff before every merge, even with owner approval or no CI. Review correctness, regressions, security, permissions, data integrity, maintainability and relevant test coverage. Never approve your own work.
- Fix all blockers, have the independent reviewer verify the fixes and rerun affected local checks. Merge only after review and relevant checks pass. Stop and report unresolved blockers, failed relevant checks, production data changes or work outside the approved scope.
- An explicit owner instruction to ship or merge authorizes merging after these steps without asking again. Otherwise stop at the open pull request and request approval. Follow project worktree, branch and cleanup conventions.
<!-- portfolio-policy:end -->
