# Roadmap

As 50 changes do OpenSpec que constroem a v1, em 10 grupos, na ordem em que são feitas. Aprovado por Marcelo em 17/10/2026. Depois vêm os acréscimos que fecham a v1 (grupos 11 e 12) e a v2, a partir do grupo 13, com os aprimoramentos do Gantt nos grupos 14 e 15, as tarefas no grupo 16, o rebranding para GerenWare no grupo 17 e o status do projeto no grupo 18. Não há dependência circular entre grupos: cada grupo usa só o que os anteriores entregaram.

## Como funciona

- Cada change tem um ID (`Fundação-1`, `Acesso-2`...) e um nome no OpenSpec (`estrutura-do-backend`...).
- Fluxo de cada change: branch nova a partir da `main` atualizada → proposta e avaliação contra os ADRs e o design técnico e visual → implementação com testes → PR → aprovação de Marcelo → archive na mesma branch → merge → volta para a `main` e apaga a branch. Detalhes no `CLAUDE.md`, seção 9.
- Correção de uma change já arquivada ganha um subnúmero (`Fundação-2.1`), só quando necessário.
- Toda change com tela entrega as versões de computador e celular, nos temas claro e escuro. Os dados fictícios de demonstração crescem a cada change: cada uma acrescenta os dela ao plano de `web/scripts/demo/plan.ts`, carregado por `npm run demo:data` (ADR-0089).
- Changes marcadas com * usam telas de cadastro da Administração ainda não desenhadas; a tela é desenhada antes da change.
- Status: Planejada, Em andamento, PR aberto, Concluída, Adiada (com o motivo).
- A tabela "Marcos" conta todas as linhas de cada grupo, com os subnúmeros, e muda junto com a linha da change.
- Em 18/10/2026, Marcelo adiou a Fundação-6 e a Fundação-7 até existir a assinatura do Azure, e o login pelo Entra foi para o grupo 9 (M365-1): sem tenant, desenvolvimento e demonstrações usam a entrada local (ADR-0078).
- Em 19/10/2026, Marcelo pediu a Fundação-3.2 (`verificacao-mais-rapida`), para a verificação do PR ficar mais rápida sem deixar de existir (ADR-0090).
- Em 19/10/2026, Marcelo trouxe as subtarefas para a v1 (ADR-0088): a Cronograma-4 (`subtarefas`) entrou logo depois da Linha do tempo, para a linha de base, o caminho crítico, o desfazer e a exportação já nascerem com elas, e as changes seguintes do grupo foram renumeradas (as propostas arquivadas citam a numeração antiga).
- Em 20/10/2026, depois da Síntese, Marcelo pediu dez ajustes, feitos em sequência antes do grupo 10: mais dados de demonstração, Sair voltando ao Início, Líder técnico como papel no sistema, "Iniciar atendimento" assumindo o chamado, baixar anexos, chamado no fornecedor num diálogo, relatório da auditoria em Excel, personalização da marca, cores das mensagens e o cliente como responsável de tarefas.
- Em 21/10/2026, Marcelo pediu mais ajustes, feitos em sequência: só a cor principal na marca, o solicitante em rosa na conversa, o espaço do ícone nos botões, o Voltar do navegador e a primeira carga mais rápida; e depois a menção ao digitar "@", a descrição do chamado em rosa, o logo na aba do navegador e os avisos no topo.
- Em 21/10/2026, depois da Operação-4, Marcelo viu Meu perfil quebrado no celular, e a correção entrou como Acesso-5.1 (`perfil-no-celular`).
- Em 22/10/2026, com o computador desligado, Marcelo pediu um jeito fácil de demonstrar de outro computador: a Cronograma-3.4 (`demonstracao-no-codespaces`) põe a demonstração no GitHub Codespaces (ADR-0113).
- Em 25/10/2026, Marcelo criou a assinatura do Azure (avaliação gratuita) para testar o sistema de ponta a ponta: a Fundação-6 e a Fundação-7 voltam para a fila, seguidas do grupo M365, com a avaliação do Microsoft 365 só para o SharePoint e o e-mail (ADR-0114).
- Em 25/10/2026, depois da M365-1, Marcelo pediu o e-mail embaixo do nome na menção, para separar pessoas de mesmo nome (Chamados-2.5, `mencao-com-email`), e o cartão da pessoa ao clicar na foto (Fundação-5.4, `cartao-da-pessoa`), os dois antes da M365-2.
- Em 27/10/2026, depois da M365-4, com duas "Marina Costa" no `dev` (a fictícia e a do tenant), Marcelo pediu o e-mail embaixo do nome em toda escolha de pessoa (Projetos-4.1, `pessoa-com-email`).
- Em 27/10/2026, depois da Projetos-4.1, Marcelo pediu a foto do Microsoft 365 no avatar, a princípio sem o contorno na cor do papel (M365-5, `foto-da-pessoa`, ADR-0124).
- Em 28/10/2026, depois da Operação-5, Marcelo perguntou se uma mudança no calendário vale para todos os cronogramas e pediu, ao salvar o calendário, ver quantas tarefas mudam e recalcular as datas (Projetos-1.1, `recalculo-do-calendario`, ADR-0126), antes da Operação-6.
- Em 29/10/2026, Marcelo perguntou como quem vende software instala na nuvem do cliente e escolheu que a Operação-6 parta do pacote de uma versão publicada, instalado pelo fornecedor (padrão) ou pela TI da empresa, e não de uma cópia do repositório (ADR-0127).
- Em 29/10/2026, com a v1 concluída, Marcelo pediu duas novidades, que formam os grupos 11 e 12, fora do roadmap aprovado em 17/10/2026: as horas do projeto, só em horas, com a visão gerencial só do administrador (ADR-0128), e a assinatura dos termos de aceite por um provedor de assinatura eletrônica trocável, começando pela Autentique, com os termos só do gerente e do administrador.
- Em 29/10/2026, para a assinatura dos termos, Marcelo aprovou que o e-mail de cada signatário fique guardado só enquanto o pedido está aberto: com o termo assinado, recusado ou cancelado, o e-mail é apagado e o nome fica no histórico; os dados completos ficam no PDF assinado que o provedor devolve, e tudo sai com o projeto excluído. Aprovou também as telas da Horas-1 e da Horas-2 no canvas "Horas do projeto".
- Em 30/10/2026, no teste da Assinatura-2 no `dev`, "Lembrar signatários" logo depois do pedido disse que o provedor não respondeu, quando a Autentique só recusou o reenvio feito há pouco; a correção entrou como Assinatura-2.1 (`lembrete-logo-depois-do-envio`).
- Em 30/10/2026, depois da Assinatura-2.1, Marcelo pediu o ícone de carregamento nos botões ao clicar, em todos os que mandam algo ao servidor, e escolheu o ícone no lugar do ícone do botão, na hora do clique, sem os itens dos menus (Fundação-5.5, `botoes-em-andamento`, ADR-0131).
- Em 30/10/2026, no teste da Fundação-5.5 no `dev`, o ícone só piscou com o servidor rápido, e dois botões ainda ficavam cinza; Marcelo escolheu o ícone visível por pelo menos meio segundo (Fundação-5.5.1, `botoes-em-andamento-visiveis`, ADR-0132).
- Em 30/10/2026, Marcelo achou os avisos, os diálogos, as gavetas, a troca de página e as abas do projeto bruscos; comparou as opções numa página de prévia e, em 31/10/2026, escolheu um aviso só, no alto, com fundo de janela, e janelas e páginas que entram e saem suaves, com o movimento reduzido só esmaecendo (Fundação-5.6, `avisos-refinados`, e Fundação-5.7, `janelas-e-paginas-suaves`, ADR-0133).
- Em 31/10/2026, com a v1 e os refinamentos concluídos, Marcelo pediu a Linha do tempo própria, prevista no ADR-0051 como evolução, para tirar a dependência da licença do Syncfusion antes de vender e depois importar do MS Project: forma o grupo 13, com a proposta aprovada por ele antes de cada implementação (ADR-0134).
- Em 31/10/2026, Marcelo definiu que a v1 fecha com a Assinatura dos termos (grupo 12) e os refinamentos do design (até a Fundação-5.7), e que da Linha do tempo própria (grupo 13) em diante é a v2.
- Em 01/11/2026, depois do mapeamento do que o MS Project faz e o FiscoProjects não, Marcelo pediu dois grupos de aprimoramentos do Gantt: o 14, com o que vale fazer primeiro (Excel, data-limite, filtros, dependências com intervalo e horas previstas por tarefa), e o 15, com a segunda leva, na ordem em que uma usa a outra. Cada proposta é aprovada por ele antes da implementação. Custos em reais, campos personalizados, dependências entre projetos, o .mpp e o nivelamento automático de recursos continuam fora (ADR-0016, ADR-0019, ADR-0128, ADR-0135).
- Em 01/11/2026, depois dos grupos 14 e 15, Marcelo pediu a seta de recolher as fases também na Lista (Cronograma-4.2), as horas das tarefas também para o gerente do projeto, com os apontamentos de cada tarefa (GanttA-5.1, ADR-0144), e o fim digitado no detalhe da tarefa, ao lado da duração (Cronograma-4.3).
- Em 01/11/2026, Marcelo achou o seletor de cores ruim e pediu que o cliente personalize as cores pela marca da empresa, sem o limite de contraste; escolheu a principal, a secundária e a da barra lateral, o texto ajustado sobre a cor e o seletor próprio em HEX, RGB e HSL, e aprovou o protótipo da seção Cores (Acesso-8.5, `cores-da-instalacao`, ADR-0146), com a proposta aprovada por ele antes da implementação.
- Em 02/11/2026, no teste da seção Cores, Marcelo viu o fundo da página de entrada ainda azul com o painel em outra cor e pediu o fundo na cor secundária (Acesso-8.5.1, `fundo-da-entrada`, ADR-0147).
- Em 02/11/2026, Marcelo pediu que quem vê cada pasta de documentos seja configurável, porque um colaborador via "01 Gestão do projeto"; escolheu configurar nas pastas padrão e em cada projeto, por papel, só pelo administrador, e só ver ou não ver (Documentos-1.1, `visibilidade-das-pastas`, ADR-0148).
- Em 02/11/2026, depois de ver um esquema da aba Atividade do Teams, Marcelo aprovou os avisos pelo Teams: escolheu a aba Atividade, e não o bot no chat, e que cada pessoa escolha em Meu perfil se os avisos na hora chegam por e-mail, pelo Teams ou pelos dois (Avisos-4, `avisos-pelo-teams`, ADR-0149), com a proposta aprovada por ele antes da implementação.
- Em 02/11/2026, ao testar os avisos pelo Teams, Marcelo achou as Configurações gerais confusas e pediu cada configuração no lugar do assunto dela: a marca junto com as cores, numa seção Visual, a pasta dos projetos em Pastas padrão, e as Configurações gerais só com as Regras gerais e o Microsoft 365 (Acesso-8.6, `configuracoes-por-assunto`, ADR-0150), com a proposta aprovada por ele antes da implementação.
- Em 02/11/2026, ao testar o Teams, Marcelo pediu que cada pessoa ligue e desligue os avisos por e-mail e pelo Teams em Meu perfil, inclusive os dois, com o e-mail ligado e o Teams desligado de início, e a escolha registrada na auditoria (Avisos-5, `canais-dos-avisos`, ADR-0151), com a proposta aprovada por ele antes da implementação.
- Em 03/11/2026, ao testar os avisos pelo Teams, Marcelo pediu que o aviso de um chamado mostre mais do que "Abrir no FiscoProjects" e, depois de ver o canvas "Chamado no Teams", pediu o chamado só para ler na página do Teams, pela entrada única do Teams (Avisos-6, `chamado-no-teams`, ADR-0152), com a proposta aprovada por ele antes da implementação.
- Em 03/11/2026, Marcelo pediu para zerar a demonstração do `dev` e recarregá-la com as novidades da v2 também fora do ERP-FIN (Cronograma-3.5, `demonstracao-atualizada`), mantendo o aplicativo do Teams e as Configurações gerais.
- Em 03/11/2026, ao testar o chamado no Teams, Marcelo perguntou se a pessoa não poderia ficar conectada para "Responder no FiscoProjects" abrir direto o chamado; das três saídas, escolheu o link do Teams ir direto à entrada da Microsoft quando não há sessão, salvo depois de Sair (Avisos-6.1, `entrada-direta-pelo-teams`, ADR-0153), com a proposta aprovada por ele antes da implementação.
- Em 05/11/2026, ao pensar num cliente em produção hospedado na nuvem do fornecedor, Marcelo perguntou como está o backup do banco num incidente e pediu a trava contra exclusão, o primeiro teste de restauração e a proposta de uma cópia fora da assinatura (Operação-4.1, `protecao-do-banco`, ADR-0154).
- Em 10/11/2026, ao comparar o FiscoProjects com o Jira e o monday.com, Marcelo pediu o quadro das tarefas, os avisos das tarefas também pelo Teams e os comentários na tarefa, que formam o grupo 16, com a proposta de cada change aprovada por ele antes da implementação, como no resto da v2; a Tarefas-1 foi implementada junto com a proposta, e ele aceitou revisá-la no PR.
- Em 17/11/2026, com a marca GerenWare escolhida e o manual de identidade visual aprovado em 16/11/2026, Marcelo pediu o rebranding: o nome GerenWare no lugar de FiscoProjects nas telas, no código, na infraestrutura, no GitHub e nas documentações, e o visual inteiro na paleta grafite e esmeralda. Forma o grupo 17, com a proposta de cada change aprovada por ele antes da implementação. Como só há dados de demonstração, Marcelo autorizou trocar também o que guarda dados: os recursos do Azure são destruídos e recriados com os nomes novos, o nome usado na proteção das senhas dos acessos também muda, e a demonstração é carregada de novo. O histórico (ADRs aceitos, changes arquivadas e os registros acima) continua como foi escrito.
- Em 17/11/2026, depois do grupo 17 entrar no roadmap, Marcelo pediu que as oito changes da marca sejam feitas em sequência, sem parar entre elas: cada uma abre o seu PR, e ele aprova depois. Enquanto os PRs anteriores não entram na `main`, a branch de cada change parte da branch da anterior, e os PRs são aprovados e entram na ordem.
- Em 19/11/2026, Marcelo trouxe o pedido de um gerente de projetos e um status report de exemplo, usado só pela estrutura (o arquivo tem dados reais e não entra no repositório): o relatório de status em PowerPoint ou PDF, para o cliente, num modelo padrão que a empresa edita no PowerPoint e sobe, gerado só pelo administrador e pelo gerente, com a opção "Mostrar horas"; o fim previsto e o real lado a lado, como no MS Project; e o que cada chamado e cada tarefa atrasada impacta no cronograma ("esse chamado impacta no go-live"). Formam o grupo 18, na ordem em que uma usa a outra: primeiro o que ameaça o cronograma, depois o relatório, que já nasce com os riscos (ADR-0164, ADR-0165, ADR-0166, aprovados por ele no mesmo dia). Como no resto da v2, a proposta de cada change é aprovada por ele antes da implementação, que começa depois de o rebranding entrar na `main`.

## Marcos

| Grupo | Changes | Concluídas |
| --- | --- | --- |
| 1. Fundação | 21 | 21 |
| 2. Acesso e administração | 21 | 21 |
| 3. Projetos | 6 | 6 |
| 4. Cronograma | 17 | 17 |
| 5. Chamados | 14 | 14 |
| 6. Avisos | 7 | 7 |
| 7. Documentos, links, acessos e termos | 6 | 6 |
| 8. Telas de síntese | 2 | 2 |
| 9. Microsoft 365 real | 7 | 7 |
| 10. Governança e operação | 7 | 7 |
| 11. Horas do projeto | 2 | 2 |
| 12. Assinatura dos termos de aceite | 3 | 3 |
| 13. Linha do tempo própria (v2) | 4 | 4 |
| 14. Aprimoramento do Gantt 1 (v2) | 6 | 6 |
| 15. Aprimoramento do Gantt 2 (v2) | 6 | 6 |
| 16. Tarefas (v2) | 4 | 4 |
| 17. Rebranding GerenWare (v2) | 10 | 9 |
| 18. Status do projeto (v2) | 7 | 5 |
| **Total** | **150** | **147** |

## 1. Fundação

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Fundação-1 | `estrutura-do-backend` | Solução .NET 10, host da API, estrutura de módulos, testes de arquitetura, `/health`, OpenAPI e Problem Details | 0047, 0060, 0061, 0074 | Concluída em 17/10/2026 ([#3](https://github.com/MarceloMLR/fisco-projects/pull/3), [#4](https://github.com/MarceloMLR/fisco-projects/pull/4)) |
| Fundação-2 | `banco-de-dados` | EF Core com SQL Server, um schema por módulo, migrações, SQL Server no Docker local e nos testes | 0048, 0056, 0075 | Concluída em 18/10/2026 ([#5](https://github.com/MarceloMLR/fisco-projects/pull/5)) |
| Fundação-3 | `pipeline-de-pr` | GitHub Actions com build, testes, formatação e `openspec validate`, exigido na regra "Protect main" | 0055 | Concluída em 18/10/2026 ([#6](https://github.com/MarceloMLR/fisco-projects/pull/6)) |
| Fundação-3.1 | `sem-verificacao-ortografica` | Retira a verificação de ortografia (cspell) do PR e a extensão do VS Code, a pedido de Marcelo | 0055 | Concluída em 18/10/2026 ([#12](https://github.com/MarceloMLR/fisco-projects/pull/12)) |
| Fundação-3.2 | `verificacao-mais-rapida` | Verificação do PR em jobs paralelos, com cache dos pacotes e só as specs no commit que muda apenas documentação, a pedido de Marcelo | 0055, 0090 | Concluída em 19/10/2026 ([#31](https://github.com/MarceloMLR/fisco-projects/pull/31)) |
| Fundação-4 | `estrutura-do-frontend` | React com TypeScript estrito, lint, testes, tipos gerados da API, textos em arquivos de tradução, servido pelo host | 0013, 0049, 0061, 0076 | Concluída em 18/10/2026 ([#7](https://github.com/MarceloMLR/fisco-projects/pull/7)) |
| Fundação-5 | `tema-e-estrutura-das-telas` | Tokens do design system no tema do MUI, IBM Plex, barra lateral, cabeçalho invisível, celular | 0012, 0050, 0062 a 0067, 0077 | Concluída em 18/10/2026 ([#8](https://github.com/MarceloMLR/fisco-projects/pull/8)) |
| Fundação-5.1 | `espaco-do-icone-nos-botoes` | Ícone dos botões a 8px do texto, como no design system, a pedido de Marcelo | 0062, 0065 | Concluída em 21/10/2026 ([#67](https://github.com/MarceloMLR/fisco-projects/pull/67)) |
| Fundação-5.2 | `voltar-do-navegador` | Um Voltar do navegador volta uma página: links nas tabelas, gavetas e formulários sem entradas a mais, a pedido de Marcelo | 0066, 0081, 0105 | Concluída em 21/10/2026 ([#68](https://github.com/MarceloMLR/fisco-projects/pull/68)) |
| Fundação-5.3 | `avisos-no-topo` | As confirmações curtas no alto, no meio da tela, a pedido de Marcelo | 0066, 0109 | Concluída em 21/10/2026 ([#73](https://github.com/MarceloMLR/fisco-projects/pull/73)) |
| Fundação-5.4 | `cartao-da-pessoa` | O avatar de outra pessoa abre o cartão dela, com o nome, o papel, o e-mail e "Copiar e-mail", em todas as telas, a pedido de Marcelo | 0065, 0069, 0118 | Concluída em 26/10/2026 ([#94](https://github.com/MarceloMLR/fisco-projects/pull/94)) |
| Fundação-5.5 | `botoes-em-andamento` | O ícone de carregamento no lugar do ícone de todo botão que manda algo ao servidor, do clique até a resposta, sem clique repetido, a pedido de Marcelo | 0062, 0065, 0131 | Concluída em 30/10/2026 ([#113](https://github.com/MarceloMLR/fisco-projects/pull/113)) |
| Fundação-5.5.1 | `botoes-em-andamento-visiveis` | O ícone de carregamento visível por pelo menos meio segundo, e "Enviar arquivos" e "Baixar planilha" das horas em andamento, sem ficar cinza, a pedido de Marcelo | 0131, 0132 | Concluída em 31/10/2026 ([#114](https://github.com/MarceloMLR/fisco-projects/pull/114)) |
| Fundação-5.6 | `avisos-refinados` | Um aviso só para todas as telas, no alto, no meio do conteúdo, com fundo de janela e o ícone, em fila, que entra e sai suave, para enquanto o ponteiro está nele e fecha pelo botão, a pedido de Marcelo | 0109, 0133 | Concluída em 31/10/2026 ([#115](https://github.com/MarceloMLR/fisco-projects/pull/115)) |
| Fundação-5.7 | `janelas-e-paginas-suaves` | Diálogos que esmaecem e crescem, gavetas que deslizam nos dois sentidos, a página e a aba que entram subindo e as contagens das abas juntas, com o movimento reduzido só esmaecendo, a pedido de Marcelo | 0133 | Concluída em 31/10/2026 ([#116](https://github.com/MarceloMLR/fisco-projects/pull/116)) |
| Fundação-6 | `infraestrutura-azure` | Terraform com App Service, Azure SQL, Key Vault, Application Insights (com o teste de disponibilidade e os alertas do ADR-0112), backups do Azure SQL (ADR-0059) e registro do aplicativo no Entra | 0052, 0053, 0114 | Concluída em 25/10/2026 ([#83](https://github.com/MarceloMLR/fisco-projects/pull/83)) |
| Fundação-6.1 | `chave-do-syncfusion-no-dev` | A chave do Syncfusion lida do Key Vault no `dev`, a pedido de Marcelo | 0051, 0087 | Concluída em 26/10/2026 ([#96](https://github.com/MarceloMLR/fisco-projects/pull/96)) |
| Fundação-7 | `deploy-desenvolvimento` | Publicação automática no ambiente de desenvolvimento a cada merge; verificação de licenças dos pacotes do NuGet no PR | 0055, 0061, 0115, 0116 | Concluída em 25/10/2026 ([#85](https://github.com/MarceloMLR/fisco-projects/pull/85)) |
| Fundação-7.1 | `demonstracao-depois-do-reinicio` | A carga dos dados de demonstração tenta de novo quando a aplicação reinicia logo depois da publicação | 0089, 0115 | Concluída em 25/10/2026 ([#90](https://github.com/MarceloMLR/fisco-projects/pull/90)) |
| Fundação-7.2 | `reinicio-depois-da-publicacao` | A aplicação reinicia logo depois da publicação, e a carga da demonstração tenta até seis vezes, a pedido de Marcelo | 0055, 0089, 0115 | Concluída em 31/10/2026 ([#122](https://github.com/MarceloMLR/fisco-projects/pull/122)) |
| Fundação-8 | `primeira-carga-mais-rapida` | Primeira abertura das telas mais rápida: aquecimento da API ao subir, leituras antes na tela e o código da Linha do tempo carregado antes, a pedido de Marcelo | 0047, 0080, 0106 | Concluída em 21/10/2026 ([#69](https://github.com/MarceloMLR/fisco-projects/pull/69)) |

## 2. Acesso e administração

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Acesso-1 | `entrada-e-sessao` | Página de entrada, entrada local por e-mail (desenvolvimento e demonstração), usuário no primeiro login, sessão de 8 h, Sair | 0005, 0009, 0054, 0078 | Concluída em 18/10/2026 ([#9](https://github.com/MarceloMLR/fisco-projects/pull/9), [#10](https://github.com/MarceloMLR/fisco-projects/pull/10)) |
| Acesso-1.1 | `sair-volta-ao-inicio` | Depois de Sair, a próxima entrada vai para o Início; a sessão expirada volta à página só para a mesma pessoa, a pedido de Marcelo | 0054, 0078 | Concluída em 20/10/2026 ([#56](https://github.com/MarceloMLR/fisco-projects/pull/56)) |
| Acesso-2 | `usuarios-e-papeis` | Papéis no sistema, primeiro e último administrador, desativar e reativar, tela Usuários | 0006, 0008, 0040 | Concluída em 18/10/2026 ([#11](https://github.com/MarceloMLR/fisco-projects/pull/11)) |
| Acesso-2.1 | `listas-mais-rapidas` | Listas sem espera aparente: leituras guardadas na sessão (TanStack Query), indicador só depois de 300 ms, menus que fecham na hora e tabela sem redesenho inútil, a pedido de Marcelo | 0049, 0050, 0080 | Concluída em 18/10/2026 ([#15](https://github.com/MarceloMLR/fisco-projects/pull/15)) |
| Acesso-2.2 | `lider-tecnico-no-sistema` | Líder técnico como papel no sistema: só quem o tem lidera tecnicamente um projeto, e é o sugerido nas telas, a pedido de Marcelo | 0040, 0072 | Concluída em 20/10/2026 ([#57](https://github.com/MarceloMLR/fisco-projects/pull/57)) |
| Acesso-3 | `auditoria` | Registro automático das alterações e dos eventos de segurança, tela de Auditoria | 0039 | Concluída em 18/10/2026 ([#13](https://github.com/MarceloMLR/fisco-projects/pull/13)) |
| Acesso-3.1 | `detalhes-em-gaveta` | Detalhes da Auditoria numa gaveta sobreposta com o fundo escurecido, padrão de todas as telas de lista com detalhe, e filtro de pessoa sem cortar o nome, a pedido de Marcelo | 0066, 0081 | Concluída em 18/10/2026 ([#16](https://github.com/MarceloMLR/fisco-projects/pull/16)) |
| Acesso-3.2 | `relatorio-da-auditoria` | Relatório da auditoria em Excel com os filtros da tela, só do administrador e registrado na própria auditoria, a pedido de Marcelo | 0039, 0046, 0058 | Concluída em 21/10/2026 ([#61](https://github.com/MarceloMLR/fisco-projects/pull/61)) |
| Acesso-4 | `armazenamento-de-arquivos` | Interface de arquivos com a implementação local | 0004 | Concluída em 18/10/2026 ([#14](https://github.com/MarceloMLR/fisco-projects/pull/14)) |
| Acesso-5 | `perfil-e-tema` | Tema no perfil e tela Meu perfil (separada da configuração da instalação a pedido de Marcelo) | 0014, 0066 | Concluída em 18/10/2026 ([#17](https://github.com/MarceloMLR/fisco-projects/pull/17)) |
| Acesso-5.1 | `perfil-no-celular` | Meu perfil no celular sem a Conta por cima das Preferências e dos Avisos por e-mail, a pedido de Marcelo | 0066 | Concluída em 22/10/2026 ([#79](https://github.com/MarceloMLR/fisco-projects/pull/79)) |
| Acesso-6 | `configuracao-da-instalacao` | Tela Configurações gerais com o nome e o logo da instalação, exibidos na barra lateral, na entrada e na aba (separada do fuso e da cor a pedido de Marcelo) | 0003, 0009, 0030, 0046, 0066 | Concluída em 19/10/2026 ([#18](https://github.com/MarceloMLR/fisco-projects/pull/18)) |
| Acesso-7 | `fuso-da-instalacao` | Fuso horário nas Configurações gerais; datas e filtros de período no fuso da instalação | 0013 | Concluída em 19/10/2026 ([#19](https://github.com/MarceloMLR/fisco-projects/pull/19)) |
| Acesso-8 | `cor-da-instalacao` | Cor principal nas Configurações gerais, com os tokens da marca derivados nos dois temas e a checagem de contraste | 0003, 0050, 0063, 0067, 0082 | Concluída em 19/10/2026 ([#20](https://github.com/MarceloMLR/fisco-projects/pull/20)) |
| Acesso-8.1 | `personalizacao-da-marca` | Seletor de cor, logo do tema escuro e cor secundária na barra lateral, nos destaques e no painel da entrada, a pedido de Marcelo | 0063, 0082 | Concluída em 21/10/2026 ([#62](https://github.com/MarceloMLR/fisco-projects/pull/62)) |
| Acesso-8.2 | `cores-das-mensagens` | Cor de cada papel na conversa dos chamados configurável, a pedido de Marcelo | 0069, 0082 | Concluída em 21/10/2026 ([#63](https://github.com/MarceloMLR/fisco-projects/pull/63)) |
| Acesso-8.3 | `so-cor-principal` | Só a cor principal na marca, sem cor secundária nem cores das mensagens, mantendo o logo escuro e o seletor de cores, a pedido de Marcelo | 0100, 0101, 0103 | Concluída em 21/10/2026 ([#65](https://github.com/MarceloMLR/fisco-projects/pull/65)) |
| Acesso-8.4 | `logo-na-aba` | O logo da instalação na aba do navegador, e o selo na cor principal sem logo, a pedido de Marcelo | 0003, 0082, 0108 | Concluída em 21/10/2026 ([#72](https://github.com/MarceloMLR/fisco-projects/pull/72)) |
| Acesso-8.5 | `cores-da-instalacao` | As cores da instalação numa seção própria, Cores, com a principal, a secundária e a da barra lateral, qualquer cor aceita com o texto ajustado, e o seletor próprio em HEX, RGB e HSL, a pedido de Marcelo | 0082, 0100, 0103, 0146 | Concluída em 02/11/2026 ([#140](https://github.com/MarceloMLR/fisco-projects/pull/140)) |
| Acesso-8.5.1 | `fundo-da-entrada` | O fundo da página de entrada na cor secundária (ou na principal), como o painel, a pedido de Marcelo | 0146, 0147 | Concluída em 02/11/2026 ([#141](https://github.com/MarceloMLR/fisco-projects/pull/141)) |
| Acesso-8.6 | `configuracoes-por-assunto` | Configurações gerais só com as Regras gerais e o Microsoft 365, a marca junto com as cores em Visual e a pasta dos projetos em Pastas padrão, a pedido de Marcelo | 0121, 0146, 0150 | Concluída em 02/11/2026 ([#145](https://github.com/MarceloMLR/fisco-projects/pull/145)) |

## 3. Projetos

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Projetos-1 | `calendario`* | Dias úteis, feriados nacionais calculados, pontos facultativos, feriados locais | 0018, 0083 | Concluída em 19/10/2026 ([#21](https://github.com/MarceloMLR/fisco-projects/pull/21)) |
| Projetos-1.1 | `recalculo-do-calendario` | Ao mudar o calendário, ver quantas tarefas e marcos de projetos em aberto mudam e recalcular as datas, a pedido de Marcelo | 0018, 0019, 0126 | Concluída em 29/10/2026 ([#104](https://github.com/MarceloMLR/fisco-projects/pull/104)) |
| Projetos-2 | `clientes` | Cadastro de clientes, inclusive o cliente novo criado pelo gerente na criação do projeto | 0015, 0046 | Concluída em 19/10/2026 ([#22](https://github.com/MarceloMLR/fisco-projects/pull/22)) |
| Projetos-3 | `projetos` | Criação com gerente e líder técnico, lista, status, somente leitura quando encerrado | 0016, 0043, 0072 | Concluída em 19/10/2026 ([#23](https://github.com/MarceloMLR/fisco-projects/pull/23)) |
| Projetos-4 | `membros-do-projeto` | Incluir pessoas pelo diretório (versão simulada), papéis no projeto, último gerente protegido | 0040, 0042 | Concluída em 19/10/2026 ([#24](https://github.com/MarceloMLR/fisco-projects/pull/24)) |
| Projetos-4.1 | `pessoa-com-email` | O e-mail embaixo do nome em toda escolha de pessoa | 0005, 0027, 0107 | Concluída em 27/10/2026 ([#101](https://github.com/MarceloMLR/fisco-projects/pull/101)) |

## 4. Cronograma

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Cronograma-1 | `cronograma` | Fases, tarefas e marcos em dias úteis, dependências que empurram, progresso ponderado, atraso, vista em lista | 0019, 0020 | Concluída em 19/10/2026 ([#25](https://github.com/MarceloMLR/fisco-projects/pull/25)) |
| Cronograma-2 | `progresso-das-tarefas` | Iniciar e Concluir, quem atualiza o quê, marco atingido | 0020, 0043 | Concluída em 19/10/2026 ([#26](https://github.com/MarceloMLR/fisco-projects/pull/26)) |
| Cronograma-2.1 | `cliente-como-responsavel` | O cliente do projeto como responsável de tarefas, a pedido de Marcelo | 0007, 0019, 0020 | Concluída em 21/10/2026 ([#64](https://github.com/MarceloMLR/fisco-projects/pull/64)) |
| Cronograma-3 | `linha-do-tempo` | Gantt do Syncfusion isolado em `ScheduleGantt`, arrastar, zoom, ajuste ao espaço, Expandir | 0051, 0071 | Concluída em 19/10/2026 ([#27](https://github.com/MarceloMLR/fisco-projects/pull/27)) |
| Cronograma-3.1 | `dados-de-demonstracao` | Comando que carrega os dados fictícios de demonstração pela API, com datas relativas ao dia, a pedido de Marcelo | 0078, 0089 | Concluída em 19/10/2026 ([#28](https://github.com/MarceloMLR/fisco-projects/pull/28)) |
| Cronograma-3.2 | `mais-dados-de-demonstracao` | Chamados em todos os projetos e status, com conversas longas, anexos, prioridade, quem acompanha e fornecedores, a pedido de Marcelo | 0089 | Concluída em 20/10/2026 ([#55](https://github.com/MarceloMLR/fisco-projects/pull/55)) |
| Cronograma-3.3 | `demonstracao-mais-rica` | Mais clientes e projetos na demonstração, em todos os status, de uma segunda gerente e a partir de um modelo, com chamados e os demais itens, e a carga só do que falta, a pedido de Marcelo | 0017, 0043, 0089 | Concluída em 21/10/2026 ([#74](https://github.com/MarceloMLR/fisco-projects/pull/74)) |
| Cronograma-3.4 | `demonstracao-no-codespaces` | Demonstração no GitHub Codespaces, preparada e carregada sozinha, com o link para compartilhar, a pedido de Marcelo | 0089, 0113 | Concluída em 25/10/2026 ([#81](https://github.com/MarceloMLR/fisco-projects/pull/81)) |
| Cronograma-3.5 | `demonstracao-atualizada` | As novidades da v2 também fora do projeto principal: horas apontadas, contratadas e previstas, carga da equipe, ausências, datas-limite, notas e dependências, para zerar e recarregar o `dev`, a pedido de Marcelo | 0089, 0128, 0137, 0138, 0139, 0141, 0142 | Concluída em 03/11/2026 ([#150](https://github.com/MarceloMLR/fisco-projects/pull/150)) |
| Cronograma-4 | `subtarefas` | Subtarefas em um nível, tarefa-resumo calculada, dependências entre quem faz o trabalho | 0019, 0088 | Concluída em 19/10/2026 ([#29](https://github.com/MarceloMLR/fisco-projects/pull/29)) |
| Cronograma-4.1 | `ajustes-das-telas` | Ajustes pedidos por Marcelo: barra de rolagem extra nas abas do projeto, dias úteis de atraso de tarefas e marcos, reabrir a mesma linha da Linha do tempo, motivo exato do CNPJ inválido, subtarefas mais claras na Lista e no detalhe e o endereço das telas no fim da carga de demonstração | 0015, 0020, 0065, 0071, 0086, 0088, 0089 | Concluída em 19/10/2026 ([#30](https://github.com/MarceloMLR/fisco-projects/pull/30)) |
| Cronograma-4.2 | `recolher-fases-na-lista` | Recolher e mostrar as fases na Lista, como na Linha do tempo, com o mesmo estado nas duas visões, a pedido de Marcelo | 0071, 0088 | Concluída em 01/11/2026 ([#136](https://github.com/MarceloMLR/fisco-projects/pull/136)) |
| Cronograma-4.3 | `fim-no-detalhe-da-tarefa` | O campo "Fim" ao lado da duração no detalhe da tarefa e em "Nova tarefa", um calculando o outro pelo calendário da instalação, a pedido de Marcelo | 0018, 0051, 0145 | Concluída em 01/11/2026 ([#139](https://github.com/MarceloMLR/fisco-projects/pull/139)) |
| Cronograma-5 | `linha-de-base-e-caminho-critico` | Linha de base e caminho crítico | 0021, 0043, 0067, 0071 | Concluída em 20/10/2026 ([#32](https://github.com/MarceloMLR/fisco-projects/pull/32)) |
| Cronograma-6 | `desfazer-no-cronograma` | Desfazer as próprias ações, inclusive em cadeia | 0021, 0071, 0091 | Concluída em 20/10/2026 ([#33](https://github.com/MarceloMLR/fisco-projects/pull/33)) |
| Cronograma-7 | `exportar-cronograma` | PDF e XML do MS Project | 0021, 0043, 0051, 0071 | Concluída em 20/10/2026 ([#34](https://github.com/MarceloMLR/fisco-projects/pull/34)) |
| Cronograma-8 | `modelos-de-projeto`* | "Salvar como modelo" e criar projeto a partir de um modelo | 0017, 0043, 0046 | Concluída em 20/10/2026 ([#35](https://github.com/MarceloMLR/fisco-projects/pull/35)) |

## 5. Chamados

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Chamados-1 | `abertura-e-lista-de-chamados` | Número único, os dois times, filtros, quem vê o quê | 0022, 0029, 0044, 0068 | Concluída em 20/10/2026 ([#36](https://github.com/MarceloMLR/fisco-projects/pull/36)) |
| Chamados-2 | `conversa-do-chamado` | Mensagens, anexos, menções, cores por papel | 0026, 0069 | Concluída em 20/10/2026 ([#37](https://github.com/MarceloMLR/fisco-projects/pull/37)) |
| Chamados-2.1 | `baixar-anexos` | Baixar cada anexo e todos de uma vez, a pedido de Marcelo | 0026 | Concluída em 20/10/2026 ([#59](https://github.com/MarceloMLR/fisco-projects/pull/59)) |
| Chamados-2.2 | `solicitante-em-rosa` | Solicitante em rosa na conversa do chamado, e quem não tem papel no cinza neutro, a pedido de Marcelo | 0069, 0104 | Concluída em 21/10/2026 ([#66](https://github.com/MarceloMLR/fisco-projects/pull/66)) |
| Chamados-2.3 | `mencionar-ao-digitar` | Mencionar ao digitar "@" e parte do nome no editor dos chamados, a pedido de Marcelo | 0026, 0107 | Concluída em 21/10/2026 ([#70](https://github.com/MarceloMLR/fisco-projects/pull/70)) |
| Chamados-2.4 | `descricao-em-rosa` | A descrição do chamado, a primeira mensagem do solicitante, na cor dele, a pedido de Marcelo | 0104 | Concluída em 21/10/2026 ([#71](https://github.com/MarceloMLR/fisco-projects/pull/71)) |
| Chamados-2.5 | `mencao-com-email` | O e-mail embaixo do nome nas listas da menção, para separar pessoas de mesmo nome, a pedido de Marcelo | 0026, 0107 | Concluída em 26/10/2026 ([#92](https://github.com/MarceloMLR/fisco-projects/pull/92)) |
| Chamados-3 | `fluxo-de-status` | Fluxo em tabela, responsável pela primeira resposta, fechamento automático | 0024, 0068 | Concluída em 20/10/2026 ([#38](https://github.com/MarceloMLR/fisco-projects/pull/38)) |
| Chamados-3.1 | `iniciar-atendimento-assume` | "Iniciar atendimento" torna responsável quem atende o chamado sem responsável, a pedido de Marcelo | 0024, 0068 | Concluída em 20/10/2026 ([#58](https://github.com/MarceloMLR/fisco-projects/pull/58)) |
| Chamados-4 | `prazos-dos-chamados`* | Dias úteis por prioridade, pausa, primeira resposta | 0025 | Concluída em 20/10/2026 ([#39](https://github.com/MarceloMLR/fisco-projects/pull/39)) |
| Chamados-5 | `trocas-e-transferencias` | Troca de responsável e solicitante, em lote, transferência entre times, pendências de quem sai | 0027, 0042 | Concluída em 20/10/2026 ([#40](https://github.com/MarceloMLR/fisco-projects/pull/40)) |
| Chamados-6 | `chamados-em-fornecedores`* | Cadastro de fornecedores e registros no chamado | 0028 | Concluída em 20/10/2026 ([#41](https://github.com/MarceloMLR/fisco-projects/pull/41)) |
| Chamados-6.1 | `fornecedor-em-dialogo` | Chamado no fornecedor resumido no painel e com os detalhes e o histórico num diálogo, a pedido de Marcelo | 0028 | Concluída em 21/10/2026 ([#60](https://github.com/MarceloMLR/fisco-projects/pull/60)) |
| Chamados-7 | `encerramento-do-projeto` | Concluir só com chamados fechados; cancelar fecha os abertos | 0043 | Concluída em 20/10/2026 ([#43](https://github.com/MarceloMLR/fisco-projects/pull/43)) |

## 6. Avisos

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Avisos-1 | `fila-de-emails` | Fila no banco e envio em segundo plano, com implementação local | 0036 | Concluída em 20/10/2026 ([#45](https://github.com/MarceloMLR/fisco-projects/pull/45)) |
| Avisos-2 | `avisos-por-email` | E-mails imediatos e resumo diário | 0037 | Concluída em 20/10/2026 ([#46](https://github.com/MarceloMLR/fisco-projects/pull/46)) |
| Avisos-3 | `sino-de-notificacoes` | Sino com contador e painel de notificações | 0038 | Concluída em 20/10/2026 ([#47](https://github.com/MarceloMLR/fisco-projects/pull/47)) |
| Avisos-4 | `avisos-pelo-teams` | Os avisos na hora também na aba Atividade do Teams, com o aplicativo da instalação e o canal escolhido por cada pessoa em Meu perfil, a pedido de Marcelo | 0037, 0038, 0149 | Concluída em 02/11/2026 ([#143](https://github.com/MarceloMLR/fisco-projects/pull/143)) |
| Avisos-5 | `canais-dos-avisos` | Os avisos que pedem ação por e-mail e pelo Teams ligados e desligados por cada pessoa em Meu perfil, com o e-mail ligado e o Teams desligado de início e as escolhas na auditoria, a pedido de Marcelo | 0037, 0149, 0151 | Concluída em 03/11/2026 ([#146](https://github.com/MarceloMLR/fisco-projects/pull/146)) |
| Avisos-6 | `chamado-no-teams` | O chamado do aviso só para ler na página do FiscoProjects no Teams, pela entrada única do Teams, com "Responder no FiscoProjects", a pedido de Marcelo | 0044, 0054, 0149, 0152 | Concluída em 03/11/2026 ([#149](https://github.com/MarceloMLR/fisco-projects/pull/149)) |
| Avisos-6.1 | `entrada-direta-pelo-teams` | O link do Teams abre o item direto, indo à entrada da Microsoft quando não há sessão, salvo depois de Sair no navegador, a pedido de Marcelo | 0054, 0117, 0152, 0153 | Concluída em 04/11/2026 ([#151](https://github.com/MarceloMLR/fisco-projects/pull/151)) |

## 7. Documentos, links, acessos e termos

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Documentos-1 | `documentos`* | Pastas padrão, versões, status, vínculo com o cronograma | 0031, 0045, 0092, 0093 | Concluída em 20/10/2026 ([#48](https://github.com/MarceloMLR/fisco-projects/pull/48)) |
| Documentos-1.1 | `visibilidade-das-pastas` | Quem vê cada pasta de documentos, por papel, nas pastas padrão e em cada projeto, mudado só pelo administrador, a pedido de Marcelo | 0045, 0148 | Concluída em 02/11/2026 ([#142](https://github.com/MarceloMLR/fisco-projects/pull/142)) |
| Documentos-2 | `links`* | Links do projeto por categoria | 0032 | Concluída em 20/10/2026 ([#49](https://github.com/MarceloMLR/fisco-projects/pull/49)) |
| Documentos-3 | `acessos` | Senha cifrada e mascarada | 0033, 0034 | Concluída em 20/10/2026 ([#50](https://github.com/MarceloMLR/fisco-projects/pull/50)) |
| Documentos-4 | `importacao-de-acessos` | Importação da planilha | 0034, 0094 | Concluída em 20/10/2026 ([#51](https://github.com/MarceloMLR/fisco-projects/pull/51)) |
| Documentos-5 | `termos-de-aceite` | Pedido, resposta com PDF assinado, recusa | 0035, 0045, 0095 | Concluída em 20/10/2026 ([#52](https://github.com/MarceloMLR/fisco-projects/pull/52)) |

## 8. Telas de síntese

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Síntese-1 | `meu-trabalho` | Fila por urgência, meus projetos e próximos marcos | 0070, 0096 | Concluída em 20/10/2026 ([#53](https://github.com/MarceloMLR/fisco-projects/pull/53)) |
| Síntese-2 | `visao-geral-do-projeto` | "Está no prazo?" | 0073 | Concluída em 20/10/2026 ([#54](https://github.com/MarceloMLR/fisco-projects/pull/54)) |

## 9. Microsoft 365 real

Até aqui, tudo roda com as implementações locais, sem depender de tenant licenciado.

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| M365-1 | `entrada-pelo-entra` | Login pelo Entra ID, recusa de convidados e recusa sem atribuição no Entra | 0004, 0007, 0009, 0117 | Concluída em 25/10/2026 ([#88](https://github.com/MarceloMLR/fisco-projects/pull/88)) |
| M365-2 | `diretorio-microsoft` | Busca de pessoas pelo Graph | 0005, 0119 | Concluída em 26/10/2026 ([#95](https://github.com/MarceloMLR/fisco-projects/pull/95)) |
| M365-3 | `arquivos-no-sharepoint` | Arquivos no SharePoint, na pasta de cada projeto | 0030, 0120 | Concluída em 26/10/2026 ([#97](https://github.com/MarceloMLR/fisco-projects/pull/97)) |
| M365-3.1 | `pasta-de-cada-projeto` | Uma pasta por projeto no armazenamento, renomeada com o projeto, e a pasta dos projetos nas Configurações gerais, a pedido de Marcelo | 0030, 0121 | Concluída em 26/10/2026 ([#98](https://github.com/MarceloMLR/fisco-projects/pull/98)) |
| M365-3.2 | `pasta-existente-do-projeto` | Escolher uma pasta que já existe no SharePoint para o projeto, a pedido de Marcelo | 0030, 0121, 0122 | Concluída em 27/10/2026 ([#99](https://github.com/MarceloMLR/fisco-projects/pull/99)) |
| M365-4 | `emails-pelo-graph` | Envio pela caixa compartilhada | 0036, 0123 | Concluída em 27/10/2026 ([#100](https://github.com/MarceloMLR/fisco-projects/pull/100)) |
| M365-5 | `foto-da-pessoa` | A foto do Microsoft 365 no avatar, sem contorno por enquanto, a pedido de Marcelo | 0118, 0119, 0124 | Concluída em 28/10/2026 ([#102](https://github.com/MarceloMLR/fisco-projects/pull/102)) |

## 10. Governança e operação

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Operação-1 | `lgpd-anonimizacao-e-retencao` | Anonimização a pedido e limpezas por prazo | 0058, 0110 | Concluída em 21/10/2026 ([#75](https://github.com/MarceloMLR/fisco-projects/pull/75)) |
| Operação-2 | `exclusao-de-projeto` | Exclusão definitiva pelo administrador (no fim, porque apaga dados de todos os módulos) | 0041, 0111 | Concluída em 21/10/2026 ([#76](https://github.com/MarceloMLR/fisco-projects/pull/76)) |
| Operação-3 | `monitoramento-e-alertas` | OpenTelemetry, Application Insights, saúde e as métricas dos alertas; o recurso, o teste de disponibilidade e os alertas ficam na Fundação-6 | 0057, 0112 | Concluída em 21/10/2026 ([#77](https://github.com/MarceloMLR/fisco-projects/pull/77)) |
| Operação-4 | `backup-e-restauracao` | Roteiro de restauração e teste trimestral; as definições dos backups ficam na Fundação-6 | 0059 | Concluída em 21/10/2026 ([#78](https://github.com/MarceloMLR/fisco-projects/pull/78)) |
| Operação-4.1 | `protecao-do-banco` | Trava do Azure contra exclusão no banco, o primeiro teste de restauração e a proposta da cópia fora da assinatura, a pedido de Marcelo | 0059, 0154 | Concluída em 05/11/2026 ([#152](https://github.com/MarceloMLR/fisco-projects/pull/152)) |
| Operação-5 | `deploy-de-producao` | Workflow manual de produção | 0055, 0125 | Concluída em 28/10/2026 ([#103](https://github.com/MarceloMLR/fisco-projects/pull/103)) |
| Operação-6 | `guia-de-instalacao` | `docs/instalacao.md` completo, com os scripts do Exchange e do SharePoint, a partir do pacote de cada versão | 0030, 0036, 0053, 0127 | Concluída em 29/10/2026 ([#105](https://github.com/MarceloMLR/fisco-projects/pull/105)) |

## Acréscimos da v1

Changes pedidas por Marcelo depois do roadmap aprovado em 17/10/2026, que fecham a v1, com as propostas aprovadas por ele antes da implementação.

## 11. Horas do projeto

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Horas-1 | `apontamento-de-horas` | Cada pessoa aponta as próprias horas no projeto, com a tarefa ou o chamado opcional, em Minhas horas | 0020, 0128 | Concluída em 29/10/2026 ([#107](https://github.com/MarceloMLR/fisco-projects/pull/107)) |
| Horas-2 | `saldo-de-horas` | Horas contratadas e adicionais de cada projeto e a visão gerencial do administrador, com o saldo e o estouro | 0016, 0128 | Concluída em 29/10/2026 ([#108](https://github.com/MarceloMLR/fisco-projects/pull/108)) |

## 12. Assinatura dos termos de aceite

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Assinatura-1 | `assinatura-dos-termos` | Pedido de aceite com um ou mais signatários (nome e e-mail) que assinam por um provedor trocável, com o provedor local; termos só do gerente e do administrador | 0035, 0045, 0095, 0129 | Concluída em 30/10/2026 ([#109](https://github.com/MarceloMLR/fisco-projects/pull/109)) |
| Assinatura-2 | `assinatura-pela-autentique` | O provedor da Autentique, com o link por e-mail, o sandbox no `dev`, a chave no Key Vault e o passo no guia de instalação | 0035, 0127, 0129, 0130 | Concluída em 30/10/2026 ([#110](https://github.com/MarceloMLR/fisco-projects/pull/110)) |
| Assinatura-2.1 | `lembrete-logo-depois-do-envio` | O lembrete recusado pelo provedor por ter mandado o link há pouco diz isso, no lugar de "não respondeu", a pedido de Marcelo | 0129, 0130 | Concluída em 30/10/2026 ([#112](https://github.com/MarceloMLR/fisco-projects/pull/112)) |

## v2

Changes da v2, a partir de 31/10/2026, com as propostas aprovadas por Marcelo antes da implementação.

## 13. Linha do tempo própria

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Gantt-1 | `linha-do-tempo-propria` | A Linha do tempo desenhada pelo próprio FiscoProjects, com o mesmo comportamento e o mesmo visual, sem o Syncfusion, e navegável pelo teclado | 0051, 0071, 0134 | Concluída em 31/10/2026 ([#117](https://github.com/MarceloMLR/fisco-projects/pull/117)) |
| Gantt-2 | `sem-chave-do-syncfusion` | A chave do Syncfusion sai do Key Vault, do Terraform, do Codespaces e da API | 0087, 0134 | Concluída em 31/10/2026 ([#118](https://github.com/MarceloMLR/fisco-projects/pull/118)) |
| Gantt-3 | `importar-do-ms-project` | O "Novo projeto" a partir do XML do MS Project, com as fases, as tarefas, os marcos, as dependências, o progresso e os responsáveis | 0017, 0021, 0134, 0135, 0136 | Concluída em 31/10/2026 ([#119](https://github.com/MarceloMLR/fisco-projects/pull/119)) |
| Gantt-3.1 | `avisos-da-importacao` | O quadro da importação do MS Project sempre visível, com o que veio do arquivo, o que ficou de fora e as tarefas sem responsável, a pedido de Marcelo | 0135 | Concluída em 31/10/2026 ([#121](https://github.com/MarceloMLR/fisco-projects/pull/121)) |

## 14. Aprimoramento do Gantt 1

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| GanttA-1 | `cronograma-no-excel` | O cronograma em Excel, para quem vê o cronograma: as fases, as tarefas, os marcos, os responsáveis, as datas, o progresso, as dependências, o atraso, o caminho crítico e a linha de base | 0021, 0099 | Concluída em 01/11/2026 ([#123](https://github.com/MarceloMLR/fisco-projects/pull/123)) |
| GanttA-2 | `data-limite-da-tarefa` | A data-limite da tarefa e do marco, que não muda as datas e avisa quando o fim passa dela, como o prazo legal de uma obrigação | 0018, 0020 | Concluída em 01/11/2026 ([#125](https://github.com/MarceloMLR/fisco-projects/pull/125)) |
| GanttA-3 | `filtros-do-cronograma` | Filtros no cronograma: atrasadas, caminho crítico, minhas tarefas, por responsável e próximas duas semanas | 0071, 0134 | Concluída em 01/11/2026 ([#126](https://github.com/MarceloMLR/fisco-projects/pull/126)) |
| GanttA-4 | `dependencias-com-intervalo` | O intervalo e os tipos "começa junto" e "termina junto" nas dependências, com a ida e volta pelo MS Project sem perdê-los (ADR novo) | 0019, 0135, 0137 | Concluída em 01/11/2026 ([#127](https://github.com/MarceloMLR/fisco-projects/pull/127)) |
| GanttA-5 | `horas-previstas-por-tarefa` | As horas previstas de cada tarefa contra as apontadas nela, só em horas | 0016, 0128, 0138 | Concluída em 01/11/2026 ([#129](https://github.com/MarceloMLR/fisco-projects/pull/129)) |
| GanttA-5.1 | `horas-da-tarefa-para-o-gerente` | As horas das tarefas também para o gerente do projeto, nos projetos que gerencia, e "Ver apontamentos" na seção Horas da tarefa, com quem apontou, o dia e as horas, a pedido de Marcelo | 0128, 0138, 0144 | Concluída em 01/11/2026 ([#138](https://github.com/MarceloMLR/fisco-projects/pull/138)) |

## 15. Aprimoramento do Gantt 2

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| GanttB-1 | `folga-das-tarefas` | Quantos dias úteis cada tarefa pode atrasar sem mudar o fim do projeto, tirados do caminho crítico | 0021, 0051 | Concluída em 01/11/2026 ([#128](https://github.com/MarceloMLR/fisco-projects/pull/128)) |
| GanttB-2 | `notas-da-tarefa` | Notas em cada tarefa e marco, como "aguardando o cliente mandar os arquivos" | 0019, 0139 | Concluída em 01/11/2026 ([#130](https://github.com/MarceloMLR/fisco-projects/pull/130)) |
| GanttB-3 | `mover-o-projeto` | Mover o cronograma inteiro em dias úteis quando o início escorrega | 0018, 0051, 0140 | Concluída em 01/11/2026 ([#131](https://github.com/MarceloMLR/fisco-projects/pull/131)) |
| GanttB-4 | `ausencias-das-pessoas` | As ausências e as férias de cada pessoa, com o aviso da tarefa que cai nelas | 0018, 0058, 0141 | Concluída em 01/11/2026 ([#132](https://github.com/MarceloMLR/fisco-projects/pull/132)) |
| GanttB-5 | `carga-da-equipe` | A carga de cada pessoa por semana, entre os projetos, pelas horas previstas e pelas ausências, com o aviso de sobrecarga | 0021, 0128, 0142 | Concluída em 01/11/2026 ([#133](https://github.com/MarceloMLR/fisco-projects/pull/133)) |
| GanttB-6 | `edicao-na-tabela` | Editar o cronograma direto na tabela, como numa planilha: nome, duração, datas, dependências e progresso, pelo teclado | 0021, 0071, 0134, 0143 | Concluída em 01/11/2026 ([#134](https://github.com/MarceloMLR/fisco-projects/pull/134)) |

## 16. Tarefas

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Tarefas-1 | `quadro-de-tarefas` | O Quadro na aba Cronograma: as tarefas nas colunas A fazer, Em andamento e Concluída, pelo progresso, movidas por quem atualiza o progresso, com os filtros do cronograma | 0020, 0071, 0086, 0155 | Concluída em 10/11/2026 ([#153](https://github.com/MarceloMLR/fisco-projects/pull/153)) |
| Tarefas-2 | `aviso-de-tarefa-atribuida` | O aviso na hora a quem passa a ser responsável por uma tarefa, por e-mail, pelo Teams e no sino, como o do chamado atribuído | 0037, 0038, 0149, 0151, 0156 | Concluída em 10/11/2026 ([#154](https://github.com/MarceloMLR/fisco-projects/pull/154)) |
| Tarefas-3 | `comentarios-da-tarefa` | Comentários em cada tarefa e marco, com menções, e o aviso na hora a quem foi mencionado e ao responsável, também pelo Teams | 0026, 0069, 0149, 0157 | Concluída em 11/11/2026 ([#156](https://github.com/MarceloMLR/fisco-projects/pull/156)) |
| Tarefas-4 | `minhas-tarefas` | A página Minhas tarefas: todas as tarefas da pessoa nos projetos em aberto, agrupadas por projeto ou por data, em Lista e Quadro, com o detalhe na própria página | 0043, 0096, 0155, 0157, 0158 | Concluída em 11/11/2026 (#157) |

## 17. Rebranding GerenWare

Referência visual: o manual de identidade visual da GerenWare (https://claude.ai/artifact/PQ5uaEs2VTiMBz9X2B2s5M) e o pacote `gerenware-marca` (SVG, PNG e favicons).

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Marca-1 | `marca-gerenware` | O ADR da marca GerenWare (nome, símbolo, paleta grafite e esmeralda e a Figtree só no nome), que substitui as cores e a identidade dos ADRs anteriores, com os arquivos da marca no repositório e o manual como referência visual | 0062, 0063, 0064, 0065, 0067, 0146 | Concluída |
| Marca-2 | `visual-grafite-e-esmeralda` | Os tokens nos dois temas, na paleta do manual: ação em esmeralda, neutros grafite, concluído em esmeralda, "em andamento" em azul-céu, entrada em grafite e o líder técnico em outra cor (hoje quase igual à esmeralda), com o contraste AA conferido em todas as telas e o design system no Claude Design atualizado | 0050, 0065, 0067, 0069, 0082, 0104, 0146, 0147 | Concluída |
| Marca-3 | `logo-e-entrada-gerenware` | A logo GerenWare onde a instalação não tem logo próprio (barra lateral, aba e celular), a página de entrada como no manual (painel grafite, frase, anéis, pontos e cartões em camadas) e os ícones do navegador e do celular | 0009, 0100, 0108, 0146, 0147 | Concluída |
| Marca-4 | `nome-gerenware-nas-telas` | O nome GerenWare nos textos das telas, nos e-mails (com o cabeçalho e o rodapé do manual), no aplicativo e na página do Teams, nas exportações e no nome padrão da instalação, com as specs e os testes que citam o nome | 0013, 0037, 0149, 0152 | Concluída |
| Marca-5 | `codigo-gerenware` | A solução, os projetos, os namespaces e os pacotes de `FiscoProjects` para `GerenWare`, com os tipos de erro da API, as métricas, a chave da conexão, a pasta de arquivos do sistema e o nome usado na proteção das senhas dos acessos; as senhas da demonstração no `dev` são gravadas de novo. Leva também os nomes de exibição e a marca `aplicacao` do Terraform, que os testes do pipeline leem junto com o código | 0033, 0047, 0057, 0061, 0089, 0161 | Concluída |
| Marca-6 | `infraestrutura-gerenware` | Os recursos do Azure do `dev` e do `prod` destruídos e recriados com o prefixo `gerenware`, inclusive o estado do Terraform, com os nomes de exibição, as marcas e os textos do Terraform e dos scripts (registro no Entra, alertas, caixa de e-mail padrão e pacote da versão), as permissões no SharePoint e na caixa compartilhada concedidas ao registro novo, o aplicativo do Teams gerado de novo e a demonstração carregada de novo | 0052, 0053, 0089, 0112, 0127, 0149, 0162 | Concluída (falta recriar os ambientes no Azure, pelo roteiro da change) |
| Marca-6.1 | `nome-do-cofre-gerenware` | O nome curto do Terraform com `gw`, como a conta do estado: o Key Vault de cada ambiente passa a ser `kv-gw<instalação><ambiente>`, que a recriação do `dev` pede porque o cofre antigo, `kv-fpmlrdev`, fica 7 dias na exclusão reversível | 0053, 0162 | Concluída |
| Marca-7 | `repositorio-gerenware` | O repositório no GitHub renomeado para `gerenware`, com a credencial federada do deploy, o ambiente do GitHub e o Codespaces atualizados | 0055, 0113, 0115, 0163 | Concluída (falta renomear o repositório no GitHub) |
| Marca-8 | `documentacao-gerenware` | README, discovery, apresentação, guias de instalação e de demonstração, glossário, custos, `CLAUDE.md` e `openspec/config.yaml` com o nome e o visual novos; o histórico fica com o nome antigo | 0001, 0159 | Concluída |
| Marca-9 | `readme-vitrine` | O README como vitrine do projeto pessoal (o problema, o que faz, as telas, como foi construído, a arquitetura e os direitos reservados), as decisões principais no índice dos ADRs e os ADRs e documentos sem referências a terceiros, a pedido de Marcelo | 0001, 0002 | PR aberto |

## 18. Status do projeto

Referência: o status report de exemplo trazido por Marcelo em 19/11/2026, só pela estrutura (o andamento, os marcos, a previsão do fim e um slide por risco, com o chamado no fornecedor e as etapas que dependem dele). Os dados de demonstração e os testes usam só os projetos fictícios.

| ID | Change | Objetivo | ADRs | Status |
| --- | --- | --- | --- | --- |
| Status-1 | `chamado-no-cronograma` | O chamado ligado às tarefas e aos marcos que ele impacta, por quem atende, com os marcos ameaçados pelas dependências e o aviso do caminho crítico, no painel do chamado, no cronograma e em "Precisa de atenção" | 0022, 0028, 0043, 0044, 0073, 0137, 0164 | Concluída |
| Status-2 | `projecao-do-atraso` | O que uma tarefa atrasada empurra: a projeção das datas pelas dependências até os marcos e o fim do projeto, sem gravar nada, no detalhe da tarefa e em "Precisa de atenção" | 0020, 0051, 0073, 0137, 0140, 0164 | Concluída |
| Status-3 | `fim-previsto-e-real` | O fim previsto, da linha de base, e o fim real, da conclusão, lado a lado na Lista, no Expandir e no Excel, como o MS Project, com o dia da conclusão informado por quem conclui | 0020, 0021, 0043, 0071, 0086, 0167 | Concluída |
| Status-4 | `relatorio-de-status` | O relatório de status em PowerPoint, no modelo padrão com o logo e as cores da instalação e o logo do cliente, gerado pelo administrador e pelo gerente, com os textos do gerente, os riscos escolhidos e "Mostrar horas", guardado nos documentos do projeto | 0073, 0092, 0128, 0144, 0148, 0164, 0165, 0166 | Concluída |
| Status-4.1 | `visual-do-relatorio` | O modelo padrão do relatório com o visual da marca: a faixa escura, os cartões com sombra, as etiquetas de status com ícone, as barras com a marca do previsto e a sequência das fases, com as cores e os logos da instalação, e os blocos repetidos, as barras, as marcas e as etiquetas no gerador, para o modelo da empresa | 0065, 0146, 0159, 0160, 0165, 0168 | PR aberto |
| Status-5 | `relatorio-em-pdf` | O relatório também em PDF, convertido pelo Microsoft 365 do PowerPoint guardado no SharePoint, depois do teste da conversão com a permissão do aplicativo | 0030, 0120, 0165 | Concluída |
| Status-6 | `modelo-do-relatorio` | O modelo da empresa: o administrador baixa o padrão e a lista dos campos, edita no PowerPoint, sobe e o sistema confere os campos antes de aceitar, com "Voltar ao padrão" | 0003, 0046, 0146, 0165 | Planejada |
