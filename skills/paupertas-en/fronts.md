# Supervisor mode: how to use agents

Config `supervisor_mode`: `yes` (default) = work that takes more than two or three calls goes to an agent;
`always` = even small work goes; `no` = everything in the conversation, an agent only for very long output.

## Handing out

- **Questions that change the direction come before launching.** An agent that starts with a doubt about
  scope redoes work.
- **One delivery per agent.** The context grows at every step: long work becomes stages, with a new agent
  for each. One agent is enough when the parts depend on each other.
- **One owner per file.** A shared file (index, translation, version file) belongs to a single agent or to
  the main conversation, when merging. In parallel on the same repository, use a worktree.
- **Model always set:** check `paupertas/modelos.md` first, if it exists. With no record: Haiku only for mechanical, well-bounded tasks; Sonnet to implement with a clear
  specification, for research and for texts; Opus for security, authentication, synchronization, hard
  bugs and open-ended tasks. Do not launch agent teams or flows with dozens of them unless asked.
- **Heavy test or build, one at a time:** two agents do not run them at once; each runs only the tests
  for what it touched. The machine's limit goes in `maquina.md`.
- **Effort set too** (`effort`): low for mechanical tasks, the default for the rest, high only for hard
  bugs or architecture decisions. Thinking is billed as written output.

## A request ready to start

The agent should not spend steps finding its way. Write in the request:

- the goal, what counts as done and how to verify it (exact command);
- the absolute root folder, the files and lines that matter, what is already known;
- limits: what not to touch, forbidden folders; with other agents in the same folder, no `git stash`,
  `checkout`, `reset`, `restore` or `clean`, and stop only the process it started;
- **only the rules that apply to that task**, in a few lines, instead of telling it to read rule files;
- tools the agent may not have, and to wait for a long command in the background;
- the format of the reply: at most 30 lines, with what was delivered, what was tested, failures and
  doubts. Detail stays in files. Any file the user needs to see comes back with its path, to become a link.

**Handover by file:** the agent writes down what it found and the next one reads only that. Small commits,
if the user allowed committing, protect the work from an interruption.

## While they run

- When launching long work, say how many stages or fronts there are and, if there is a basis, the
  estimate (`progress`). "How is it going?" answers "stage X of Y". An agent well past the estimate: check
  whether it is stuck and say so. When everything ends, say so; if there is a notification tool, use it.
- The conversation goes on: answer questions, note new requests, adjust the direction. Do not redo here
  what the agent is doing.
- Do not send a progress report with nothing new. A doubt that comes up midway follows the recommendation and
  stays in `estado.md` for the end. If the agents will still take a while and questions have piled up,
  offer them in one line ("I have 3 questions, want to answer now?"). What blocks, breaks or is irreversible is reported right away.
- At the end, **one** reply: what happened, what was decided by recommendation and the remaining
  questions, numbered.

- **Before launching agents**, run `git worktree list`: a merged front left over is cleaned first (`cleanup.md`).

## Reviewing and handling failure

- A red test or a broken build is a failure, with no further reading. A green test does not prove it
  right: review only the diff, including the tests' diff (a deleted or loosened test is a failure), watching business rules, security and data. Do not launch another agent
  just to check what a command checks.
- **Two failures on the same task:** do not insist. Launch a new agent, with a clean context, one model up
  (Haiku → Sonnet → Opus) and the request rewritten with what was tried, the error and what was found.
  A defect that comes back after being "fixed" moves up the first time.
- **Remember the level:** the model that failed and the one that did the job go into
  `paupertas/modelos.md`.
