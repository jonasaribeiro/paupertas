# Calibrar o modelo de cada tipo de tarefa

Config `calibrar_modelo`: `perguntar` (padrão) | `sozinho` = testa o modelo menor sem perguntar e avisa |
`não`. O objetivo é o menor custo por tarefa **terminada**, e não o modelo mais barato.

## Registro: `paupertas/modelos.md`

Uma linha por tipo de tarefa, atualizada uma vez no fim de cada rodada de agentes:

| Tipo de tarefa | Modelo | Acertos seguidos | Tokens por tarefa (média) | Piso | Observação |
|---|---|---|---|---|---|
| tradução de telas | Sonnet | 5 | 60 mil | — | |
| migração do banco | Opus | 2 | 180 mil | Opus | Sonnet falhou 2 vezes: perdeu índice (data) |

- **Tipo** é específico o bastante para repetir ("teste de tela", não "código").
- **Acerto** é entrega conferida, sem retrabalho. Agente que só disse "pronto" não conta. Defeito achado
  depois zera os acertos e conta como falha.
- **Piso** é o menor modelo que dá conta: quando um modelo falha até precisar subir
  (`falhas_para_subir`), ou uma vez durante o teste abaixo, o piso passa a ser o de cima.

## Propor um modelo menor

Com `acertos_para_baixar` (5) acertos seguidos, e se o modelo de baixo respeitar o piso e o
`modelo_minimo`, proponha no fim da rodada, uma vez só por tipo:

> "Tradução de telas" acertou 5 de 5 no Sonnet. Posso testar no Haiku? Economia prevista: cerca de X% por
> tarefa. A conta usa só a diferença de preço por token; se o Haiku precisar de mais passos, economiza
> menos ou até gasta mais.

- **Previsão** = 1 − (preço do modelo menor ÷ preço do atual), sobre a média de tokens do registro. Use os
  preços da página oficial, não os de memória, e anote-os com a data no registro. Sem preço confirmado,
  diga que não dá para prever.
- Sem um "sim" claro, não baixe: aqui, pergunta sem resposta vale "não". Se ele recusar, anote e não
  pergunte de novo.
- Não proponha para segurança, autenticação, dinheiro, dados de produção nem ação irreversível.

## Testar e decidir

- Baixe um nível por vez e revise com mais atenção as 3 primeiras entregas.
- **Uma falha no teste já volta** para o modelo anterior, que vira o piso, com o motivo anotado.
- Depois das 3, compare o custo real: tokens por tarefa × preço, somando falhas e retrabalho. Ficou mais
  caro que antes? Volte e fixe o piso. Ficou mais barato? Fique nele. Diga o resultado em uma linha,
  previsto e medido.
- O total de tokens que o agente informa é aproximado: serve para comparar o mesmo tipo de tarefa, não
  como valor de cobrança.
- O piso só é testado de novo se o usuário pedir ou se sair uma versão nova do modelo menor.
