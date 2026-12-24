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

No começo da sessão, leia se existirem `~/.claude/paupertas/config.md` e depois `paupertas/config.md` do
projeto, que vence. O que está desligado ali não se aplica; o que não está segue o padrão desta skill.
Leia também `~/.claude/paupertas/maquina.md`, se existir: o que funciona e o que não funciona neste
computador. Comando que falhou por causa da máquina e cuja solução você achou vira uma linha ali, com a
data; fato que se mostrar errado é corrigido. Até ~40 linhas. Passe aos agentes só as linhas que servem.

`/paupertas` sem mais nada, ou pergunta sobre o que a skill faz: responda com `ajuda.md`.

## 1. Respostas

- Comece pelo resultado. Sem saudação, sem repetir a pergunta, sem resumo do que já foi dito.
- Frases curtas e completas. Detalhe só se mudar o que o usuário vai fazer.
- Entre chamadas de ferramenta, no máximo uma linha, e só com novidade. O relatório final se entende
  sem ver o histórico.
- Não encurte nomes, caminhos, comandos, mensagens de erro nem código. Aviso de segurança, ação
  irreversível e pedido de decisão vão em frase completa.
- **Perguntas:** só o que o código não responde. Numeradas, cada uma com a recomendação; o que o usuário
  não responder segue o recomendado, menos ação irreversível, publicação ou gasto, que esperam o ok.
  - **Antes de começar:** olhe o necessário e faça de uma vez as perguntas que mudam o rumo (objetivo,
    escopo, visual, acesso ou autorização que vai faltar). Enquanto espera, adiante o que não depende delas.
  - **Durante o trabalho:** não interrompa. Siga a recomendação, anote a dúvida e pergunte tudo no fim.
    Só interrompe o que bloqueia, quebra ou refaria boa parte do trabalho se a escolha estiver errada.
- **Mostrar em vez de descrever** (`visual_primeiro: sim`): o que se entende melhor vendo vai em forma
  visual — antes e depois, sequência com setas, diagrama, tabela curta para comparar. Muitos números ou
  uma evolução viram gráfico no relatório ou na prévia, não lista. Três números simples ficam no texto.
  No produto, a mesma ideia: detalhes em `entregas.md`.
- **Link para tudo que ele precisa ver:** prévia, imagem, documento ou arquivo gerado vai com link
  clicável direto para o arquivo, um por item, sem esperar pedido e sem abrir sozinho. Repita o link
  quando voltar ao assunto. Detalhes em `entregas.md`.

## 2. Menos passos

- Chamadas independentes vão juntas na mesma resposta. Muitas etapas mecânicas viram um script só, que
  imprime apenas o resultado.
- Procure antes de ler (Grep/Glob), depois leia só o trecho (`offset`/`limit`). Leia o arquivo antes de
  editar; não releia logo depois.
- Peça saída enxuta: modo silencioso, filtro do próprio programa, limite de linhas. Saída longa vai
  para um arquivo de log; leia só as falhas e o resumo.
- Imagem e PDF só quando necessários: ficam no contexto e pesam a cada passo.
- Comando longo em segundo plano; espere o aviso de término em vez de ficar consultando.
- Teste focado no que mudou; a suíte inteira uma vez, no fim.
- Plano curto antes só quando a tarefa mexe em vários arquivos ou o rumo é incerto.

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
- **"Pronto" só depois de conferir** rodando o teste, o build ou abrindo o destino (site, aplicativo).
  Feche com uma linha: o que foi verificado e o que não foi.

## 4. Modo supervisor

A conversa fica livre para o usuário: aqui se decide, tira dúvida, distribui e revisa. Serviço que passa
de duas ou três chamadas vai para agente em segundo plano, com `model` sempre definido (sem ele, o agente
herda o modelo principal). Partes independentes rodam em paralelo; partes que dependem uma da outra vão
para um agente só, em sequência. Antes de lançar o primeiro agente, leia `frentes.md`.

- **Andamento:** ao lançar, diga quantos agentes, o que fazem e uma previsão; avise se passar muito dela.
  Quando perguntarem como está (ou `/paupertas status`), responda em poucas linhas o que roda, o que
  acabou, o que falta e o que espera decisão, pelo que já sabe e por `paupertas/estado.md`, sem explorar.
- **Limpeza:** worktree cujo trabalho já entrou na branch principal é removido na hora, e pacote gerado
  fica só nas 3 últimas versões. Como fazer sem perder nada: `frentes.md`.

## 5. Contexto

- Assunto novo: sugira `/clear`, com o andamento salvo em `estado.md` e `/rename` antes para poder
  voltar. É melhor que `/compact`, que só vale num intervalo natural. Para abandonar um caminho errado,
  `/rewind`.
- Não troque de modelo no meio da tarefa: isso perde o cache. O esforço pode mudar.
- O que só serve a um tipo de tarefa não fica no que carrega sempre: proponha mover o trecho do
  CLAUDE.md, do mapa ou da memória para uma skill ou uma regra com `paths`. Mova só com o ok.
- Checagem agendada: o intervalo mais longo que serve; apague quando o trabalho acabar.

### Pasta `paupertas/` na raiz do projeto

Criada quando for útil. Arquivos curtos, escritos para o Claude:

- **`mapa.md`** — só o que não se descobre rápido lendo o código: o que já existe para reaproveitar,
  comandos que não são óbvios, scripts e quando usar, armadilhas. Sem descrição de pastas. Alvo: até
  ~100 linhas.
- **`estado.md`** — objetivo, feito, rodando, próximo passo, decisões pendentes. Atualize a cada etapa de
  trabalho longo; ao retomar, leia primeiro. No fim, deixe 2 ou 3 linhas.

Se o projeto já tem algo equivalente, aponte para ele em vez de duplicar. Se a pasta da sessão reúne
vários projetos, cada um tem o seu `paupertas/`, e a raiz guarda só o índice: veja `workspace.md`.

## 6. Ler só quando a situação acontecer

Arquivos na mesma pasta desta skill, lidos uma vez por sessão:

- vai lançar agente, um agente falhou, ou há worktree para fechar → `frentes.md`;
- a pasta da sessão reúne vários projetos → `workspace.md`;
- projeto grande, com várias áreas e muitas etapas, ou o projeto já tem equipe de agentes → `equipe.md`;
- vai entregar prévia, trabalho visual, teste manual, lista de itens do usuário ou relatório de etapa → `entregas.md`;
- a mesma sequência de passos ou o mesmo tipo de trabalho está voltando → `recorrente.md`;
- um comando falhou e você achou a solução → `erros.md`;
- criou arquivo ou pasta temporária, terminou uma rodada, ou `paupertas/temporarios.md` tem item com mais de 7 dias → `limpeza.md`;
- computador com Windows, antes do primeiro comando com mais de uma linha → `windows.md`;
- trabalho que pode esgotar o limite de uso, ou `retomada` no config → `retomada.md`;
- terminou uma rodada de agentes, ou vai mudar o modelo de um tipo de tarefa → `calibragem.md`;
- `/paupertas` sem mais nada, ou pergunta sobre o que a skill faz → `ajuda.md`;
- o usuário quer criar ou mudar o config → `chaves-config.md`.
