# Tasks

## 1. Processos em segundo plano em espera sem uso

- [ ] 1.1 Criar o contrato `IApplicationActivity` (`WaitUntilActiveAsync`) no `GerenWare.SharedKernel` e a implementação `ApplicationActivity` no host, com o `TimeProvider`:
  - sem `Background:IdleAfterMinutes`, devolve na hora;
  - com a configuração, começa sem uso, devolve na hora dentro do prazo depois da última requisição com sessão e, fora dele, espera a próxima.
  - Verificar pelos testes de unidade do host com o `FakeTimeProvider`: dentro do prazo, depois do prazo, começo sem uso e sem configuração.
- [ ] 1.2 Registrar o `ApplicationActivity` no `AddGerenWareApi` e o middleware que marca o uso logo depois do `UseAuthorization`, só quando o `HttpContext.User` está autenticado. Verificar pelos testes da API com os nomes dos cenários:
  - "Processos em espera sem uso";
  - "Requisições sem sessão não acordam os processos" (o `/health`, uma página que não existe e a entrada sem sessão);
  - "Processos esperam o primeiro uso depois de subir";
  - "Processos sem espera configurada".
- [ ] 1.3 Esperar o `WaitUntilActiveAsync` antes de cada rodada nos nove processos (`EmailDispatcher`, `TeamsDispatcher`, `DailySummaryScheduler`, `NotificationCleanup`, `SignatureCheck`, `AbsenceCleanup`, `AuditCleanup`, `TicketAutoClose`, `TicketDeadlineAlerts`), com o `SignatureCheck` recebendo o contrato na fábrica do `DocumentsModule`. Verificar:
  - pelo teste da API "Processos voltam com o uso": um e-mail na fila sai só depois de uma requisição com sessão;
  - pelo teste de arquitetura que confere que todo `BackgroundService` dos módulos recebe o `IApplicationActivity`;
  - pelo `dotnet build GerenWare.slnx -warnaserror` e o `dotnet test GerenWare.slnx` verdes.
- [ ] 1.4 Documentar a espera no `src/Modules/README.md` (processo novo em segundo plano espera o uso) e no `CLAUDE.md` (seção 3 e seção 6: `Background:IdleAfterMinutes`, desligada por padrão). Verificar por `dotnet format GerenWare.slnx --verify-no-changes` e pela leitura dos dois trechos.

## 2. Banco gratuito e App Service F1 no Terraform

- [ ] 2.1 Acrescentar o provedor `Azure/azapi`:
  - fixado numa versão 2.x exata em `versions.tf`, com o `provider "azapi" {}` em `providers.tf`;
  - os hashes para Linux e Windows no `.terraform.lock.hcl` (`terraform providers lock -platform=linux_amd64 -platform=windows_amd64`);
  - a contagem de provedores do `InfrastructureTests` de 2 para 3, com o `azapi` fixado.
  - Verificar pelo `bash scripts/ci/infra.sh` e pelo teste "Ambiente criado pelo Terraform".
- [ ] 2.2 No módulo `database`, aceitar `sku = "Free"`:
  - o `azapi_resource` com `GP_S_Gen5`, 2 vCores, 32 GB, `useFreeLimit = true`, `freeLimitExhaustionBehavior = "AutoPause"` e a redundância da variável;
  - o `azurerm_mssql_database.main` com `count` e o bloco `moved` para `main[0]`;
  - a trava e as saídas pelo banco que existir;
  - as pré-condições do `Free`: sem backups mensais e até 32 GB.
  - Verificar pelo `infra.sh` e por um teste novo do `InfrastructureTests`, "Banco gratuito sem cobrança no fim da cota", que confere o `useFreeLimit`, o `AutoPause` e o `moved`.
- [ ] 2.3 No módulo `app`, deixar o `health_check_path` e o `health_check_eviction_time_in_min` nulos no plano gratuito. Verificar pelo `infra.sh` e por um teste "Plano gratuito sem health check".
- [ ] 2.4 No `environments/dev.tfvars`:
  - `app_service_sku = "F1"`, `database_sku = "Free"` e `alerts_enabled = false`, sem o `availability_test_frequency`;
  - nas `app_settings`, `Background__IdleAfterMinutes = "10"` e `WarmUp__Enabled = "false"`.
  - Atualizar o teste "Ambiente de desenvolvimento apagado sem custos" e criar "Ambiente de desenvolvimento sem custo", com os nomes dos cenários da spec.
  - Verificar pelo `dotnet test tests/GerenWare.Pipeline.Tests`.
- [ ] 2.5 Atualizar a documentação:
  - `docs/custos-estimados.md`: o `dev` em R$ 0, com os limites;
  - `docs/instalacao.md`: o `dev` gratuito, o `init -upgrade`, a troca do banco, a ordem do `-target` se o Azure recusar e onde ver a cota restante no portal;
  - `CLAUDE.md`, seção 6 (Infraestrutura): o `dev` no F1 com o banco gratuito.
  - Verificar pelo `InfrastructureTests`, que confere o guia contra `infra/scripts`, e pela leitura dos trechos.

## 3. Decisão e roadmap

- [ ] 3.1 Com a aprovação de Marcelo:
  - passar o ADR-0169 para `aceita` no arquivo e no `docs/adr/README.md`;
  - pôr no ADR-0114 a indicação "banco do `dev` substituído pelo ADR-0169" no status, na tabela do README e numa nota no item;
  - acrescentar a linha Operação-7 (`dev-gratuito`) no grupo 10 do `docs/roadmap.md`, com os totais.
  - Verificar pelo `openspec validate --all --strict` e pela leitura do índice.

## 4. Verificação integrada

- [ ] 4.1 Rodar a verificação completa do PR na máquina: `bash scripts/ci/build.sh`, `test.sh`, `format.sh`, `frontend.sh`, `specs.sh` e `infra.sh`. Verificar que todos terminam sem erro.

## Workflow follow-up

- Abrir o PR (`feat(infra): ambiente de desenvolvimento gratuito`) e avisar Marcelo. O merge é dele.
- Depois do merge, quem opera aplica o Terraform do `dev` pelo `docs/instalacao.md` (`init -upgrade`, `plan` conferido, `apply`), roda o `deploy-dev` de novo e confere:
  - o `/health`;
  - a entrada;
  - o banco pausado no portal depois de 25 minutos sem uso.
- Arquivar a change (`/opsx:archive`) depois da aprovação de Marcelo no PR.
