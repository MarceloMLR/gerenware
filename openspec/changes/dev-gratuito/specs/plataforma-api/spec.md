## ADDED Requirements

### Requirement: Processos em segundo plano em espera sem uso

Com `Background:IdleAfterMinutes` configurado, os processos em segundo plano MUST esperar, sem acessar o banco, enquanto a aplicação passa esse tempo sem requisições de alguém com sessão, e também depois de subir, até a primeira delas. Quando ela chega, os processos MUST voltar e fazer o que ficou pendente. Requisições sem sessão, como o `/health`, MUST NOT contar como uso. Sem a configuração, os processos MUST rodar sempre, cada um no seu intervalo (ADR-0047, ADR-0169).

#### Scenario: Processos em espera sem uso
- **WHEN** a espera está configurada para 10 minutos e a aplicação passa 10 minutos sem requisições de alguém com sessão
- **THEN** nenhum processo em segundo plano faz a sua rodada nem acessa o banco

#### Scenario: Processos voltam com o uso
- **WHEN** os processos estão em espera, um e-mail está na fila e chega uma requisição de alguém com sessão
- **THEN** os processos voltam, e o e-mail é enviado na rodada seguinte da fila

#### Scenario: Requisições sem sessão não acordam os processos
- **WHEN** os processos estão em espera e só chegam requisições sem sessão, como o `/health` e páginas que não existem
- **THEN** os processos continuam em espera

#### Scenario: Processos esperam o primeiro uso depois de subir
- **WHEN** a espera está configurada e a aplicação acaba de subir, sem nenhuma requisição de alguém com sessão
- **THEN** nenhum processo em segundo plano faz a sua rodada até a primeira delas

#### Scenario: Processos sem espera configurada
- **WHEN** a espera não está configurada e a aplicação passa horas sem requisições
- **THEN** cada processo em segundo plano continua fazendo as suas rodadas no seu intervalo
