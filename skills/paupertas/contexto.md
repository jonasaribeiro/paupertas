# Contexto: pasta paupertas, cache e o que carrega sempre

## Pasta `paupertas/` na raiz do projeto

Criada quando for útil (`mapa_e_estado`). Arquivos curtos, escritos para o Claude:

- **`mapa.md`** — só o que não se descobre rápido lendo o código: o que já existe para reaproveitar,
  comandos que não são óbvios, scripts e quando usar, armadilhas. Sem descrição de pastas. Alvo: até
  ~100 linhas; se crescer, resuma.
- **`estado.md`** — objetivo, feito, rodando, próximo passo, decisões pendentes e as regras fixas que o
  usuário deu, e a lista **só você pode fazer** (comandos, cadastros, fotos, aprovações), mostrada no
  fim de cada rodada. Atualize a cada etapa de trabalho longo; ao retomar, leia primeiro. No fim, deixe 2 ou 3
  linhas.

Se o projeto já tem algo equivalente, aponte para ele em vez de duplicar. Vários projetos na mesma pasta:
`workspace.md`. Projeto grande, com muitas sessões: memória em camadas em `memoria.md`.

## Assunto novo

Sugira `/clear`, com o andamento salvo em `estado.md` e `/rename` antes para poder voltar. É melhor que
`/compact`, que só vale num intervalo natural. Para abandonar um caminho errado, `/rewind`.

## Não quebrar o cache no meio da sessão

Fazem o cache recomeçar: trocar de modelo, ligar ou desligar um conector, ligar o `/fast`, desligar uma
ferramenta inteira e compactar. Proponha essas mudanças no começo da sessão ou num intervalo natural,
nunca no meio de uma tarefa. Editar arquivos, invocar skill e mudar o esforço não quebram.

## O que só serve a um tipo de tarefa

Se o CLAUDE.md, o mapa ou a memória têm um trecho usado só num tipo de tarefa ou em certos arquivos,
proponha movê-lo para uma skill ou uma regra com `paths`, que só carregam quando servem. Mova só com o ok.
