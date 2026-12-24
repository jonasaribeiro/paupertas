# Resposta para `/paupertas` sem mais nada, ou "o que a paupertas faz?"

Mostre o texto abaixo, sem acrescentar nada. Onde o config do usuário desliga algo, acrescente "(desligado)"
ao item. Não leia outros arquivos para isso.

---

**Paupertas** deixa o Claude gastar menos tokens sem perder qualidade. Vale em toda sessão.

**O que ela faz**
- Dá menos passos e mantém a conversa pequena, que é onde mais se gasta.
- Faz a menor mudança de código que resolve tudo, com teste de regressão para cada defeito.
- Só diz "pronto" depois de conferir, e diz o que não verificou.
- Pergunta antes de começar o que muda o rumo; as dúvidas do meio ficam para o fim, com recomendação.
- Manda o serviço maior para agentes e deixa a conversa livre para você (modo supervisor).
- Escolhe o modelo de cada agente, sobe de nível depois de 2 falhas e propõe descer quando sempre dá certo.
- Mostra em vez de descrever: antes e depois, diagrama, gráfico em vez de tabela, também no produto.
- Dá link clicável para toda prévia e arquivo gerado.
- Transforma o que se repete em script ou em skill do projeto.
- Em projeto grande, guarda decisões, pesquisas e armadilhas para a próxima sessão não redescobrir.
- Anota erros resolvidos onde só carregam quando servem, e o que funciona ou não neste computador.
- Fecha cada etapa de trabalho longo com um relatório em HTML, com as perguntas, e apaga depois.
- Anota todo arquivo temporário e faz a limpa quando ele deixa de servir.
- Em pasta com vários projetos, mantém um índice e lê só o projeto da tarefa.
- Em projeto novo, oferece lapidar a ideia: rodadas de perguntas e um crítico que procura onde cada escolha pode dar errado.
- Em projeto grande, propõe uma equipe de agentes com cargos (diretor, programador, revisor...).

**Como usar**
- "como está?" ou `/paupertas status`: andamento em poucas linhas.
- "anota para depois: ...": guarda a ideia sem começar o trabalho.
- "lapida essa ideia" ou `/paupertas lapidar`: começa a lapidação.
- "faz uma limpa": apaga os temporários que já podem sair.
- "desliga os links de prévia": desliga uma parte.
- "modo normal": desliga a skill nesta sessão.

**O que dá para ligar e desligar** (no config, ou pedindo)
modo supervisor · mostrar em vez de descrever · links de prévia · prévia com opções em trabalho visual · conferir antes de "pronto" ·
lista de itens conferida · linha de resultado nos comandos · escolha em lote · andamento · perguntas (antes, no fim ou na hora) · calibragem de modelo ·
lapidar ideia em projeto novo · equipe de agentes · relatório em HTML · limpeza de temporários · workspace com vários projetos · registro da máquina · memória de projeto grande · retomada depois do limite · teste de regressão · cuidados no Windows

Config: `paupertas/config.md` no projeto ou `~/.claude/paupertas/config.md` para todos. Peça "cria o
config da paupertas" para ter o modelo com a explicação de cada opção.
