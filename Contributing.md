# Contributing

## Workflow

1. Branch off `staging` (not `main`) — see [Deployment](Deployment) for the full 2-tier model + rationale.
   ```bash
   git checkout -b <branch-name> staging
   ```
2. Open a PR into `staging`. Both `main` and `staging` are branch-protected with real, required CI checks (`build (20.x)`/`build (22.x)` — `npm ci && npm run build && npm test`) — a PR cannot merge until both are green on that exact commit, and nobody (including the owner) can push directly to either branch.
3. `staging` → `main` only happens through the release step: a real merge commit (not squash), a version bump, and a git tag. This is a separate, explicit step from merging a feature PR into `staging`.
4. Merging to `main` auto-deploys — see [Deployment](Deployment).

If using Claude Code: `/ship` covers steps 1-2 (commit, push, optionally open+merge the PR into `staging`); `/release` covers step 3.

## Branch naming

No strict convention, but most historical branches follow `<issue-number>-<short-slug>` when tied to a tracked issue, or `<type>-<short-slug>` (e.g. `fix-idor-broken-access-control`) for ad-hoc work.

## Before opening a PR

```bash
npm run build   # must be clean — no tsc errors (this is the typecheck)
npm test        # must be green — jest --passWithNoTests
npm run lint    # eslint . — don't add new errors (CI doesn't gate it yet; /release reports it vs main)
```

`src/` must not use `any`, `!` non-null assertions or `@ts-ignore` (enforced by `eslint.config.mjs`; relaxed only for `src/__tests__/**`). Import via the `@/` alias.

## Testing

- Config: `jest.config.ts` — `ts-jest` preset, root `src/`, alias `@/* → src/*`.
- Test files: `src/__tests__/`, mirroring `src/` by feature area.
- Coverage as of v2.2.2: 52 suites / ~476 tests (the real-Puppeteer ATS integration test is skipped when `CI_NO_CHROME` is set). At v1.7.0 it was 24 suites / 136 tests, spanning auth (service/controller/refresh), candidate self-service (upload/download CV, LinkedIn export parsing, visits), the shared CV-section base controller/service (including pagination, soft-delete, restore, upload-images), CV profile CRUD + default-profile synthesis, public-profile aggregation (slug/email resolution, visit recording, `?profile=` filtering), CORS config, CSRF middleware + double-submit token validation, `verifyToken` (token extraction + blacklist + session-revocation + CSRF), rate limiting, request logging, PDF and DOCX export, and DB connection handling.
- Historically thin spots (education/experience/award/certificate/project/reference CRUD controllers themselves, `querySafe`, `tokenBlacklist`, most i18n utils) — cross-check `src/__tests__/` directly for current state before assuming a gap still exists; this list drifts as new sections get their own tests.

When intentionally changing response behavior (e.g. a message string, a default language, a function's parameter signature), update the corresponding test assertions in the same PR and say so explicitly in the PR description — don't let a broken assertion linger as "expected to fail."

## Issue tracker

Bugs and feature proposals are tracked as GitHub Issues on this repo (`datvt243/resume-nodejs-api`), using labels: `bug`, `enhancement`, `security`, `refactor`, `testing`, `performance`, `devops`, `documentation`. An issue closed by a release PR's `Closes #N` only fires once that PR lands on `main` (the default branch) — merging into `staging` alone never auto-closes it, even if the PR body says so (see [Deployment](Deployment)). `TODO.md` at the repo root has a broader (though not always current) gap-analysis snapshot — cross-check it against actual code/issues before trusting it, since it isn't updated automatically as fixes land.

## Agent-hub workflow (Claude Code)

Tracked code work goes through agent-hub (`agent-hub/README.md`): `/todo "<task>"` (or `/worker implementer` → `/worker verifier`) → `/ship [--merge]` → `/release`.

## Commit / PR conventions

- Conventional-ish prefixes: `feat:`, `fix:`, `fix(security):`, `chore:`, `docs:`, `ci:`, `refactor:`.
- PR descriptions should include a **Test plan** checklist (build/test commands run, plus any manual/live verification performed) — this repo has a history of shipping bugs that only surfaced via live testing, not unit tests alone (see [Security](Security)'s incident history), so documenting what was actually exercised matters.
