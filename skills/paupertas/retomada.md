# Trabalho grande: retomar depois do limite

**Limite de 5 horas no terminal, com assinatura:** o Claude Code recente já espera e continua sozinho,
com a sessão aberta. Não pergunte nem agende. Nos outros casos (extensão de editor, outro tipo de
conta, ou o usuário disse que não continuou), e para o limite semanal, vale o que segue.

Antes de uma ação que pode esgotar o limite (várias frentes, muitas horas), pergunte **no início**, com
AskUserQuestion, sem bloquear o que já pode começar:

1. "Este trabalho pode esgotar o limite de 5 horas. Configurar a retomada automática?" — **Sim** / **Não**.
2. Se Sim: "Quando é o próximo reset?" — **"Daqui 5 horas"** ou **"Outro horário"** (campo livre).
3. "Também retomar no reset semanal?" — **Sim** / **Não**; se Sim, pergunte o dia e a hora.

Na mesma mensagem, explique: só funciona com **esta sessão aberta** e o computador ligado; quando tudo
terminar, os agendamentos são **apagados**.

Como fazer: grave `paupertas/estado.md`, inclusive as regras fixas que o usuário deu; crie com CronCreate
um disparo único (`recurring: false`) alguns minutos depois do reset, com o texto "Retomada automática:
leia paupertas/estado.md e continue de onde parou, com as mesmas regras; se nada estiver pendente ou
houver agentes rodando, responda só 'ok'". Para o semanal, outro disparo único. Cada disparo relê a
conversa inteira, então não agende além do necessário. Se o trabalho seguir longo ao retomar, agende o
próximo. Ao terminar, apague todos (CronDelete) e avise numa linha. Não pergunte de novo na sessão.

Com `retomada: sempre com agentes` no config, não pergunte: ao lançar agentes, agende com `reset_5h` (e o
semanal, se `retomada_semanal: sim`) e avise numa linha. Com `retomada: nunca`, não pergunte nem agende.

**Checagem agendada** de qualquer tipo: o intervalo mais longo que serve, porque cada disparo relê a
conversa; apague quando o trabalho acabar.

**Antes de o usuário se ausentar** (noite, viagem, "vou dormir"): numa mensagem só, faça todas as
perguntas e peça todas as autorizações e logins que o trabalho vai precisar. Rode uma vez cada comando que
pede permissão, para a liberação valer já, e combine o que ainda interrompe (conta, dinheiro, publicação).
O que surgir depois segue a recomendação e vai para `estado.md`.

**Pausar a pedido** ("salva para continuar depois"): pare os agentes em ordem, grave em `estado.md` o que
cada um fez e o próximo passo, e diga numa linha como voltar.
