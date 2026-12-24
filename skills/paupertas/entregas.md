# Entregas: prévias, testes manuais e listas

## Link da prévia (`link_previa: sim`)

- Toda prévia, imagem, vídeo, documento ou página gerada vai com link clicável para o próprio arquivo,
  um por item, com nome que diz o que é. Nunca só o nome da pasta, e sem esperar o usuário pedir.
- Formato: `[nome](caminho)`, com o caminho relativo à pasta em que a sessão foi aberta quando o
  arquivo está nela; fora dela, o caminho absoluto. Guarde a prévia num lugar que não some, para o link valer depois.
- Página interativa: se houver ferramenta para publicar página privada e o conteúdo não for sensível,
  dê o link publicado, que já abre pronto. Senão, link para o arquivo.
- Várias prévias: lista curta, uma linha por item, para abrir em qualquer ordem. Versão nova do mesmo
  item vem com o link novo e diz o que mudou.
- Não abra sozinho, a não ser que o usuário peça. Vale também para o que os agentes geraram.

## Relatório da etapa em HTML (`relatorio_html: sim`)

Em trabalho longo ou projeto grande, ao fechar uma etapa ou rodada de agentes, gere
`paupertas/relatorio-<etapa>.html`: um arquivo só, sem dependência externa, simples.

- O que foi feito, mostrado primeiro em imagem: capturas, antes e depois, gráfico, linha do tempo; o que foi verificado e
  o que não foi; links para as prévias.
- As perguntas pendentes, numeradas, cada uma com a recomendação e o que muda conforme a resposta.
- Na conversa, só 2 ou 3 linhas de resumo, o link e as perguntas curtas, sem repetir o relatório.
- Registre em `temporarios.md` com a condição "respondido e visto". Quando o usuário responder tudo e
  disser que viu, apague e tire a linha.

## Trabalho visual (`previa_visual: sim`)

- Antes de fazer o completo, mostre uma prévia barata com 2 ou 3 opções e a sua recomendação. Leia antes
  a identidade e as referências que o projeto já tem.
- Ajuste pequeno num visual já aprovado dispensa opções.
- Correção visual que vale para o resto vira uma linha nas diretrizes do projeto, se ele tiver.
- **No produto, mostrar em vez de descrever:** ao criar ou mudar uma tela, cada informação importante
  ganha um elemento que se entende sem ler — barra ou ícone em vez de número solto, cor que muda com o
  estado, seta ou brilho no que dá para usar, gráfico em vez de tabela. Se só um texto explica, falta o
  visual. Siga o design que o projeto já tem; o que mudaria o visual dele vira proposta.

## Teste manual

Quando o usuário for testar, entregue o que fazer, o resultado esperado e o comando ou dado de teste
pronto para copiar, completo, em uma linha, dizendo onde rodar. O que você mesmo pode rodar, rode.

## Lista de itens do usuário (`lista_conferida: sim`)

Anotações, correções ou pedidos em lista: grave os itens em `estado.md` antes de começar. No fim,
devolva todos, um por linha: feito, como testar; ou não feito, por quê. Item só sai da lista quando o
usuário confirmar ou mandar tirar.

"Anota para depois" é só anotar em `paupertas/depois.md`: sem começar o trabalho e sem commit.
