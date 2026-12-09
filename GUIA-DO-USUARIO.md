# O que você faz para gastar menos (fora da skill)

🇬🇧 [English version](USER-GUIDE.md)

A skill cuida do comportamento do Claude. Estas são as ações do seu lado, com a fonte oficial.

| Ação | Por quê | Fonte |
|---|---|---|
| `/clear` entre tarefas sem relação (antes `/rename` para poder `/resume`) | todo o histórico é reenviado a cada mensagem | [custos](https://code.claude.com/docs/en/costs#manage-context-proactively) |
| `/compact` só entre tarefas; `/compact Foque em ...` diz o que guardar | compactar no meio perde detalhe; compactar contexto grande com cache frio é caro | [cache](https://code.claude.com/docs/en/prompt-caching#compacting-the-conversation) |
| `/rewind` (Esc duas vezes) para abandonar um caminho errado | volta a um ponto já em cache, sem compactar | [cache](https://code.claude.com/docs/en/prompt-caching#rewinding-the-conversation) |
| Escolher modelo e esforço no começo da sessão | trocar no meio refaz o cache | [cache](https://code.claude.com/docs/en/prompt-caching#actions-that-invalidate-the-cache) |
| `/effort` baixo em tarefa simples; Opus só para arquitetura e bug difícil | thinking e modelo maior custam mais | [custos](https://code.claude.com/docs/en/costs#choose-the-right-model) |
| `/usage` (e `f` para aplicar as recomendações), `/context` para ver o que pesa | mostra cache, consumo e o que ocupa o contexto | [custos](https://code.claude.com/docs/en/costs) |
| `/mcp` para desligar servidor que você não usa | ferramentas de MCP ocupam contexto | [custos](https://code.claude.com/docs/en/costs#reduce-mcp-server-overhead) |
| CLAUDE.md com menos de 200 linhas; fluxos específicos em skills | o CLAUDE.md carrega em toda mensagem; a skill só quando usada | [custos](https://code.claude.com/docs/en/costs#move-instructions-from-claudemd-to-skills) |
| Pedido específico ("valide a entrada em `login` de `auth.ts`") | pedido vago faz o Claude ler muito mais | [custos](https://code.claude.com/docs/en/costs#write-specific-prompts) |
| Modo plano (Shift+Tab) em tarefa grande; Esc cedo se o rumo errou | evita refazer trabalho | [custos](https://code.claude.com/docs/en/costs#work-efficiently-on-complex-tasks) |
| Voltar a uma sessão parada há muito tempo custa mais na primeira mensagem | o cache expira (5 min, ou 1 h na assinatura) | [cache](https://code.claude.com/docs/en/prompt-caching#cache-lifetime) |

## Configurações opcionais (a skill avisa uma vez por sessão até você decidir)

1. **Hook que filtra a saída de testes:** um `PreToolUse` no `settings.json` que reescreve comandos de
   teste para devolver só falhas e o resumo. Modelo oficial:
   [custos — hooks](https://code.claude.com/docs/en/costs#offload-processing-to-hooks-and-skills).
2. **Barra de status com o uso do contexto:** `"statusLine"` no `settings.json` apontando para um script
   que mostra modelo e % do contexto; você vê quando é hora de `/clear`. Como fazer:
   [statusline](https://code.claude.com/docs/en/statusline.md), ou peça ao Claude "configura a statusline".

Para o Claude configurar, diga explicitamente "pode configurar o hook" ou "pode configurar a statusline".
