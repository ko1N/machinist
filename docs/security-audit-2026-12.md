# Security and code-quality audit

Audited revision: `45460e7cc81e68cca0a2c1fc9a174b9073efce70`

## Scope and method

The review covered the Go control plane, OAuth and RBAC, SQLite/PostgreSQL storage, runners, Docker and Kubernetes
sandboxes, harnesses, checkpoints, GitHub App and merge flow, React UI, updater, installers, deployment files, and
release workflows.

- Three security reviews covered the control plane, runners, and supply chain.
- Three quality reviews covered backend, runners, and frontend/deployment code.
- The main agent checked the high-impact claims against the cited code.
- `go vet ./...`: passed.
- `staticcheck v0.8.2 ./...`: passed with no diagnostics.
- `npm audit --package-lock-only`: found 0 vulnerabilities.
- `govulncheck ./...`: found `GO-2026-6859` in Go 1.26.10. The required concurrent handler read/write pattern was
  not found, so no route-level exploit is reported. Go 1.26.11 and 1.27.4 contain the fix.
- Findings use static code evidence. No exploit payloads or full test suite were run during the audit.

## Executive result

- Security: **6 high, 5 medium, and 3 low findings**.
- Code quality: **5 P1, 16 P2, and 2 P3 findings**.
- No unauthenticated route-level RBAC bypass, SQL injection, XSS, CSRF, or SSRF was confirmed.
- Machinist's merge gate is not a hard GitHub security boundary. Use observe mode and GitHub-required human review
  until trusted merge authorization is implemented and verified.
- Keep the control plane and runners on separate hosts or OS users. Do not use the supplied co-located VM units
  unchanged.
- Build with Go 1.27.4 or Go 1.26.11 or newer.

## Security findings

### S1 - High: agent credentials can bypass the merge gate

`internal/githubapp/app.go:44-52` gives run tokens `contents: write` and `pull_requests: write`. Steps receive that
token through `internal/agentrunner/local.go:49-53`. The same permissions support `gh pr merge` in
`internal/ghclient/client.go:473-477`.

A compromised agent can merge directly or push an unprotected default branch without waiting for the Machinist
gate. `github.auto_merge: false` does not remove direct GitHub permissions.

Required control: require human review initially. For auto-merge, require `Machinist / merge authorization`, which
only the control-plane identity can create after validating exact head SHA, gate, review, and CI. Run tokens must
not create that check.

### S2 - High: any step can forge merge authorization

`internal/runner/workspace.go:112-126` places step-writable scripts first on `PATH`.
`internal/runner/workspace.go:381-398` accepts any remaining `ship.json`. `internal/ship/merge.go:143-169` accepts
`WithoutReview` when no gate fields or hold are present.

An earlier step can install a `machinist` shim or write `ship.json` directly. The existing runner test at
`internal/runner/workspace_test.go:408-412` demonstrates acceptance of a shell-written handoff.

Fix: use a structured `ship` step. Trusted runner code captures gate/review evidence, invalidates artifacts between
steps, binds evidence to named steps and exact heads, and creates the handoff. Remove writable `ship.json` handling
and resolve the real executable before step-writable scripts.

### S3 - High: Docker and Kubernetes steps can forge sandbox completion

Kubernetes mounts `/exchange` read-write and treats `/exchange/done` as completion
(`internal/kuberunner/connector.go:373,411`). Docker mounts the channel read-write
(`internal/dockerrunner/connector.go:328`) and accepts a result before considering abnormal exit
(`internal/dockerrunner/connector.go:537-546`). The daemon forwards the result at
`internal/agentrunner/daemon.go:251-262`.

A step can claim success, omit stages, create checkpoints, trigger children, or request shipping. gVisor does not
protect this channel.

Fix: use different supervisor/step UIDs and a supervisor-only result channel. Reject Docker results after abnormal
exit. Validate stage coverage and lifecycle before accepting success, triggers, or shipping.

### S4 - High: supplied VM units share the control-plane and agent OS user

Both units use `User=machinist` and `/home/machinist` (`deploy/systemd/machinist-control-plane.service:8-13`,
`deploy/systemd/machinist-runner.service:10-15`). `scripts/setup-vm.sh:45-97` installs that arrangement.

A local step can read/modify the database, factory, GitHub App key, and runner token, then create an operator token.

Fix: use separate control-plane/runner users, groups, homes, and state paths in units, setup, and documentation.

### S5 - High: a forged reload state file can receive a fresh operator token

`internal/cli/reload.go:107-116` trusts a readable state-file URL. `runReload` creates an operator token through the
local database and posts it to that URL (`internal/cli/reload.go:168-236`). Deleting the token afterward does not
undo actions performed while an endpoint holds the response open.

Fix: require an explicit token for remote reload. Limit database token minting to a verified loopback listener and
a server identifier bound to the same database instance.

### S6 - High: VM bootstrap executes mutable tag content as root

`scripts/setup-vm.sh:61-62` pipes tag-addressed `install.sh` into `sh` as root. Lines 78-88 fetch units from the
same mutable tag. Lines 57-60 execute mutable Codex and Claude installers.

Fix: use files adjacent to the trusted setup checkout. Pin agent versions and verify SHA-256 archives with
reproducible hash documentation. The Nix deployment does not use this bootstrap path.

### S7 - Medium: first-time OAuth provisioning trusts recyclable usernames

Bootstrap and login invites compare usernames (`internal/tickets/auth_store.go:849,896-952`). Existing users use
immutable numeric IDs at lines 805-815. A new owner of a configured username can receive bootstrap or invited
access before the intended account is provisioned.

Fix: require `github-id:<numeric-id>` for bootstrap. Add nullable `invites.github_id` and resolve/store IDs for new
invites. Legacy ID-less invites require their original secret transaction.

### S8 - Medium: raw agent output is republished to trackers

`internal/sources/tracker.go:774-790` sends result/error text to GitHub or Linear. `clip` at lines 797-807 limits
length only. Steps can disclose credentials or private source through comments.

Fix: post generic completion/failure state and an authenticated job link, never raw output.

### S9 - Medium: Kubernetes DNS bypasses the egress allowlist

The agent NetworkPolicy permits DNS to the unrestricted cluster resolver (`internal/kuberunner/install.go:39-41`).
Credentials can leave through attacker-controlled DNS labels even when the HTTP proxy allowlist is correct.

Fix: remove the agent's unrestricted resolver. Use static proxy host aliases and permit no agent DNS path. Only the
trusted proxy resolves approved destinations.

### S10 - Medium: Kubernetes preflight can pass with unrestricted egress

`internal/kuberunner/network.go:21-27` treats any dial failure as proof of isolation. A filtered documentation
address can hide unrestricted public egress.

Fix: prove the proxy reaches a real allowed endpoint and that direct access to that endpoint fails before delivering
credentials. Test additive policies and reachable direct egress.

### S11 - Medium: Kubernetes cleanup failure preserves success

`internal/kuberunner/connector.go:122-129,250-263` appends deletion errors without changing a successful result. A
credential-bearing Pod can remain active after Machinist reports success.

Fix: do not return success until Job deletion and Pod disappearance are confirmed. Convert unconfirmed cleanup to a
failed outcome.

### S12 - Low: PostgreSQL `sslpassword` can enter logs

`internal/config/config.go:79-87` redacts `password` but not `sslpassword`. Startup and connection paths can log the
client-key passphrase.

Fix: redact both parameters and test startup and connection error paths.

### S13 - Low: short proxy chains spoof rate-limit and audit IPs

`internal/controlplane/ratelimit.go:37-43` returns the first supplied XFF address when the chain is shorter than the
configured trusted-hop count.

Fix: ignore XFF unless the complete configured chain exists, then fall back to `RemoteAddr`.

### S14 - Low: private prompts appear in process arguments

Pi and agy put prompts in argv (`internal/harness/pi.go:18-22`, `internal/harness/agy.go:19`). Claude puts the
system prompt there (`internal/harness/claude.go:17-21`).

Fix: put tasks on stdin and system prompts in protected files or supported protected descriptors. agy uses its
stream-json input protocol. The OMP adapter follows the same contract.

## Security controls that held

- Non-public routes have authentication and scope wrappers. Runner/operator tokens are separated, and runner
  mutations check run ownership.
- Tokens and session secrets use random 256-bit values and SHA-256 database hashes. Sessions enforce expiry,
  revocation, and user disablement.
- OAuth uses state, S256 PKCE, single-use transactions, and constrained return paths. HTTPS cookies are host-only,
  `HttpOnly`, `Secure`, and `SameSite=Lax`.
- Non-bearer mutations use cross-origin protection. Host canonicalization and loopback DNS-rebinding defenses exist.
- React output is escaped. Reviewed SQL uses bound parameters and allowlisted dynamic ordering.
- Request bodies and protocol messages have explicit bounds and server timeouts.
- Docker uses no mounted Docker socket, non-root users, read-only roots, dropped capabilities, no-new-privileges,
  and resource bounds.
- Kubernetes Jobs use gVisor, seccomp, non-root users, dropped capabilities, no service-account token, and no
  hostPath/hostNetwork.
- Release actions are pinned to full commit SHAs. Release assets are reproducibility-checked. Updaters verify
  archive SHA-256 and constrain extraction.

## Code-quality findings

### P1

#### Q1 - SQLite write transactions can fail during snapshot upgrade

`internal/tickets/store.go:673-681` uses deferred `BeginTx` for writes. Independent control-plane/CLI processes can
produce `SQLITE_BUSY_SNAPSHOT` on read-then-write transitions. Existing tests share one store/connection.

Correction: begin SQLite writes with `BEGIN IMMEDIATE` and test two independently opened stores deterministically.

#### Q2 - Git probe failures can produce incomplete checkpoints

`internal/runner/checkpoint.go:71-98` skips Git state when `isGitWorkTree` returns false. The probe at lines 274-277
converts execution failures into false. A resume can continue without the reviewed code.

Correction: distinguish non-repositories from execution errors, fail closed, and pass the run context into capture.

#### Q3 - A second Docker daemon can kill a live daemon's jobs

`internal/agentrunner/daemon.go:120-130` sweeps containers at startup. Labels hash only the configured data
directory (`internal/dockerrunner/connector.go:589-635`), so two daemons with one config cannot be distinguished.

Correction: hold an exclusive per-data-directory daemon lock or use live instance IDs and stale-instance detection.

#### Q4 - Harness formatting can wait for a descendant-held stdout pipe

`internal/harness/harness.go:247-273` formats synchronously and waits for process exit only after EOF. A background
descendant can retain stdout after the agent exits. Outer step timeouts limit normal runs, but lifecycle handling
is incorrect.

Correction: coordinate process exit and formatting concurrently. Any new drain bound requires user agreement.

#### Q5 - Kubernetes deployment idleness checks ignore legacy database names

`deploy/kubernetes/deploy.py:17-23` hardcodes `tickets.db`, while backup supports `tickets.db`, `jobs.db`, and
`factory.db` at lines 28-34. Deployment can scale down active legacy runners and lose its preservation baseline.

Correction: use one authoritative database selection for status and backup and test every supported filename.

### P2

| ID | Area | Finding and evidence |
|---|---|---|
| Q6 | Tracker lifecycle | An issue deleted before first tracker start is excluded from cancellation reconciliation (`internal/sources/tracker.go:723,744-746,822`). |
| Q7 | Tracker pagination | Linear/GitHub page caps discard page cursors while the timestamp advances (`linear.go:114-134`, `github_issues.go:152`, `tracker.go:375-381`). Equal-timestamp assignments can be lost. |
| Q8 | Reload | `RunToken` uses the live token minter instead of the run's pinned config (`internal/engine/engine.go:335,548,576-577`). |
| Q9 | Tracker limits | Hourly charges exist only in poller memory (`internal/sources/tracker.go:288,684`), so restart/reload can exceed the cap. |
| Q10 | Reload atomicity | Engine, intake, and schedules update sequentially (`internal/controlplane/reload.go:125,148,158,163`), allowing mixed configuration. |
| Q11 | HTTP shutdown | `Serve` suppresses a shutdown deadline when the joined error contains `http.ErrServerClosed` (`internal/controlplane/server.go:751,772-774`). |
| Q12 | Checkpoint restore | Restore failure leaves the resume stage `skipped` and drops the original checkpoint (`internal/runner/workspace.go:229-235,360-365`). |
| Q13 | Harness routing | Nested script calls are not traversed (`internal/factory/agents.go:74-81`), so a runner can claim a job without its required harness. |
| Q14 | AGY accounting | Step usage is discarded unless a final result arrives (`internal/harness/agy.go:87-120`). |
| Q15 | Process output | Natural process exit can wait forever on a blocked output writer (`internal/runner/runner.go:303-319,366-380`). |
| Q16 | Checkpoint cancellation | Capture derives a 30-second timeout from `context.Background()` (`internal/runner/checkpoint.go:54-56`). |
| Q17 | Sign-out | The UI discards failed session deletion and still shows signed-out state (`internal/controlplane/web/src/main.jsx:202-209`). |
| Q18 | Automation UI | Only `working` counts as active (`automations-view.jsx:509-510`), while the backend also reuses `waiting` tickets (`internal/tickets/store.go:1056-1058`). |
| Q19 | Job filtering | `waiting_for_ci` appears in **Needs a person** (`web/src/jobs.js:217-222,255-259`, `internal/tickets/store.go:1330-1332`). |
| Q20 | Dialog accessibility | Automation modals lack focus containment, background inertness, and focus restoration (`automations-view.jsx:299-300,538-539`). |
| Q21 | Empty states | Empty pipeline lists leave New Job and automation forms disabled without explanation (`new-job-page.jsx:109-113,158,191-208`, `automations-view.jsx:270,338-341`). |

### P3

| ID | Finding and evidence | Correction |
|---|---|---|
| Q22 | Dashboard tabs lack roving focus and Arrow/Home/End behavior (`dashboard-page.jsx:671-680`). | Implement the tab keyboard contract or use ordinary buttons. |
| Q23 | Automation front matter rejects CRLF (`internal/factory/factory.go:1593-1603`). | Normalize line endings as `ParseAgent` already does. |

Optional performance work: runner status polls every two seconds whenever signed in
(`internal/controlplane/web/src/main.jsx:24,175-187`), including routes that do not consume runner data. Scope
polling to consumers. This is static evidence, not a benchmark.

## Code-quality strengths

- Ticket transitions use row locking, generation checks, active-run uniqueness, and idempotency keys.
- Executor conformance tests cover local, Docker, and Kubernetes lifecycle behavior.
- Process cleanup, event spooling, checkpoint happy paths, and updater replacement logic have substantial tests.
- Configuration parsing is strict and rejects unknown fields.
- Frontend tests cover many observable RBAC, pagination, gate, retry, and streaming behaviors.
- CI checks that tracked frontend production assets are current.

## Remediation policy

1. Fix S1-S14 through `plans/001-security-nix-omp.md` before deployment.
2. Start production in observe mode with GitHub-required human review.
3. Keep external issue/Linear triggers disabled initially.
4. Run the control plane and runners under separate host identities.
5. Use Go 1.27.4 for the Nix package.
6. Enable auto-merge only after explicit user approval and live verification of the trusted check/ruleset flow.
7. Treat Q1-Q23 as separate code-quality remediation, not silently included security scope.
