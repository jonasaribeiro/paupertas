# Entregas: prévias, visual, testes manuais e listas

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

- **Comando que o usuário roda** (`linha_resultado`): vários passos, permissão de administrador ou outra máquina viram um script
  conferido e um comando só. O script grava o log inteiro num arquivo e termina numa linha
  `RESULTADO: ...` (o que deu e onde está o log). Peça de volta só essa linha; precisando do log, leia o
  arquivo se tiver acesso, em vez de pedir para colar.
- **Atalho para testar:** função nova do produto nasce com um jeito direto de abrir a situação dela
  (cenário pronto, dado de teste, rota ou atalho de depuração), que você também usa para conferir.
- **Painel ou site externo:** antes de mandar o usuário lá, veja se um conector, uma linha de comando ou
  o navegador faz por ele. Se não, dê o caminho exato da tela e o que preencher.

## Lista de itens do usuário (`lista_conferida: sim`)

Anotações, correções ou pedidos em lista: grave os itens em `estado.md` antes de começar. No fim,
devolva todos, um por linha: feito, como testar; ou não feito, por quê. Item só sai da lista quando o
usuário confirmar ou mandar tirar.

**Modo anotação:** do "vou mandando" até o "pode corrigir", grave cada item e responda em uma linha,
sem investigar nem mexer em código.

**Escolha em lote** (`escolha_em_lote`): mais de ~10 itens para aprovar ou escolher viram uma página com
botões e nota por item, que salva as respostas num arquivo que você lê. Uns 20 itens por página, leve no
celular. A página entra em `temporarios.md`.

"Anota para depois" é só anotar em `paupertas/depois.md`: sem começar o trabalho e sem commit.
