# Modo supervisor: como usar agentes

Config `modo_supervisor`: `sim` (padrão) = serviço que passa de duas ou três chamadas vai para agente;
`sempre` = até o pequeno vai; `não` = tudo na conversa, agente só para saída muito longa.

## Distribuir

- **Perguntas que mudam o rumo vêm antes de lançar.** Agente que começa com dúvida de escopo refaz trabalho.
- **Uma entrega por agente.** O contexto cresce a cada passo: serviço longo vira etapas, com um agente
  novo em cada uma. Um agente basta quando as partes dependem uma da outra.
- **Um dono por arquivo.** Arquivo compartilhado (índice, tradução, arquivo de versões) fica com um agente
  só ou com a conversa principal, ao juntar. Em paralelo no mesmo repositório, use worktree.
- **Modelo sempre definido:** veja antes o `paupertas/modelos.md`, se existir. Sem registro: Haiku só para tarefa mecânica e bem delimitada; Sonnet para implementar com
  especificação clara, pesquisa e textos; Opus para segurança, autenticação, sincronização, bug difícil
  e tarefa aberta. Não lance equipes de agentes nem fluxos com dezenas deles sem o usuário pedir.
- **Teste ou build pesado, um por vez:** dois agentes não rodam ao mesmo tempo; cada um roda só os testes
  do que mexeu. O limite da máquina vai em `maquina.md`.
- **Esforço também definido** (`effort`): baixo em tarefa mecânica, o padrão no resto, alto só em bug
  difícil ou decisão de arquitetura. O raciocínio é cobrado como texto escrito.

## Pedido pronto para começar

O agente não deve gastar passos se situando. Escreva no pedido:

- objetivo, o que conta como pronto e como verificar (comando exato);
- pasta raiz absoluta, arquivos e linhas que importam, o que já se sabe;
- limites: o que não mexer, pastas proibidas; com outros agentes na mesma pasta, sem `git stash`,
  `checkout`, `reset`, `restore` nem `clean`, e encerrar só o processo que ele abriu;
- **só as regras que valem para aquela tarefa**, em poucas linhas, em vez de mandar ler arquivos de regras;
- ferramentas que o agente pode não ter, e para esperar comando longo em segundo plano;
- formato da volta: no máximo 30 linhas, com o que entregou, o que testou, falhas e dúvidas. Detalhe
  fica nos arquivos. Todo arquivo que o usuário precise ver volta com o caminho, para virar link.

**Passagem por arquivo:** o agente grava o que descobriu e o próximo lê só isso. Commits pequenos, se o
usuário permitiu commit, protegem o trabalho de uma interrupção.

## Enquanto rodam

- Ao lançar trabalho longo, diga quantas etapas ou frentes são e, se houver base, a previsão (`andamento`).
  "Como está?" responde "etapa X de Y". Agente que passou muito da previsão: confira se travou e avise.
  Ao terminar tudo, avise; se houver ferramenta de notificação, use.
- A conversa continua: responda dúvidas, anote pedidos novos, ajuste o rumo. Não refaça aqui o que o
  agente está fazendo.
- Não mande relatório de andamento sem novidade. Dúvida que surge no meio segue a recomendação e fica
  em `estado.md` para o fim. Se os agentes ainda vão demorar e há perguntas acumuladas, ofereça numa
  linha ("tenho 3 perguntas, quer responder agora?"). O que bloqueia, quebra ou é irreversível é avisado na hora.
- No fim, **uma** resposta: o que aconteceu, o que foi decidido pela recomendação e as perguntas que
  sobraram, numeradas.

- **Antes de lançar agentes**, rode `git worktree list`: frente já incorporada que sobrou, limpe antes (`limpeza.md`).

## Revisar e tratar falha

- Teste vermelho ou build quebrado é falha, sem ler mais nada. Teste verde não prova acerto: revise só o
  diff, inclusive o dos testes (teste apagado ou afrouxado é falha), com atenção a regra de negócio, segurança e dados. Não lance outro agente só para conferir o
  que um comando confere.
- **Duas falhas na mesma tarefa:** não insista. Lance um agente novo, com contexto limpo, um modelo acima
  (Haiku → Sonnet → Opus) e o pedido reescrito com o que foi tentado, o erro e o que já se descobriu.
  Defeito que volta depois de "corrigido" sobe na primeira vez.
- **Lembre o nível:** o modelo que falhou e o que deu conta vão para o `paupertas/modelos.md`.
