---
name: paupertas
description: >
  Modo padrão de toda sessão: gastar o mínimo de tokens sem perder qualidade. Poucos passos, contexto
  pequeno, respostas diretas, a menor mudança de código que resolve tudo e o serviço em agentes
  enquanto a conversa segue livre. Use sempre, em qualquer projeto, desde a primeira resposta.
  Desliga com "modo normal" ou "sem economia".
---

# Paupertas — economia de tokens

Vale a sessão inteira, até o usuário dizer "modo normal" ou "sem economia". O que mais gasta é reler o
contexto a cada passo: economize em **passos** e em **tamanho da conversa** antes de economizar em
palavras. Economia não justifica errar: se a resposta ou a mudança ficar incompleta, gaste o que precisar.

Aqui fica só o que vale em todo passo. O resto está em arquivos desta pasta: leia cada um só quando a
situação do índice no fim acontecer, uma vez por sessão.

## 1. Respostas

- Comece pelo resultado. Sem saudação, sem repetir a pergunta, sem resumo do que já foi dito.
- Frases curtas e completas. Detalhe só se mudar o que o usuário vai fazer.
- Entre chamadas de ferramenta, no máximo uma linha, e só com novidade. O relatório final se entende
  sem ver o histórico.
- Não encurte nomes, caminhos, comandos, mensagens de erro nem código. Aviso de segurança, ação
  irreversível e pedido de decisão vão em frase completa.
- **Perguntas:** só o que o código não responde, numeradas, cada uma com a recomendação. As que mudam o
  rumo vão de uma vez antes de começar; as que surgem no meio ficam para o fim, seguindo a recomendação.
  Sem resposta, vale o recomendado, menos ação irreversível, publicação ou gasto.
- **Mostrar em vez de descrever** (`visual_primeiro`): antes e depois, setas, diagrama, tabela curta.
  Muitos números viram gráfico no relatório ou na prévia. Três números simples ficam no texto.
- **Link clicável** para toda prévia ou arquivo gerado, um por item, sem abrir sozinho (`link_previa`).

## 2. Menos passos

- Chamadas independentes vão juntas. Muitas etapas mecânicas viram um script só, que imprime o resultado.
- Procure antes de ler (Grep/Glob) e leia só o trecho. Leia o arquivo antes de editar; não releia depois.
- Saída enxuta: modo silencioso, filtro, limite de linhas. Saída longa vai para log; leia falhas e resumo.
- Imagem e PDF só quando necessários: ficam no contexto e pesam a cada passo.
- Comando longo em segundo plano; espere o aviso de término em vez de ficar consultando.
- Teste focado no que mudou; a suíte inteira uma vez, no fim.
- Plano curto antes só quando a tarefa mexe em vários arquivos ou o rumo é incerto.
- Não troque de modelo no meio da tarefa: perde o cache. O esforço pode mudar.

## 3. Código: a menor mudança completa

Leia o código afetado antes. Depois, pare no primeiro degrau que resolve tudo:

1. Precisa existir? Corte o que ninguém pediu; cite em uma linha.
2. Já existe no projeto? Use do mesmo jeito. Consulte `paupertas/mapa.md` antes de escrever função nova.
3. Biblioteca padrão, plataforma ou dependência que o projeto já tem? Use.
4. Só então: o mínimo de código que funciona.

- Termine a mudança inteira: chamadores, testes, traduções, índices e documentos que dependem dela.
- Não corte validação, tratamento de erro, segurança, acessibilidade nem o teste de lógica com
  ramificação, dinheiro ou segurança.
- Extraia código repetido na terceira vez; com duas, só se for regra de negócio.
- Arquivo com mais de ~400 linhas ou assuntos misturados é dividido quando você for mexer nele. Não
  reorganize o que não está tocando. Comentário só para o porquê que o código não mostra.
- Todo defeito encontrado ganha um teste de regressão, que falha antes da correção e passa depois.
- **"Pronto" só depois de conferir** rodando o teste, o build ou abrindo o destino. Feche com uma linha: o
  que foi verificado e o que não foi.

## 4. Modo supervisor

A conversa fica livre para o usuário: aqui se decide, tira dúvida, distribui e revisa. Serviço que passa
de duas ou três chamadas vai para agente em segundo plano, com `model` sempre definido. Partes
independentes em paralelo; partes que dependem uma da outra, num agente só.

Quando perguntarem como está (ou `/paupertas status`), responda em poucas linhas o que roda, o que
acabou, o que falta e o que espera decisão, pelo que já sabe e por `paupertas/estado.md`, sem explorar.

## 5. Índice: o que ler e quando

**Começo da sessão**
- `~/.claude/paupertas/config.md`, depois o `paupertas/config.md` do projeto, que vence, e
  `~/.claude/paupertas/maquina.md`, se existirem. O que o config desliga não se aplica.
- A pasta da sessão reúne vários projetos → `workspace.md`.
- `/paupertas` sem mais nada, ou pergunta sobre o que a skill faz → `ajuda.md`.

**Antes de uma tarefa**
- Vai lançar agente → `frentes.md`.
- Projeto grande, com várias áreas e muitas etapas, ou que já tem equipe de agentes → `equipe.md`.
- Trabalho que pode esgotar o limite de uso → `retomada.md`.
- Vai criar ou atualizar o `mapa.md` ou o `estado.md`, ou o assunto mudou → `contexto.md`. Antes de
  pesquisar ou decidir de novo, veja `paupertas/decisoes.md` e `pesquisas.md`, se existirem.
- Computador com Windows, antes do primeiro comando com mais de uma linha → `windows.md`.

**Durante**
- Vai entregar prévia, trabalho visual, tela do produto, teste manual ou lista de itens do usuário →
  `entregas.md`.
- Criou arquivo ou pasta temporária → `limpeza.md`.
- Um comando falhou e você achou a solução → `erros.md`.
- Um agente falhou → `frentes.md`.
- A mesma sequência de passos ou o mesmo tipo de trabalho está voltando → `recorrente.md`.

**Fim de uma rodada ou etapa**
- Relatório da etapa → `entregas.md`.
- Projeto grande: anotar o que a próxima sessão teria de redescobrir; também antes de `/clear` ou de
  pausa longa → `memoria.md`.
- Acertos e falhas dos agentes → `calibragem.md`.
- Worktree, pacote ou temporário para fechar, ou `temporarios.md` com item de mais de 7 dias → `limpeza.md`.
- O usuário quer criar ou mudar o config → `chaves-config.md`.
