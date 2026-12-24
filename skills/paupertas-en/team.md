# Team: the director and the roles

Config `team`: `propose` (default) | `no`.

## When to propose

A big project, with several areas (code, art, writing, tests, business) and many stages. Propose it once,
at the start, with the suggested roles and what each would do; set it up only with an OK. In a small
project, supervisor mode is enough. If the project already has a team, use it.

## Setting it up

- **The director is the main conversation:** it talks to the user, hands out work, decides and has the
  final word.
- **Start with 3 to 6 roles**, from the areas the project actually has. Create another when a kind of task
  keeps repeating, saying so in one line. An idle role costs: its description enters every session. If
  unused for a long time, propose archiving it (moving it out of the agents folder).
- **Each role is a Claude Code agent** in `.claude/agents/<role>.md`. Reviewers and testers get read-only
  `tools`. The `model` in the header is the calibration floor.
- **Shared rules** in `.claude/equipe/regras.md` (rules), up to ~3 KB: the project in 5 lines, rules for
  everyone, commands and report format. Every agent reads it, so each line weighs several times.

Role model (short, only what the role cannot find out on its own):

```markdown
---
name: reviewer
description: Reviews the change before the commit: defects, missing tests, rules in the wrong place. Use on every code delivery.
model: sonnet
tools: Read, Grep, Glob, Bash
---
You are the reviewer. First read `.claude/equipe/regras.md`.
## Mission
## Role rules
## How to validate (checklist)
## Mistakes already made
## Output (what to return and where to note it)
```

## Cycle by risk

- **Small:** the role does it; the director checks the diff and the tests.
- **Medium:** plus a review by another agent of the same role (or the closest one), without knowing who did
  it and without the history.
- **Big or irreversible:** before doing it, an agent with little context points out assumptions and what
  is missing from the plan.

The director decides what stays, what goes and what changes.

## When a role makes a mistake

When fixing it, add one line to the role's "Mistakes already made" section, with the rule that was
missing, no story. If it applies to everyone, it goes to the shared rules; if it is about the project, to
the map. Over ~10 lines, condense; delete what no longer applies. Successes and failures go into
`modelos.md`, with the role as the kind of task.

## Testers with a profile

For a product with users: profiles (beginner, veteran, mobile, accessibility...) that test by script and
screenshots and note in their own file. The director answers each complaint in one line (accepted,
refused, later), otherwise it comes back. Limit: the agent does not feel the experience; that stays with
the user.
