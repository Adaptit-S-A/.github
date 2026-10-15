<!-- Merging to main deploys production. Keep this proportional to the change and delete whatever does not apply. -->

## Summary

What changes, in two or three lines. Link the work item: `KAN-XXX`.

## Context

The failure, requirement or constraint behind it, with the smallest evidence that proves it — a log line, a measurement, a reproduction.

## ✅ Validation

What was run and observed, and where. Name the environment and the check: tests, a local run, a QA deploy, a query, a probe against the live endpoint.

## 🚀 Rollout and rollback

How this reaches each environment, anything that must happen out of band and in what order, and how it is undone. Say so if a revert alone is not sufficient — a migration already applied, a contract consumers have adopted, or an imperative change Argo cannot see.

## 💥 Blast radius

What else this touches. Where relevant:

- environments, and the image pin or chart version range that moves with it
- a new or changed integration event, and the ServiceDefaults republish and bump it needs
- a database migration, and whether it is reversible and safe to land pre-merge
- data access that must stay tenant-scoped
- config or secrets that need wiring through Vault, VSO and chart env — not merely storing

## Follow-ups

Known work deliberately excluded, so reviewers do not ask for it.
