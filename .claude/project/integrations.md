# Integrations

> **TEMPLATE — replace the guidance below with YOUR project's external dependencies.**
> Agents read this file to know which outside services and tools the system relies on and how to call them safely. Delete this banner once filled in.

List the external services, APIs, and tools the system depends on. For each: what it is used for, where its config/credentials live, and any wrapper rule. Keep this current — agents trust it before reaching for outside calls.

## In scope

Document each integration the current version actually uses: its purpose, where connection settings and secrets come from (config vs. secret store — never hardcoded), and the rule that calls stay behind a service/helper rather than inline.
> e.g. "Outbound notifications go through a hosted provider; credentials come from the environment, never the repo, and all sends route through one helper."

## Local tool dependencies

Note any non-network binaries or runtimes the host must have installed, with their purpose and where the path/version is configured, so the environment can be reproduced.

## Explicitly out of scope

List integrations deliberately NOT used yet, and the design choice that keeps a future swap localized (one seam to change), so agents don't scatter calls in anticipation.
> e.g. "External identity, third-party sync, and managed object storage are out of scope for now; each is fronted by a thin seam so it can be adopted later in one place."
