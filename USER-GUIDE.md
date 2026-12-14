# What you do to spend less (outside the skill)

🇧🇷 [Versão em português](GUIA-DO-USUARIO.md)

The skill handles Claude's behavior. These are the actions on your side, with the page of the official
Claude Code documentation where each one is described.

| Action | Why | Source (official docs) |
|---|---|---|
| `/clear` between unrelated tasks (before that, `/rename` so you can `/resume`) | the whole history is resent with every message | Costs › Manage context proactively |
| `/compact` only between tasks; `/compact Focus on ...` says what to keep | compacting in the middle loses detail; compacting a large context with a cold cache is expensive | Prompt caching › Compacting the conversation |
| `/rewind` (Esc twice) to abandon a wrong path | returns to a point already cached, without compacting | Prompt caching › Rewinding the conversation |
| Choose model and effort at the start of the session | switching in the middle redoes the cache | Prompt caching › Actions that invalidate the cache |
| Low `/effort` on simple tasks; Opus only for architecture and hard bugs | thinking and a bigger model cost more | Costs › Choose the right model |
| `/usage` (and `f` to apply the recommendations), `/context` to see what weighs | shows cache, consumption and what fills the context | Costs |
| `/mcp` to turn off a server you don't use | MCP tools take up context | Costs › Reduce MCP server overhead |
| CLAUDE.md with fewer than 200 lines; specific flows in skills | CLAUDE.md loads with every message; a skill only when used | Costs › Move instructions from CLAUDE.md to skills |
| Specific request ("validate the input in `login` in `auth.ts`") | a vague request makes Claude read much more | Costs › Write specific prompts |
| Plan mode (Shift+Tab) on a big task; Esc early if the direction went wrong | avoids redoing work | Costs › Work efficiently on complex tasks |
| Returning to a session left idle for a long time costs more in the first message | the cache expires (5 min, or 1 h on a subscription) | Prompt caching › Cache lifetime |

## Optional settings (the skill warns once per session until you decide)

1. **Hook that filters test output:** a `PreToolUse` hook in the Claude Code settings that rewrites test
   commands to return only the failures and the summary. Official model: Costs › Offload processing to
   hooks and skills.
2. **Status bar with context usage:** the `statusLine` option in the Claude Code settings, pointing to a
   script that shows the model and the % of context; you see when it is time for `/clear`. How to do it:
   the Status line page of the official docs, or ask Claude "set up the statusline".

To have Claude configure it, say explicitly "you can configure the hook" or "you can configure the statusline".
