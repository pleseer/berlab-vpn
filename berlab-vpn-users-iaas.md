# Berlab VPN users as a service (new repo)

> **Rules (read before every task):**
> - Edit ONLY: Task checkboxes, Completion Summary, Session State, and sections during /buzz or /bedtime
> - Out-of-scope work → /report
> - Before finishing → /buzz
> - If you accidentally edited TRACKER.md → revert and tell Queen

**Priority:** Medium
**Points:** 2
**Blocked By:** - (`fmc-vpn` approvers needed before Phase 2)

## Objective

The repo `pleseer/berlab-vpn` lets the team, through GitHub Actions:

- **list** all Berlab RA-VPN users in the FMC local realm with their last VPN login date,
- **set-password** for one user (creates the user if missing), with the password taken only from the
  Actions secret `VPN_NEW_PASSWORD`,
- **delete** users.

FMC is the source of truth. The tool keeps no own user data, no metadata and no password.

## Why This Approach

The old repo (`ltrcld2397-vpn-users`) already solves the hard parts: FMC login with TLS diagnostics, the
pending-change guard, force-deploy, one run at a time, approval environment. It is hard-wired to
`labuser01…10`. We reuse that safety core and drop the fixed seat model.

## Technical Context

- **Source repo (read-only input):** `~/Projects/ai-pod-berlab/ltrcld2397-vpn-users`
  - `scripts/lib/fmc.sh` — config, TLS, `fmc_login`, `fmc_api`, `fmc_check_no_pending`, `deploy_ftd`
  - `.github/workflows/vpn-users.yml` — read-only `list` job + `change` job behind environment `fmc-vpn`
  - `merged_oas3.json` — FMC OpenAPI spec (untracked, 11 MB; keep out of git, reference only)
- **FMC endpoints** (domain `e276abec…`, realm `5a2aeed6…`):
  - `GET/POST /object/localrealmusers`, `GET/PUT/DELETE /object/localrealmusers/{id}`
  - `GET /analysis/useractivity` — user events; filter `username` is CONTAINS, `sort=time:desc`
  - `GET /analysis/activesessions` — currently connected users
- **Keep from the old repo:** never print FMC creds, token or password; `::add-mask::`; pending-change check
  before any write; `forceDeploy`; `concurrency` group; runner `[self-hosted, linux, berlab-github-runner]`.
- **Constraints:**
  - The FTD is shared: every deploy pushes all pending changes. Never deploy without the guard.
  - `workflow_dispatch` inputs are visible to everyone with read access — so no password input.
  - Same FMC as the LTR lab: `labuserNN` users are visible and changeable by this tool too.

## Design

### Actions (one workflow, `workflow_dispatch`)

| Action | Writes FMC | Approval | What it does |
|---|---|---|---|
| `check` | no | no | FMC login + version |
| `list` | no | no | all realm users: name, last login date, connected now |
| `set-password` | yes | `fmc-vpn` | one user; password from `VPN_NEW_PASSWORD`; creates if missing, else resets; one deploy |
| `delete` | yes | `fmc-vpn` | one or more users; one deploy |

Inputs: `action`, `users` (comma list, validated `^[a-z0-9][a-z0-9._-]{2,31}$`; exactly one for
`set-password`), `allow_pending_changes`.

### Passwords

- Only source: environment secret `VPN_NEW_PASSWORD` in `fmc-vpn`; only the approved write job can read it.
- Flow: operator runs `gh secret set VPN_NEW_PASSWORD --env fmc-vpn`, dispatches `set-password`, approves,
  gives the password to the user out of band, then deletes or changes the secret.
- Secret unset or empty → job fails before FMC login. Check length/charset against FMC rules; pass via env,
  never argv; never in logs, summary or artifacts.
- Job summary: user name and `created` or `reset`.

### Last login

1. `useractivity?username=<name>&sort=time:desc`, filter the **exact** name client-side (`labuser1` matches
   `labuser10`), keep VPN login events, take the newest `time`. No event → `never`.
2. `activesessions` for "connected now".
3. Risk: FMC keeps events only up to its DB limit, so old logins drop out (checked in the spike).

## Decisions

- **D1 Language — decided:** one stdlib-only Python CLI (`urllib`, no dependencies), called by the workflow.
- **D2 Repo setup — decided:** clean start, no history. Read the old repo for input (FMC login, TLS handling,
  pending-change guard, deploy, workflow layout) and port the logic to Python. **Open:** who approves `fmc-vpn`?

## Tasks

### Phase 0 — Spike (read-only, live FMC, needs operator OK)
- [ ] Run `check` + `list` from the old repo to confirm creds/runner still work
- [ ] `GET /analysis/useractivity?username=labuser&sort=time:desc&limit=50` — VPN login event name, `time`
      unit, oldest event available (retention)
- [ ] `GET /analysis/activesessions` while a test user is connected — confirm it shows up
- [ ] Find FMC local-realm password rules (length, allowed characters)

### Phase 1 — Repo + read-only
- [ ] Read the old repo (`scripts/lib/fmc.sh`, workflow) and note what to port
- [ ] Python CLI skeleton; port FMC login/TLS/API/pending-check/deploy from `fmc.sh`; `.gitignore` the OpenAPI spec
- [ ] `check`, `list` (last login, connected now) → table in job summary
- [ ] Workflow: read-only job without environment; lint + unit tests on PRs
- [ ] README (actions, inputs, secret names, safety)

### Phase 2 — Writes (approval env)
- [ ] `set-password`: read secret, fail if empty, validate; `POST` if missing, `PUT` if exists; one deploy
- [ ] `delete`: one or more users; one deploy
- [ ] Test on `vpntest01`: secret unset → refuses; set secret → created → VPN login → `list` shows it →
      new secret → reset → delete

## Risks / Open Questions

- RA-VPN logins may not reach FMC user activity. Fallback: FTD syslog 113039/722051 or `show vpn-sessiondb`.
- `PUT` on a local realm user may need fields beyond `password`; verify in Phase 2.
- A deploy still pushes others' pending changes; the guard stays mandatory.
- The tool can change or delete the LTR `labuserNN` users; approvers must check the names.

## Done Criteria

- [ ] `list` shows every realm user with last login date (verified against a real test login)
- [ ] `set-password` creates or resets a user from `VPN_NEW_PASSWORD`; password never appears anywhere
- [ ] `set-password` refuses to run without the secret
- [ ] Every write waits for `fmc-vpn` approval and runs one deploy; pending-change guard tested
- [ ] Lint + unit tests green in CI

---

## Session State

**Last Updated:** 2026-12-23
**Current Task:** D1 (Python) and D2 (clean start) decided
**Next Step:** Phase 0 spike, then Phase 1; name `fmc-vpn` approvers before Phase 2
**Context Notes:** API facts taken from `ltrcld2397-vpn-users/merged_oas3.json` (untracked)

---

## Completion Summary

**Achieved:** -
**Resume Notes:** -
