# Long work: resuming on its own after the limit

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
