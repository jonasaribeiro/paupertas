# Limpeza: nada temporário fica esquecido no computador

Config `limpeza`: `sim` (padrão) = registra e apaga o que está liberado | `perguntar` = mostra a lista e
espera o ok antes de apagar | `não`.

## Registrar ao criar

Todo arquivo ou pasta temporária que você criar fora do que se apaga sozinho ganha uma linha em
`paupertas/temporarios.md`, na hora:

```markdown
| Caminho | O que é | Criado | Apagar quando |
|---|---|---|---|
| C:/Users/ana/projeto-wt-login | worktree da frente de login | 2026-12-23 | o trabalho entrar na branch principal |
| paupertas/relatorio-marco-2.html | relatório da etapa | 2026-12-23 | o usuário responder e disser que viu |
| dist/jogo-0.4.zip | pacote gerado | 2026-12-23 | houver 3 versões mais novas |
```

A lista é desta máquina: fica fora do git (acrescente ao `.gitignore`).

Entra: worktree, relatório e prévia que já cumpriram o papel, download, extração, pacote gerado, script
de uso único, log grande, banco ou servidor de teste. Não entra: o que é do projeto e vai para o git, e
pasta temporária da sessão que o sistema já limpa.

## Quando limpar

- No fim de cada rodada de trabalho e quando um item cumpre a condição.
- Ao começar uma sessão no projeto, se a lista tiver item com mais de 7 dias.
- Quando o usuário pedir uma limpa. Na primeira limpa de um projeto, procure também o que sobrou de antes
  da lista (`git worktree list`, pacotes antigos, relatórios e prévias velhos) e mostre para ele decidir.

## Como apagar sem perder nada

- Apague só o que está na lista, com a condição cumprida e conferida. Caminho exato, um por vez; nada de
  apagar por padrão amplo nem a pasta de cima.
- Antes, confira que não há trabalho único ali (alteração sem commit, arquivo que só existe nele). Se
  houver, mantenha e avise.
- Worktree segue o passo a passo de `frentes.md`.
- Item sem condição clara, ou que você não criou: mostre a lista e espere o ok.
- Apagou, tire a linha. No fim, uma linha: quantos itens e quanto espaço liberou.
- Comando de apagar bloqueado não se contorna: peça ao usuário.
