## Why

O ambiente `dev` custa cerca de R$ 126 por mês (App Service B1, Azure SQL Basic, teste de disponibilidade e alertas) só para teste e demonstração, com dados fictícios, e Marcelo quer o mesmo ambiente sem custo. O App Service F1 e a oferta gratuita do Azure SQL cobrem isso, desde que o banco possa pausar. Foi por isso que o ADR-0114 recusou a oferta gratuita: os processos em segundo plano consultam o banco o dia inteiro e gastam a cota do mês em poucos dias.

## What Changes

- O `dev` passa para o App Service F1 e o Azure SQL na oferta gratuita. O banco é serverless, pausa sozinho depois de 15 minutos sem uso e, se a cota do mês acabar, fica parado até o mês seguinte, sem cobrança. O ambiente fica sem alertas e sem teste de disponibilidade.
- No plano gratuito, o App Service não faz o health check no `/health`, porque ele consulta o banco a cada minuto e não o deixaria pausar.
- Os processos em segundo plano (a fila de e-mails e a do Teams, o resumo diário, os prazos dos chamados, o fechamento automático, a conferência das assinaturas e as limpezas) entram em espera quando a aplicação passa o tempo configurado sem requisições (`Background:IdleAfterMinutes`), sem tocar no banco. Eles voltam na primeira requisição seguinte e fazem o que ficou pendente. Sem a configuração, nada muda, como na produção.
- O banco gratuito é criado pelo provedor `azapi`, da Microsoft (MPL-2.0, como o `azurerm`), porque o `azurerm` 5.9.0 não tem a opção da oferta gratuita (`useFreeLimit`). Os outros planos continuam no `azurerm`.
- **BREAKING (só no `dev`)**: a oferta gratuita não se aplica a um banco que já existe. O banco do `dev` é recriado, e a publicação carrega a demonstração de novo.
- O ADR-0169 substitui a regra do banco do `dev` do ADR-0114 e registra as opções recusadas (Supabase, Vercel e Static Web Apps).

## Capabilities

### New Capabilities

### Modified Capabilities

- `infraestrutura`: o ambiente de desenvolvimento passa do B1 com o Basic para o App Service gratuito com a oferta gratuita do Azure SQL, sem alertas e sem health check no plano gratuito.
- `plataforma-api`: novo requisito, os processos em segundo plano em espera quando a aplicação fica sem uso.

## Non-goals

- Trocar o banco por PostgreSQL (Supabase) ou hospedar fora do Azure (Vercel, Static Web Apps): o ADR-0169 registra por que não.
- Mudar a produção: os padrões das variáveis continuam os da produção, e o modo de espera fica desligado sem a configuração.
- Voltar o `dev` para a Brazil South: ele continua na West US 3 enquanto a assinatura não tem cota lá (ADR-0114).
- Um ambiente de demonstração separado que volte aos dados fictícios toda noite.
- Garantir o horário dos processos agendados no `dev`: o resumo diário, os avisos de prazo e o fechamento automático só rodam quando alguém usa a aplicação.

## Impact

- **Terraform:** `versions.tf`, `providers.tf` e `.terraform.lock.hcl` (o provedor `azapi`), o módulo `database` (a oferta gratuita), o módulo `app` (sem health check no plano gratuito), as variáveis da raiz e `environments/dev.tfvars`.
- **Aplicação:**
  - O `GerenWare.SharedKernel` ganha o contrato da atividade da aplicação.
  - O host ganha a implementação e a marcação das requisições.
  - Os nove processos em segundo plano dos módulos Notifications, Documents, Projects, Audit e Tickets passam a esperar antes de cada rodada.
- **Testes:** `InfrastructureTests` e os testes do modo de espera, no host e num processo de módulo.
- **Documentação:** ADR-0169 e o índice dos ADRs, `docs/custos-estimados.md`, `docs/instalacao.md`, `CLAUDE.md` e `docs/roadmap.md` (Operação-7).
- **Operação no `dev`:** apagar o banco Basic, aplicar o Terraform e publicar. Esse ambiente tem só dados de demonstração.
