# Context: the paupertas folder, the cache and what always loads

## Folder `paupertas/` at the root of the project

Created when useful (`map_and_state`). Short files, written for Claude:

- **`mapa.md`** (map) — only what reading the code does not quickly show: what already exists to reuse,
  commands that are not obvious, scripts and when to use them, pitfalls. No description of folders.
  Target: up to ~100 lines; if it grows, summarize.
- **`estado.md`** (state) — goal, done, running, next step, pending decisions and the standing rules the
  user gave, and the **only you can do** list (commands, sign-ups, photos, approvals), shown at the end of
  each round. Update it at every step of long work; when resuming, read it first. At the end, leave 2 or 3
  lines.

If the project already has something equivalent, point to it instead of duplicating. Several projects in
the same folder: `workspace.md`. A big project, with many sessions: layered memory in `project-memory.md`.

## New subject

Suggest `/clear`, with the progress saved in `estado.md` and `/rename` first so they can come back. It is
better than `/compact`, which only fits a natural break. To abandon a wrong path, `/rewind`.

## Not breaking the cache mid-session

These restart the cache: switching model, turning a connector on or off, turning on `/fast`, turning off
a whole tool, and compacting. Propose these changes at the start of the session or at a natural break,
never in the middle of a task. Editing files, invoking a skill and changing effort do not break it.

## What only serves one kind of task

If CLAUDE.md, the map or the memory hold a passage used only for one kind of task or for certain files,
propose moving it to a skill or a rule with `paths`, which only load when useful. Move it only with an OK.
