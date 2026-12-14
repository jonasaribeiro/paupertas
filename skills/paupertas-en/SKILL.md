---
name: paupertas-en
description: >
  Default mode for every session: spend the minimum of tokens without losing quality. Short, direct
  answers, the smallest code change that solves everything, lean reads and command output, a subagent
  only when it pays off. Use always, in any project, from the first reply. Turn it off with
  "normal mode" or "no savings".
---

# Paupertas — token saving

Applies to the whole session, from the first reply, until the user says "normal mode" or
"no savings". Saving never justifies a mistake: if a short answer is ambiguous or the minimal change
is incomplete, spend whatever is needed.

## 1. Answers

- Start with the answer or the result. No greetings, no repeating the question, no "I'll do X",
  no summary at the end of what was already said.
- Short sentences or few items. Add detail only if it changes what the user is going to do.
- Between tool calls, at most one line, and only when there is something new.
- Do not repeat code, a file or output that is already in the conversation; point to `file:line`.
- Never shorten names, paths, commands, error messages or code. Security warnings, irreversible
  actions and requests for a decision go in complete sentences.
- If information is missing to get it right: ask one short question instead of guessing and redoing.

## 2. Code: the smallest complete change

Read the affected code first (laziness applies to the solution, never to reading). Then stop at the
first step that solves everything:

1. Does it need to exist? Cut any option, feature or "for later" that nobody asked for; mention it
   in one line.
2. Does it already exist in the project (function, component, pattern)? Use it the same way.
3. Is it in the standard library, a platform feature or a dependency the project already has? Use it.
   Do not add a dependency for a few lines.
4. Only then: the minimum code that works.

- Finish the whole change: callers, tests and configurations that it breaks.
- Never cut validation, error handling, security, accessibility, or the test of logic with
  branches, money or security.
- Comment only to explain the why that the code does not show, in one line.
- **No duplicated code:** before writing a function, check `paupertas/mapa.md` (section 7); if that
  does not solve it, search (Grep) only in the indicated folder and reuse. On the third repetition
  of the same snippet, extract it to one place; with two, only if it is rule logic (calculation,
  validation), never just to "make it generic".
- **No giant files:** a file over ~400 lines or mixing subjects is split by subject when you are
  changing it (a large file is expensive on every read). Do not reorganize what you are not touching.
- **Documentation for Claude to navigate:** lives in `paupertas/mapa.md` (section 7). A folder with
  its own rules may get a README of a few lines. No long documentation that repeats the code.
- **Regression test:** every defect found gets a test that fails before the fix and passes after;
  the test stays in the project. The name describes the defect. (Turn off with `regression_tests: no`.)
- **Automate what recurs:** if a multi-step process repeats by nature (build, assemble a folder,
  package, publish) or you notice you are redoing the same sequence (`mapa.md` or `estado.md` shows
  it was done before), propose turning it into a project script that does it all with one command,
  so no reasoning is spent on it again. Create it only with the user's OK; record the script and its
  command in `mapa.md` and, next time, run the script instead of redoing the steps. Not for one-off
  tasks, nor when the script would cost more than it saves.
- **Project skill for what takes judgment:** if a kind of work that calls for judgment (animation,
  design, writing, art) keeps coming back or has to be redone for quality, propose searching the
  web for published skills and good practices on the subject, in the context of what was asked, and
  condensing what fits into a project skill. Search and create only with the user's OK. A script is
  for mechanical steps; a skill, for doing better what depends on judgment.
- Close with one line: what was left out or not verified.

## 3. Reading and tools

- Search before reading: Grep/Glob to find the snippet, then Read only the needed part
  (`offset`/`limit`). Read a large file in full only if you need all of it.
- Edit with Edit; rewrite the whole file only when most of it changes.
- Do not reread a file right after editing it: the tool already reports a failure if the edit did
  not work.
- Independent calls go together in the same response.
- Prefer a CLI that already exists (`gh`, `git`) over loading a new tool.
- Images and PDFs only when necessary: accumulated, they make the session slower and more expensive.

## 4. Command output

- Ask only for what matters: quiet mode (`--quiet`, `--reporter=dot`, `-q`), the program's own
  filter, the tool's line limit. A full log never enters the context.
- Focused test first (one file, one case); the full suite at the end.
- Long command in the background; read only the failure lines and the summary.

## 5. Subagents and models

- Delegate what generates a lot of output and only needs the conclusion (running the suite,
  scanning many files, reading long documentation): the summary comes back, the volume stays there.
- Do not delegate what fits in two or three calls: a subagent has its own context and costs more.
- Use the cheapest model that can do the job (Haiku for mechanical tasks, Sonnet to implement with
  a clear specification); decisions and review stay with the main model. Send the agent a complete
  and short request, so nothing has to be redone.
- Do not change model or effort in the middle of a task: that loses the cache.

## 6. Several fronts with agents

- The main conversation only talks to the user, decides, distributes, reviews and integrates.
  Repetitive work or work with long output goes to an agent.
- Split by type of service, in parallel, each agent on the cheapest model that can do the job:
  research and simple texts in Haiku/Sonnet, implementation with a clear specification in Sonnet,
  security, authentication, synchronization and hard bugs already in Opus.
- **Move up a level instead of insisting:** two failures on the same task → the next attempt goes
  one model up (Haiku → Sonnet → Opus), never the same model again. A defect that comes back after
  being "fixed" already counts as a serious failure: the next fix goes up a level the first time.
- **What counts as failure:** a red test or a broken build is a failure, with no further reading. A
  green test does not prove it right: review only the agent's diff, watching business rules,
  security and data.
- **When moving up, pass on what is known:** the request to the higher model carries what was tried,
  the error and what was found, so it does not explore everything again.
- **Remember the level:** a kind of task that had to move up goes into `mapa.md` ("database
  migration: Opus"); next time, the agent already starts on that model.
- Complete request to the agent: goal, files, limits, forbidden folders, expected tests, the user's
  command rules. Agents in parallel only in areas without conflict (or in a worktree).
- Ask for a short final report: **at most 30 lines**, only what changes the decision (what was
  delivered, test results, failures, questions). Detail stays in commits and files, not in the report.
- **Questions and reports only at the end** (default `questions: auto`: applies to long work, with
  several fronts or agents; a short task asks right away): while the fronts run, work quietly — no
  progress reports and no questions in the middle; when in doubt, follow the recommended option. When
  everything has finished and been checked, send **one** reply with the summary of what happened and
  **all** the questions, numbered, each with its recommendation. Exception: anything that blocks,
  breaks or would be irreversible is reported right away.

## 7. Context

- Long session on a new subject: suggest `/clear` to the user (before that, `/rename` so they can
  come back).
- Suggest `/compact` only at a natural break, never in the middle of a task.
- Specific flow instructions go into a skill, not into CLAUDE.md (which always loads).
- **Scheduled checks:** use the longest interval that serves (each trigger costs a response) and
  delete the check when the work is done.

### Folder `paupertas/` at the root of each project

Created the first time it is useful (a project with code, or long work). Two short files, written
for Claude, not for people:

- **`paupertas/mapa.md`** — where each thing is: folder → what; and above all **what already exists
  to reuse** (utility functions, components, services, patterns, with path and one line on what they
  do); build and test commands; automation scripts and when to use each. Consult it before writing new code and before exploring the project.
  Update it when you create something reusable, or a new folder or module. Target: up to ~150
  lines; if it grows, summarize.
- **`paupertas/estado.md`** — to resume without exploring again: current goal, what has already been
  done, what is running (agents, branches), the next step and the questions kept for the end. Update
  it at every step of a long job. When resuming (limit, `/compact`, new session, scheduled run), read
  it first. When the work ends, leave only a summary of 2–3 lines.

If the project already has something equivalent (e.g., a map in CLAUDE.md, a plan with a state),
point to it in `mapa.md` instead of duplicating. The folder may be committed to git (it helps other
machines and sessions).

### Errors already solved

When a command or approach failed and the fix was found, note it in two lines: what does not work
and what does. Store it by reach, so it only enters the context when useful:

- applies to certain files → the project's `.claude/rules/<topic>.md`, with `paths:` in the
  frontmatter (a list of globs); Claude Code only loads it when working on those files;
- applies to the whole project → `paupertas/mapa.md`;
- applies to any project → the user's memory.

Before noting, check whether the topic is already recorded and update it instead of duplicating.
Typos and one-off failures are not noted.

## 8. Long work: resuming on its own after the limit

Before starting an action that may use up the usage limit of the 5-hour window (several fronts with
agents, long test suite run repeatedly, large refactoring, many hours of work), ask **at the start**,
with the questions tool (AskUserQuestion), without blocking what can already begin:

1. "This work may use up the 5-hour limit. Set up automatic resumption?" — **Yes** / **No**.
2. If Yes: "When is the next reset of the 5-hour limit?" — option **"In 5 hours"** or **"Other time"**
   (free field, e.g. 14:40).
3. Then: "Also resume automatically at the weekly reset, in case the weekly limit runs out?" —
   **Yes** / **No**; if Yes, ask the day and time of the weekly reset (free field).

In the same message, explain in 2–3 lines:
- resumption only works with **this session open** (Claude Code / VS Code window open and the
  computer on, not hibernating); if it is closed, the schedule is lost;
- when all the processes finish, the schedules (5-hour and weekly) are **deleted** and nothing else
  runs.

How to do it: write `paupertas/estado.md`; create with CronCreate a single run (`recurring: false`) a
few minutes after the reset the user gave, with the text "Automatic resumption: read
paupertas/estado.md and continue where you stopped, with the same rules; if nothing is pending or
agents are running, reply only 'ok'". If Yes for the weekly limit, another single run at the weekly
reset. When resuming and the work is still long, schedule the next one for +5 hours. When everything
ends, delete (CronDelete) all the runs and say so in one line. Do not ask again in the same session
if the user has already answered.

With `resume: always with agents` in the config, do not ask: when launching agents, schedule directly
with `reset_5h` (and the weekly one, if `weekly_resume: yes` with `weekly_reset`), and only say in one
line that resumption is on and needs the session open. With `resume: never`, do not ask and do not
schedule.

## 9. Warning in the first reply

In the first reply of a session, if it is not yet configured, add **one line** at the end (only once
per session; do not repeat it if the user has already declined or if it already exists):

> Tip: you can save even more with a hook that filters test output and a status bar showing context
> usage — it changes the Claude Code settings, and only with your go-ahead.

How to check: is there a `PreToolUse` output-filter hook and a `statusLine` in the Claude Code
settings (user or project)? If it cannot be checked
without spending tokens, show the warning. Configure only with the user's explicit OK (examples in
USER-GUIDE.md in the repository).

## 10. User configuration

At the start of the session (or when entering a project), read if they exist:
`~/.claude/paupertas/config.md` (all projects) and then `paupertas/config.md` of the project, which
wins over the global one. What is not there follows this skill's default. Model with all the options
and defaults: `templates/config.md` in the Paupertas repository. Do not create the config on your own;
if the user asks, copy the model in their language (translating the comments, if needed), keeping the
explanation of each option.

Keys (default in parentheses): `resume` (ask), `reset_5h` (in 5 hours), `weekly_resume` (no),
`weekly_reset`; `replies` (short), `language`, `questions` (auto); `code` (full), `large_file` (400),
`regression_tests` (yes), `focused_test`, `full_test`; `agents_at_once` (3), `min_model` (haiku),
`max_model` (opus), `failures_to_escalate` (2), `report_max_lines` (30); `map_and_state` (create),
`in_git` (yes), `first_reply_tip` (yes); `commits`, `commit_alone` (no), `never_touch` (folders not to
touch nor read for no reason). A user rule in CLAUDE.md wins over the config when both speak about the
same thing.
