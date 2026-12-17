# Paupertas

🇧🇷 [Versão em português](README.md)

*Paupertas* is Latin for "poverty": the Franciscan vow of living with little, without waste.

A skill for [Claude Code](https://code.claude.com) that makes every session more economical in tokens
without losing quality: fewer steps, a smaller conversation, direct answers and the smallest code change
that solves everything. Bigger work goes to agents, and the conversation stays free for you. Everything
can be turned off.

Written from scratch, inspired by the ideas of [caveman](https://github.com/JuliusBrussee/caveman) (short
answers) and [ponytail](https://github.com/DietrichGebert/ponytail) (smallest code change), plus the
official [costs](https://code.claude.com/docs/en/costs) and
[prompt caching](https://code.claude.com/docs/en/prompt-caching) recommendations of Claude Code.

## Install

1. Copy the folder `skills/paupertas-en` to `~/.claude/skills/` (on Windows,
   `C:\Users\<you>\.claude\skills\`).
2. To apply in **every** session, add to `~/.claude/CLAUDE.md`:

   ```markdown
   ## Paupertas: token saving (always)
   In every session, from the first reply, follow the **paupertas-en** skill
   (`~/.claude/skills/paupertas-en/SKILL.md`), without waiting for a request. Turn it off with "normal mode".
   In requests to subagents, include only the rules that apply to the task.
   ```

Sessions that are already open start using it when they are reopened.

**Or as a plugin** (Claude Code): `/plugin marketplace add jonasaribeiro/paupertas`, then
`/plugin install paupertas@jonasaribeiro` (brings both languages; step 2 above still applies, pointing to
`paupertas:paupertas-en`).

## Configure (optional)

Copy [templates/config.md](templates/config.md) to `paupertas/config.md` in the project (or to
`~/.claude/paupertas/config.md`, for all projects) and change whatever you want: automatic resume after
the limit (5 hours and weekly), supervisor mode, questions right away or at the end, preview links,
regression tests, agents and models, forbidden folders.

## What stays with you

Commands such as `/clear`, `/compact`, `/usage` and model choice are described in
[USER-GUIDE.md](USER-GUIDE.md).

## License

MIT.
