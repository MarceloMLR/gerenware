---
status: aceita
date: 2026-10-13
decision-makers: Marcelo Ribeiro
---

# ADR-0002: Tratar o GerenWare como projeto pessoal

Texto revisto em 08/12/2026, a pedido de Marcelo, só para tirar referências a terceiros; a decisão é a mesma (change `readme-vitrine`).

## Contexto e problema

O GerenWare é um produto pensado para equipes de implantação e suporte que hoje espalham cronogramas, chamados, documentos e acessos de clientes entre planilhas, e-mails e pastas. Marcelo o desenvolve como projeto pessoal, com a possibilidade de licenciar ou vender o código a empresas no futuro. Quem é o titular do código e que regras garantem que nada de terceiros entre nele?

## Fatores de decisão

- Poder licenciar ou vender o código no futuro sem disputa de titularidade.
- Nenhum dado real de pessoas, clientes ou empresas no repositório.
- Manter aberta a possibilidade de parcerias com empresas mais tarde.

## Opções consideradas

- A. Projeto pessoal de verdade
- B. Projeto desenvolvido dentro de uma empresa
- C. Projeto pessoal com acordo por escrito com uma empresa parceira

## Resultado da decisão

Opção escolhida: **A. Projeto pessoal de verdade**, porque é a única que garante a titularidade do código sem depender de negociação.

Regras:

- Desenvolver em máquina e contas pessoais: GitHub, tenant Microsoft, assinatura do Azure e conta do Claude pessoais, nunca de terceiros.
- Não usar dados reais: nomes de pessoas, clientes, chamados ou acessos reais ficam de fora. Dados de demonstração e de testes são fictícios.
- Fornecedores são apenas registros cadastráveis, nunca nomes fixos no código.
- Antes de licenciar ou vender o código, pedir a um advogado que confira a titularidade. Esta decisão não é parecer jurídico.

### Consequências

- Bom, porque Marcelo mantém todos os direitos e pode licenciar ou vender o código.
- Bom, porque nenhum dado real entra no repositório.
- Ruim, porque o desenvolvimento acontece só no tempo livre, e o uso inicial fica com Marcelo e pessoas convidadas.

### Confirmação

O repositório fica em conta pessoal; o seed e os testes usam apenas dados fictícios; uma revisão antes de cada versão confirma que não há nomes de clientes, de empresas ou de fornecedores fixos no código.

## Prós e contras das opções

### A. Projeto pessoal de verdade

- Bom, porque a titularidade é clara.
- Bom, porque permite licenciar ou vender para qualquer empresa.
- Ruim, porque o desenvolvimento acontece só no tempo livre.
- Ruim, porque não há usuários reais desde cedo.

### B. Projeto desenvolvido dentro de uma empresa

- Bom, porque traz tempo alocado e usuários reais.
- Ruim, porque o código pertence à empresa e não pode ser vendido.

### C. Projeto pessoal com acordo por escrito com uma empresa parceira

- Bom, porque permite uso real sem perder a titularidade.
- Ruim, porque exige negociação e advogado.
- Neutro, porque continua possível no futuro, por um novo ADR.
