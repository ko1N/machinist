# Nix packaging and runners

## Nix packaging

The Machinist flake owns the React/Go package, development shell, checks, and NixOS control-plane module (D-001).
Nix builds use Go 1.27.4. Other supported build paths require Go 1.26.11 or newer so the Go HTTP standard-library
fix is present. The infrastructure repository supplies host-specific configuration and secret files.

The NixOS module uses a dedicated control-plane account and `/var/lib/machinist`. Configuration contains no secrets.
Secret files stay outside the Nix store.

## Flake-aware builds

When `docker.nix_flakes` is enabled, a root `flake.nix` present after checkout makes later steps run through
`nix develop --command` (D-002). A repository without a root flake keeps the existing execution path.

`docker.cache_directory` enables persistent per-repository caches. The runner derives cache identity from the
canonical repository name, never from an unchecked filesystem path. Containers mount fixed cache directories at
`/nix` and at the tool-cache location. Go, npm, and XDG cache variables point into that tool-cache location.

Different repositories never share cache mounts. Jobs for one repository share its mutable cache trust domain.
The runner does not mount the cache parent into a job. Host-side path handling must not follow a cache-root symlink
planted by a job.

The direct Nix store uses `NIX_REMOTE=local`. Nix's store locking supports concurrent access from jobs for the same
repository. Host Nix garbage collection and the build tools' own eviction manage cache maintenance.

## Nested sandbox

The runner image disables Nix's nested build sandbox and relies on the outer gVisor container (D-003). Step
processes are non-root. The container retains a read-only root filesystem, dropped capabilities, no privilege
escalation, and the operator-approved CPU, memory, PID, and time bounds.

A trusted supervisor may use a different UID to protect its result channel. Step processes must not receive the
supervisor's result-directory permissions or signal privileges.
