# Open decisions (revisit as the product matures)

> **TEMPLATE — replace the guidance below with YOUR project's unresolved decisions.**
> Agents read this file to surface unsettled choices instead of silently assuming an answer. Delete this banner once filled in.

List the decisions that are deliberately unsettled. For each, note what is open and what you'd need before committing, so agents flag the gap rather than guess. Keep the sections that apply (delete the rest, add your own).

## Access / roles model
Record which roles or permission tiers exist today and which finer distinctions are still undecided, so agents don't invent new roles on their own.
> e.g. "Whether finer-grained roles are needed depends on real usage — revisit once it reveals a separation need."

## Data retention & erasure
Note any unsettled retention periods and the erasure/anonymization flow, especially where a record carries compliance weight, so deletion isn't treated as a simple cascade.

## Resource access control
State where access to protected resources is still open (public vs. authenticated delivery), so agents confirm before exposing or restricting one.

## Production data store
Capture which engine targets are decided vs. open (sizing, auth model), and the portability target, so agents keep changes engine-neutral until settled.

## Test tooling
Note which test runners or layers are not yet chosen, so agents propose rather than assume a tool when the first test is needed.

## Background / scheduled work
Record whether deferred or recurring work uses an in-process scheduler vs. an external trigger, and where such jobs live, so agents don't hard-wire one approach.
