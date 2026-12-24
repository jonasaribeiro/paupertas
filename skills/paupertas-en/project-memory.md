# Big project memory: note what the next session would have to rediscover

Config `memory`: `auto` (default) = in a project with many sessions or several areas | `no`. In a small
project, `mapa.md` and `estado.md` are enough.

## What is worth noting (and what is not)

Cut-off question: **would the next session spend steps finding this out again, without finding it by
reading the code?** If not, do not note it.

- **Worth it:** a decision and its reason, a discarded alternative, a pitfall, a standing rule from the
  user, a research result, what was tried and failed, a link between parts that the code does not show.
- **Not worth it:** a summary of the code, a description of folders, what git or the docs already keep,
  the conversation.

## Layers: each one loads only when useful

1. **Always:** `estado.md` (where it stopped) and `mapa.md` (a short index, with one line pointing to each
   file in the layers below).
2. **When the subject comes up:**
   - `paupertas/decisoes.md` (decisions) — one line per decision: date, decision, reason, what was
     discarded. Avoids debating and researching again. A replaced decision is struck through with the
     date of the new one, not deleted.
   - `paupertas/pesquisas.md` (research) — what was already researched: question, conclusion, source and
     date. Before researching again, look here; an old result is checked, not redone from scratch.
   - Notes on one area of the code (invariants, pitfalls, how to test): a rule in `.claude/rules/` with
     `paths` for the files of that area. Claude Code only loads it when someone works there.
3. **Only when missing:** git history, project documents, old conversation.

## When to note

- **At the end of each stage or round:** go through the cut-off question and note what is left, in a few
  lines. The cost is small next to what the next session saves.
- **Before `/clear`, compacting or a long pause:** update `estado.md` with the exact next step, the
  commands, the files that matter and what to read to resume.
- Right away, if the decision is important: do not leave it for the end.

## So it does not become a burden

- Written for Claude: one line per fact, with `file:line` when it points to code.
- Update instead of appending; delete what no longer applies. An old fact blocks new work.
- Caps: `mapa.md` ~100 lines, `estado.md` ~40, each subject file ~150. Over that, condense.
- When resuming, read only `estado.md` and what it points to. The others, only when the subject comes up.
