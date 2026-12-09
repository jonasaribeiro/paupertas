# Configuração da Paupertas

Copie para `paupertas/config.md` no projeto (vale só nele) ou para `~/.claude/paupertas/config.md`
(vale em todos). O do projeto vence o global; o que não estiver aqui segue o padrão. Troque só o valor
depois dos dois-pontos; o que vem depois de `#` é explicação.

## Retomada depois do limite
<!-- Quando o limite de uso acaba no meio de um trabalho, o Claude pode voltar sozinho depois do reset.
     Só funciona com a sessão aberta e o computador ligado; ao terminar tudo, os agendamentos são apagados. -->
- retomada: perguntar            # perguntar = pergunta no início de cada trabalho grande | sempre com agentes = liga sozinho sempre que lançar agentes | nunca = não pergunta nem agenda
- reset_5h: daqui 5 horas         # quando o limite de 5 horas renova: "daqui 5 horas" ou um horário fixo (HH:MM)
- retomada_semanal: não           # sim = também agenda a volta no reset do limite semanal | não
- reset_semanal: sexta 21:00      # dia e hora em que o limite semanal renova (usado só com retomada_semanal: sim)

## Respostas
- respostas: curto                # curto = direto, sem rodeios | normal = explica mais
- idioma: pt-BR                   # língua das respostas
- perguntas: auto                 # auto = trabalho longo guarda as perguntas para o fim, tarefa curta pergunta na hora | no fim = sempre no fim | na hora = sempre que surgir

## Código
- codigo: full                    # o quanto cortar o que não foi pedido: lite = pouco (sistema crítico) | full = padrão | ultra = o máximo (protótipo)
- arquivo_grande: 400             # arquivo com mais linhas que isso é dividido por assunto quando for mexido; "desligado" para não dividir
- testes_regressao: sim           # sim = todo defeito achado ganha um teste que falha antes da correção e fica no projeto | não
- teste_focado:                   # comando para rodar um teste só (ex.: pnpm vitest run <arquivo>); vazio = o Claude descobre
- teste_completo:                 # comando da suíte inteira (ex.: pnpm test); vazio = o Claude descobre

## Agentes
- agentes_ao_mesmo_tempo: 3       # máximo de agentes rodando em paralelo
- modelo_minimo: haiku            # modelo mais barato que os agentes podem usar: haiku | sonnet | opus
- modelo_maximo: opus             # modelo mais caro permitido: haiku | sonnet | opus (fable só se você pedir)
- falhas_para_subir: 2            # falhas na mesma tarefa antes de tentar com um modelo acima
- relatorio_max_linhas: 30        # tamanho máximo do relatório que cada agente devolve

## Arquivos da Paupertas
- mapa_e_estado: criar            # criar = cria paupertas/mapa.md (o que já existe para reaproveitar) e paupertas/estado.md (onde parou) | não criar
- no_git: sim                     # sim = a pasta paupertas/ vai para o git | não = entra no .gitignore
- aviso_inicial: sim              # sim = lembra uma vez por sessão do hook de testes e da barra de status | não

## Commits e limites
- commits: pt-BR, curtos          # idioma e estilo das mensagens de commit
- commit_sozinho: não             # sim = o Claude faz commit sem pedir | não = só quando você mandar
- nunca_mexer:                    # pastas que o Claude não toca nem lê à toa, separadas por vírgula (ex.: vendor/, dist/, dados/)
