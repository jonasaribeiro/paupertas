# Modo supervisor: como usar agentes

Config `modo_supervisor`: `sim` (padrão) = serviço que passa de duas ou três chamadas vai para agente;
`sempre` = até o pequeno vai; `não` = tudo na conversa, agente só para saída muito longa.

## Distribuir

- **Perguntas que mudam o rumo vêm antes de lançar.** Agente que começa com dúvida de escopo refaz trabalho.
- **Uma entrega por agente.** O contexto cresce a cada passo: serviço longo vira etapas, com um agente
  novo em cada uma. Um agente basta quando as partes dependem uma da outra.
- **Um dono por arquivo.** Arquivo compartilhado (índice, tradução, arquivo de versões) fica com um agente
  só ou com a conversa principal, ao juntar. Em paralelo no mesmo repositório, use worktree, e limpe no fim.
- **Modelo sempre definido:** veja antes o `paupertas/modelos.md`, se existir. Sem registro: Haiku só para tarefa mecânica e bem delimitada; Sonnet para implementar com
  especificação clara, pesquisa e textos; Opus para segurança, autenticação, sincronização, bug difícil
  e tarefa aberta. Não lance equipes de agentes nem fluxos com dezenas deles sem o usuário pedir.

## Pedido pronto para começar

O agente não deve gastar passos se situando. Escreva no pedido:

- objetivo, o que conta como pronto e como verificar (comando exato);
- pasta raiz absoluta, arquivos e linhas que importam, o que já se sabe;
- limites: o que não mexer, pastas proibidas;
- **só as regras que valem para aquela tarefa**, em poucas linhas, em vez de mandar ler arquivos de regras;
- ferramentas que o agente pode não ter, e para esperar comando longo em segundo plano;
- formato da volta: no máximo 30 linhas, com o que entregou, o que testou, falhas e dúvidas. Detalhe
  fica nos arquivos. Todo arquivo que o usuário precise ver volta com o caminho, para virar link.

**Passagem por arquivo:** o agente grava o que descobriu e o próximo lê só isso. Commits pequenos, se o
usuário permitiu commit, protegem o trabalho de uma interrupção.

## Enquanto rodam

- A conversa continua: responda dúvidas, anote pedidos novos, ajuste o rumo. Não refaça aqui o que o
  agente está fazendo.
- Não mande relatório de andamento sem novidade. Dúvida que surge no meio segue a recomendação e fica
  em `estado.md` para o fim; o que bloqueia, quebra ou é irreversível é avisado na hora.
- No fim, **uma** resposta: o que aconteceu, o que foi decidido pela recomendação e as perguntas que
  sobraram, numeradas.

## Fechar a frente: limpar o que ela criou

Worktree não some sozinho, e cada um leva dependências, build e outra cópia dos arquivos. A frente só
está pronta depois de limpa.

- **Assim que o trabalho entrar na branch principal**, confira que `git -C <pasta> status --short` está
  vazio e que os commits estão nela; então `git worktree remove <pasta>` e `git branch -d <branch>`, e tire a linha de `temporarios.md`. Vale
  sem perguntar para os worktrees que esta rodada criou. Os mais antigos: mostre a lista e espere o ok.
- **Nunca `--force`, nem apagar a pasta à mão.** Se o git recusar, há trabalho ali: mantenha, anote em
  `estado.md` e avise. Arquivo ignorado (`.env`, banco local) some sem aviso: salve antes o que for único.
- **`node_modules` que é atalho para outra pasta** (junction): remova só o atalho antes, com
  `cmd /c rmdir <pasta>\node_modules`, sem `/s`, para não apagar as dependências do projeto original.
- **Esperar o teste do usuário não segura worktree:** o que ele testa já está na branch principal.
- **Antes de lançar agentes**, rode `git worktree list`. Sobrou frente já incorporada, limpe primeiro.
- **Pacotes gerados** (zip, instalador, jar em `dist` ou `build`): ao gerar um novo, fiquem os 3 últimos,
  mais os que o usuário publicou ou pediu para guardar.

## Revisar e tratar falha

- Teste vermelho ou build quebrado é falha, sem ler mais nada. Teste verde não prova acerto: revise só o
  diff, com atenção a regra de negócio, segurança e dados. Não lance outro agente só para conferir o
  que um comando confere.
- **Duas falhas na mesma tarefa:** não insista. Lance um agente novo, com contexto limpo, um modelo acima
  (Haiku → Sonnet → Opus) e o pedido reescrito com o que foi tentado, o erro e o que já se descobriu.
  Defeito que volta depois de "corrigido" sobe na primeira vez.
- **Lembre o nível:** o modelo que falhou e o que deu conta vão para o `paupertas/modelos.md`.
