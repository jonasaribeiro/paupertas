# Paupertas configuration

Copy to `paupertas/config.md` in the project (applies only there) or to `~/.claude/paupertas/config.md`
(applies to all). The project one wins over the global; what is not here follows the default. Change
only the value after the colon; what comes after `#` is an explanation.

## Resume after the limit
<!-- When the usage limit runs out in the middle of a big job, Claude can come back by itself after the reset.
     In the terminal, with a subscription, Claude Code already does this on its own for the 5-hour limit.
     It only works with the session open and the computer on; when everything ends, the schedules are deleted. -->
- resume: ask                     # ask = asks at the start of each big job | always with agents = turns on by itself whenever agents are launched | never = does not ask nor schedule
- reset_5h: in 5 hours            # when the 5-hour limit renews: "in 5 hours" or a fixed time (HH:MM)
- weekly_resume: no               # yes = also schedules the return at the weekly limit reset | no
- weekly_reset: friday 21:00      # day and time the weekly limit renews (used only with weekly_resume: yes)

## Replies
- replies: short                  # short = direct, no detours | normal = explains more
- language: en-US                 # language of the replies
- questions: auto                 # auto = what changes the direction is asked before starting, and a doubt that comes up midway waits for the end | at the end = everything at the end | right away = whenever it comes up
- unanswered: recommended         # what to do with a question you did not answer: recommended = follows the recommendation (except irreversible actions, publishing or spending) | ask = asks again
- preview_link: yes               # yes = every preview or generated file comes with a clickable link, one per item | no
- result_line: yes                # a command you run writes the log to a file and ends with one RESULT line, the only one you send back | no
- batch_choice: yes               # more than ~10 items to choose become a page with buttons | no
- progress: yes                   # yes = gives an estimate when starting long work and answers "how is it going?" in a few lines | no
- visual_first: yes               # yes = shows instead of describing (before and after, diagram, chart instead of a table), in replies, reports and the product | no

## Code
- code: full                      # how much to cut what was not asked: lite = a little (critical system) | full = default | ultra = the most (prototype)
- large_file: 400                 # a file with more lines than that is split by subject when it is changed; "off" to not split
- regression_tests: yes           # yes = every defect found gets a test that fails before the fix and stays in the project | no
- focused_test:                   # command to run a single test; empty = Claude finds out
- full_test:                      # command for the whole suite; empty = Claude finds out
- check_done: yes                 # yes = only says "done" after running the test or opening the destination, and says what was not verified | no
- visual_preview: yes             # yes = visual work starts with a preview with 2 or 3 options | no
- checked_list: yes               # yes = each item of your list comes back with what was done and how to test | no

## Agents
- supervisor_mode: yes            # yes = bigger work goes to agents and the conversation stays free | always = even small work goes | no = everything in the conversation
- agents_at_once: 3               # maximum number of agents running in parallel
- min_model: haiku                # cheapest model the agents may use: haiku | sonnet | opus
- max_model: opus                 # most expensive model allowed: haiku | sonnet | opus (fable only if you ask)
- failures_to_escalate: 2         # failures on the same task before trying again with a model one level up
- calibrate_model: ask            # a kind of task that always works may go to a smaller model: ask = proposes it and shows the expected saving | on its own = tries it and says so | no
- successes_to_lower: 5           # successes in a row before proposing a smaller model
- refine: suggest                 # new project: suggest = offers rounds of questions and a critic that looks for where each choice could go wrong | no
- team: propose                   # big project: propose = suggests at the start a team of agents with roles (director, programmer, reviewer...) | no
- html_report: yes                # long work: yes = each stage closes with an HTML report, with the questions, deleted after it is answered and seen | no
- cleanup: yes                    # yes = notes every temporary file in paupertas/temporarios.md and deletes it when cleared | ask = shows the list first | no
- workspace: auto                 # folder with several projects: auto = each project with its own paupertas/ and an index at the root | no
- machine: yes                    # yes = reads and keeps ~/.claude/paupertas/maquina.md, with what works and what does not on this computer | no
- report_max_lines: 30            # maximum size of the report each agent returns

## Paupertas files
- map_and_state: create           # create = creates paupertas/mapa.md (what already exists to reuse, commands and pitfalls) and paupertas/estado.md (where it stopped) | don't create
- memory: auto                    # big project: auto = notes decisions, research and pitfalls in layers that only load when useful | no
- in_git: yes                     # yes = the paupertas/ folder goes to git | no = goes into .gitignore
- windows_help: yes               # yes = uses the list of precautions for commands on Windows | no

## Commits and limits
- commits: English, short         # language and style of the commit messages
- commit_alone: no               # yes = Claude commits without asking | no = only when you say so
- never_touch:                    # folders Claude does not touch nor read for no reason, separated by commas (e.g. vendor/, dist/, data/)
