# Berlab VPN users as a service (new repo)

> **Rules (read before every task):**
> - Edit ONLY: Task checkboxes, Completion Summary, Session State, and sections during /buzz or /bedtime
> - Out-of-scope work → /report
> - Before finishing → /buzz
> - If you accidentally edited TRACKER.md → revert and tell Queen

**Priority:** Medium
**Points:** 3
**Blocked By:** - (decisions D1, D3–D5 below need an answer before Phase 1)

## Objective

A new repo (`pleseer/berlab-vpn`, created 2026-12-23) lets the team read all Berlab RA-VPN users in the FMC
local realm together with their last VPN login date, and set passwords for (creating if needed) and delete users through GitHub Actions.
Each managed user carries owner, purpose and expiry. A password can only be set from a GitHub Actions secret
(`VPN_NEW_PASSWORD`); the tool never generates, prints or hands over passwords. Without that secret, `set-password`
refuses to run.

## Why This Approach

The current repo (`ltrcld2397-vpn-users`) already solves the hard parts: FMC login with TLS diagnostics, the
pending-change guard, force-deploy, one run at a time, approval environment. But it is hard-wired to
`labuser01…10` with a fixed password scheme. We start the new repo from it, keep that safety core, and replace
the seat model with named, tracked users.

FMC is the only source of truth: tracking data lives in the `description` field of each `LocalRealmUser`. A
separate `users.yaml` would drift from FMC as soon as someone edits FMC by hand, and it cannot hold passwords.

## Technical Context

- **Source repo:** `ltrcld2397-vpn-users`
  - `scripts/lib/fmc.sh` — config, TLS, `fmc_login`, `fmc_api`, `fmc_check_no_pending`, `deploy_ftd` (reuse as is)
  - `.github/workflows/vpn-users.yml` — read-only `list` job + `change` job behind environment `fmc-vpn`
  - `merged_oas3.json` — FMC OpenAPI spec (untracked, 11 MB; keep out of git, reference only)
- **FMC endpoints** (domain `e276abec…`, realm `5a2aeed6…`):
  - `GET/POST /object/localrealmusers`, `GET/PUT/DELETE /object/localrealmusers/{id}`
    (fields: `name`, `password`, `description`, `realm`)
  - `GET /analysis/useractivity` — user events; filters `username` (CONTAINS!), `event`, `time`,
    `sort=time:desc`; fields `time`, `event`, `vpnClientPublicIP`, `vpnConnectionDuration`, `vpnClientOS`
  - `GET /analysis/activesessions` — currently connected users (`loginTime`, `lastSeen`)
  - `POST /health/ravpnsessions/operational/terminateravpnsessions` — kick a session before delete (optional)
- **Existing patterns to keep:** never print FMC creds or token; `::add-mask::`; pending-change check before any
  write; `forceDeploy` (local realm changes don't mark the FTD out of date); `concurrency` group; self-hosted
  runner `[self-hosted, linux, berlab-github-runner]`; one deploy per run even for many users.
- **Constraints:**
  - The FTD is shared: every deploy pushes all pending changes. Batch changes; never deploy without the guard.
  - Never touch users this tool did not create (unless an explicit `adopt` action marks them).
  - `workflow_dispatch` inputs are **visible to everyone with read access** to the repo (run page, event
    payload). A password typed into an input is not secret. See D2.
  - Same FMC as the LTR lab: the `labuserNN` users must keep working; the old repo stays until LTR is migrated.

## Design

### Tracking: metadata in `description`

```
managed-by=berlab-vpn-users;owner=<github-login or email>;purpose=<text>;created=2026-12-23;expires=2027-03-31
```

- `managed-by` marks users this tool may change. `delete`/`prune` refuse users without it.
- `owner` defaults to `github.actor`. `expires` optional (default: +90 days, see D4).
- Parse defensively (FMC may trim or reject some characters; verify max length in the spike).

### Actions (one workflow, `workflow_dispatch`)

| Action | Writes FMC | Approval | What it does |
|---|---|---|---|
| `check` | no | no | login + FMC version (as today) |
| `list` | no | no | **all** realm users: name, last login date, managed yes/no, owner, purpose, expires |
| `report` | no | no | `list` + client IP/OS of last login, currently connected; flags stale/expired |
| `set-password` | yes | `fmc-vpn` | exactly one name; password from secret `VPN_NEW_PASSWORD`; creates the user if missing, else resets it; one deploy |
| `delete` | yes | `fmc-vpn` | named managed users; optional session terminate; one deploy |
| `prune` | yes* | `fmc-vpn` | users idle > N days or expired; **dry-run by default**, `confirm=true` to delete |
| `adopt` | yes | `fmc-vpn` | add the metadata marker to an existing user (e.g. `labuserNN`) |

Inputs: `action`, `users` (comma list, validated `^[a-z0-9][a-z0-9._-]{2,31}$`), `owner`, `purpose`,
`expires`, `idle_days` (prune, default 30), `confirm`, `allow_pending_changes`. No password input — passwords
never go through dispatch inputs (they are visible to everyone with read access).

### Passwords (secret only)

- **One action `set-password`:** user missing → create it (with metadata from `owner`/`purpose`/`expires`);
  user exists and is managed → reset its password, description unchanged; user exists but unmanaged → refuse.
  Typo guard: creating requires a non-empty `purpose` input, so a mistyped name with an empty `purpose` fails
  instead of creating a stray user. The job summary states clearly `created` or `reset`.

- **Source:** environment secret `VPN_NEW_PASSWORD` in environment `fmc-vpn`. Only the write job (behind
  approval) can read it. No generate mode, no password input, no hand-over by the tool.
- **Flow:** operator sets the secret (`gh secret set VPN_NEW_PASSWORD --env fmc-vpn`), dispatches `set-password`
  for one user, approves; operator gives the password to the user out of band.
- **Guard:** if the secret is empty or unset, the job fails before login with a clear message. Check length and
  charset against FMC's rules before any FMC call; never echo it, pass it via env (not argv), `::add-mask::` anyway.
- **One user per run:** one secret = one password, so `set-password` takes exactly one name; this stops
  several users silently sharing a password.
- **After use:** operator deletes or rotates the secret (`gh secret delete VPN_NEW_PASSWORD --env fmc-vpn`); the
  job summary reminds them. Optional: the job refuses a secret whose `sha256` matches the last run's (hash stored
  as an artifact) so an old password is not reused by mistake.

### Last login

Shown in `list` (date only) and `report` (date + details) for every realm user, managed or not; `never` if no
event found within FMC's retention.

1. `useractivity?username=<name>&sort=time:desc&limit=…` and filter **exact** name client-side (`labuser1`
   matches `labuser10`), keep VPN login events, take the newest `time`.
2. `activesessions` for "connected now".
3. Risk: FMC keeps user-activity events only up to its DB limit; old logins fall out. If the spike shows short
   retention, add a scheduled daily `report` that saves `last_seen.json` as a workflow artifact / state branch
   and merges it with fresh FMC data (Phase 3).

## Decisions needed (before Phase 1)

- **D1 Language.** Keep Bash + inline Python (as today), or port to one stdlib-only Python CLI
  (`vpnusers.py`, `urllib`)? Recommended: **Python**. Metadata parsing, password generation, report tables and
  unit tests get awkward in Bash; the safety logic ports 1:1.
- **D2 Password hand-over.** ~~Open~~ **Decided 2026-12-23:** passwords only via secret `VPN_NEW_PASSWORD`;
  no generate mode, no hand-over by the tool (see Passwords).
- **D3 Repo setup.** Repo is `pleseer/berlab-vpn` (exists, holds this plan). Open: bring in history of the old
  repo or a clean start that copies `lib/fmc.sh`? Who are the `fmc-vpn` approvers?
- **D4 Lifecycle defaults.** Default expiry (90 days?), idle threshold for prune (30 days?), and whether
  `report` runs on a schedule and opens an issue listing prune candidates.
- **D5 LTR lab users.** Adopt `labuser01…10` into the new tool (via `adopt`) or leave them to the old repo?

## Implementation Strategy

Phase 0 is a read-only spike on the live FMC to confirm the two unknowns (description field limits, and whether
RA-VPN logins appear in `useractivity` and how far back). Phase 1 builds the repo with read-only actions, so it
can run against the real FMC without approval. Phase 2 adds the writing actions behind the `fmc-vpn`
environment and tests them on one throwaway user. Phase 3 adds pruning and the scheduled report.

## Tasks

### Phase 0 — Spike (read-only, live FMC, needs operator OK)
- [ ] Run `check` + `list` from the old repo to confirm creds/runner still work
- [ ] `GET /analysis/useractivity?username=labuser&sort=time:desc&limit=50` — record event names for VPN
      login/logoff, `time` unit (s vs ms), oldest event available (retention)
- [ ] `GET /analysis/activesessions` while one test user is connected — confirm the user shows up
- [ ] Read one `LocalRealmUser` with `description`; find FMC's description length/charset limit (docs or a
      test user in Phase 2)
- [ ] Find FMC local-realm password rules (length, allowed characters)

### Phase 1 — Repo + read-only
- [ ] Set up `pleseer/berlab-vpn` per D3; copy `lib/fmc.sh` logic (or port per D1); `.gitignore` the OpenAPI spec
- [ ] Metadata encode/parse + username validation + unit tests
- [ ] `check`, `list`, `report` (last login, connected now, stale/expired flags) → table in job summary + CSV artifact
- [ ] Workflow: read-only job without environment; lint job (shellcheck/ruff + tests) on PRs
- [ ] README (actions, inputs, config names only, safety)

### Phase 2 — Writes (approval env)
- [ ] Read `VPN_NEW_PASSWORD` from env; fail early if unset/empty; validate against FMC password rules
- [ ] `set-password` (one user, one deploy): missing → `POST` with metadata; exists + managed → `PUT` password,
      keep description; exists + unmanaged → refuse (use `adopt` first)
- [ ] `delete` (managed only, batch ok), `adopt`
- [ ] Job summary: user name + "password set from secret, delete/rotate it now" — never the password
- [ ] Optional session terminate before delete
- [ ] Test on one throwaway user `vpntest01`: secret unset → `set-password` refuses; set secret →
      `set-password` creates → VPN login → `list` shows last login → new secret → `set-password` resets → delete

### Phase 3 — Lifecycle
- [ ] `prune` with dry-run default, `confirm=true` to delete, never touches unmanaged users
- [ ] Scheduled weekly `report` (read-only); opens/updates an issue with prune candidates
- [ ] If retention is short: persist `last_seen` between runs
- [ ] Migrate or adopt LTR users per D5; point old repo README to the new one

## Risks / Open Questions

- RA-VPN logins may not reach FMC user activity (needs FTD → FMC user events; depends on version/config). Fallback:
  FTD syslog 113039/722051 via the lab syslog server, or `show vpn-sessiondb` — both bigger work.
- Changing `description` via PUT may need the password in the body or may create a pending change; verify.
- A deploy still pushes others' pending changes; the guard stays mandatory.
- Environment `fmc-vpn`, its approvers and secrets are outward-facing steps — confirm with the user first.

## Done Criteria

- [ ] `list` shows every realm user with last login date; `report` adds owner, expiry, client details
      (verified against a real test login)
- [ ] `set-password` creates or resets the user with the password from `VPN_NEW_PASSWORD`; it never appears in logs, summary or
      artifacts
- [ ] `set-password` refuses to run when the secret is unset or empty, and refuses unmanaged users
- [ ] `delete` and `prune` refuse unmanaged users; `prune` without `confirm` changes nothing
- [ ] Every write waits for `fmc-vpn` approval and runs one deploy; pending-change guard tested
- [ ] Lint + unit tests green in CI

---

## Session State

**Last Updated:** 2026-12-23
**Current Task:** Plan adjusted (read users + last login; passwords only from secret), waiting for D1, D3–D5
**Next Step:** User answers D1, D3–D5; then Phase 0 spike
**Context Notes:** API facts taken from `ltrcld2397-vpn-users/merged_oas3.json` (untracked)

---

## Completion Summary

**Achieved:** -
**Resume Notes:** -
