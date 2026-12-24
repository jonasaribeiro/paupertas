# Memória de projeto grande: anotar o que a próxima sessão teria de redescobrir

Config `memoria`: `auto` (padrão) = em projeto com muitas sessões ou várias áreas | `não`. Em projeto
pequeno, `mapa.md` e `estado.md` bastam.

## O que vale anotar (e o que não)

Pergunta de corte: **a próxima sessão gastaria passos para descobrir isso de novo, e não acharia lendo o
código?** Se não, não anote.

- **Vale:** decisão e motivo, alternativa descartada, armadilha, regra fixa do usuário, resultado de
  pesquisa, o que foi testado e falhou, ligação entre partes que o código não mostra.
- **Não vale:** resumo do código, descrição de pastas, o que o git ou a documentação já guardam, conversa.

## Camadas: cada uma carrega só quando serve

1. **Sempre:** `estado.md` (onde parou) e `mapa.md` (índice curto, com uma linha apontando para cada
   arquivo das camadas abaixo).
2. **Quando o assunto aparece:**
   - `paupertas/decisoes.md` — uma linha por decisão: data, decisão, motivo, o que foi descartado. Evita
     rediscutir e repesquisar. Decisão substituída é riscada com a data da nova, não apagada.
   - `paupertas/pesquisas.md` — o que já se pesquisou: pergunta, conclusão, fonte e data. Antes de
     pesquisar de novo, olhe aqui; resultado com data antiga é conferido, não refeito do zero.
   - Notas de uma área do código (invariantes, armadilhas, como testar): regra em `.claude/rules/` com
     `paths` para os arquivos daquela área. O Claude Code só carrega quando alguém mexe ali.
3. **Só quando faltar:** histórico do git, documentos do projeto, conversa antiga.

## Quando anotar

- **No fim de cada etapa ou rodada:** passe pela pergunta de corte e anote o que sobrou, em poucas linhas.
  O custo é pequeno perto do que a próxima sessão economiza.
- **Antes de `/clear`, de compactar ou de uma pausa longa:** atualize o `estado.md` com o próximo passo
  exato, os comandos, os arquivos que importam e o que ler para retomar.
- Na hora, se a decisão for importante: não deixe para o fim.

## Para não virar peso

- Escrita para o Claude: uma linha por fato, com `arquivo:linha` quando aponta para código.
- Atualize em vez de acrescentar; apague o que deixou de valer. Fato velho trava trabalho novo.
- Tetos: `mapa.md` ~100 linhas, `estado.md` ~40, cada arquivo de assunto ~150. Passou, condense.
- Ao retomar, leia só o `estado.md` e o que ele indicar. Os outros, só quando o assunto aparecer.
