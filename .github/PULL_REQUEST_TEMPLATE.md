<!-- Keep the description proportional to the diff. Delete every section and line that does not apply. -->
<!-- Title: gitmoji + conventional commit, scoped to service and env — 🚑 fix(devices/production): inherit chart CPU limit -->

## Change

What changes, in one or two lines.

## Problem

The failure, requirement or constraint behind it. Give the smallest evidence that proves it — a log line, a measurement, a reproduction — not a narrative.

## Verification

How you know it works, and where it was checked. Name the environment.

## Platform impact

- **Environments**: unstable / qa / production, and whether a gitops image pin or chart version range has to move with this
- **Migration**: reversible? safe to land on the shared pre-merge database?
- **Contract**: integration event or shared type added or changed, so ServiceDefaults needs a republish and a version bump
- **Tenancy**: new reads and writes stay tenant-scoped
- **Config or secret**: wired end to end — Vault, VSO, chart env, code default — not just stored
- **Rollback**: the revert, or why a revert alone is not enough

## Out of scope

Known follow-ups deliberately excluded, so reviewers do not ask for them.
