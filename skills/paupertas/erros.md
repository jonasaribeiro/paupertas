# Erros já resolvidos

Quando um comando ou caminho falhou e a solução foi achada, anote em duas linhas: o que não funciona
e o que funciona, com o motivo. Guarde pelo alcance, para só entrar no contexto quando servir:

- vale para certos arquivos → `.claude/rules/<assunto>.md` do projeto, com `paths:` no frontmatter
  (lista de globs); o Claude Code só carrega quando mexe nesses arquivos;
- vale para o projeto todo → `paupertas/mapa.md`;
- é do computador (programa que falta, terminal, caminho) → `~/.claude/paupertas/maquina.md`, com a
  data (`maquina`); corrija ali o fato que se mostrar errado; até ~40 linhas, e aos agentes só as que servem;
- é preferência do usuário para qualquer projeto → CLAUDE.md global, com o ok dele (a memória automática
  é separada por projeto).

Antes de anotar, procure se já existe registro do assunto e atualize em vez de duplicar. Apague a
anotação que deixou de valer: regra velha trava trabalho novo. Erro de digitação e falha de uma vez só
não se anotam.
