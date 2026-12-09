## Why

Marcelo vai apresentar o GerenWare no LinkedIn e mostrar o repositório a quem pedir. Hoje o `README.md` diz que o código ainda vai nascer e que o roadmap tem 49 changes. Alguns documentos também contam de onde a ideia veio, com referências ao emprego atual de Marcelo e a fornecedores reais. O repositório precisa se apresentar como o projeto pessoal que é: um produto pensado para os problemas de equipes de implantação e suporte.

## What Changes

- **`README.md` de vitrine:**
  - a logo nos temas claro e escuro, e os badges da tecnologia;
  - o problema que o GerenWare resolve e o que ele faz, com imagens das telas e dados fictícios;
  - como ele foi construído, com os números;
  - a arquitetura e como rodar na máquina;
  - os links da documentação;
  - a nota de direitos reservados.
- **Imagens das telas** em `docs/imagens/`, tiradas da demonstração.
- **Índice dos ADRs:** `docs/adr/README.md` ganha "Decisões principais", uma entrada com as decisões que explicam o produto e a arquitetura, para quem não vai ler os 168.
- **ADR-0002** escrito como projeto pessoal, sem a origem da ideia nem o emprego atual. O arquivo passa a se chamar `0002-projeto-pessoal.md`.
- **ADR-0028** sem os nomes dos fornecedores.
- **`discovery.md`, `ADR-0113`, `CLAUDE.md` e `openspec/config.yaml`** com a regra de "sem recursos de terceiros" no lugar de "do empregador".
- **Exceção ao ADR-0001:** pedida por Marcelo em 08/12/2026. ADRs aceitos mudam de texto só para tirar referências a terceiros, sem mudar nenhuma decisão. O histórico do Git guarda o texto antigo.
- **`docs/roadmap.md`** com a Marca-9.

## Capabilities

### New Capabilities

### Modified Capabilities

Nenhuma: só documentação.

## Non-goals

- Mudar a visibilidade do repositório, a descrição e os tópicos no GitHub, ou apagar branches. A sessão não tem permissão para mudar as configurações do repositório, e Marcelo faz isso no GitHub.
- Reescrever o histórico do Git (regra do projeto). Para entregar o código a alguém sem o histórico, Marcelo pode criar uma cópia nova do repositório.
- Juntar ou apagar ADRs.
- Escolher uma licença de uso: o código fica com todos os direitos reservados.

## Impact

- Só documentação e imagens: `README.md`, `docs/imagens/`, `docs/adr/`, `docs/discovery.md`, `docs/roadmap.md`, `CLAUDE.md` e `openspec/config.yaml`. Pela verificação do PR, só as specs rodam.
