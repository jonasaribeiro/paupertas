# Workspace with several projects

Config `workspace`: `auto` (default) | `no`. Applies when the session's folder gathers several projects
(several folders with their own repository, README or dependency file) or the user says it is a workspace.

## Layout

```
workspace/
├── paupertas/            ← only what crosses projects
│   ├── indice.md         ← one project per line (index)
│   ├── estado.md         ← active project and work involving more than one (state)
│   └── config.md         ← optional; the project's one wins
├── app-a/
│   └── paupertas/        ← map, state, models and temporary files of app-a
└── app-b/
    └── paupertas/
```

`indice.md`, built once with a quick look (list of folders and the start of each README) and updated when
a project comes in or leaves:

```markdown
| Project | Folder | What it is | Test | Note |
|---|---|---|---|---|
| Shop | app-a/ | shop website, Next.js | `make test` in the folder | uses the app-b API |
| API | app-b/ | API and database | `go test ./...` | |
```

## Navigating without exploring again

- **At the start:** read only the root's `paupertas/indice.md` and `paupertas/estado.md`.
- **The task belongs to one project:** read its `paupertas/mapa.md` and `estado.md`, and mark it as
  active in the root state. Do not read the other projects.
- **It is not clear which project:** ask before starting.
- **Switching projects:** update the state of the one you leave, mark the new one as active and read only
  its files.
- **A task that crosses projects:** the root state says which ones are involved; each project keeps its own
  progress in its folder.

## Where to save

- What applies to one project goes in its `paupertas/`: map, state, models, temporary files and errors.
- What applies to several (a shared convention, a shared script, a link between projects) goes in the root.
- Config: global, then the root's, then the project's, which wins.

## Precautions

- Commands and agents get the project's absolute folder (`git -C <project>`). Projects with separate
  repositories can have one agent each, in parallel, without conflict.
- Links: path relative to the folder where the session was opened.
- Claude Code only loads a project's `CLAUDE.md`, rules and skills after some file of it is read or edited.
  The agents in a project's `.claude/agents/` do not show up in a session opened in the workspace: for a
  team, create the roles in the root's `.claude/agents/` with the project's name in front
  (`shop-reviewer`), or open the session in the project folder.
