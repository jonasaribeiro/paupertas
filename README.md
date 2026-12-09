# economia-de-tokens

Skill para o [Claude Code](https://code.claude.com) que deixa toda sessão mais econômica em tokens sem
perder qualidade: respostas curtas e diretas, a menor mudança de código que resolve tudo, leitura e saída
de comando enxutas, subagentes só quando compensam.

Escrita do zero, inspirada nas ideias de [caveman](https://github.com/JuliusBrussee/caveman) (respostas
curtas) e [ponytail](https://github.com/DietrichGebert/ponytail) (menor mudança de código), mais as
recomendações oficiais de [custos](https://code.claude.com/docs/en/costs) e
[cache de prompt](https://code.claude.com/docs/en/prompt-caching) do Claude Code.

## Instalar

1. Copie a pasta `skills/economia-de-tokens` para `~/.claude/skills/` (no Windows,
   `C:\Users\<você>\.claude\skills\`).
2. Para valer em **toda** sessão, acrescente ao `~/.claude/CLAUDE.md`:

   ```markdown
   ## Economia de tokens (sempre)
   Em toda sessão, desde a primeira resposta, siga a skill **economia-de-tokens**
   (`~/.claude/skills/economia-de-tokens/SKILL.md`), sem esperar pedido. Desliga com "modo normal".
   Inclua as regras dela nos pedidos aos subagentes.
   ```

Sessões já abertas passam a usar quando forem reabertas.

## O que fica com você

Comandos como `/clear`, `/compact`, `/usage` e a escolha de modelo estão em
[GUIA-DO-USUARIO.md](GUIA-DO-USUARIO.md).

## Licença

MIT.
