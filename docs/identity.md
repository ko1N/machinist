# Identity and merge authorization

## Immutable GitHub provisioning

Existing Machinist users resolve through GitHub's immutable numeric account ID (D-004). Bootstrap configuration uses
`github-id:<numeric-id>` and compares that ID with the OAuth profile. A username is display metadata, not an
authorization key.

New GitHub-login invites resolve the intended login to its numeric ID when an admin creates the invite. The
`invites.github_id` column is nullable so existing databases can migrate without inventing identities. A pending
ID-less invite requires the original secret invite transaction. It cannot auto-provision through username matching.

## Trusted merge authorization

A pipeline requests shipping through a structured `ship` step (D-006):

```yaml
- name: merge
  ship:
    review: none
    merge_gate: require
```

`review` accepts `none` or `required`. `merge_gate` accepts `require` or `optional`. Legacy
`run: machinist merge` steps fail validation with a migration error.

The runner invalidates shipping artifacts between steps, captures gate and review evidence from their named steps,
and binds the evidence to the exact local and remote head. Step-writable files cannot create a shipping handoff.

The GitHub App has Checks: write so the control plane can publish `Machinist / merge authorization`. Run tokens keep
Checks: read. Only the control-plane token requests Checks: write. Auto-merge also requires branch protection or a
ruleset that requires this check and gives the run identity no bypass. Observe mode does not publish the check.

## Security remediation

The security remediation scope includes every S1-S14 finding from the initial audit (D-007). Code-quality-only
findings are separate work. Production starts in observe mode even after the trusted merge protocol lands.
