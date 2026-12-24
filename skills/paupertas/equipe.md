# Equipe: o diretor e os cargos

Config `equipe`: `propor` (padrão) | `não`.

## Quando propor

Projeto grande, com várias áreas (código, arte, texto, testes, negócio) e muitas etapas. Proponha uma vez,
no começo, com a lista de cargos sugerida e o que cada um faria; monte só com o ok. Em projeto pequeno,
o modo supervisor basta. Se o projeto já tem equipe, use a dele.

## Montar

- **Diretor é a conversa principal:** conversa com o usuário, distribui, decide e dá a palavra final.
- **Comece com 3 a 6 cargos**, das áreas que o projeto tem de fato. Crie outro quando um tipo de tarefa se
  repetir, avisando numa linha. Cargo parado custa: a descrição dele entra em toda sessão. Sem uso há
  muito tempo, proponha arquivar (tirar da pasta de agentes).
- **Cada cargo é um agente do Claude Code** em `.claude/agents/<cargo>.md`. Revisor e tester ganham `tools`
  só de leitura. O `model` do cabeçalho é o piso da calibragem.
- **Regras comuns** em `.claude/equipe/regras.md`, até ~3 KB: o projeto em 5 linhas, regras que valem para
  todos, comandos e formato do relatório. Todo agente lê, então cada linha pesa várias vezes.

Modelo de cargo (curto, só o que o cargo não descobre sozinho):

```markdown
---
name: revisor
description: Revisa a mudança antes do commit: defeito, falta de teste, regra fora do lugar. Use em toda entrega de código.
model: sonnet
tools: Read, Grep, Glob, Bash
---
Você é o revisor. Leia primeiro `.claude/equipe/regras.md`.
## Missão
## Regras do cargo
## Como validar (lista de conferência)
## Erros já cometidos
## Saída (o que devolver e onde anotar)
```

## Ciclo pelo risco

- **Pequena:** o cargo faz; o diretor confere o diff e os testes.
- **Média:** mais uma revisão por outro agente do mesmo cargo (ou do mais próximo), sem saber quem fez e
  sem o histórico.
- **Grande ou irreversível:** antes de fazer, um agente com pouco contexto aponta suposições e o que falta
  no plano.

O diretor decide o que fica, o que sai e o que muda.

## Quando um cargo erra

Ao corrigir, acrescente uma linha na seção "Erros já cometidos" do cargo, com a regra que faltou, sem
história. Se vale para todos, vai para as regras comuns; se é do projeto, para o mapa. Passou de ~10
linhas, condense; apague o que deixou de valer. Acertos e falhas entram no `modelos.md`, com o cargo
como tipo de tarefa.

## Testers com perfil

Para produto com usuários: perfis (novato, veterano, celular, acessibilidade...) que testam por roteiro e
capturas e anotam em arquivo próprio. O diretor responde cada reclamação em uma linha (acatado, recusado,
depois), senão ela volta. Limite: o agente não sente a experiência; isso fica com o usuário.
