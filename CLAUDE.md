# kycflow-web

Next.js + TypeScript frontend for the KYC platform. User-facing KYC flow + admin reviewer UI.

## Agent skills

### Issue tracker

Issues live in GitHub Issues. See `docs/agents/issue-tracker.md`.

### Triage labels

Default label vocabulary (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context repo. See `docs/agents/domain.md`.

## Conventions

- Language: TypeScript (strict mode, no `any`)
- Framework: Next.js App Router
- Pages: `src/app/kyc/` (user), `src/app/admin/kyc/` (reviewer)
- No comments unless WHY is non-obvious.
