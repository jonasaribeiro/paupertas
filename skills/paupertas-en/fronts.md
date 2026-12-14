# Several fronts with agents (and agent failures)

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
