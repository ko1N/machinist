# Decision Ledger

This file records each decision that the user made, with its reason and its history.
IDs are stable. Never renumber or delete an entry.

Statuses:

- `Accepted`: the decision is binding.
- `Rejected`: the entry names an alternative, and the rejection of that alternative is binding.
- `Superseded`: a later entry replaced this decision. Name the later ID. The entry remains for history.
- `Deferred follow-up`: the decision needs more evidence before adoption.

## Packaging and runners

**D-001 - Machinist owns its Nix package and NixOS module**
- Status: Accepted
- Decision: Add a Nix flake with a complete React/Go package, development shell, checks, and a NixOS control-plane module. The infrastructure repository imports the module and keeps host-specific values.
- Alternatives considered: Keep ad hoc binary installation and host-owned service definitions.
- Rationale: The user requested a Nix flake. The service definition stays next to the code whose configuration it generates.
- Consequences/constraints: Builds use Go 1.27.4. Other release builds require at least Go 1.26.11.
- Owning architecture section: [Nix packaging](nix-runners.md#nix-packaging)

**D-002 - Flake-aware jobs use per-repository caches**
- Status: Accepted
- Decision: Enter a root flake's dev shell after checkout and retain per-repository Go, npm, XDG, and Nix caches.
- Alternatives considered: Fresh caches for every run, or only explicit pipeline scripts.
- Rationale: The user selected automatic flake support and persistent caches because discarded build caches are a major cost.
- Consequences/constraints: Cache identity is the canonical repository. Different repositories never share mounts. Concurrent jobs for one repository share its mutable cache trust domain.
- Owning architecture section: [Flake-aware builds](nix-runners.md#flake-aware-builds)

**D-003 - gVisor is the sandbox boundary for containerized Nix builds**
- Status: Accepted
- Decision: Disable Nix's nested build sandbox in the runner image and rely on the outer gVisor job container.
- Alternatives considered: Require Nix's nested namespace sandbox inside gVisor.
- Rationale: The user selected the outer gVisor boundary after being told that Nix's nested sandbox may not work inside gVisor.
- Consequences/constraints: The image sets `sandbox = false`. Step processes remain non-root and capability-dropped inside the gVisor container.
- Owning architecture section: [Nested sandbox](nix-runners.md#nested-sandbox)

## Identity

**D-004 - OAuth provisioning uses immutable GitHub IDs**
- Status: Accepted
- Decision: Bootstrap uses `github-id:<numeric-id>`. New GitHub-login invites resolve and store numeric IDs in a nullable `invites.github_id` column.
- Alternatives considered: Recyclable usernames, or secret-link-only invites without a schema change.
- Rationale: The user selected numeric identity binding and approved the nullable column. Existing pending ID-less invites require their original secret link.
- Consequences/constraints: Existing users continue to resolve by numeric ID. SQLite and PostgreSQL migrations preserve pending invites without trusting their username alone.
- Owning architecture section: [Immutable GitHub provisioning](identity.md#immutable-github-provisioning)

## Harnesses

**D-005 - Add an OMP harness adapter**
- Status: Accepted
- Decision: Support OMP as a first-class coding-agent harness with headless JSON events and model overrides.
- Alternatives considered: Drive OMP through a generic custom command without native event or usage handling.
- Rationale: The user explicitly requested an OMP harness adapter.
- Consequences/constraints: Tasks use stdin. System prompts use protected files. Assistant text, tool actions, and usage are recorded; thinking and tool-result payloads are not.
- Owning architecture section: [OMP harness](omp-harness.md#omp-harness)

## Merge authorization

**D-006 - Shipping is trusted runner and control-plane work**
- Status: Accepted
- Decision: Replace writable `ship.json` handoffs with a structured `ship` step. The runner owns gate/review evidence and handoff creation. The control plane publishes a required check after validating the exact head, gate, review, and CI.
- Alternatives considered: Keep the current writable handoff and observe mode without fixing S1/S2.
- Rationale: The user approved the complete merge security fix and the structured wire-format change.
- Consequences/constraints: Legacy `run: machinist merge` pipelines fail with a migration error. The GitHub App needs Checks: write, but run tokens keep Checks: read. Only the control-plane token may create the required check.
- Owning architecture section: [Trusted merge authorization](identity.md#trusted-merge-authorization)

**D-007 - Remediate every audited security finding**
- Status: Accepted
- Decision: Fix S1-S14 from the security audit before the initial deployment.
- Alternatives considered: Fix only deployment-specific findings or leave Kubernetes and installer issues upstream.
- Rationale: The user asked to fix all of the reported security issues.
- Consequences/constraints: Observe mode remains the initial production policy. Code-quality-only findings are outside this remediation scope.
- Owning architecture section: [Security remediation](identity.md#security-remediation)
