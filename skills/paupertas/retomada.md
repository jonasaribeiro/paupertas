# Trabalho grande: retomar sozinho depois do limite

Antes de começar uma ação que pode consumir o limite de uso da janela de 5 horas (várias frentes com
agentes, suíte longa repetida, refatoração grande, muitas horas de trabalho), pergunte **logo no
início**, com a ferramenta de perguntas (AskUserQuestion), sem bloquear o que já pode começar:

1. "Este trabalho pode esgotar o limite de 5 horas. Configurar a retomada automática?" —
   **Sim** / **Não**.
2. Se Sim: "Quando é o próximo reset do limite de 5 horas?" — opção **"Daqui 5 horas"** ou
   **"Outro horário"** (o campo livre, ex.: 14:40).
3. Depois: "Também retomar sozinho no reset semanal, caso o limite da semana acabe?" — **Sim** /
   **Não**; se Sim, pergunte o dia e a hora do reset semanal (campo livre).

Na mesma mensagem, explique em 2–3 linhas:

- a retomada só funciona com **esta sessão aberta** (janela do Claude Code/VS Code aberta e o
  computador ligado, sem hibernar); fechando, o agendamento se perde;
- quando todos os processos terminarem, os agendamentos (5 horas e semanal) são **apagados** e nada
  mais roda.

Como fazer: grave `paupertas/estado.md`; crie com CronCreate um disparo único (`recurring: false`)
alguns minutos depois do reset informado, com o texto "Retomada automática: leia paupertas/estado.md e
continue de onde parou, com as mesmas regras; se nada estiver pendente ou houver agentes rodando,
responda só 'ok'". Se Sim para o semanal, outro disparo único no reset semanal. Ao retomar e o
trabalho ainda for longo, agende o próximo para +5 horas. Ao terminar tudo, apague (CronDelete) todos
os disparos e avise numa linha. Não pergunte de novo na mesma sessão se o usuário já respondeu.

Com `retomada: sempre com agentes` no config, não pergunte: ao lançar agentes, agende direto com
`reset_5h` (e o semanal, se `retomada_semanal: sim` com `reset_semanal`), e só avise numa linha que
a retomada está ligada e que precisa da sessão aberta. Com `retomada: nunca`, não pergunte nem agende.
