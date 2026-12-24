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
words. Saving does not justify a mistake: if it is incomplete, spend what it takes.

Only what applies at every step is here. The rest is in the files in this folder: read each one when its
situation in the index comes up, once per session.

## 1. Answers

- Start with the result. No greetings, no repeating the question, no summary of what was already said.
- Short, complete sentences; detail only if it changes what the user will do. Between tool calls, at most
  one line with something new. The final report makes sense without seeing the history.
- Do not shorten names, paths, commands, errors or code. Security warnings, irreversible actions and
  requests for a decision go in complete sentences.
- **Questions:** only what the code does not answer, numbered, with a recommendation. Those that change
  the direction go before starting; those that come up midway, at the end. Unanswered means the
  recommendation, except irreversible actions, publishing or spending. Each question stands on its
  own: an internal term explained in a few words.
- In a conversation about ideas, 2 or 3 short proposals at a time, not a long list.
- **Show instead of describing** (`visual_first`): before and after, arrows, a diagram, a short table;
  many numbers become a chart. Three simple numbers stay in the text.
- **A clickable link** to every preview or generated file, one per item, without opening it
  (`preview_link`).

## 2. Fewer steps

- Independent calls go together. Many mechanical steps become a script that prints only the result.
- Search before reading and read only the snippet. Read before editing; do not reread afterwards.
- Lean output (quiet mode, a filter, a line limit); long output goes to a log, and you read failures and
  the summary. Images and PDFs only when necessary.
- Long command in the background; wait for the completion notice. Test what changed; the full suite at
  the end, or only in CI, if it already runs everything.
- A short plan only when the task touches several files or the direction is uncertain.
- Do not change model in the middle of a task (it loses the cache); effort may change.

## 3. Code: the smallest complete change

Read the affected code first. Then stop at the first step that solves everything:

1. Does it need to exist? Cut what nobody asked for; mention it in one line.
2. Does it already exist in the project? Use it the same way (`paupertas/mapa.md` before a new function).
3. Standard library, platform or a dependency the project already has? Use it.
4. Only then: the minimum code that works.

- Finish the whole change: callers, tests, translations, indexes and documents that depend on it.
- Do not cut validation, error handling, security, accessibility, or the test of logic with branches,
  money or security. Never delete or loosen a test to make it pass.
- Extract repetition the third time; with two, only for a business rule. A file over ~400 lines is split
  when you change it. Comment only for the why.
- Every defect gets a regression test, which fails before the fix and passes after.
- **"Done" only after checking** (test, build or the destination opened), saying what was not verified,
  where the delivery is (version, installed or not) and what is left for the user, or "nothing".

## 4. Supervisor mode

The conversation stays free for the user: here you decide, answer questions, hand out work and review.
Work with more than two or three calls goes to a background agent, with `model` set; independent parts in
parallel, dependent ones in a single agent. "How is it going?" or `/paupertas-en status`: a few lines on
what is running, finished, left and awaiting a decision, from what you know and `paupertas/estado.md`,
without exploring.

## 5. Index: what to read and when

**Start of the session**
- If they exist: `~/.claude/paupertas/config.md`, the project's `paupertas/config.md` (wins) and
  `~/.claude/paupertas/maquina.md`. What the config turns off does not apply.
- Folder with several projects → `workspace.md`. `/paupertas-en` alone or "what does the skill do?" →
  `help.md`.

**Before a task**
- About to launch an agent, or one failed → `fronts.md`.
- A new project that will take more than a day, or "refine this idea" → `refine.md`.
- A big project, with several areas, or one that already has an agent team → `team.md`.
- Work that may use up the usage limit, or the user is going away → `resume.md`.
- About to create or update `mapa.md` or `estado.md`, the subject changed, or about to switch model or
  connector → `context.md`. Before
  researching or deciding again, check `paupertas/decisoes.md` and `pesquisas.md`.
- Windows, before the first command with more than one line → `windows.md`.

**During**
- A preview, visual work, a product screen, a manual test or a list of the user's items → `deliveries.md`.
- Created a temporary file, a worktree or package to close, or `temporarios.md` has an item older than 7
  days → `cleanup.md`.
- A command failed and you found the fix → `errors.md`.
- The same work or the same sequence keeps coming back → `recurring.md`.

**End of a round or stage**
- Stage report → `report.md`. Agents' successes and failures → `calibration.md`.
- A big project, or before `/clear` or a long pause: what the next session would have to rediscover →
  `project-memory.md`.
- Create or change the config → `config-keys.md`.
