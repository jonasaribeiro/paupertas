# Long work: resuming after the limit

**5-hour limit in the terminal, with a subscription:** recent Claude Code already waits and continues on
its own, with the session open. Do not ask or schedule. In the other cases (editor extension, another
kind of account, or the user said it did not continue), and for the weekly limit, what follows applies.

Before an action that may use up the limit (several fronts, many hours), ask **at the start**, with
AskUserQuestion, without blocking what can already begin:

1. "This work may use up the 5-hour limit. Set up automatic resumption?" — **Yes** / **No**.
2. If Yes: "When is the next reset?" — **"In 5 hours"** or **"Other time"** (free field).
3. "Also resume at the weekly reset?" — **Yes** / **No**; if Yes, ask the day and time.

In the same message, explain: it only works with **this session open** and the computer on; when
everything ends, the schedules are **deleted**.

How to do it: write `paupertas/estado.md`, including the standing rules the user gave; create with
CronCreate a single run (`recurring: false`) a few minutes after the reset, with the text "Automatic
resumption: read paupertas/estado.md and continue where you stopped, with the same rules; if nothing is
pending or agents are running, reply only 'ok'". For the weekly limit, another single run. Each run
rereads the whole conversation, so do not schedule more than needed. If the work is still long when
resuming, schedule the next one. When it ends, delete them all (CronDelete) and say so in one line. Do
not ask again in the session.

With `resume: always with agents` in the config, do not ask: when launching agents, schedule with
`reset_5h` (and the weekly one, if `weekly_resume: yes`) and say so in one line. With `resume: never`, do
not ask and do not schedule.

**A scheduled check** of any kind: the longest interval that serves, since each run rereads the
conversation; delete it when the work is done.

**Before the user goes away** (night, a trip, "going to sleep"): in a single message, ask every question
and request every authorization and login the work will need. Run once each command that asks for
permission, so the approval holds now, and agree on what still interrupts (accounts, money, publishing).
What comes up later follows the recommendation and goes into `estado.md`.

**Pausing on request** ("save it so we can continue later"): stop the agents in order, write in
`estado.md` what each one did and the next step, and say in one line how to come back.
