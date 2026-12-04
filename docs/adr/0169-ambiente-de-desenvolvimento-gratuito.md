---
status: proposta
date: 2026-12-03
decision-makers: Marcelo Ribeiro
---

# ADR-0169: Ambiente de desenvolvimento gratuito no Azure

Substitui, no ADR-0114, a decisão do banco do ambiente de desenvolvimento e demonstração (o Basic, opção 2) e acrescenta o App Service gratuito e a espera dos processos em segundo plano. O resto do ADR-0114 continua, inclusive a região do `dev`. Proposta aberta para a decisão de Marcelo, porque muda um ADR aceito e a conta do Azure dele.

## Contexto e problema

O `dev` custa cerca de R$ 126 por mês. A conta inclui o App Service B1 (R$ 76), o Azure SQL Basic (R$ 31), o teste de disponibilidade e os alertas (R$ 49), conforme `docs/custos-estimados.md`. O ambiente é só para teste e demonstração, com dados fictícios. Marcelo pediu em 03/12/2026 que ele não custe nada.

O ADR-0114 recusou a oferta gratuita do Azure SQL porque os processos em segundo plano consultam o banco o dia inteiro, o que esgota a cota do mês em dois ou três dias. A pergunta é como ter o mesmo ambiente sem custo, sem mudar o produto nem a produção.

## Fatores de decisão

- Custo zero no `dev`, sem cobrança nem quando um limite acaba.
- O `dev` igual às instalações das empresas: a mesma aplicação, o mesmo banco (SQL Server), o mesmo Terraform e a mesma publicação (ADR-0047, ADR-0053, ADR-0055).
- A produção sem nenhuma mudança de comportamento nem de estado.
- Nenhuma licença comercial ou copyleft forte nova (ADR-0050).

## Opções consideradas

- G1. Supabase gratuito (PostgreSQL) com a aplicação na Vercel.
- G2. Azure Static Web Apps gratuito para as telas, com a API em funções gerenciadas.
- G3. Uma conta Azure for Students, com os créditos e os serviços gratuitos por 12 meses.
- G4. App Service F1 com a oferta gratuita do Azure SQL, que pausa no fim da cota (`AutoPause`), e os processos em segundo plano em espera quando ninguém usa a aplicação.
- G5. Como G4, mas com o banco cobrando o que passar da cota (`BillOverUsage`).

## Resultado da decisão

Opção escolhida: **G4**.

| Item | Definição |
| --- | --- |
| Aplicação | App Service F1, sem Always On e sem o health check do App Service, que chamaria o `/health` a cada minuto e manteria o banco acordado |
| Banco | Oferta gratuita do Azure SQL: serverless General Purpose, 2 vCores, 32 GB, pausa depois de 15 minutos sem uso. No fim da cota do mês, fica parado até o mês seguinte (`AutoPause`), sem cobrança. Criado pelo provedor `azapi`, da Microsoft, porque o `azurerm` fixado não tem a opção |
| Monitoramento | Application Insights mantido, dentro dos 5 GB gratuitos do mês. Sem teste de disponibilidade e sem alertas |
| Processos em segundo plano | Com `Background:IdleAfterMinutes` (10 no `dev`), os processos esperam enquanto ninguém com sessão usa a aplicação e voltam na primeira requisição com sessão. Sem a configuração, como na produção, rodam sempre |
| Aquecimento | Desligado no `dev`, para a partida provocada por um robô não acordar o banco |
| Banco atual | O Basic é apagado e o banco gratuito é criado vazio, porque a oferta não se aplica a um banco que já existe. A publicação recarrega a demonstração |
| Volta | Voltar para o B1 e o Basic é mudar o `dev.tfvars` |

Motivos da escolha:

- **G1** troca o SQL Server pelo PostgreSQL, com outro provedor do EF Core e migrações novas. A Vercel não roda a API .NET, os processos em segundo plano nem as entradas da forma como estão, e o `dev` deixaria de ser igual às instalações.
- **G2** reescreve a API em funções, sem os processos em segundo plano, e o banco continuaria pago.
- **G3** pede outra conta e outra assinatura. Os créditos acabam, e a oferta gratuita do Azure SQL não vale na Azure for Students Starter.
- **G5** pode cobrar, e a escolha não tem volta: um banco em `BillOverUsage` não pode voltar para `AutoPause`.

### Consequências

- Bom, porque o `dev` deixa de custar cerca de R$ 126 por mês, com a mesma aplicação e a mesma publicação.
- Bom, porque a espera dos processos é configuração: a produção e as instalações não mudam.
- Ruim, porque o `dev` fica mais lento na primeira visita depois de parado: a partida a frio da aplicação e a retomada do banco levam até um minuto.
- Ruim, porque o `dev` pode ficar fora do ar:
  - até o mês seguinte, se a cota do banco acabar;
  - até o dia seguinte, se os 60 minutos de CPU do F1 acabarem.
- Ruim, porque no `dev` os processos agendados só rodam com alguém usando a aplicação: o resumo diário, os prazos dos chamados, o fechamento automático e as limpezas.
- Ruim, porque o Terraform ganha um terceiro provedor, o `azapi` (MPL-2.0, fixado), só para o banco gratuito.
- Ruim, porque cada partida da aplicação no `dev` ainda aplica as migrações e acorda o banco por 15 minutos. Se isso gastar a cota, as migrações do `dev` passam para o pipeline, como na produção, numa change própria.
- Neutra, porque o `dev` continua na West US 3 enquanto a assinatura não tem cota na Brazil South (ADR-0114).

### Confirmação

O `InfrastructureTests` confere:

- o `dev.tfvars` com o F1, o banco gratuito e os alertas desligados;
- o health check só fora do plano gratuito;
- o banco gratuito com `useFreeLimit` e `AutoPause`;
- o `moved` do banco de hoje;
- o `azapi` fixado.

Os testes do host e de um processo de módulo cobrem a espera (ADR-0056). No `dev`, depois do `apply`:

- o portal mostra o banco na oferta gratuita, com a cota restante;
- 25 minutos sem uso, o banco aparece pausado;
- a demonstração continua funcionando na primeira visita seguinte.

## Prós e contras das opções

### G1. Supabase com Vercel

- Bom, porque os dois têm camadas gratuitas generosas.
- Ruim, porque troca o banco, o provedor do EF Core e as migrações, e a Vercel não hospeda a API .NET com os processos em segundo plano.

### G2. Static Web Apps

- Bom, porque as telas ficam numa CDN gratuita.
- Ruim, porque a API teria de virar funções, sem os processos em segundo plano, e o banco continuaria pago.

### G3. Azure for Students

- Bom, porque os créditos cobririam o B1 e o Basic por um tempo.
- Ruim, porque pede outra conta, os créditos acabam, e a oferta gratuita do Azure SQL não vale na Starter.

### G4. F1 com a oferta gratuita em `AutoPause`

- Bom, porque custa zero, com a mesma aplicação e o mesmo Terraform.
- Ruim, porque fica fora do ar quando um limite acaba e pede a espera dos processos.

### G5. F1 com a oferta gratuita em `BillOverUsage`

- Bom, porque o banco nunca para.
- Ruim, porque pode cobrar, e a escolha não tem volta.
