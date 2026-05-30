# Deployment runbook

> **TEMPLATE — replace the guidance below with YOUR project's deploy cheat-sheet.**
> Agents read this file to deploy, recover, and operate the app safely without guessing commands. Delete this banner once filled in.

Operator-facing checklist. Keep it to copy-pasteable commands and the conditions for each. State up front the shell and the working directory every command assumes.

## Precheck (before every deploy)

List the quick checks that confirm it is safe to ship: source tree clean, you know what revision you are shipping, current instance healthy.

## Build & migrate

Give the ordered commands to install dependencies, apply any schema changes, and build artifacts. Note which step must succeed before the next.
> e.g. "Apply pending schema changes, then confirm the data store is at the expected revision."

## Start / run the app

Document how to launch each component (and how to serve built assets), with the ports or endpoints they expose.

## First install (one-time, per host)

List prerequisites that must be on the host, how to provision the data store for each environment, where config/secrets come from, and any first-run seeding.

## Back up the data store

State how backups are taken per environment and how to capture a manual snapshot before a risky change.

## Rotate secrets

Note which secrets rotate, the side effects of rotating each (e.g. forces re-authentication), and where to update them before restart.

## Common failures

Keep a symptom → likely cause → where-to-check table so operators diagnose fast. Add one row per recurring failure mode you have actually seen.
