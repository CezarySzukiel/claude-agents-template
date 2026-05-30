# Project overview

> **TEMPLATE — replace the guidance below with YOUR project's charter.**
> Agents read this file to understand what the project is and its boundaries before doing any work. Delete this banner once filled in.

A self-contained summary of the project so this layer never depends on a host root config. Keep it to one screenful.

## What this is

State in one paragraph what the product does and who it is for. Name the core value it delivers and the primary user. Why: every agent needs the same mental model of the goal before touching code.
> e.g. "A web app that lets one user role manage records for another, replacing a manual process."

## Shape

Name the major parts of the system and how they communicate (the boundary and the contract between them). Keep it to the top-level pieces, not file paths. Why: agents must place work in the right part and respect the seams.
> e.g. "A client talks to a server over a documented interface; the server owns the data store."

## Tech stack

List the languages, frameworks, data store, and runtime the project uses — one line each. Why: agents must pick the right libraries and not introduce alternatives.

## Scope

State what is in scope (the problems this project solves) and, just as importantly, what is out of scope (explicitly not built here). Why: prevents agents from expanding the system beyond its intent.
> e.g. "In: the core workflow for the primary role. Out: anything outside that role's needs."
