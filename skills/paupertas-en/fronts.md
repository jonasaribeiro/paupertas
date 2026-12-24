# Supervisor mode: how to use agents

Config `supervisor_mode`: `yes` (default) = work that takes more than two or three calls goes to an agent;
`always` = even small work goes; `no` = everything in the conversation, an agent only for very long output.

## Handing out

- **Questions that change the direction come before launching.** An agent that starts with a doubt about
  scope redoes work.
- **One delivery per agent.** The context grows at every step: long work becomes stages, with a new agent
  for each. One agent is enough when the parts depend on each other.
- **One owner per file.** A shared file (index, translation, version file) belongs to a single agent or to
  the main conversation, when merging. In parallel on the same repository, use a worktree, and
  clean it up at the end.
- **Model always set:** check `paupertas/modelos.md` first, if it exists. With no record: Haiku only for mechanical, well-bounded tasks; Sonnet to implement with a clear
  specification, for research and for texts; Opus for security, authentication, synchronization, hard
  bugs and open-ended tasks. Do not launch agent teams or flows with dozens of them unless asked.

## A request ready to start

The agent should not spend steps finding its way. Write in the request:

- the goal, what counts as done and how to verify it (exact command);
- the absolute root folder, the files and lines that matter, what is already known;
- limits: what not to touch, forbidden folders;
- **only the rules that apply to that task**, in a few lines, instead of telling it to read rule files;
- tools the agent may not have, and to wait for a long command in the background;
- the format of the reply: at most 30 lines, with what was delivered, what was tested, failures and
  doubts. Detail stays in files. Any file the user needs to see comes back with its path, to become a link.

**Handover by file:** the agent writes down what it found and the next one reads only that. Small commits,
if the user allowed committing, protect the work from an interruption.

## While they run

- The conversation goes on: answer questions, note new requests, adjust the direction. Do not redo here
  what the agent is doing.
- Do not send a progress report with nothing new. A doubt that comes up midway follows the recommendation and
  stays in `estado.md` for the end; what blocks, breaks or is irreversible is reported right away.
- At the end, **one** reply: what happened, what was decided by recommendation and the remaining
  questions, numbered.

## Closing the front: clean up what it created

A worktree does not go away by itself, and each one carries dependencies, a build and another copy of the
files. The front is only done after it is clean.

- **As soon as the work is in the main branch**, check that `git -C <folder> status --short` is empty and
  that the commits are there; then `git worktree remove <folder>` and `git branch -d <branch>`, and remove its line from `temporarios.md`. No need to
  ask for the worktrees this round created. For older ones: show the list and wait for an OK.
- **Never `--force`, and never delete the folder by hand.** If git refuses, there is work in it: keep it,
  note it in `estado.md` and say so. An ignored file (`.env`, local database) goes without warning: save
  first whatever exists only there.
- **A `node_modules` that is a shortcut to another folder** (junction): remove only the shortcut first,
  with `cmd /c rmdir <folder>\node_modules`, without `/s`, so the original project keeps its dependencies.
- **Waiting for the user's test does not hold a worktree:** what they test is already in the main branch.
- **Before launching agents**, run `git worktree list`. If a merged front is left over, clean it first.
- **Generated packages** (zip, installer, jar in `dist` or `build`): when a new one is made, keep the last
  3, plus any the user published or asked to keep.

## Reviewing and handling failure

- A red test or a broken build is a failure, with no further reading. A green test does not prove it
  right: review only the diff, watching business rules, security and data. Do not launch another agent
  just to check what a command checks.
- **Two failures on the same task:** do not insist. Launch a new agent, with a clean context, one model up
  (Haiku → Sonnet → Opus) and the request rewritten with what was tried, the error and what was found.
  A defect that comes back after being "fixed" moves up the first time.
- **Remember the level:** the model that failed and the one that did the job go into
  `paupertas/modelos.md`.
