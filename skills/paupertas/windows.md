# Comandos no Windows sem erro repetido (`ajuda_windows: sim`)

- **Código com mais de uma linha não vai dentro do comando:** aspas e blocos quebram. Grave num arquivo
  temporário com Write e rode o arquivo. O mesmo vale para mensagem de commit longa (`commit -F`).
- **Confira uma vez qual linguagem de script existe** e anote no `maquina.md`. O atalho da loja da Microsoft
  responde no lugar do Python quando ele não está na máquina; nesse caso, use Node ou PowerShell.
- **Um comando por chamada, sem encadear**, quando o usuário libera comandos por regra: se um pedaço não
  está liberado, o comando inteiro pede autorização. Use `git -C <pasta>` em vez de entrar na pasta.
- **Se o usuário reclamar dos pedidos de autorização**, sugira `/fewer-permission-prompts`. Comando
  bloqueado não se contorna: use outro caminho seguro ou peça a ele.
- **Pasta com cópia de mesmo nome** (Documentos e OneDrive): confira a raiz do repositório no começo e
  passe o caminho absoluto aos agentes.
- **Busca lenta:** restrinja a pasta; deixe de fora dependências e worktrees.
