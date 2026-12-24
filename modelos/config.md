# Configuração da Paupertas

Copie para `paupertas/config.md` no projeto (vale só nele) ou para `~/.claude/paupertas/config.md`
(vale em todos). O do projeto vence o global; o que não estiver aqui segue o padrão. Troque só o valor
depois dos dois-pontos; o que vem depois de `#` é explicação.

## Retomada depois do limite
<!-- Quando o limite de uso acaba no meio de um trabalho, o Claude pode voltar sozinho depois do reset.
     No terminal, com assinatura, o Claude Code já faz isso sozinho no limite de 5 horas.
     Só funciona com a sessão aberta e o computador ligado; ao terminar tudo, os agendamentos são apagados. -->
- retomada: perguntar            # perguntar = pergunta no início de cada trabalho grande | sempre com agentes = liga sozinho sempre que lançar agentes | nunca = não pergunta nem agenda
- reset_5h: daqui 5 horas         # quando o limite de 5 horas renova: "daqui 5 horas" ou um horário fixo (HH:MM)
- retomada_semanal: não           # sim = também agenda a volta no reset do limite semanal | não
- reset_semanal: sexta 21:00      # dia e hora em que o limite semanal renova (usado só com retomada_semanal: sim)

## Respostas
- respostas: curto                # curto = direto, sem rodeios | normal = explica mais
- idioma: pt-BR                   # língua das respostas
- perguntas: auto                 # auto = o que muda o rumo é perguntado antes de começar, e a dúvida que surge no meio fica para o fim | no fim = tudo no fim | na hora = sempre que surgir
- sem_resposta: recomendado      # o que fazer com pergunta que você não respondeu: recomendado = segue a recomendação (menos ação irreversível, publicação ou gasto) | perguntar = pergunta de novo
- link_previa: sim                # sim = toda prévia ou arquivo gerado vem com link clicável, um por item | não
- linha_resultado: sim           # comando que você roda grava o log num arquivo e termina numa linha RESULTADO, a única que você manda de volta | não
- escolha_em_lote: sim            # mais de ~10 itens para escolher viram uma página com botões | não
- andamento: sim                  # sim = dá uma previsão ao começar trabalho longo e responde "como está?" em poucas linhas | não
- visual_primeiro: sim            # sim = mostra em vez de descrever (antes e depois, diagrama, gráfico em vez de tabela), nas respostas, nos relatórios e no produto | não

## Código
- codigo: full                    # o quanto cortar o que não foi pedido: lite = pouco (sistema crítico) | full = padrão | ultra = o máximo (protótipo)
- arquivo_grande: 400             # arquivo com mais linhas que isso é dividido por assunto quando for mexido; "desligado" para não dividir
- testes_regressao: sim           # sim = todo defeito achado ganha um teste que falha antes da correção e fica no projeto | não
- teste_focado:                   # comando para rodar um teste só; vazio = o Claude descobre
- teste_completo:                 # comando da suíte inteira; vazio = o Claude descobre
- conferir_pronto: sim            # sim = só diz "pronto" depois de rodar o teste ou abrir o destino, e diz o que não verificou | não
- previa_visual: sim              # sim = trabalho visual começa por uma prévia com 2 ou 3 opções | não
- lista_conferida: sim            # sim = cada item da sua lista volta com o que foi feito e como testar | não

## Agentes
- modo_supervisor: sim            # sim = serviço maior vai para agentes e a conversa fica livre | sempre = até o pequeno vai | não = tudo na conversa
- agentes_ao_mesmo_tempo: 3       # máximo de agentes rodando em paralelo
- modelo_minimo: haiku            # modelo mais barato que os agentes podem usar: haiku | sonnet | opus
- modelo_maximo: opus             # modelo mais caro permitido: haiku | sonnet | opus (fable só se você pedir)
- falhas_para_subir: 2            # falhas na mesma tarefa antes de tentar com um modelo acima
- calibrar_modelo: perguntar      # tipo de tarefa que sempre dá certo pode ir para um modelo menor: perguntar = propõe e mostra a economia prevista | sozinho = testa e avisa | não
- acertos_para_baixar: 5          # acertos seguidos antes de propor um modelo menor
- lapidar: sugerir                # projeto novo: sugerir = oferece rodadas de perguntas e um crítico que procura onde cada escolha pode dar errado | não
- equipe: propor                  # projeto grande: propor = sugere no começo uma equipe de agentes com cargos (diretor, programador, revisor...) | não
- relatorio_html: sim             # trabalho longo: sim = cada etapa fecha com um relatório em HTML, com as perguntas, apagado depois de respondido e visto | não
- limpeza: sim                    # sim = anota todo arquivo temporário em paupertas/temporarios.md e apaga quando liberado | perguntar = mostra a lista antes | não
- workspace: auto                 # pasta com vários projetos: auto = cada projeto com o seu paupertas/ e um índice na raiz | não
- maquina: sim                    # sim = lê e mantém ~/.claude/paupertas/maquina.md, com o que funciona e o que não funciona neste computador | não
- relatorio_max_linhas: 30        # tamanho máximo do relatório que cada agente devolve

## Arquivos da Paupertas
- mapa_e_estado: criar            # criar = cria paupertas/mapa.md (o que já existe para reaproveitar, comandos e armadilhas) e paupertas/estado.md (onde parou) | não criar
- memoria: auto                   # projeto grande: auto = anota decisões, pesquisas e armadilhas em camadas que só carregam quando servem | não
- no_git: sim                     # sim = a pasta paupertas/ vai para o git | não = entra no .gitignore
- ajuda_windows: sim              # sim = usa a lista de cuidados com comandos no Windows | não

## Commits e limites
- commits: pt-BR, curtos          # idioma e estilo das mensagens de commit
- commit_sozinho: não             # sim = o Claude faz commit sem pedir | não = só quando você mandar
- nunca_mexer:                    # pastas que o Claude não toca nem lê à toa, separadas por vírgula (ex.: vendor/, dist/, dados/)
