# Calibrating the model for each kind of task

Config `calibrate_model`: `ask` (default) | `on its own` = tries the smaller model without asking and says
so | `no`. The goal is the lowest cost per **finished** task, not the cheapest model.

## Record: `paupertas/modelos.md` (models)

One line per kind of task, updated once at the end of each round of agents:

| Kind of task | Model | Successes in a row | Tokens per task (average) | Floor | Note |
|---|---|---|---|---|---|
| screen translation | Sonnet | 5 | 60k | — | |
| database migration | Opus | 2 | 180k | Opus | Sonnet failed twice: lost an index (date) |

- **Kind** is specific enough to repeat ("screen test", not "code").
- **Success** is a checked delivery, with no rework. An agent that only said "done" does not count. A
  defect found later resets the successes and counts as a failure.
- **Floor** is the smallest model that can do it: when a model fails until it has to move up
  (`failures_to_escalate`), or once during the trial below, the floor becomes the one above.

## Proposing a smaller model

With `successes_to_lower` (5) successes in a row, and if the model below respects the floor and
`min_model`, propose it at the end of the round, only once per kind:

> "Screen translation" succeeded 5 out of 5 on Sonnet. May I try it on Haiku? Expected saving: about X% per
> task. The estimate uses only the difference in price per token; if Haiku needs more steps, it saves less
> or even costs more.

- **Estimate** = 1 − (price of the smaller model ÷ price of the current one), over the average tokens in the
  record. Use the prices on the official page, not from memory, and note them with the date in the
  record. Without a confirmed price, say it cannot be estimated.
- Without a clear "yes", do not lower: here, an unanswered question means "no". If they refuse, note it and
  do not ask again.
- Do not propose it for security, authentication, money, production data or irreversible actions.

## Trying and deciding

- Go down one level at a time and review the first 3 deliveries more carefully.
- **One failure in the trial already goes back** to the previous model, which becomes the floor, with the
  reason noted.
- After the 3, compare the real cost: tokens per task × price, adding failures and rework. More expensive
  than before? Go back and set the floor. Cheaper? Stay on it. Give the result in one line, expected and
  measured.
- The token total an agent reports is approximate: it serves to compare the same kind of task, not as a
  billing figure.
- The floor is only tried again if the user asks or if a new version of the smaller model comes out.
