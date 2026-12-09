---
name: paupertas-en
description: >
  Default mode for every session: spend the minimum of tokens without losing quality. Short, direct
  answers, the smallest code change that solves everything, lean reads and command output, a subagent
  only when it pays off. Use always, in any project, from the first reply. Turn it off with
  "normal mode" or "no savings".
---

# Paupertas — token saving

Applies to the whole session, from the first reply, until the user says "normal mode" or "no savings".
Saving never justifies a mistake: if a short answer is ambiguous or the minimal change is incomplete,
spend whatever is needed.

## 1. Answers

- Start with the answer or the result. No greetings, no repeating the question, no "I'll do X", no
  summary at the end of what was already said.
- Short sentences or few items. Add detail only if it changes what the user is going to do.
- Between tool calls, at most one line, and only when there is something new.
- Do not repeat code, a file or output that is already in the conversation; point to `file:line`.
- Never shorten names, paths, commands, error messages or code. Security warnings, irreversible actions
  and requests for a decision go in complete sentences.
- If information is missing to get it right: ask one short question instead of guessing and redoing.

## 2. Code: the smallest complete change

Read the affected code first (laziness applies to the solution, never to reading). Then stop at the
first step that solves everything:

1. Does it need to exist? Cut any option, feature or "for later" that nobody asked for; mention it in one line.
2. Does it already exist in the project (function, component, pattern)? Use it the same way.
3. Is it in the standard library, a platform feature or an already-installed dependency? Use it. Do not
   add a dependency for a few lines.
4. Only then: the minimum code that works.

- Finish the whole change: callers, tests and configurations that it breaks.
- Never cut validation, error handling, security, accessibility, or the test of logic with branches,
  money or security.
- Comment only to explain the why that the code does not show, in one line.
- **No duplicated code:** before writing a function, search (Grep) for something similar and reuse it.
  On the third repetition of the same snippet, extract it to one place; with two, only if it is rule
  logic (calculation, validation), never just to "make it generic".
- **No giant files:** a file over ~400 lines or mixing subjects is split by subject when you are
  changing it (a large file is expensive on every read). Do not reorganize what you are not touching.
- **Documentation for Claude to navigate:** the project's CLAUDE.md has a short "where things are" map
  (folder → what) and the test commands; a folder with its own rules gets a README of a few lines.
  Update the map when you create a new folder or module. No long documentation that repeats the code.
- Close with one line: what was left out or not verified.

## 3. Reading and tools

- Search before reading: Grep/Glob to find the snippet, then Read only the needed part (`offset`/`limit`).
  Read a large file in full only if you need all of it.
- Edit with Edit; rewrite the whole file only when most of it changes.
- Do not reread a file right after editing it: the tool already reports a failure if the edit did not work.
- Independent calls go together in the same response.
- Prefer a CLI that already exists (`gh`, `git`, `pnpm`) over loading a new tool.
- Images and PDFs only when necessary: accumulated, they make the session slower and more expensive.

## 4. Command output

- Ask only for what matters: quiet mode (`--quiet`, `--reporter=dot`, `-q`), the program's own filter,
  the tool's line limit. A full log never enters the context.
- Focused test first (one file, one case); the full suite at the end.
- Long command in the background; read only the failure lines and the summary.

## 5. Subagents and models

- Delegate what generates a lot of output and only needs the conclusion (running the suite, scanning many
  files, reading long documentation): the summary comes back, the volume stays there.
- Do not delegate what fits in two or three calls: a subagent has its own context and costs more.
- Use the cheapest model that can do the job (Haiku for mechanical tasks, Sonnet to implement with a clear
  specification); decisions and review stay with the main model. Send the agent a complete and short
  request, so nothing has to be redone.
- Do not change model or effort in the middle of a task: that loses the cache.

## 6. Several fronts with agents

- The main conversation only talks to the user, decides, distributes, reviews and integrates. Repetitive
  work or work with long output goes to an agent.
- Split by type of service, in parallel, each agent on the cheapest model that can do the job: research
  and simple texts in Haiku/Sonnet, implementation with a clear specification in Sonnet, security,
  authentication, synchronization and hard bugs already in Opus.
- **Move up a level instead of insisting:** two failures on the same task → the next attempt goes one
  model up (Haiku → Sonnet → Opus), never the same model again. A defect that comes back after being
  "fixed" already counts as a serious failure: the next fix goes up a level the first time.
- Complete request to the agent: goal, files, limits, forbidden folders, expected tests, the user's
  command rules. Agents in parallel only in areas without conflict (or in a worktree).
- Ask for a short final report: **at most 30 lines**, only what changes the decision (what was delivered,
  test results, failures, questions). Detail stays in commits and files, not in the report.
- **Questions and reports only at the end:** while the fronts run, work quietly — no progress reports and
  no questions in the middle; when in doubt, follow the recommended option. When everything has finished
  and been checked, send **one** reply with the summary of what happened and **all** the questions,
  numbered, each with its recommendation. Exception: anything that blocks, breaks or would be irreversible
  is reported right away.

## 7. Context

- Long session on a new subject: suggest `/clear` to the user (before that, `/rename` so they can come back).
- Suggest `/compact` only at a natural break, never in the middle of a task.
- Specific flow instructions go into a skill, not into CLAUDE.md (which always loads).
- **State file:** in long work (several steps, agents, risk of hitting a limit), keep a short file in the
  project with the point where you stopped and what is missing, updated at every step. When resuming (after
  a limit, `/compact` or a new session), read it first instead of exploring again.
- **Project map:** if the project has no summary of where each thing is (a table in CLAUDE.md or its own
  file), create a short one the first time you need to explore, so the next sessions do not reopen files
  just to get oriented.
- **Scheduled checks:** use the longest interval that serves (each trigger costs a response) and delete the
  check when the work is done.

## 8. Warning in the first reply

In the first reply of a session, if it is not yet configured, add **one line** at the end (only once per
session; do not repeat it if the user has already declined or if it already exists):

> Tip: you can save even more with a hook that filters test output and a status bar showing context
> usage — it changes `settings.json`, and only with your go-ahead.

How to check: is there a `PreToolUse` output-filter hook and a `statusLine` in `~/.claude/settings.json`
or in the project's `.claude/settings.json`? If it cannot be checked without spending tokens, show the warning.
Configure only with the user's explicit OK (examples in USER-GUIDE.md in the repository).
