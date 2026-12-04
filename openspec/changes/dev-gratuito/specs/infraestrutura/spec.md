## MODIFIED Requirements

### Requirement: Ambiente de desenvolvimento no Azure

O ambiente de desenvolvimento e demonstração MUST usar o App Service gratuito e o banco da oferta gratuita do Azure SQL, que pausa sem uso e fica parado até o mês seguinte quando a cota acaba, sem backups mensais, alertas, teste de disponibilidade nem health check, para não ter custo. Até as integrações com o Microsoft 365, ele MUST rodar como `Development`, e a aplicação aplica as próprias migrações (ADR-0114, ADR-0169).

#### Scenario: Ambiente de desenvolvimento apagado sem custos
- **WHEN** o ambiente de desenvolvimento é apagado com `terraform destroy`
- **THEN** nada dele continua cobrado, porque ele não guarda backups mensais

#### Scenario: Ambiente de desenvolvimento sem custo
- **WHEN** quem opera aplica o Terraform com os parâmetros do ambiente de desenvolvimento
- **THEN** a aplicação fica no plano gratuito do App Service, sem health check, o banco fica na oferta gratuita, e nenhum alerta nem teste de disponibilidade é criado

#### Scenario: Cota gratuita do banco esgotada
- **WHEN** o banco do ambiente de desenvolvimento usa toda a cota gratuita do mês
- **THEN** ele fica parado até o começo do mês seguinte, sem cobrança, e volta sozinho
