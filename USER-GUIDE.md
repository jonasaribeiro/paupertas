# What you do to spend less (outside the skill)

🇧🇷 [Versão em português](GUIA-DO-USUARIO.md)

The skill handles Claude's behavior. These are the actions on your side, with the page of the official
Claude Code documentation where each one is described.

| Action | Why | Source (official docs) |
|---|---|---|
| `/clear` between unrelated tasks (before that, `/rename` so you can `/resume`) | the whole history is resent with every message | Costs › Manage context proactively |
| `/compact` only between tasks; `/compact Focus on ...` says what to keep | compacting in the middle loses detail; compacting a large context with a cold cache is expensive | Prompt caching › Compacting the conversation |
| `/autocompact 200k` if you use long conversations (the default is 400k; the value is saved) | every step rereads the whole conversation; compacting earlier makes every step smaller, but loses detail more often | Model configuration |
| `/rewind` (Esc twice) to abandon a wrong path | returns to a point already cached, without compacting | Prompt caching › Rewinding the conversation |
| Choose the model at the start of the session; `/effort` can change whenever you want | switching model in the middle redoes the cache; on current models, switching effort does not | Prompt caching › Actions that invalidate the cache |
| Low `/effort` on simple tasks; Opus only for architecture and hard bugs | thinking and a bigger model cost more | Costs › Choose the right model |
| `/model opusplan` on a big task (plan, then implement); on a small task, a single model | Opus plans, Sonnet executes; every time you enter or leave plan mode, the model changes and the cache is redone | Model configuration |
| `/usage` (and `f` to apply the recommendations), `/context` to see what weighs | shows cache, consumption and what fills the context | Costs |
| `/mcp` to turn off a server you don't use | MCP tools take up context | Costs › Reduce MCP server overhead |
| Every now and then, `/skill-doctor` to see the cost and use of each skill, and uninstall the ones you don't use | the list of skills and connectors loads in every session and every agent | Costs |
| Turn connectors and `/fast` on or off at the start of the session, not in the middle | these changes restart the cache | Prompt caching › Actions that invalidate the cache |
| CLAUDE.md with fewer than 200 lines; specific flows in skills | CLAUDE.md loads with every message; a skill only when used | Costs › Move instructions from CLAUDE.md to skills |
| Specific request ("validate the input in `login` in `auth.ts`") | a vague request makes Claude read much more | Costs › Write specific prompts |
| Plan mode (Shift+Tab) on a big task; Esc early if the direction went wrong | avoids redoing work | Costs › Work efficiently on complex tasks |
| Returning to a session left idle for a long time costs more in the first message | the cache expires (5 min, or 1 h on a subscription) | Prompt caching › Cache lifetime |

**`opusplan` and the skill do not do the same thing, and they work together.** `opusplan` picks the
model of the main conversation by phase (planning or executing). The skill picks each agent's model by
the kind of task and moves up one level (Haiku → Sonnet → Opus) after two failures, which `opusplan`
does not do.

## Optional settings in Claude Code

- **Status bar:** shows the model, how much of the context is in use and whether the cache is warm. It
  spends no tokens, and you see when it is time for `/clear`. To get it, ask Claude "set up the status
  bar" (the Status line page of the official docs).
- **Before using an output filter or another saving tool,** check in `/usage` what is weighing. In
  independent tests, popular filters gave a small, null or negative gain, because the agent ended up
  taking more steps.

## Turning off what you do not want

Tell Claude "turn that off" or change the option in your config (model in
[templates/config.md](templates/config.md)). To turn off the whole skill in the session: "normal mode".
