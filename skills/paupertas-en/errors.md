# Errors already solved

When a command or approach failed and the fix was found, note it in two lines: what does not work and
what does, with the reason. Store it by reach, so it only enters the context when useful:

- applies to certain files → the project's `.claude/rules/<topic>.md`, with `paths:` in the
  frontmatter (a list of globs); Claude Code only loads it when working on those files;
- applies to the whole project → `paupertas/mapa.md`;
- applies to any project → the user's memory (it is a reminder; a rule without exceptions goes in
  CLAUDE.md, with the user's OK).

Before noting, check whether the topic is already recorded and update it instead of duplicating. Delete a
note that no longer applies: an old rule blocks new work. Typos and one-off failures are not noted.
