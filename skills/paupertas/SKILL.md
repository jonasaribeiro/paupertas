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
3. Biblioteca padrão, recurso da plataforma ou dependência já instalada? Use. Não adicione
   dependência por poucas linhas.
4. Só então: o mínimo de código que funciona.

- Termine a mudança inteira: chamadores, testes e configurações que ela quebra.
- Nunca corte validação, tratamento de erro, segurança, acessibilidade nem o teste de lógica com
  ramificação, dinheiro ou segurança.
- Comentário só para o porquê que o código não mostra, em uma linha.
- **Sem código repetido:** antes de escrever uma função, procure (Grep) se algo parecido já existe e
  reaproveite. Na terceira repetição do mesmo trecho, extraia para um lugar só; com duas, só se for
  lógica de regra (cálculo, validação), nunca para "deixar genérico".
- **Sem arquivo gigante:** arquivo que passa de ~400 linhas ou mistura assuntos é dividido por assunto
  quando você for mexer nele (arquivo grande custa caro a cada leitura). Não reorganize o que não
  está tocando.
- **Documentação para o Claude navegar:** o CLAUDE.md do projeto tem um mapa curto "onde fica cada
  coisa" (pasta → o quê) e os comandos de teste; pasta com regra própria ganha um README de poucas
  linhas. Atualize o mapa quando criar pasta ou módulo novo. Nada de documentação longa que repete o
  código.
- Feche com uma linha: o que ficou de fora ou não foi verificado.

## 3. Leitura e ferramentas

- Procure antes de ler: Grep/Glob para achar o trecho, depois Read só da parte necessária
  (`offset`/`limit`). Arquivo grande inteiro só se precisar dele inteiro.
- Edite com Edit; reescrever o arquivo todo só quando a maior parte muda.
- Não releia arquivo logo depois de editar: a ferramenta já falhou se não deu certo.
- Chamadas independentes vão juntas na mesma resposta.
- Prefira a CLI que já existe (`gh`, `git`, `pnpm`) a carregar ferramenta nova.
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

## 6. Várias frentes com agentes

- A conversa principal só conversa com o usuário, decide, distribui, revisa e integra. Trabalho
  repetitivo ou de saída longa vai para agente.
- Divida por tipo de serviço, em paralelo, cada agente no modelo mais barato que dá conta:
  pesquisa e textos simples em Haiku/Sonnet, implementação com especificação clara em Sonnet,
  segurança, autenticação, sincronização e bug difícil já em Opus.
- **Subir de nível em vez de insistir:** duas falhas na mesma tarefa → a próxima tentativa vai um
  modelo acima (Haiku → Sonnet → Opus), nunca o mesmo de novo. Defeito que volta depois de
  "corrigido" já conta como falha bastante: a próxima correção sobe um nível na primeira vez.
- Pedido completo ao agente: objetivo, arquivos, limites, pastas proibidas, testes esperados,
  regras de comando do usuário. Agentes em paralelo só em áreas sem conflito (ou em worktree).
- Peça relatório final curto: **no máximo 30 linhas**, só o que muda a decisão (o que entregou,
  resultado dos testes, falhas, perguntas). Detalhe fica nos commits e arquivos, não no relatório.
- **Perguntas e relato só no fim:** enquanto as frentes rodam, trabalhe calado — sem relatório de
  andamento e sem perguntas no meio; diante de dúvida, siga a opção recomendada. Quando tudo
  terminar e for conferido, mande **uma** resposta com o resumo do que aconteceu e **todas** as
  perguntas, numeradas, cada uma com a sua recomendação. Exceção: algo que bloqueia, quebra ou
  seria irreversível é avisado na hora.

## 7. Contexto

- Sessão longa com assunto novo: sugira ao usuário `/clear` (antes, `/rename` para poder voltar).
- Sugira `/compact` só num intervalo natural, nunca no meio de uma tarefa.
- Instrução de fluxo específico vai para skill, não para o CLAUDE.md (que carrega sempre).
- **Arquivo de estado:** em trabalho longo (várias etapas, agentes, risco de limite), mantenha um
  arquivo curto no projeto com o ponto em que parou e o que falta, atualizado a cada etapa. Ao
  retomar (depois de limite, `/compact` ou sessão nova), leia ele primeiro em vez de reexplorar.
- **Mapa do projeto:** se o projeto não tem um resumo de onde fica cada coisa (tabela no
  CLAUDE.md ou arquivo próprio), crie um curto na primeira vez que precisar explorar, para as
  próximas sessões não reabrirem arquivos só para se situar.
- **Checagens agendadas:** use o intervalo mais longo que serve (cada disparo custa uma resposta)
  e apague a checagem quando o trabalho acabar.

## 8. Aviso na primeira resposta

Na primeira resposta de uma sessão, se ainda não estiver configurado, acrescente no fim **uma linha**
(só uma vez por sessão; não repita se o usuário já recusou ou se já existe):

> Dica: dá para economizar mais com um hook que filtra a saída de testes e uma barra de status com o
> uso do contexto — mexe no `settings.json`, só com a sua liberação.

Como saber: há hook `PreToolUse` de filtro de saída e `statusLine` em `~/.claude/settings.json` ou
no `.claude/settings.json` do projeto? Se não der para conferir sem gastar, mostre o aviso.
Configurar só com o ok explícito do usuário (exemplos no GUIA-DO-USUARIO.md do repositório).
