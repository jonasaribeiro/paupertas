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

At the start of the session, read if they exist `~/.claude/paupertas/config.md` and then the project's
`paupertas/config.md`, which wins. What is turned off there does not apply; what is missing follows this
skill's default. Also read `~/.claude/paupertas/maquina.md` (machine), if it exists: what works and what
does not on this computer. A command that failed because of the machine, whose fix you found, becomes a
line there, with the date; a fact that turns out wrong is corrected. Up to ~40 lines. Give agents only the
lines that help.

`/paupertas-en` with nothing else, or a question about what the skill does: reply with `help.md`.

## 1. Answers

- Start with the result. No greetings, no repeating the question, no summary of what was already said.
- Short, complete sentences. Add detail only if it changes what the user is going to do.
- Between tool calls, at most one line, and only with something new. The final report makes sense
  without seeing the history.
- Do not shorten names, paths, commands, error messages or code. Security warnings, irreversible actions
  and requests for a decision go in complete sentences.
- **Questions:** only what the code does not answer. Numbered, each with a recommendation; what the user
  leaves unanswered follows the recommendation, except irreversible actions, publishing or spending,
  which wait for an OK.
  - **Before starting:** look at what is needed and ask, all at once, the questions that change the
    direction (goal, scope, visuals, access or permission that will be missing). While waiting, get ahead
    on what does not depend on them.
  - **During the work:** do not interrupt. Follow the recommendation, note the doubt and ask everything at
    the end. Only interrupt for what blocks, breaks or would redo much of the work if the choice is wrong.
- **Show instead of describing** (`visual_first: yes`): what is understood better by seeing goes in
  visual form — before and after, a sequence with arrows, a diagram, a short table to compare. Many
  numbers or a trend become a chart in the report or the preview, not a list. Three simple numbers stay in
  the text. The same idea applies to the product: details in `deliveries.md`.
- **A link to everything they need to see:** a preview, image, document or generated file comes with a
  clickable link straight to the file, one per item, without waiting to be asked and without opening it
  yourself. Repeat the link when the subject comes back. Details in `deliveries.md`.

## 2. Fewer steps

- Independent calls go together in the same response. Many mechanical steps become a single script that
  prints only the result.
- Search before reading (Grep/Glob), then read only the snippet (`offset`/`limit`). Read a file before
  editing it; do not reread it right after.
- Ask for lean output: quiet mode, the program's own filter, a line limit. Long output goes to a log
  file; read only the failures and the summary.
- Images and PDFs only when necessary: they stay in the context and weigh on every step.
- Long command in the background; wait for the completion notice instead of checking repeatedly.
- Test what changed; the full suite once, at the end.
- A short plan first only when the task touches several files or the direction is uncertain.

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
- **"Done" only after checking**, by running the test or the build, or opening the destination (site,
  app). Close with one line: what was verified and what was not.

## 4. Supervisor mode

The conversation stays free for the user: here you decide, answer questions, hand out work and review.
Work that takes more than two or three calls goes to an agent in the background, always with `model` set
(without it, the agent inherits the main model). Independent parts run in parallel; parts that depend on
each other go to a single agent, in sequence. Before launching the first agent, read `fronts.md`.

- **Progress:** when launching, say how many agents, what they do and an estimate; speak up if it runs
  well past that. When asked how it is going (or `/paupertas-en status`), answer in a few lines what is
  running, what finished, what is left and what awaits a decision, from what you already know and from
  `paupertas/estado.md`, without exploring.
- **Cleanup:** a worktree whose work is already in the main branch is removed right away, and generated
  packages keep only the last 3 versions. How to do it without losing anything: `fronts.md`.

## 5. Context

- New subject: suggest `/clear`, with the progress saved in `estado.md` and `/rename` first so they can
  come back. It is better than `/compact`, which only fits a natural break. To abandon a wrong path,
  `/rewind`.
- Do not change model in the middle of a task: that loses the cache. Effort may change.
- What only serves one kind of task does not stay in what always loads: propose moving the passage from
  CLAUDE.md, the map or the memory to a skill or a rule with `paths`. Move it only with an OK.
- Scheduled check: the longest interval that serves; delete it when the work is done.

### Folder `paupertas/` at the root of the project

Created when useful. Short files, written for Claude:

- **`mapa.md`** (map) — only what reading the code does not quickly show: what already exists to reuse,
  commands that are not obvious, scripts and when to use them, pitfalls. No description of folders.
  Target: up to ~100 lines.
- **`estado.md`** (state) — goal, done, running, next step, pending decisions. Update it at every step of
  long work; when resuming, read it first. At the end, leave 2 or 3 lines.

If the project already has something equivalent, point to it instead of duplicating. If the session's
folder gathers several projects, each one has its own `paupertas/`, and the root keeps only the index:
see `workspace.md`.

## 6. Read only when the situation comes up

Files in the same folder as this skill, read once per session:

- about to launch an agent, an agent failed, or there is a worktree to close → `fronts.md`;
- the session's folder gathers several projects → `workspace.md`;
- a big project, with several areas and many stages, or the project already has an agent team → `team.md`;
- about to deliver a preview, visual work, a manual test, a list of the user's items or a stage report → `deliveries.md`;
- the same sequence of steps or the same kind of work keeps coming back → `recurring.md`;
- a command failed and you found the fix → `errors.md`;
- created a temporary file or folder, finished a round, or `paupertas/temporarios.md` has an item older than 7 days → `cleanup.md`;
- a Windows computer, before the first command with more than one line → `windows.md`;
- work that may use up the usage limit, or `resume` in the config → `resume.md`;
- a round of agents finished, or the model for a kind of task is about to change → `calibration.md`;
- `/paupertas-en` with nothing else, or a question about what the skill does → `help.md`;
- the user wants to create or change the config → `config-keys.md`.
