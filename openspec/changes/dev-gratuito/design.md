## Context

O `dev` (`app-gerenware-mlr-dev`, West US 3) roda no App Service B1 com Always On e o health check no `/health`, e usa o Azure SQL Basic sempre ligado. O teste de disponibilidade roda a cada 15 minutos e há quatro alertas (ADR-0114). Ele roda como `Development` e tem só dados fictícios, que a publicação recarrega. A aplicação aplica as próprias migrações ao subir (`DevelopmentDatabaseMigration`), aquece as telas (`StartupWarmUp`) e tem nove processos em segundo plano, cada um com o seu `PeriodicTimer`. Eles abrem um escopo por rodada e consultam o banco: a fila de e-mails e a do Teams a cada 30 segundos, o resumo diário a cada minuto e os outros de hora em hora ou a cada 6 horas.

Os limites das ofertas gratuitas (documentação da Microsoft, conferida em 03/12/2026):

- **App Service F1:** 60 minutos de CPU por dia e 1 GB de memória, sem Always On e sem SLA. A aplicação é descarregada depois de 20 minutos sem requisições e volta na requisição seguinte. Com a cota de CPU esgotada, o site fica parado até o dia seguinte (HTTP 403).
- **Azure SQL, oferta gratuita:** por banco e por mês, 100.000 segundos de vCore, 32 GB de dados e 32 GB de backup. O banco é serverless (GP_S_Gen5, 2 vCores), pausa sozinho depois de 15 minutos sem conexões, um prazo fixo, e não há SLA.
  - Com `AutoPause` no fim da cota, o banco fica parado até o mês seguinte, e não dá para trocar depois para `BillOverUsage`.
  - A oferta vale só para um banco novo: o Basic de hoje não pode ser convertido nem restaurado nela.
  - Pausado com o mínimo de 0,5 vCore, cada vez que o banco acorda custa pelo menos 450 segundos de vCore (15 minutos × 0,5). A cota cobre cerca de 55 horas por mês de uso real.
- **`azurerm` 5.9.0** (fixado): o `azurerm_mssql_database` não tem os atributos `use_free_limit` e `free_limit_exhaustion_behavior`. A documentação da oferta gratuita usa o provedor `azapi` com `Microsoft.Sql/servers/databases@2023-08-01`.

## Goals / Non-Goals

**Goals:**
- Custo zero no `dev`, com o mesmo código e o mesmo pipeline de publicação.
- Banco pausado sempre que ninguém usa a aplicação, para a cota do mês durar.
- Produção e instalações das empresas sem nenhuma mudança de comportamento: as variáveis novas ficam desligadas por padrão, e o estado da produção não muda.

**Non-Goals:**
- Levar as migrações do `dev` para o pipeline, como na produção. Ver "Risks".
- Alerta da cota do banco, que custaria um alerta de métrica.

## Decisions

### D1. App Service F1 com a aplicação de hoje

O `app_service_sku = "F1"` já é aceito pelo módulo `app` (`free_plan` desliga o Always On). No plano gratuito, o módulo passa também a não ter `health_check_path` nem `health_check_eviction_time_in_min`. O health check do App Service chama o `/health` a cada minuto, o que mantém a aplicação carregada e o banco acordado, porque o `/health` consulta o banco. O `deploy.sh` continua esperando o `/health` por até 10 minutos, o suficiente para a partida a frio e para o banco acordar. A conexão já tem `EnableRetryOnFailure`, que repete o erro 40613 enquanto o banco retoma.

*Alternativas:* Static Web Apps ou Vercel com outro banco, recusados no ADR-0169. Os dois pedem reescrever a hospedagem da API .NET, as entradas e os processos em segundo plano, e o `dev` deixaria de ser igual às instalações.

### D2. Banco gratuito pelo `azapi`, no mesmo módulo `database`

- `database_sku = "Free"` liga a oferta gratuita. O módulo cria o banco pelo `azapi_resource` (`Microsoft.Sql/servers/databases@2023-08-01`) com `GP_S_Gen5`, 2 vCores, 32 GB, `useFreeLimit = true`, `freeLimitExhaustionBehavior = "AutoPause"` e a redundância dos backups da variável. Os outros planos continuam no `azurerm_mssql_database`.
- Os dois recursos ganham `count`. Um bloco `moved` leva o `azurerm_mssql_database.main` de hoje para `azurerm_mssql_database.main[0]`, para o estado das instalações existentes não mudar. A trava `nao-apagar-banco` e as saídas (`database_id`, `database_name`) passam a usar o banco que existir.
- Pré-condições: `Free` sem backups mensais (o `dev` já não tem) e sem tamanho acima de 32 GB. A retenção curta fica nos 7 dias padrão, porque a política não vai no recurso do `azapi`.
- O provedor `Azure/azapi` (MPL-2.0, da Microsoft, a mesma licença do `azurerm`) entra fixado numa versão 2.x exata em `versions.tf`, com o bloco `provider "azapi" {}` em `providers.tf` e os hashes no `.terraform.lock.hcl` para Linux e Windows. Ele lê a assinatura e a entrada das mesmas fontes que o `azurerm`: o Azure CLI na máquina e as variáveis `ARM_*` com OIDC no pipeline.

*Alternativas:*
- Subir o `azurerm` até a versão que tenha os atributos, se existir. Isso troca uma versão principal fixada (ADR-0060) e pode mudar outros recursos.
- `azurerm_resource_group_template_deployment` com um ARM: o Terraform não acompanha as mudanças do banco.
- Criar o banco à mão pelo `az sql db create`: sai do Terraform, ao contrário do ADR-0053.

### D3. Processos em segundo plano em espera sem uso

O F1 descarrega a aplicação depois de 20 minutos sem requisições, mas qualquer requisição conta, e o endereço público `*.azurewebsites.net` recebe varreduras de robôs. Com a aplicação carregada, a fila de e-mails consultaria o banco a cada 30 segundos, e o banco não pausaria. Por isso a espera conta só as requisições de alguém com sessão.

- **Contrato:** `IApplicationActivity` no `GerenWare.SharedKernel`, com `Task WaitUntilActiveAsync(CancellationToken)`. Ele é usado pela `Infrastructure` dos módulos, que já depende do `SharedKernel`, sem referência ao host (ADR-0047).
- **Implementação:** `ApplicationActivity`, no host, com o `TimeProvider`.
  - Sem `Background:IdleAfterMinutes`, devolve na hora, como hoje.
  - Com a configuração, devolve na hora se a última requisição com sessão foi há menos que o tempo configurado. Senão, espera uma `TaskCompletionSource` que a próxima requisição com sessão completa.
  - Ao subir, começa sem uso.
- **Marcação:** um middleware logo depois do `UseAuthorization` chama `MarkUsed()` quando `HttpContext.User` está autenticado, pelo cookie da sessão ou pelo token do Teams. O `/health`, os arquivos das telas, a página que não existe, a entrada sem sessão e o aviso da Autentique não contam.
- **Nos processos:** cada um dos nove (`EmailDispatcher`, `TeamsDispatcher`, `DailySummaryScheduler`, `NotificationCleanup`, `SignatureCheck`, `AbsenceCleanup`, `AuditCleanup`, `TicketAutoClose`, `TicketDeadlineAlerts`) chama `await activity.WaitUntilActiveAsync(stoppingToken)` antes de cada rodada. A rodada em andamento termina, e o `PeriodicTimer` guarda no máximo um tique pendente, então a volta não repete rodadas.
  - O `SignatureCheck` lê a fila em memória dos avisos da Autentique na rodada seguinte ao uso. Se a aplicação for descarregada antes, a conferência periódica acha a assinatura depois.
- **No `dev`:** `Background__IdleAfterMinutes = "10"` e `WarmUp__Enabled = "false"` nas `app_settings`. Sem o aquecimento, a partida a frio provocada por um robô não acorda o banco por ele. Dez minutos bastam para a fila de e-mails e a do Teams, que rodam a cada 30 segundos, esvaziarem depois do último clique.

*Alternativas:*
- Confiar só na descarga do F1: os robôs mantêm a aplicação carregada.
- Contar qualquer requisição menos o `/health`: as varreduras acordariam os processos.
- Desligar os processos no `dev`: a demonstração perde os e-mails, o Teams e as assinaturas.
- Um intervalo maior em cada processo: o banco ainda acordaria a cada rodada.

### D4. Alertas e teste de disponibilidade desligados no `dev`

`alerts_enabled = false` já tira o teste de disponibilidade e os quatro alertas (módulo `alerts`). O Application Insights fica: ele cobra por GB recebido, os primeiros 5 GB do mês são gratuitos, e o `dev` fica muito abaixo disso com a amostragem de 5 traces por segundo.

### D5. ADR-0169

O ADR-0169 substitui a decisão do banco do ambiente de desenvolvimento do ADR-0114 (o Basic) e acrescenta o App Service gratuito e a espera dos processos. As opções recusadas ficam registradas: Supabase com Vercel, Static Web Apps, Azure for Students e `BillOverUsage`. O ADR-0114 ganha a indicação no status e a nota no item substituído (ADR-0001).

## Risks / Trade-offs

- [A partida a frio provocada por um robô ainda aplica as migrações, que acordam o banco por 15 minutos] → O aquecimento fica desligado no `dev`, e a cota cobre cerca de 220 despertares por mês. Se o consumo passar do esperado no portal ("Free amount remaining"), a saída é uma change que leva as migrações do `dev` para o pipeline (`migrate.sh`, como na produção) e desliga o `Database:MigrateOnStartup`.
- [Cota do banco esgotada: o `dev` fica sem banco até o mês seguinte] → Sem custo, como pedido. O `/health` responde 503, e a tela de erro aparece. A decisão de pagar a mais (`BillOverUsage`, sem volta) fica com Marcelo, fora desta change.
- [Cota de CPU do F1 (60 minutos por dia) ou memória de 1 GB insuficientes] → A partida da API .NET leva poucos segundos de CPU, e a demonstração é leve. Se faltar, o site para até o dia seguinte. O B1 volta mudando o `.tfvars`.
- [A assinatura pode não ter cota do F1 na West US 3 (o ADR-0114 registrou a falta de cota na Brazil South também para o gratuito)] → O `plan` não mostra cota. Se o `apply` recusar, o `app_location` leva o `dev` para outra região com cota, junto com o banco.
- [Trocar o B1 pelo F1 no mesmo plano pode ser recusado com o Always On ligado] → O módulo desliga o Always On e o health check no mesmo `apply`. Se o Azure recusar a ordem, quem opera aplica primeiro o site (`-target`) e depois o plano. O passo fica no `docs/instalacao.md`.
- [O banco Basic é apagado: a demonstração é recarregada e o que foi feito à mão no `dev` se perde] → O `dev` tem só dados fictícios. A publicação carrega a demonstração de novo (`demo:data`), e quem testou à mão sabe que perde o que fez.
- [Processos agendados fora do horário no `dev`: o resumo das 07:30 sai no primeiro uso do dia, e os prazos só são conferidos com alguém usando] → Registrado nos Non-goals da proposta e no ADR-0169. A produção não liga a espera.
- [Um terceiro provedor no Terraform] → O `azapi` é da Microsoft, MPL-2.0 como o `azurerm`, fixado e só usado no banco gratuito. O `InfrastructureTests` confere a versão fixada.
- [O bloco `moved` errado recriaria o banco de uma instalação] → Teste do `InfrastructureTests` para o `moved`, e o `plan.sh` da produção com `PLAN_MUST_MATCH=true` reprova a publicação se o plano mudar o banco.

## Migration Plan

1. PR com o Terraform, a aplicação, os testes e a documentação. Merge por Marcelo. O `deploy-dev` publica a aplicação com a espera, ainda desligada no B1.
2. Quem opera, na máquina e pelo `docs/instalacao.md`:
   - `terraform init -upgrade` para baixar o `azapi`.
   - `terraform plan` com o `dev.tfvars`: o plano mostra o Basic sendo apagado (com a trava trocada), o banco gratuito criado, o plano F1, o site sem Always On e sem health check, as `app_settings` novas, e o teste de disponibilidade e os alertas sendo apagados.
   - `terraform apply`.
3. Rodar o `deploy-dev` de novo (ou reiniciar o site): a aplicação aplica as migrações no banco novo, e o `deploy.sh` carrega a demonstração.
4. Conferir o `/health`, a entrada e, depois de 25 minutos sem uso, o banco pausado no portal.

Rollback: voltar o `dev.tfvars` para `B1` e `Basic` e aplicar. O banco é recriado no Basic, e a publicação recarrega a demonstração.
