# Commands on Windows without repeated errors (`windows_help: yes`)

- **Code with more than one line does not go inside the command:** quotes and blocks break. Write it to a
  temporary file with Write and run the file. The same goes for a long commit message (`commit -F`).
- **Check once which scripting language exists** and note it in `maquina.md`. The Microsoft Store shortcut
  answers in place of Python when it is not on the machine; in that case, use Node or PowerShell.
- **One command per call, without chaining**, when the user allows commands by rule: if one part is not
  allowed, the whole command asks for permission. Use `git -C <folder>` instead of entering the folder.
- **If the user complains about permission requests**, suggest `/fewer-permission-prompts`. Do not work
  around a blocked command: use another safe path or ask them.
- **A folder with a copy of the same name** (Documents and OneDrive): check the repository root at the
  start and give agents the absolute path.
- **Slow search:** narrow the folder; leave out dependencies and worktrees.
