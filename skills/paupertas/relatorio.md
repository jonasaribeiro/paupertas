# Relatório da etapa em HTML (`relatorio_html: sim`)

Em trabalho longo ou projeto grande, ao fechar uma etapa ou rodada de agentes, entregue
`paupertas/relatorio-<etapa>.html`: um arquivo só, sem dependência externa.

## Conteúdo

- O que foi feito, primeiro em imagem: capturas, antes e depois, gráfico, linha do tempo. O que foi
  verificado e o que não foi; links para as prévias.
- As perguntas pendentes, numeradas, cada uma com a recomendação e o que muda conforme a resposta.
- Na conversa, só 2 ou 3 linhas de resumo, o link e as perguntas curtas, sem repetir o relatório.

## Quem monta (o HTML não passa pela conversa principal)

O HTML escrito aqui ficaria no contexto e seria relido em todos os passos seguintes. Então:

1. Grave só os dados em `paupertas/relatorio-<etapa>.json`: fatos, números, caminhos das capturas e
   perguntas com recomendação. É o que você teria de pensar de qualquer forma.
2. Se o projeto já tem o script de relatório (veja o `mapa.md`), rode-o com o arquivo de dados.
3. Senão, um agente monta o HTML a partir dos dados: Haiku para relatório simples, Sonnet se tiver
   gráfico ou layout mais cuidado. A volta é só o caminho do arquivo.
4. No segundo relatório do projeto, proponha criar o script: um agente Sonnet faz o modelo e o gerador
   uma vez, e daí em diante montar não gasta tokens de modelo e o visual sai sempre igual.

Relatório de poucas linhas não precisa de agente nem de HTML: vai direto na conversa.

## Depois

Registre o HTML e o JSON em `temporarios.md` com a condição "respondido e visto". Quando o usuário
responder tudo e disser que viu, apague os dois e tire as linhas.
