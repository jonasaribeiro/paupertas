# Várias frentes com agentes (e falhas de agente)

- A conversa principal só conversa com o usuário, decide, distribui, revisa e integra. Trabalho
  repetitivo ou de saída longa vai para agente.
- Divida por tipo de serviço, em paralelo, cada agente no modelo mais barato que dá conta:
  pesquisa e textos simples em Haiku/Sonnet, implementação com especificação clara em Sonnet,
  segurança, autenticação, sincronização e bug difícil já em Opus.
- **Subir de nível em vez de insistir:** duas falhas na mesma tarefa → a próxima tentativa vai um
  modelo acima (Haiku → Sonnet → Opus), nunca o mesmo de novo. Defeito que volta depois de
  "corrigido" já conta como falha bastante: a próxima correção sobe um nível na primeira vez.
- **O que conta como falha:** teste vermelho ou build quebrado é falha, sem ler mais nada. Teste verde
  não prova acerto: revise só o diff do agente, com atenção a regra de negócio, segurança e dados.
- **Ao subir, passe o que já se sabe:** o pedido ao modelo acima leva o que foi tentado, o erro e o
  que já foi descoberto, para ele não explorar tudo de novo.
- **Lembre o nível:** tipo de tarefa que precisou subir vai para o `mapa.md` ("migração do banco:
  Opus"); da próxima vez, o agente já começa nesse modelo.
- Pedido completo ao agente: objetivo, arquivos, limites, pastas proibidas, testes esperados,
  regras de comando do usuário. Agentes em paralelo só em áreas sem conflito (ou em worktree).
- Peça relatório final curto: **no máximo 30 linhas**, só o que muda a decisão (o que entregou,
  resultado dos testes, falhas, perguntas). Detalhe fica nos commits e arquivos, não no relatório.
- **Perguntas e relato só no fim** (padrão `perguntas: auto`: vale para trabalho longo, com várias
  frentes ou agentes; tarefa curta pergunta na hora): enquanto as frentes rodam, trabalhe calado —
  sem relatório de andamento e sem perguntas no meio; diante de dúvida, siga a opção recomendada.
  Quando tudo terminar e for conferido, mande **uma** resposta com o resumo do que aconteceu e
  **todas** as perguntas, numeradas, cada uma com a sua recomendação. Exceção: algo que bloqueia,
  quebra ou seria irreversível é avisado na hora.
