# What you do to spend less (outside the skill)

🇧🇷 [Versão em português](GUIA-DO-USUARIO.md)

The skill handles Claude's behavior. These are the actions on your side, with the official source.

| Action | Why | Source |
|---|---|---|
| `/clear` between unrelated tasks (before that, `/rename` so you can `/resume`) | the whole history is resent with every message | [costs](https://code.claude.com/docs/en/costs#manage-context-proactively) |
| `/compact` only between tasks; `/compact Focus on ...` says what to keep | compacting in the middle loses detail; compacting a large context with a cold cache is expensive | [cache](https://code.claude.com/docs/en/prompt-caching#compacting-the-conversation) |
| `/rewind` (Esc twice) to abandon a wrong path | returns to a point already cached, without compacting | [cache](https://code.claude.com/docs/en/prompt-caching#rewinding-the-conversation) |
| Choose model and effort at the start of the session | switching in the middle redoes the cache | [cache](https://code.claude.com/docs/en/prompt-caching#actions-that-invalidate-the-cache) |
| Low `/effort` on simple tasks; Opus only for architecture and hard bugs | thinking and a bigger model cost more | [costs](https://code.claude.com/docs/en/costs#choose-the-right-model) |
| `/usage` (and `f` to apply the recommendations), `/context` to see what weighs | shows cache, consumption and what fills the context | [costs](https://code.claude.com/docs/en/costs) |
| `/mcp` to turn off a server you don't use | MCP tools take up context | [costs](https://code.claude.com/docs/en/costs#reduce-mcp-server-overhead) |
| CLAUDE.md with fewer than 200 lines; specific flows in skills | CLAUDE.md loads with every message; a skill only when used | [costs](https://code.claude.com/docs/en/costs#move-instructions-from-claudemd-to-skills) |
| Specific request ("validate the input in `login` in `auth.ts`") | a vague request makes Claude read much more | [costs](https://code.claude.com/docs/en/costs#write-specific-prompts) |
| Plan mode (Shift+Tab) on a big task; Esc early if the direction went wrong | avoids redoing work | [costs](https://code.claude.com/docs/en/costs#work-efficiently-on-complex-tasks) |
| Returning to a session left idle for a long time costs more in the first message | the cache expires (5 min, or 1 h on a subscription) | [cache](https://code.claude.com/docs/en/prompt-caching#cache-lifetime) |

## Optional settings (the skill warns once per session until you decide)

1. **Hook that filters test output:** a `PreToolUse` in `settings.json` that rewrites test commands to
   return only the failures and the summary. Official model:
   [costs — hooks](https://code.claude.com/docs/en/costs#offload-processing-to-hooks-and-skills).
2. **Status bar with context usage:** `"statusLine"` in `settings.json` pointing to a script that shows
   the model and the % of context; you see when it is time for `/clear`. How to do it:
   [statusline](https://code.claude.com/docs/en/statusline.md), or ask Claude "set up the statusline".

To have Claude configure it, say explicitly "you can configure the hook" or "you can configure the statusline".
