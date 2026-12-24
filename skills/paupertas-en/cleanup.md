# Cleanup: nothing temporary is left forgotten on the computer

Config `cleanup`: `yes` (default) = records and deletes what is cleared | `ask` = shows the list and waits
for an OK before deleting | `no`.

## Record when creating

Every temporary file or folder you create outside what is deleted automatically gets a line in
`paupertas/temporarios.md` (temporary), right away:

```markdown
| Path | What it is | Created | Delete when |
|---|---|---|---|
| C:/Users/ana/project-wt-login | worktree of the login front | 2026-12-23 | the work is in the main branch |
| paupertas/report-milestone-2.html | stage report | 2026-12-23 | the user answers and says they saw it |
| dist/game-0.4.zip | generated package | 2026-12-23 | there are 3 newer versions |
```

The list belongs to this machine: keep it out of git (add it to `.gitignore`).

In: worktrees, reports and previews that have served their purpose, downloads, extractions, generated
packages, one-off scripts, large logs, test databases or servers, a page published to validate or answer
(delete the publication too, after saving the answers in the project). Out: what belongs to the project and
goes to git, and the session's temporary folder that the system already cleans.

## When to clean

- At the end of each round of work and when an item meets its condition.
- When starting a session in the project, if the list has an item older than 7 days.
- When the user asks for a cleanup. In the first cleanup of a project, also look for what was left from
  before the list (`git worktree list`, old packages, old reports and previews) and show it for them to
  decide.

## Worktrees and generated packages

A worktree does not go away by itself, and each one carries dependencies, a build and another copy of the
files. The front is only done after it is clean.

- **As soon as the work is in the main branch**, check that `git -C <folder> status --short` is empty and
  that the commits are there; then `git worktree remove <folder>` and `git branch -d <branch>`, and remove its line from `temporarios.md`. No need to
  ask for the worktrees this round created. For older ones: show the list and wait for an OK.
- **Never `--force`, and never delete the folder by hand.** If git refuses, there is work in it: keep it,
  note it in `estado.md` and say so. An ignored file (`.env`, local database) goes without warning: save
  first whatever exists only there.
- **A `node_modules` that is a shortcut to another folder** (junction): remove only the shortcut first,
  with `cmd /c rmdir <folder>\node_modules`, without `/s`, so the original project keeps its dependencies.
- **Waiting for the user's test does not hold a worktree:** what they test is already in the main branch.
- **Generated packages** (zip, installer, jar in `dist` or `build`): when a new one is made, keep the last
  3, plus any the user published or asked to keep.

## How to delete without losing anything

- Delete only what is on the list, with the condition met and checked. Exact path, one at a time; never
  delete by a broad pattern or the folder above.
- First, check there is no unique work there (uncommitted changes, a file that exists only there). If
  there is, keep it and say so.
- An item with no clear condition, or one you did not create: show the list and wait for an OK.
- Once deleted, remove the line. At the end, one line: how many items and how much space was freed.
- Do not work around a blocked delete command: ask the user.
