# O que você faz para gastar menos (fora da skill)

🇬🇧 [English version](USER-GUIDE.md)

A skill cuida do comportamento do Claude. Estas são as ações do seu lado, com a página da documentação
oficial do Claude Code onde cada uma está.

| Ação | Por quê | Fonte (doc oficial) |
|---|---|---|
| `/clear` entre tarefas sem relação (antes `/rename` para poder `/resume`) | todo o histórico é reenviado a cada mensagem | Costs › Manage context proactively |
| `/compact` só entre tarefas; `/compact Foque em ...` diz o que guardar | compactar no meio perde detalhe; compactar contexto grande com cache frio é caro | Prompt caching › Compacting the conversation |
| `/rewind` (Esc duas vezes) para abandonar um caminho errado | volta a um ponto já em cache, sem compactar | Prompt caching › Rewinding the conversation |
| Escolher modelo e esforço no começo da sessão | trocar no meio refaz o cache | Prompt caching › Actions that invalidate the cache |
| `/effort` baixo em tarefa simples; Opus só para arquitetura e bug difícil | thinking e modelo maior custam mais | Costs › Choose the right model |
| `/model opusplan` em tarefa grande (planejar e depois implementar); em tarefa pequena, um modelo só | Opus planeja, Sonnet executa; a troca acontece uma vez, ao sair do modo plano, e refaz o cache | Model configuration |
| `/usage` (e `f` para aplicar as recomendações), `/context` para ver o que pesa | mostra cache, consumo e o que ocupa o contexto | Costs |
| `/mcp` para desligar servidor que você não usa | ferramentas de MCP ocupam contexto | Costs › Reduce MCP server overhead |
| CLAUDE.md com menos de 200 linhas; fluxos específicos em skills | o CLAUDE.md carrega em toda mensagem; a skill só quando usada | Costs › Move instructions from CLAUDE.md to skills |
| Pedido específico ("valide a entrada em `login` de `auth.ts`") | pedido vago faz o Claude ler muito mais | Costs › Write specific prompts |
| Modo plano (Shift+Tab) em tarefa grande; Esc cedo se o rumo errou | evita refazer trabalho | Costs › Work efficiently on complex tasks |
| Voltar a uma sessão parada há muito tempo custa mais na primeira mensagem | o cache expira (5 min, ou 1 h na assinatura) | Prompt caching › Cache lifetime |

**`opusplan` e a skill não fazem a mesma coisa, e funcionam juntos.** O `opusplan` escolhe o modelo da
conversa principal pela fase (planejar ou executar). A skill escolhe o modelo de cada agente pelo tipo de
tarefa e sobe um nível (Haiku → Sonnet → Opus) depois de duas falhas, o que o `opusplan` não faz.

## Configurações opcionais (a skill avisa uma vez por sessão até você decidir)

1. **Hook que filtra a saída de testes:** um hook `PreToolUse` nas configurações do Claude Code que
   reescreve comandos de teste para devolver só falhas e o resumo. Modelo oficial: Costs › Offload
   processing to hooks and skills.
2. **Barra de status com o uso do contexto:** a opção `statusLine` nas configurações do Claude Code,
   apontando para um script que mostra modelo e % do contexto; você vê quando é hora de `/clear`. Como
   fazer: página Status line da doc oficial, ou peça ao Claude "configura a statusline".

Para o Claude configurar, diga explicitamente "pode configurar o hook" ou "pode configurar a statusline".
