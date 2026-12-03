# Cloud agent handoff: Machinist security, Nix, and OMP

Status: Ready for implementation
Branch: `machinist-security-nix`
Base revision: `45460e7cc81e68cca0a2c1fc9a174b9073efce70`

## Current state

The security and code-quality reviews are complete. No remediation code has landed. This branch currently contains
only the audit, architecture decisions, and implementation handoff. Do not report any S1-S14 finding as fixed until
its implementation and regression tests pass.

## Start here

Read these files in order:

1. `AGENTS.md`.
2. `plans/001-security-nix-omp.md` — the approved serial slice plan and verification commands.
3. `docs/decisions.md` — binding user decisions D-001 through D-007.
4. `docs/security-audit-2026-12.md` — every finding with file/line evidence.
5. `docs/identity.md`, `docs/nix-runners.md`, and `docs/omp-harness.md` — the target architecture.

The original umbrella plan is in `ko1n-infra/plans/003-machinist-deployment.md`. Do not edit that repository in
this assignment.

## Assignment

Implement Machinist Slices 1-11, then the closeout in Slice 12. This covers:

- trusted merge authorization and the control-plane-only required check;
- Docker/Kubernetes result integrity and cleanup;
- numeric OAuth identity binding and database migration;
- tracker, proxy, DSN, and prompt confidentiality;
- Kubernetes DNS and egress preflight;
- VM account separation and verified installation content;
- reload token provenance;
- patched toolchains and the Nix flake/module;
- the OMP adapter;
- flake-aware Docker execution and persistent per-repository caches.

Code-quality-only findings are documented but are not part of this assignment.

## Binding decisions

- Use a structured `ship` step. Legacy `run: machinist merge` fails with a migration error.
- Only the control-plane token may request Checks: write. Run tokens keep Checks: read.
- Bootstrap uses numeric GitHub IDs. New invites store numeric IDs in nullable `invites.github_id`; legacy ID-less
  invites require their original secret link.
- OMP tasks use stdin and system prompts use protected files. Do not log thinking or tool-result payloads.
- Root flakes affect steps after checkout. Nix stores and tool caches are per repository, never global.
- The outer gVisor container is the sandbox boundary. Nix's nested sandbox is disabled in the runner image.
- Production starts in observe mode. Do not enable auto-merge in this assignment.

## Working method

- Work serially and commit one verified slice at a time. Do not push unless the user explicitly authorizes it.
- Run the narrow verification in each slice. Run the full chain only in closeout.
- Prove each new guard by breaking it, watching the test fail, restoring from a scratchpad backup with `cmp`, and
  rerunning the test.
- Keep tests deterministic and isolated. Do not bind fixed ports, use shared locks/paths, sleep for progress, or
  depend on external services.
- New SQL requires SQLite/PostgreSQL coverage plus the schema/index/plan tests required by `sql-style`.
- New Nix files must be tracked before normal Git-flake evaluation. Stop for the user if that requires an action
  outside your Git permissions.
- Do not read or write secrets. This assignment needs no deployment credentials.
- Stop and report any new limit, unapproved storage/wire change, unsafe library default, real test defect, or
  security tradeoff. Do not silently narrow a fix or add a workaround.

## Completion contract

Return a report with:

1. Final branch and commit SHA.
2. Changed files and behavior for every slice.
3. Every S1-S14 finding mapped to its code and regression tests.
4. Exact commands and results, including every guard proof.
5. `just check`, `nix flake check`, and `govulncheck ./...` results after the last edit.
6. Open issues, explicitly separating live Hetzner/Kubernetes verification from code defects.
7. Any user decisions needed before infra or auto-merge.

The user then merges and pushes the reviewed branch to `ko1N/machinist#main`. The infra owner updates the pinned
input and begins infra Slice 12. Do not deploy or modify infra yourself.

## Production integration values

These values guide the Nix module and runner configuration but are not deployment tasks for this assignment:

- Public endpoint: `machine.strictlypaste.xyz`; backend `core.tailscale.ip:8097` on nixbox01.
- GitHub project: `ko1N/machinist`; initial admin GitHub ID `177208107`.
- Hetzner: four Docker/gVisor jobs, each capped at 4 CPUs, 8 GiB RAM, 512 PIDs, and 60 minutes.
- OMP provider/model: OpenRouter and `openrouter/moonshotai/kimi-k3.1-pro`.
- Services restart on failure every 5 seconds without a start give-up limit.
- No native Prometheus endpoint is added or assumed.
