# Tasks

## 1. README de vitrine

- [x] 1.1 Gerar as imagens das telas em `docs/imagens/` a partir das capturas da demonstração (dados fictícios): as do computador em JPEG de 1600 px, com a barra de janela e a borda, e a do celular em PNG, com a moldura dos aparelhos. Verificar pelo tamanho de cada arquivo (até 350 KB) e abrindo cada imagem.
- [x] 1.2 Reescrever o `README.md`:
  - a logo com `<picture>` para os temas claro e escuro, e os badges;
  - o problema, as funcionalidades, como foi construído (com os números do repositório) e a arquitetura (com um diagrama em imagem, nos temas claro e escuro);
  - como rodar na máquina, a documentação e os direitos reservados.
  - Verificar pelos links relativos, que existem no repositório, e pelos números, conferidos com o repositório.

## 2. Referências a terceiros

- [x] 2.1 Escrever o ADR-0002 como projeto pessoal, renomeá-lo para `0002-projeto-pessoal.md` e atualizar a linha do índice. Verificar que nenhum documento aponta para o nome antigo.
- [x] 2.2 Tirar os nomes dos fornecedores do ADR-0028 e trocar "do empregador" por "de terceiros" no `discovery.md`, no ADR-0113, no `CLAUDE.md` e no `openspec/config.yaml`. Verificar com `git grep -i "empregador\|avalara\|oobj"`, que não acha nada fora das changes arquivadas.

## 3. Índice e roadmap

- [x] 3.1 Acrescentar "Decisões principais" no começo de `docs/adr/README.md`. Verificar que cada link abre um ADR existente.
- [x] 3.2 Acrescentar a Marca-9 (`readme-vitrine`) no grupo 17 do `docs/roadmap.md`, com os totais. Verificar pela soma da tabela de resumo.

## 4. Verificação

- [x] 4.1 Rodar `openspec validate --all --strict` e `bash scripts/ci/changes.sh` (só documentação). Verificar que os dois terminam sem erro.
