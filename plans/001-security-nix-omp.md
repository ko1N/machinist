# Machinist Security Remediation, Nix, and OMP

Status: Approved
Target workflow: agent-orchestration

## User Requirements

- Remediate every S1-S14 finding in [the security audit](../docs/security-audit-2026-12.md) before deployment.
- Add a Nix flake, a NixOS control-plane module, and an OMP harness adapter.
- Support root-flake development shells and persistent per-repository Go, npm, XDG, and Nix caches in Docker jobs.
- Use gVisor as the outer sandbox. Disable Nix's nested sandbox in the runner image.
- Keep code-quality-only findings outside this implementation plan.
- Do not deploy or change ko1n-infra from this assignment. Infra starts after the user merges and pushes this work.

## Constraints

- Start from branch `machinist-security-nix`, based on `45460e7cc81e68cca0a2c1fc9a174b9073efce70`.
- Follow `AGENTS.md`, [the decision ledger](../docs/decisions.md), and the architecture documents in `docs/`.
- Use `coding-agent`, `nix-style`, `bash-style`, `sql-style`, and `concurrent-io` for their respective surfaces.
- Work serially in the order below. Commit one reviewed, verified slice at a time. Do not push unless the user
  explicitly authorizes that exact operation.
- Do not read or write secrets. No deployment credentials are needed for this assignment.
- Do not introduce a new limit without explicit user agreement. Pre-approved design changes are the structured
  `ship` protocol, nullable `invites.github_id`, and the outer-gVisor/Nix-sandbox boundary.
- New Nix files must be tracked before normal Git-flake evaluation. Follow `nix-style`; do not change the package
  layout to work around untracked-file invisibility.
- Every new guard needs a guard proof: break it, see its test fail, restore from a scratchpad backup with `cmp`,
  then rerun the test. Timing-sensitive tests need repeated-loop evidence.
- Subagents stop and report design decisions, schema questions, real defects, unsafe library defaults, and blocked
  files. They do not silently choose a workaround.

## Non-Goals

- No ko1n-infra edits, host deployment, DNS changes, GitHub OAuth/App creation, or runner secret setup.
- No Podman support, public repositories, external issue/Linear triggers, or auto-merge enablement.
- No live Kubernetes cluster claim without a cluster. Fake-client and conformance proof is required here.
- No fixes for code-quality-only Q1-Q23 findings unless required directly by a security remediation.

## Relevant Context

- [Full audit](../docs/security-audit-2026-12.md): S1-S14 and Q1-Q23 with file/line evidence.
- [Decisions](../docs/decisions.md): D-001 through D-007 are binding.
- [Identity and merge architecture](../docs/identity.md): structured shipping and numeric OAuth provisioning.
- [Nix runner architecture](../docs/nix-runners.md): flake execution, cache isolation, and nested-sandbox policy.
- [OMP architecture](../docs/omp-harness.md): command, input, event, and privacy contract.
- Production integration: nixbox01 runs only the control plane; Hetzner runs four Docker/gVisor jobs with 4 CPUs,
  8 GiB RAM, 512 PIDs, and 60 minutes. Production starts in observe mode and uses OMP with OpenRouter.

## Slice Plan

- [ ] Slice 1: Trusted merge protocol and runner-owned authorization (S2)
  Goal: Steps cannot shim Machinist, forge `ship.json`, or reuse another step's artifacts to request a merge.
  Acceptance:
  - Implement `ship: { review: none|required, merge_gate: require|optional }`; reject legacy
    `run: machinist merge` with a migration error.
  - Trusted runner code invalidates and captures gate/review evidence, binds it to named steps and exact heads, and
    creates the handoff. Remove writable `ship.json` handling and migrate pipelines/docs.
  - Resolve the real Machinist executable before step-writable script directories.
  - Adversarial tests cover shims, prewritten artifacts, background writers, missing stages, and head changes.
  Verification: `go test ./internal/ship ./internal/runner ./internal/factory ./internal/agentrunner`.
  Depends on: none
  Parallel: no - this is the design slice.

- [ ] Slice 2: Control-plane-only required GitHub check (S1)
  Goal: Run tokens cannot authorize a merge or satisfy branch protection themselves.
  Acceptance:
  - Split run/control-plane token permissions. The app supports Checks: write; only the control plane requests it.
  - Publish `Machinist / merge authorization` only after exact-head, gate, review, CI, and handoff validation.
  - Auto-merge requires a ruleset/branch protection that requires this check and gives the run identity no bypass.
    Observe mode does not publish the check.
  - Test direct merges, forged checks, stale heads, missing rulesets, and API failures.
  Verification: `go test ./internal/githubapp ./internal/ghclient ./internal/ship ./internal/engine`.
  Depends on: Slice 1
  Parallel: no

- [ ] Slice 3: Sandbox completion integrity and Kubernetes cleanup (S3, S11)
  Goal: Steps cannot forge results and successful runs cannot leave credential-bearing pods alive.
  Acceptance:
  - Use different supervisor/step UIDs and a supervisor-only result channel. Reject Docker results after abnormal
    exit and remove stale results before start.
  - Validate stage coverage/lifecycle for success, waiting, triggers, and shipping. Kubernetes success requires
    confirmed Job deletion and Pod disappearance.
  - Add adversarial Docker/Kubernetes conformance cases while preserving non-root steps and dropped capabilities.
  Verification: `go test ./internal/dockerrunner ./internal/kuberunner ./internal/agentrunner ./internal/runner`.
  Depends on: Slice 1
  Parallel: no

- [ ] Slice 4: Immutable OAuth provisioning, DSN redaction, and proxy fallback (S7, S12, S13)
  Goal: Close the identity, log-secret, and proxy-attribution findings.
  Acceptance:
  - Require `github-id:<numeric-id>` for bootstrap. Add nullable `invites.github_id`; resolve/store IDs for new
    invites. ID-less legacy invites require their original secret transaction.
  - Cover new/upgraded SQLite and PostgreSQL databases, wrong IDs, renames, and legacy invites. Add required schema,
    index, and query-plan coverage.
  - Redact `password` and `sslpassword`. Reject short XFF chains by falling back to `RemoteAddr`.
  Verification: `go test ./internal/tickets ./internal/controlplane ./internal/config`.
  Depends on: none
  Parallel: no

- [ ] Slice 5: Tracker disclosure and private prompt transport (S8, S14)
  Goal: Agent output and argv cannot disclose private data outside its intended boundary.
  Acceptance:
  - Replace raw tracker result/error comments with generic state plus an authenticated job link.
  - Put tasks on stdin. Put system prompts in protected mode-0600 files or supported protected descriptors for
    Claude, Pi, agy, and the future OMP adapter. agy uses documented stream-json input.
  - Inspect argv in tests and exercise token-shaped output, arbitrary private text, and vendor input protocols.
  Verification: `go test ./internal/sources ./internal/harness ./internal/cli`.
  Depends on: none
  Parallel: no

- [ ] Slice 6: Kubernetes DNS and egress preflight (S9, S10)
  Goal: Jobs cannot exfiltrate through DNS or pass preflight while direct egress is available.
  Acceptance:
  - Remove the agent's unrestricted resolver. Use static proxy host aliases and permit no agent DNS path.
  - Prove the proxy reaches a real allowed endpoint and that direct access to it fails before credentials arrive.
  - Test A/AAAA/TXT attempts, additive policies, direct egress, and proxy failure.
  Verification: `go test ./internal/kuberunner`; `python3 -m unittest discover -s deploy/kubernetes -p 'test_*.py'`.
  Depends on: Slice 3
  Parallel: no

- [ ] Slice 7: VM identity separation and verified bootstrap (S4, S6)
  Goal: Separate VM privileges and execute only verified installation content.
  Acceptance:
  - Use distinct control-plane/runner users, groups, homes, and state paths in units, setup, and docs.
  - Use adjacent trusted installer/unit files. Pin agent versions and verify SHA-256 archives with reproducible
    hash documentation. No mutable remote script execution remains.
  - Test identity separation, checksum failure preservation, and shell syntax.
  Verification: targeted setup/install tests and `bash -n scripts/setup-vm.sh install.sh`.
  Depends on: none
  Parallel: no

- [ ] Slice 8: Reload token provenance (S5)
  Goal: A forged state file cannot send a database-minted token to a remote endpoint.
  Acceptance:
  - Remote reload requires an explicitly supplied token. Database minting is limited to a verified loopback
    listener and a server identifier bound to the same database instance.
  - Test remote URLs, mismatched databases, forged IDs, and held-open responses without token disclosure.
  Verification: `go test ./internal/cli ./internal/controlplane`.
  Depends on: none
  Parallel: no

- [ ] Slice 9: Secure toolchains and the Nix flake
  Goal: Provide reproducible patched packages and a NixOS control-plane module.
  Acceptance:
  - Require Go 1.26.11 in docs/workflows and update Docker build bases. Nix uses Go 1.27.4.
  - Add `packages.machinist`, a complete React/Go build, dev shell, formatter, checks, lockfile, and
    `nixosModules.default`. Use `buildNpmPackage` and `buildGoModule` with pinned hashes.
  - The module uses a dedicated user, `/var/lib/machinist`, generated YAML, external secrets, and tolerated
    hardening. Approved service restart policy is `Restart=on-failure`, `RestartSec=5s`, and no start give-up.
  Verification: focused Nix package/module evaluation, followed by normal Git-flake evaluation after tracking.
  Depends on: Slices 1-8
  Parallel: no

- [ ] Slice 10: OMP harness adapter
  Goal: Drive OMP headlessly with private input and useful progress/usage output.
  Acceptance:
  - Register OMP in detection, agents, UI, docs, and an OMP default pipeline. Use
    `--print --mode json --no-session --no-title --auto-approve`, protected system-prompt input, and task stdin.
  - Parse real session/text/tool/usage events. Suppress thinking and tool results. Share the Pi-compatible
    formatter rather than adding a duplicate convention.
  - Test argv privacy, events, usage, failures, model overrides, detection, and pipeline behavior. Show visual
    changes to the user before commit.
  Verification: `go test ./internal/harness ./internal/cli ./internal/agentrunner`; frontend harness/badge tests.
  Depends on: Slices 5 and 9
  Parallel: no

- [ ] Slice 11: Flake-aware Docker builds and persistent per-repository caches
  Goal: gVisor jobs use repository flakes and retain dependencies without cross-repo sharing.
  Acceptance:
  - Add validated `docker.nix_flakes` and `docker.cache_directory`. Run later steps through `nix develop --command`
    when a root flake exists; leave non-flake repositories unchanged.
  - Mount per-repository `/nix` and tool caches. Set `NIX_REMOTE=local`, `XDG_CACHE_HOME`, `GOCACHE`,
    `GOMODCACHE`, and `npm_config_cache`. Use canonical repo hashes, fixed mounts, and safe host-side paths.
  - Test flake/no-flake execution, cache reuse, concurrent same-repo access, repo isolation, path handling, and
    cancellation. Do not claim live Hetzner proof in this assignment.
  Verification: `go test ./internal/config ./internal/dockerrunner ./internal/runner ./internal/agentrunner`.
  Depends on: Slices 3 and 9
  Parallel: no

- [ ] Slice 12: Closeout and integration handoff
  Goal: Reconcile the implementation and return a deployable source revision.
  Acceptance:
  - Main agent reviews the full diff, S1-S14 coverage, integration, unrelated changes, docs, decisions, and changed
    files for implicit state machines.
  - Run `test-cleanup`; retain valuable adversarial regressions and remove only feature-throwaway work.
  - Run `just check`, `nix flake check`, and `govulncheck ./...` after the last edit.
  - Mark all slices complete and report the final commit SHA, changed files, exact checks/results, guard proofs,
    unresolved issues, and the fact that live Hetzner/Kubernetes verification remains with the integration owner.
  Verification: the complete chain above.
  Depends on: Slices 1-11
  Parallel: no

## Risks And Questions

- Structured `ship` intentionally breaks legacy merge pipelines. Do not retain an insecure compatibility path.
- Checks: write is safe only if run-token minting cannot request it. Prove that with tests.
- Per-repository caches are mutable by jobs for that repository. Cross-repo mounts and cache-parent mounts are not
  permitted.
- Nix's direct per-repository stores require concurrent-access tests. Do not substitute one global store.
- New Nix files require Git tracking before normal flake evaluation.
- Stop for the user on any new limit, schema change beyond D-004, wire-format change beyond D-006, or security
  tradeoff not already recorded.

## Handoff Notes

- Return the branch for user review. Do not push unless explicitly authorized.
- The user merges and pushes `machinist-security-nix` to `ko1N/machinist#main`. The infra owner then updates the
  `machinist` input and starts infra Slice 12 in `ko1n-infra/plans/003-machinist-deployment.md`.
- Production still starts in observe mode. Enabling auto-merge needs another user decision and live ruleset proof.

## Open Items / Follow-ups

- Live Hetzner gVisor, Nix cache, and concurrent-job verification.
- Live Kubernetes conformance when a cluster is available.
- Code-quality findings Q1-Q23.
- Shared Nix binary cache and host backup operations.
