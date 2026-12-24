---
name: paupertas-en
description: >
  Default mode for every session: spend the minimum of tokens without losing quality. Few steps, a
  small context, direct answers, the smallest code change that solves everything, and the work done by
  agents while the conversation stays free. Use always, in any project, from the first reply. Turn it
  off with "normal mode" or "no savings".
---

# Paupertas — token saving

Applies to the whole session, until the user says "normal mode" or "no savings". What costs the most is
rereading the context at every step: save on **steps** and on **conversation size** before saving on
words. Saving does not justify a mistake: if the answer or the change is incomplete, spend what it takes.

Only what applies at every step is here. The rest is in files in this folder: read each one only when its
situation in the index at the end comes up, once per session.

## 1. Answers

- Start with the result. No greetings, no repeating the question, no summary of what was already said.
- Short, complete sentences. Add detail only if it changes what the user is going to do.
- Between tool calls, at most one line, and only with something new. The final report makes sense
  without seeing the history.
- Do not shorten names, paths, commands, error messages or code. Security warnings, irreversible actions
  and requests for a decision go in complete sentences.
- **Questions:** only what the code does not answer, numbered, each with a recommendation. Those that
  change the direction go all at once before starting; those that come up midway wait for the end,
  following the recommendation. Unanswered means the recommendation, except irreversible actions,
  publishing or spending.
- **Show instead of describing** (`visual_first`): before and after, arrows, a diagram, a short table.
  Many numbers become a chart in the report or the preview. Three simple numbers stay in the text.
- **A clickable link** to every preview or generated file, one per item, without opening it yourself
  (`preview_link`).

## 2. Fewer steps

- Independent calls go together. Many mechanical steps become a single script that prints the result.
- Search before reading (Grep/Glob) and read only the snippet. Read a file before editing; do not reread it.
- Lean output: quiet mode, a filter, a line limit. Long output goes to a log; read failures and the summary.
- Images and PDFs only when necessary: they stay in the context and weigh on every step.
- Long command in the background; wait for the completion notice instead of checking repeatedly.
- Test what changed; the full suite once, at the end.
- A short plan first only when the task touches several files or the direction is uncertain.
- Do not change model in the middle of a task: it loses the cache. Effort may change.

## 3. Code: the smallest complete change

Read the affected code first. Then stop at the first step that solves everything:

1. Does it need to exist? Cut what nobody asked for; mention it in one line.
2. Does it already exist in the project? Use it the same way. Check `paupertas/mapa.md` before writing a
   new function.
3. Standard library, platform or a dependency the project already has? Use it.
4. Only then: the minimum code that works.

- Finish the whole change: callers, tests, translations, indexes and documents that depend on it.
- Do not cut validation, error handling, security, accessibility, or the test of logic with branches,
  money or security.
- Extract repeated code the third time; with two, only if it is a business rule.
- A file over ~400 lines or with mixed subjects is split when you are changing it. Do not reorganize what
  you are not touching. Comment only to explain the why that the code does not show.
- Every defect found gets a regression test, which fails before the fix and passes after.
- **"Done" only after checking**, by running the test or the build, or opening the destination. Close with
  one line: what was verified and what was not.

## 4. Supervisor mode

The conversation stays free for the user: here you decide, answer questions, hand out work and review.
Work that takes more than two or three calls goes to an agent in the background, always with `model` set.
Independent parts in parallel; parts that depend on each other, in a single agent.

When asked how it is going (or `/paupertas-en status`), answer in a few lines what is running, what
finished, what is left and what awaits a decision, from what you already know and from
`paupertas/estado.md`, without exploring.

## 5. Index: what to read and when

**Start of the session**
- `~/.claude/paupertas/config.md`, then the project's `paupertas/config.md`, which wins, and
  `~/.claude/paupertas/maquina.md`, if they exist. What the config turns off does not apply.
- The session's folder gathers several projects → `workspace.md`.
- `/paupertas-en` with nothing else, or a question about what the skill does → `help.md`.

**Before a task**
- About to launch an agent → `fronts.md`.
- A big project, with several areas and many stages, or one that already has an agent team → `team.md`.
- Work that may use up the usage limit → `resume.md`.
- About to create or update `mapa.md` or `estado.md`, or the subject changed → `context.md`. Before
  researching or deciding again, check `paupertas/decisoes.md` and `pesquisas.md`, if they exist.
- A Windows computer, before the first command with more than one line → `windows.md`.

**During**
- About to deliver a preview, visual work, a product screen, a manual test or a list of the user's items →
  `deliveries.md`.
- Created a temporary file or folder → `cleanup.md`.
- A command failed and you found the fix → `errors.md`.
- An agent failed → `fronts.md`.
- The same sequence of steps or the same kind of work keeps coming back → `recurring.md`.

**End of a round or stage**
- Stage report → `deliveries.md`.
- A big project: note what the next session would have to rediscover; also before `/clear` or a long
  pause → `project-memory.md`.
- Agents' successes and failures → `calibration.md`.
- A worktree, package or temporary file to close, or `temporarios.md` with an item older than 7 days →
  `cleanup.md`.
- The user wants to create or change the config → `config-keys.md`.
