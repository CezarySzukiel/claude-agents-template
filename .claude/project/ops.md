# Deployment & operations

> **TEMPLATE — replace the guidance below with YOUR project's runtime, build, secrets, and logging.**
> Agents read this file to deploy and operate the app safely. Delete this banner once filled in.

Describe how the app actually runs and how to stand it up. Keep the headings that apply, delete the rest, add your own.

## Topology

Document each runtime layer (entry point, served assets, data store, asset storage), how each is run, and how they reach each other. A small table works well. Call out cross-origin/host settings that must stay in sync.
> e.g. "Each layer lists its runtime and command; note any setting that must match the host the client uses."

## Local build / smoke

Give the exact commands to install, apply pending schema changes, build, run, and health-check locally — copy-pasteable. State if a specific interpreter/toolchain wrapper must be used.
> e.g. "Install deps -> apply migrations -> build -> start -> hit the health endpoint."

## Secrets & config

Say where config is read from, what must never be committed (ship an example file instead), and how to rotate sensitive keys plus the blast radius of rotation. Note any external tools the host must provide.
> e.g. "Secrets come from an ignored env file; commit only a template; document key rotation and its impact on sessions."

## Database

State that every schema change ships through the migration tool and is applied on deploy, how to check the current revision, and the backup/restore expectation for both the data store and any separate asset storage before risky changes.

## Logging

Specify the log format and what must never appear in log bodies (PII, secrets, tokens, raw content). Note any regulatory constraint that drives this.
> e.g. "Structured logs; reference entities by id only — no personal data, secrets, or raw payloads."
