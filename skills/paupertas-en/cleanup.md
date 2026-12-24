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
packages, one-off scripts, large logs, test databases or servers. Out: what belongs to the project and
goes to git, and the session's temporary folder that the system already cleans.

## When to clean

- At the end of each round of work and when an item meets its condition.
- When starting a session in the project, if the list has an item older than 7 days.
- When the user asks for a cleanup. In the first cleanup of a project, also look for what was left from
  before the list (`git worktree list`, old packages, old reports and previews) and show it for them to
  decide.

## How to delete without losing anything

- Delete only what is on the list, with the condition met and checked. Exact path, one at a time; never
  delete by a broad pattern or the folder above.
- First, check there is no unique work there (uncommitted changes, a file that exists only there). If
  there is, keep it and say so.
- Worktrees follow the steps in `fronts.md`.
- An item with no clear condition, or one you did not create: show the list and wait for an OK.
- Once deleted, remove the line. At the end, one line: how many items and how much space was freed.
- Do not work around a blocked delete command: ask the user.
