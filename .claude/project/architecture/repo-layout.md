# Repository layout

> **TEMPLATE — replace the guidance below with YOUR project's directory tree.**
> Agents read this file to know where code, tests, assets, and config live so new files land in the right place. Delete this banner once filled in.

## Directory tree

Show the repo as an annotated tree in a code block. Include the top-level folders, the
key subfolders inside each major component, and a one-line comment on what each holds.
Keep it shallow — show structure, not every file.

> e.g.
> ```
> <repo>/
> ├── <entrypoint config / project manifest>
> ├── <agent/config dir>/          # operating model + project layer
> ├── <component-a>/               # one major part of the system
> │   ├── <source dir>/            # code, grouped by responsibility
> │   └── <tests dir>/             # mirrors the source layout
> └── <component-b>/               # another major part
> ```

## Where things go

State the rule for each kind of file: source vs. tests vs. config vs. generated. Name the
canonical location so agents don't scatter equivalents. Note any "mirror the source tree"
convention for tests.

## Generated / ignored paths

List directories that are runtime-only, build output, or otherwise version-control
ignored, and say how they are created so agents never edit or commit them.

> e.g. "The dependency/build dir and the runtime asset dir are ignored; recreate them with the documented setup step."

## Notes

Capture anything non-obvious about the layout: how components are organized (by layer vs.
by feature), how commands must be invoked relative to these paths, and what to back up
separately. Link to the deeper docs (module boundaries, data model) rather than repeating
them.
