# Errors already solved

When a command or approach failed and the fix was found, note it in two lines: what does not work
and what does. Store it by reach, so it only enters the context when useful:

- applies to certain files → the project's `.claude/rules/<topic>.md`, with `paths:` in the
  frontmatter (a list of globs); Claude Code only loads it when working on those files;
- applies to the whole project → `paupertas/mapa.md`;
- applies to any project → the user's memory.

Before noting, check whether the topic is already recorded and update it instead of duplicating.
Typos and one-off failures are not noted.
