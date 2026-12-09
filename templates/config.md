# Paupertas configuration

Copy to `paupertas/config.md` in the project (applies only there) or to `~/.claude/paupertas/config.md`
(applies to all). The project one wins over the global; what is not here follows the default. Change
only the value after the colon; what comes after `#` is an explanation.

## Resume after the limit
<!-- When the usage limit runs out in the middle of a big job, Claude can come back by itself after the reset.
     It only works with the session open and the computer on; when everything ends, the schedules are deleted. -->
- resume: ask                     # ask = asks at the start of each big job | always with agents = turns on by itself whenever agents are launched | never = does not ask nor schedule
- reset_5h: in 5 hours            # when the 5-hour limit renews: "in 5 hours" or a fixed time (HH:MM)
- weekly_resume: no               # yes = also schedules the return at the weekly limit reset | no
- weekly_reset: friday 21:00      # day and time the weekly limit renews (used only with weekly_resume: yes)

## Replies
- replies: short                  # short = direct, no detours | normal = explains more
- language: en-US                 # language of the replies
- questions: auto                 # auto = long work keeps the questions for the end, a short task asks right away | at the end = always at the end | right away = whenever it comes up

## Code
- code: full                      # how much to cut what was not asked: lite = a little (critical system) | full = default | ultra = the most (prototype)
- large_file: 400                 # a file with more lines than that is split by subject when it is changed; "off" to not split
- regression_tests: yes           # yes = every defect found gets a test that fails before the fix and stays in the project | no
- focused_test:                   # command to run a single test (e.g. pnpm vitest run <file>); empty = Claude finds out
- full_test:                      # command for the whole suite (e.g. pnpm test); empty = Claude finds out

## Agents
- agents_at_once: 3               # maximum number of agents running in parallel
- min_model: haiku                # cheapest model the agents may use: haiku | sonnet | opus
- max_model: opus                 # most expensive model allowed: haiku | sonnet | opus (fable only if you ask)
- failures_to_escalate: 2         # failures on the same task before trying again with a model one level up
- report_max_lines: 30            # maximum size of the report each agent returns

## Paupertas files
- map_and_state: create           # create = creates paupertas/mapa.md (what already exists to reuse) and paupertas/estado.md (where it stopped) | don't create
- in_git: yes                     # yes = the paupertas/ folder goes to git | no = goes into .gitignore
- first_reply_tip: yes            # yes = reminds once per session about the test hook and the status bar | no

## Commits and limits
- commits: English, short         # language and style of the commit messages
- commit_alone: no               # yes = Claude commits without asking | no = only when you say so
- never_touch:                    # folders Claude does not touch nor read for no reason, separated by commas (e.g. vendor/, dist/, data/)
