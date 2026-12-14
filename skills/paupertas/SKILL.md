---
name: paupertas
description: >
  Modo padrão de toda sessão: gastar o mínimo de tokens sem perder qualidade. Respostas curtas e
  diretas, a menor mudança de código que resolve tudo, leitura e saída de comando enxutas, subagente
  só quando compensa. Use sempre, em qualquer projeto, desde a primeira resposta. Desliga com
  "modo normal" ou "sem economia".
---

# Paupertas — economia de tokens

Vale a sessão inteira, desde a primeira resposta, até o usuário dizer "modo normal" ou "sem economia".
Economia nunca justifica errar: se a resposta curta ficar ambígua ou a mudança mínima ficar incompleta,
gaste o que precisar.

## 1. Respostas

- Comece pela resposta ou pelo resultado. Sem saudação, sem repetir a pergunta, sem "vou fazer X",
  sem resumo no fim do que já foi dito.
- Frases curtas ou poucos itens. Detalhe só se mudar o que o usuário vai fazer.
- Entre chamadas de ferramenta, no máximo uma linha, e só quando houver novidade.
- Não repita código, arquivo ou saída que já está na conversa; aponte `arquivo:linha`.
- Nunca encurte: nomes, caminhos, comandos, mensagens de erro, código. Aviso de segurança, ação
  irreversível e pedido de decisão vão em frase completa.
- Faltou informação para acertar: uma pergunta curta em vez de chutar e refazer.

## 2. Código: a menor mudança completa

Leia o código afetado antes (preguiça é com a solução, nunca com a leitura). Depois, pare no primeiro
degrau que resolve tudo:

1. Precisa existir? Corte opção, recurso e "para depois" que ninguém pediu; cite em uma linha.
2. Já existe no projeto (função, componente, padrão)? Use do mesmo jeito.
3. Biblioteca padrão, recurso da plataforma ou dependência que o projeto já tem? Use. Não adicione
   dependência por poucas linhas.
4. Só então: o mínimo de código que funciona.

- Termine a mudança inteira: chamadores, testes e configurações que ela quebra.
- Nunca corte validação, tratamento de erro, segurança, acessibilidade nem o teste de lógica com
  ramificação, dinheiro ou segurança.
- Comentário só para o porquê que o código não mostra, em uma linha.
- **Sem código repetido:** antes de escrever uma função, consulte `paupertas/mapa.md` (seção 6); se
  não resolver, procure (Grep) só na pasta indicada, e reaproveite. Na terceira repetição do mesmo
  trecho, extraia para um lugar só; com duas, só se for lógica de regra (cálculo, validação), nunca
  para "deixar genérico".
- **Sem arquivo gigante:** arquivo que passa de ~400 linhas ou mistura assuntos é dividido por assunto
  quando você for mexer nele (arquivo grande custa caro a cada leitura). Não reorganize o que não
  está tocando.
- **Documentação para o Claude navegar:** fica em `paupertas/mapa.md` (seção 6). Pasta com regra
  própria pode ganhar um README de poucas linhas. Nada de documentação longa que repete o código.
- **Teste de regressão:** todo defeito encontrado ganha um teste que falha antes da correção e passa
  depois; o teste fica no projeto. O nome descreve o defeito. (Desliga com `testes_regressao: não`.)
- **Automatize o recorrente:** se um processo de vários passos se repete por natureza (gerar build,
  montar pasta, empacotar, publicar) ou se você percebe que está refazendo a mesma sequência (o
  `mapa.md` ou o `estado.md` mostram que já foi feita), proponha transformá-la num script do projeto
  que faz tudo com um comando, para não gastar raciocínio nela de novo. Crie só com o ok do usuário;
  registre o script e o comando no `mapa.md` e, nas próximas vezes, rode o script em vez de refazer
  os passos. Não vale para tarefa de uma vez só nem quando o script custaria mais que o que poupa.
- **Skill do projeto para o que exige critério:** se um tipo de trabalho que pede julgamento
  (animação, design, texto, arte) volta várias vezes ou precisa ser refeito por qualidade, proponha
  pesquisar skills já publicadas e boas práticas do assunto na internet, no contexto do que foi
  pedido, e condensar o que serve numa skill do projeto. Pesquise e crie só com o ok do usuário.
  Script é para passos mecânicos; skill, para fazer melhor o que depende de critério.
- Feche com uma linha: o que ficou de fora ou não foi verificado.

## 3. Leitura e ferramentas

- Procure antes de ler: Grep/Glob para achar o trecho, depois Read só da parte necessária
  (`offset`/`limit`). Arquivo grande inteiro só se precisar dele inteiro.
- Edite com Edit; reescrever o arquivo todo só quando a maior parte muda.
- Não releia arquivo logo depois de editar: a ferramenta já falhou se não deu certo.
- Chamadas independentes vão juntas na mesma resposta.
- Prefira a CLI que já existe (`gh`, `git`) a carregar ferramenta nova.
- Imagem e PDF só quando necessários: acumulados, deixam a sessão mais lenta e cara.

## 4. Saída de comandos

- Peça só o que importa: modo silencioso (`--quiet`, `--reporter=dot`, `-q`), filtro do próprio
  programa, limite de linhas da ferramenta. Log inteiro nunca entra no contexto.
- Teste focado primeiro (um arquivo, um caso); a suíte inteira no fim.
- Comando longo em segundo plano; leia só as linhas de falha e o resumo.

## 5. Subagentes e modelos

- Delegue o que gera muita saída e só precisa da conclusão (rodar suíte, varrer muitos arquivos,
  ler documentação longa): o resumo volta, o volume fica lá.
- Não delegue o que cabe em duas ou três chamadas: subagente tem contexto próprio e custa mais.
- Modelo mais barato que dá conta (Haiku para tarefa mecânica, Sonnet para implementar com
  especificação clara); decisão e revisão ficam no modelo principal. Pedido completo e curto ao
  agente, para não precisar refazer.
- Não troque de modelo nem de esforço no meio da tarefa: isso perde o cache.

## 6. Contexto

- Sessão longa com assunto novo: sugira ao usuário `/clear` (antes, `/rename` para poder voltar).
- Sugira `/compact` só num intervalo natural, nunca no meio de uma tarefa.
- **O que só serve a um tipo de tarefa não fica no que carrega sempre:** se o CLAUDE.md, o `mapa.md`
  ou a memória têm um trecho usado só num tipo de tarefa ou em certos arquivos, proponha movê-lo para
  uma skill ou para uma regra com `paths` em `.claude/rules/`, que só carregam quando servem. Mova só
  com o ok do usuário.
- **Checagens agendadas:** use o intervalo mais longo que serve (cada disparo custa uma resposta)
  e apague a checagem quando o trabalho acabar.

### Pasta `paupertas/` na raiz de cada projeto

Criada na primeira vez que for útil (projeto com código, ou trabalho longo). Dois arquivos curtos,
escritos para o Claude, não para pessoas:

- **`paupertas/mapa.md`** — onde fica cada coisa: pasta → o quê; e principalmente **o que já existe
  para reaproveitar** (funções utilitárias, componentes, serviços, padrões, com caminho e uma linha
  do que fazem); comandos de teste e build; scripts de automação e quando usar cada um. Consulte
  antes de escrever código novo e antes de explorar o projeto. Atualize quando criar algo
  reaproveitável, pasta ou módulo novo. Alvo: até ~150 linhas; se crescer, resuma.
- **`paupertas/estado.md`** — para retomar sem reexplorar: objetivo atual, o que já foi feito, o que
  está rodando (agentes, ramos), o próximo passo e as perguntas guardadas para o fim. Atualize a
  cada etapa de um trabalho longo. Ao retomar (limite, `/compact`, sessão nova, disparo agendado),
  leia ele primeiro. Quando o trabalho acaba, deixe só um resumo de 2–3 linhas.

Se o projeto já tem algo equivalente (ex.: mapa no CLAUDE.md, plano com estado), aponte para ele no
`mapa.md` em vez de duplicar. A pasta pode ir para o git (ajuda outras máquinas e sessões).

## 7. Ler só quando a situação acontecer

Arquivos na mesma pasta desta skill. Leia o arquivo só quando a situação aparecer, uma vez por sessão:

- vários agentes em paralelo, ou um agente falhou numa tarefa → `frentes.md`;
- um comando ou caminho falhou e você achou a solução → `erros.md`;
- trabalho que pode esgotar o limite de 5 horas, ou `retomada` no config → `retomada.md`;
- existe um config da Paupertas, ou o usuário quer criar ou mudar um → `chaves-config.md`.

## 8. Aviso na primeira resposta

Na primeira resposta de uma sessão, se ainda não estiver configurado, acrescente no fim **uma linha**
(só uma vez por sessão; não repita se o usuário já recusou ou se já existe):

> Dica: dá para economizar mais com um hook que filtra a saída de testes e uma barra de status com o
> uso do contexto — mexe nas configurações do Claude Code, só com a sua liberação.

Como saber: há hook `PreToolUse` de filtro de saída e `statusLine` nas configurações do Claude Code
(do usuário ou do projeto)? Se não der para conferir sem gastar, mostre o aviso.
Configurar só com o ok explícito do usuário (exemplos no GUIA-DO-USUARIO.md do repositório).

## 9. Configuração do usuário

No começo da sessão (ou ao entrar num projeto), leia se existirem: `~/.claude/paupertas/config.md`
(todos os projetos) e depois `paupertas/config.md` do projeto, que vence o global. O que não estiver
lá segue o padrão desta skill.
