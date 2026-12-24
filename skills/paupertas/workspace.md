# Workspace com vários projetos

Config `workspace`: `auto` (padrão) | `não`. Vale quando a pasta da sessão reúne vários projetos (várias
pastas com repositório, README ou arquivo de dependências próprios) ou o usuário diz que é um workspace.

## Organização

```
workspace/
├── paupertas/            ← só o que cruza projetos
│   ├── indice.md         ← um projeto por linha
│   ├── estado.md         ← projeto ativo e trabalho que envolve mais de um
│   └── config.md         ← opcional; o do projeto vence
├── app-a/
│   └── paupertas/        ← mapa, estado, modelos e temporarios do app-a
└── app-b/
    └── paupertas/
```

`indice.md`, montado uma vez com uma olhada rápida (lista de pastas e começo de cada README) e
atualizado quando entra ou sai um projeto:

```markdown
| Projeto | Pasta | O que é | Testar | Observação |
|---|---|---|---|---|
| Loja | app-a/ | site da loja, Next.js | `make test` na pasta | usa a API do app-b |
| API | app-b/ | API e banco | `go test ./...` | |
```

## Navegar sem reexplorar

- **Ao começar:** leia só `paupertas/indice.md` e `paupertas/estado.md` da raiz.
- **A tarefa é de um projeto:** leia o `paupertas/mapa.md` e o `estado.md` dele, e marque-o como ativo
  no estado da raiz. Não leia os outros projetos.
- **Não está claro qual é o projeto:** pergunte antes de começar.
- **Trocar de projeto:** atualize o estado do que sai, marque o novo como ativo e leia só o dele.
- **Tarefa que cruza projetos:** o estado da raiz diz quais estão envolvidos; cada projeto guarda o seu
  andamento na pasta dele.

## Onde guardar

- O que vale para um projeto vai no `paupertas/` dele: mapa, estado, modelos, temporários e erros.
- O que vale para vários (convenção comum, script compartilhado, ligação entre projetos) vai na raiz.
- Config: global, depois o da raiz, depois o do projeto, que vence.

## Cuidados

- Comandos e agentes recebem a pasta absoluta do projeto (`git -C <projeto>`). Projetos com repositórios
  separados podem ter um agente cada, em paralelo, sem conflito.
- Links: caminho relativo à pasta em que a sessão foi aberta.
- O Claude Code só carrega o `CLAUDE.md`, as regras e as skills de um projeto depois que algum arquivo
  dele é lido ou editado. Os agentes da pasta `.claude/agents/` de um projeto não aparecem numa sessão
  aberta no workspace: para uma equipe, crie os cargos no `.claude/agents/` da raiz com o nome do
  projeto na frente (`loja-revisor`), ou abra a sessão na pasta do projeto.
