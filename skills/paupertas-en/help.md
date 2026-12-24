# Reply to `/paupertas-en` with nothing else, or "what does paupertas do?"

Show the text below, adding nothing. Where the user's config turns something off, add "(off)" to that
item. Do not read other files for this.

---

**Paupertas** makes Claude spend fewer tokens without losing quality. It applies to every session.

**What it does**
- Takes fewer steps and keeps the conversation small, which is where most is spent.
- Makes the smallest code change that solves everything, with a regression test for each defect.
- Only says "done" after checking, and says what was not verified.
- Asks before starting what changes the direction; doubts that come up midway wait for the end, with a
  recommendation.
- Sends bigger work to agents and keeps the conversation free for you (supervisor mode).
- Picks each agent's model, moves up after 2 failures and proposes moving down when it always works.
- Shows instead of describing: before and after, diagrams, charts instead of tables, also in the product.
- Gives a clickable link to every preview and generated file.
- Turns what repeats into a script or a project skill.
- In a big project, keeps decisions, research and pitfalls so the next session does not rediscover them.
- Notes solved errors where they only load when useful, and what works or not on this computer.
- Closes each stage of long work with an HTML report, with the questions, and deletes it afterwards.
- Notes every temporary file and cleans up when it is no longer needed.
- In a folder with several projects, keeps an index and reads only the task's project.
- In a new project, offers to refine the idea: rounds of questions and a critic that looks for where each choice could go wrong.
- In a big project, proposes a team of agents with roles (director, programmer, reviewer...).

**How to use it**
- "how is it going?" or `/paupertas-en status`: progress in a few lines.
- "note for later: ...": keeps the idea without starting the work.
- "refine this idea" or `/paupertas refine`: starts the refining.
- "clean up": deletes the temporary files that can go.
- "turn off the preview links": turns off one part.
- "normal mode": turns the skill off for this session.

**What can be turned on and off** (in the config, or by asking)
supervisor mode · show instead of describing · preview links · preview with options in visual work · checking before "done" ·
checked list of items · result line in commands · batch choice · progress · questions (before, at the end or right away) · model calibration ·
refine the idea in a new project · agent team · HTML report · temporary file cleanup · workspace with several projects · machine record · big project memory · resuming after the limit · regression tests · Windows precautions

Config: `paupertas/config.md` in the project or `~/.claude/paupertas/config.md` for all. Ask "create the
paupertas config" to get the model with an explanation of each option.
