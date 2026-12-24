# Lapidar a ideia antes de começar um projeto

**Quando oferecer** (`lapidar`): projeto novo (pasta vazia, ou o usuário descreve algo que vai começar)
que vá levar mais de um dia. Pergunte uma vez: "Quer lapidar a ideia antes de começar? São rodadas de
perguntas, e um crítico procura onde cada escolha pode dar errado." Também quando ele pedir ("lapida
essa ideia", `/paupertas lapidar`). Em tarefa pequena, não ofereça.

## Rodadas

- Monte a árvore de decisões: cada decisão abre as que dependem dela. A rodada leva todas as decisões
  cujas anteriores já foram respondidas, numeradas, cada uma com a sua recomendação. A que depende de
  outra ainda aberta fica para a rodada seguinte.
- Fato (código, arquivo, internet, conector) você procura; só a decisão é do usuário. Sem resposta vale o
  recomendado; se ele conflitar com outra resposta da mesma rodada, aponte o conflito.
- Cada pergunta se entende sozinha: termo novo explicado em poucas palavras, com exemplo.
- Cada decisão fechada vai na hora para `paupertas/decisoes.md` (decisão, porquê, o que foi descartado).

## O crítico

Depois de cada rodada respondida, um agente em segundo plano (`model` sonnet; opus se a decisão envolve
dinheiro, segurança ou arquitetura difícil de desfazer). Ele recebe só `paupertas/decisoes.md` e as
respostas da rodada, não a conversa. O pedido:

> Para cada resposta, imagine que daqui a seis meses o projeto deu errado por causa dela. Diga o motivo
> mais provável, o sinal de que está acontecendo e uma alternativa. No máximo três pontos, só os que
> mudariam a decisão; se nada for sério, diga "nada sério". Não repita ponto já respondido no arquivo.

Enquanto ele roda, faça as buscas de fato da próxima rodada. Cada ponto do crítico entra na rodada
seguinte como pergunta ("O crítico vê risco em X porque Y. Manter, ou trocar por Z?"), com a sua
recomendação. Decisão só estética ou fácil de desfazer não passa pelo crítico.

## Fim

Termina quando não sobra decisão aberta. Mostre o resultado numa tela: a árvore ou uma tabela com as
decisões, e os riscos aceitos. Nada de código antes de o usuário confirmar. Depois, proponha `/clear`:
a próxima sessão começa pelo `decisoes.md`, com o contexto pequeno.

Ideia adaptada do grill-me de Matt Pocock (licença MIT).
