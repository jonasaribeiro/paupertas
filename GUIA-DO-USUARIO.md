# O que você faz para gastar menos (fora da skill)

🇬🇧 [English version](USER-GUIDE.md)

A skill cuida do comportamento do Claude. Estas são as ações do seu lado, com a página da documentação
oficial do Claude Code onde cada uma está.

| Ação | Por quê | Fonte (doc oficial) |
|---|---|---|
| `/clear` entre tarefas sem relação (antes `/rename` para poder `/resume`) | todo o histórico é reenviado a cada mensagem | Costs › Manage context proactively |
| `/compact` só entre tarefas; `/compact Foque em ...` diz o que guardar | compactar no meio perde detalhe; compactar contexto grande com cache frio é caro | Prompt caching › Compacting the conversation |
| `/autocompact 200k` se você usa conversas longas (o padrão é 400k; o valor fica salvo) | cada passo relê a conversa inteira; compactar antes deixa todos os passos menores, mas perde detalhe mais vezes | Model configuration |
| `/rewind` (Esc duas vezes) para abandonar um caminho errado | volta a um ponto já em cache, sem compactar | Prompt caching › Rewinding the conversation |
| Escolher o modelo no começo da sessão; o `/effort` pode mudar quando quiser | trocar de modelo no meio refaz o cache; nos modelos atuais, trocar o esforço não | Prompt caching › Actions that invalidate the cache |
| `/effort` baixo em tarefa simples; Opus só para arquitetura e bug difícil | thinking e modelo maior custam mais | Costs › Choose the right model |
| `/model opusplan` em tarefa grande (planejar e depois implementar); em tarefa pequena, um modelo só | Opus planeja, Sonnet executa; cada entrada e cada saída do modo plano troca o modelo e refaz o cache | Model configuration |
| `/usage` (e `f` para aplicar as recomendações), `/context` para ver o que pesa | mostra cache, consumo e o que ocupa o contexto | Costs |
| `/mcp` para desligar servidor que você não usa | ferramentas de MCP ocupam contexto | Costs › Reduce MCP server overhead |
| De tempos em tempos, `/skill-doctor` para ver o custo e o uso de cada skill, e desinstalar a que você não usa | a lista de skills e conectores carrega em toda sessão e em todo agente | Costs |
| Ligar ou desligar conector e `/fast` no começo da sessão, não no meio | essas mudanças fazem o cache recomeçar | Prompt caching › Actions that invalidate the cache |
| CLAUDE.md com menos de 200 linhas; fluxos específicos em skills | o CLAUDE.md carrega em toda mensagem; a skill só quando usada | Costs › Move instructions from CLAUDE.md to skills |
| Pedido específico ("valide a entrada em `login` de `auth.ts`") | pedido vago faz o Claude ler muito mais | Costs › Write specific prompts |
| Modo plano (Shift+Tab) em tarefa grande; Esc cedo se o rumo errou | evita refazer trabalho | Costs › Work efficiently on complex tasks |
| Voltar a uma sessão parada há muito tempo custa mais na primeira mensagem | o cache expira (5 min, ou 1 h na assinatura) | Prompt caching › Cache lifetime |

**`opusplan` e a skill não fazem a mesma coisa, e funcionam juntos.** O `opusplan` escolhe o modelo da
conversa principal pela fase (planejar ou executar). A skill escolhe o modelo de cada agente pelo tipo de
tarefa e sobe um nível (Haiku → Sonnet → Opus) depois de duas falhas, o que o `opusplan` não faz.

## Configurações opcionais do Claude Code

- **Barra de status:** mostra o modelo, o quanto do contexto está ocupado e se o cache está quente. Não
  gasta tokens, e você vê quando é hora de `/clear`. Para ter, peça ao Claude "configura a barra de
  status" (página Status line da doc oficial).
- **Antes de usar filtro de saída ou outra ferramenta de economia,** veja em `/usage` o que está pesando.
  Em testes independentes, filtros populares deram ganho pequeno, nulo ou negativo, porque o agente
  acabou dando mais passos.

## Desligar o que você não quer

Diga ao Claude "desliga tal coisa" ou mude a opção no seu config (modelo em
[modelos/config.md](modelos/config.md)). Para desligar a skill inteira na sessão: "modo normal".
