# Paupertas

🇬🇧 [English version](README.en.md)

*Paupertas* é "pobreza" em latim: o voto franciscano de viver com pouco, sem desperdício.

Skill para o [Claude Code](https://code.claude.com) que deixa toda sessão mais econômica em tokens sem
perder qualidade: respostas curtas e diretas, a menor mudança de código que resolve tudo, leitura e saída
de comando enxutas, subagentes só quando compensam.

Escrita do zero, inspirada nas ideias de [caveman](https://github.com/JuliusBrussee/caveman) (respostas
curtas) e [ponytail](https://github.com/DietrichGebert/ponytail) (menor mudança de código), mais as
recomendações oficiais de [custos](https://code.claude.com/docs/en/costs) e
[cache de prompt](https://code.claude.com/docs/en/prompt-caching) do Claude Code.

## Instalar

1. Copie a pasta `skills/paupertas` para `~/.claude/skills/` (no Windows,
   `C:\Users\<você>\.claude\skills\`).
2. Para valer em **toda** sessão, acrescente ao `~/.claude/CLAUDE.md`:

   ```markdown
   ## Paupertas: economia de tokens (sempre)
   Em toda sessão, desde a primeira resposta, siga a skill **paupertas**
   (`~/.claude/skills/paupertas/SKILL.md`), sem esperar pedido. Desliga com "modo normal".
   Inclua as regras dela nos pedidos aos subagentes.
   ```

Sessões já abertas passam a usar quando forem reabertas.

**Ou como plugin** (Claude Code): `/plugin marketplace add jonasaribeiro/paupertas` e depois
`/plugin install paupertas@jonasaribeiro` (traz as duas línguas; o passo 2 acima continua valendo,
apontando para `paupertas:paupertas`).

## Configurar (opcional)

Copie [modelos/config.md](modelos/config.md) para `paupertas/config.md` no projeto (ou para
`~/.claude/paupertas/config.md`, para todos) e troque o que quiser: retomada automática depois do limite
(5 horas e semanal), perguntas na hora ou no fim, testes de regressão, agentes e modelos, pastas proibidas.

## O que fica com você

Comandos como `/clear`, `/compact`, `/usage` e a escolha de modelo estão em
[GUIA-DO-USUARIO.md](GUIA-DO-USUARIO.md).

## Licença

MIT.
