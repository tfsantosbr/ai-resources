---
name: plan-prd
description: Lê um PRD (gerado por create-jira-prd ou indicado diretamente) e produz um plano de implementação em Markdown (PLAN.md), na mesma pasta do PRD — tarefas ordenadas por dependência, identificando quais podem ser paralelizadas por múltiplos agentes, com passos obrigatórios de build, testes e code review. Não implementa nada por conta própria — só planeia — e no final pergunta sempre ao utilizador se quer que o plano seja executado.
argument-hint: <caminho-do-PRD.md | CODIGO-TAREFA> [--review-skill=<nome>] [--stack=<descrição>] (ex.: .specs/tasks/ABC-123/PRD.md ou ABC-123)
allowed-tools: [Read, Glob, Grep, Bash, PowerShell, Write, Edit, AskUserQuestion, TodoWrite, Agent, Skill]
---

# plan-prd

Lê um PRD já existente e transforma-o num plano de execução: uma lista de tarefas concretas, ordenadas por dependência, com indicação explícita de quais podem correr em paralelo (por múltiplos agentes) e quais têm de ser sequenciais. O resultado é sempre um ficheiro `PLAN.md`, escrito na mesma pasta do PRD que lhe deu origem.

**Dependências desta skill — não são genéricas por omissão:** o modelo de decomposição em tarefas (Passo 3) e a skill de code review invocada no fim (Passo 4) assumem, por omissão, o perfil de repositório mais comum deste utilizador — um monorepo com backend .NET em padrão Mediator (Contracts → Handler → Controller) e frontend Vue 3 sem testes automatizados, revisto com a skill `dotnet-vue-review`. Estes valores são **argumentos configuráveis**, não regras fixas:

- `--stack=<descrição>` (opcional) — descreve a arquitetura real do repositório quando diferente do perfil por omissão (ex.: `--stack="API em Express + React, sem padrão Mediator"`). Quando presente, o Passo 3 deriva as categorias de tarefas a partir desta descrição em vez do modelo por omissão.
- `--review-skill=<nome>` (opcional) — nome da skill/comando a invocar como portão de code review no fim do plano (Passo 4/6). Por omissão: `dotnet-vue-review`; se essa skill não estiver disponível ou não fizer sentido para a stack do repositório, usar `/code-review` genérico ou perguntar ao utilizador.

Esta skill **não implementa o PRD por si só**. Só planeia. A implementação efetiva só arranca se o utilizador confirmar explicitamente no Passo 7 — nunca avançar para código sem essa confirmação.

## Argumentos

O utilizador invocou com: $ARGUMENTS

- Se `$ARGUMENTS` parecer um caminho de ficheiro (termina em `.md`, contém `/` ou `\`), tratar como o caminho direto do PRD.
- Se `$ARGUMENTS` parecer um código de tarefa (padrão tipo `ABC-123`), tratar como código de tarefa e localizar o PRD automaticamente (Passo 1).
- `--stack=<descrição>` e `--review-skill=<nome>`: ver secção acima.
- Se vazio ou ambíguo, perguntar ao utilizador (`AskUserQuestion` ou texto direto) se quer indicar o caminho do PRD ou o código da tarefa.

## Passo 1 — Localizar e ler o PRD

1. Se foi dado um caminho direto, ler esse ficheiro com `Read`. Se não existir, avisar e parar (não inventar um PRD).
2. Se foi dado um código de tarefa, localizar o PRD por esta ordem de prioridade (a mesma convenção partilhada com a skill `create-jira-prd`):
   1. Uma convenção já documentada no `CLAUDE.md` do repositório.
   2. Uma pasta de specs já existente (`Glob` por `**/PRD.md`, `**/*.specs/**`, `docs/prd/**`, etc., filtrando pelo código da tarefa).
   3. Por omissão, `.specs/tasks/<CODIGO>/PRD.md`.
   - Se encontrar mais do que um candidato plausível, perguntar ao utilizador qual usar.
   - Se não encontrar nenhum, informar o utilizador e perguntar se quer indicar o caminho manualmente ou gerar o PRD primeiro com `/create-jira-prd` — não continuar sem PRD.
3. Ler o PRD por completo. Confirmar que tem, no mínimo, uma secção de critérios de aceitação e uma secção de solução técnica proposta — se o PRD estiver claramente incompleto para estes efeitos, avisar o utilizador antes de continuar.

## Passo 2 — Reunir contexto adicional e confirmar o perfil do repositório

1. Ler os `CLAUDE.md` relevantes (raiz do repositório e o mais próximo da funcionalidade, ex. o do frontend) para confirmar as convenções da equipa — não assumir que o PRD já capturou tudo, o código pode ter avançado desde que o PRD foi escrito.
2. Ter em conta as memórias já carregadas no contexto (`MEMORY.md` e ficheiros de memória associados) sobre boas práticas e convenções já confirmadas pela equipa neste repositório — usar isso para descrever as tarefas de acordo com o que já está estabelecido, em vez de reinventar padrões.
3. Validar rapidamente (via `Glob`/`Grep`, não uma exploração exaustiva) que os principais caminhos de ficheiro referidos no PRD (secção "Estado atual do código") ainda existem e não mudaram de forma que invalide o plano. Se algo relevante mudou desde que o PRD foi escrito, assinalar isso no PLAN em vez de silenciosamente ignorar a divergência.
4. Confirmar a secção "Branches" do PRD (branch de origem, branch de trabalho, branch de destino do PR). Se o PRD não tiver essa secção, perguntar ao utilizador antes de continuar — o plano depende de saber em que branch as tarefas vão ser executadas.
5. **Confirmar o perfil de arquitetura** que vai orientar o Passo 3:
   - Se `--stack=<descrição>` foi passado, usar essa descrição diretamente.
   - Caso contrário, verificar rapidamente se o repositório corresponde ao perfil por omissão (backend .NET com pastas de Contracts/Handlers/Controllers em padrão Mediator; frontend Vue sem framework de testes configurado — sem script `test` relevante no `package.json`). Se corresponder, seguir o modelo por omissão do Passo 3 sem mais perguntas.
   - Se **não** corresponder claramente (stack diferente, arquitetura em camadas diferente, frontend com testes automatizados configurados), não forçar o modelo por omissão — derivar as categorias equivalentes a partir da estrutura real encontrada (pastas, camadas, ferramentas de build/teste presentes no `package.json`/ficheiros de projeto) e documentar essa adaptação no cabeçalho do `PLAN.md`.

## Passo 3 — Decompor o PRD em tarefas

Quebrar a "Solução técnica proposta" (e as restantes secções relevantes) do PRD em tarefas atómicas e verificáveis. As categorias abaixo são o **modelo por omissão** para o perfil de repositório confirmado no Passo 2 (monorepo .NET em padrão Mediator + Vue); se o Passo 2 identificou uma arquitetura diferente ou `--stack` foi fornecido, adaptar os nomes/fronteiras das categorias à realidade do repositório em vez de forçar estes nomes:

- **Backend — contratos**: novos tipos de request/response na camada de contratos do backend (queries/commands e respetivos resultados).
- **Backend — schema**: só incluir esta categoria se o PRD explicitamente pedir alterações a entidades de dados ou uma nova migration. **Nunca inventar uma tarefa de migration que o PRD não pediu** — se o PRD tiver uma nota tipo "impacto no schema: nenhum", respeitar isso e não criar essa tarefa.
- **Backend — handler/query**: implementação da lógica de negócio (handlers, joins, agregações).
- **Backend — controller/endpoint**: novo(s) endpoint(s), mapeamentos entre camadas.
- **Backend — testes**: só incluir esta categoria se o utilizador pedir testes automatizados para esta tarefa (por omissão, perguntar — ver nota abaixo). Quando incluída: seguir a convenção de testes já estabelecida no repositório (framework, se usa infraestrutura real ou mocks — respeitar o que já está em uso, não impor uma preferência).
- **Frontend — cliente API**: regenerar/atualizar o cliente TypeScript a partir da definição da API (depende do endpoint backend estar pronto/estável), se o repositório usar geração automática de cliente.
- **Frontend — router/menu**: novas rotas, route-builders, entradas de menu, se aplicável à estrutura do frontend.
- **Frontend — componentes/views**: novos componentes de UI, ViewModels locais, funções de mapeamento.
- **Qualidade — build**: comandos de build/lint/type-check do repositório (compilação e análise estática — não são testes).
- **Qualidade — testes**: incluir testes automatizados de frontend **apenas se o repositório já tiver um framework de testes de frontend configurado** (script `test` real no `package.json`, não apenas `lint`/`type-check`). Se não tiver, a validação de frontend é sempre o plano de testes manuais do PRD — não gerar uma tarefa de "testes automatizados de frontend" para um repositório que não os suporta. Para o backend, incluir os testes automatizados nesta categoria apenas se a categoria "Backend — testes" acima foi incluída.
- **Qualidade — code review**: invocar a skill de review resolvida (Passo 4) sobre o diff resultante.

**Nota sobre testes automatizados:** por omissão, perguntar ao utilizador (`AskUserQuestion`) se quer testes automatizados de backend para esta tarefa, antes de os incluir no plano — não assumir que sim. Se o utilizador já tiver dito explicitamente que não quer (nesta conversa ou em instrução anterior), não perguntar de novo: omitir a categoria "Backend — testes" e ir direto para o plano de testes manuais do PRD como única forma de validação.

Para cada tarefa, registar:
- **ID** curto (ex.: `T1`, `T2`, ...).
- **Título** e **descrição** objetiva (o suficiente para outra sessão/agente a executar sem voltar a ler o PRD inteiro).
- **Ficheiros** a criar/alterar (caminhos concretos, retirados da secção técnica do PRD).
- **Depende de**: lista de IDs de tarefas que têm de terminar antes.
- **Critério de conclusão**: como se verifica que a tarefa está feita (ex.: "endpoint responde 200 com o payload X", "build sem erros", "todos os testes da secção Y passam").

## Passo 4 — Ordenar, identificar paralelização e resolver a skill de review

1. Fazer a ordenação topológica das tarefas pelas suas dependências.
2. Agrupar as tarefas sem dependências entre si na mesma "onda"/fase — essas podem ser atribuídas a agentes diferentes em paralelo.
3. Padrão típico de ondas para uma feature backend+frontend sob o perfil por omissão (adaptar às fases reais quando o Passo 2 identificou uma arquitetura diferente):
   - **Fase 0 — Setup**: confirmar/criar a branch de trabalho a partir da branch de origem (secção "Branches" do PRD).
   - **Fase 1 (paralelo)**: contratos backend + scaffolding de frontend que não depende de tipos gerados (estrutura de rotas, esqueleto dos componentes com um tipo local provisório).
   - **Fase 2**: implementação do(s) handler(s) e do(s) endpoint(s) (depende da Fase 1 backend).
   - **Fase 3**: regenerar o cliente API (depende da Fase 2 estar a compilar/expor o contrato), se aplicável.
   - **Fase 4 (paralelo)**: ligar os componentes frontend ao cliente API real + (se pedidos) escrever testes de integração backend — são independentes entre si.
   - **Fase 5 — Build**: comandos de build/type-check/lint do repositório (gate sequencial, só depois de todas as fases de implementação).
   - **Fase 6 — Testes**: testes automatizados de backend só se existirem nesta tarefa; o plano de testes manuais do PRD cobre sempre o que não tiver testes automatizados configurados.
   - **Fase 7 — Code review**: invocar a skill de review resolvida abaixo sobre o diff (gate sequencial, só depois de build+testes passarem).
4. **Resolver a skill de code review** a usar na Fase 7:
   - Se `--review-skill=<nome>` foi passado, usar essa.
   - Caso contrário, por omissão `dotnet-vue-review` — mas só se o Passo 2 confirmou que o repositório corresponde a esse perfil (.NET + Vue). Se o repositório for de outra stack e nenhum `--review-skill` foi indicado, usar a skill genérica `/code-review` e assinalar essa escolha no `PLAN.md`.
5. **Atenção a conflitos de escrita**: se alguma tarefa altera uma migration de base de dados ou um ficheiro muito partilhado (ex.: o ponto de entrada da aplicação, o contexto de dados central), essa tarefa não deve ser paralelizada com outra que toque no mesmo ficheiro — marcar essa dependência explicitamente mesmo que, à partida, parecessem independentes.
6. Se a execução em paralelo for feita por múltiplos agentes (`Agent` tool) no mesmo repositório, recomendar isolamento por `isolation: "worktree"` para evitar que dois agentes editem os mesmos ficheiros ao mesmo tempo na mesma árvore de trabalho — registar essa recomendação no PLAN.

## Passo 5 — Escrever o `PLAN.md`

Escrever no mesmo diretório do PRD (ex.: `.specs/tasks/<CODIGO>/PLAN.md`). Se já existir um `PLAN.md` nessa pasta, avisar o utilizador e perguntar se deve ser substituído antes de o sobrescrever.

Estrutura mínima do ficheiro:

1. **Cabeçalho** — referência ao PRD de origem (caminho/link), branches (reaproveitar a secção "Branches" do PRD), data de geração do plano, e o perfil de arquitetura assumido (por omissão ou via `--stack`/detetado no Passo 2) — para que quem ler o plano depois saiba que pressupostos foram usados.
2. **Objetivo** — 1-2 linhas resumindo o objetivo do PRD.
3. **Visão geral das fases** — tabela ou lista das ondas de execução (Passo 4), indicando claramente quais tarefas em cada fase podem correr em paralelo e em que agente/área (Backend/Frontend/Geral).
4. **Tarefas detalhadas** — uma entrada por tarefa (ID, título, descrição, ficheiros, depende-de, critério de conclusão), agrupadas por fase.
5. **Portões de qualidade** — secção dedicada e explícita a:
   - Build (comandos exatos deste repositório).
   - Testes: testes automatizados apenas onde o repositório já os suporta (Passo 3); caso contrário, a validação é o plano de testes manuais transcrito/referenciado do PRD.
   - Code review (a skill resolvida no Passo 4, sobre o diff final, antes de qualquer commit/PR).
6. **Cobertura dos critérios de aceitação** — tabela ligando cada critério de aceitação do PRD às tarefas que o cobrem, para garantir que nada fica por implementar.
7. **Riscos/notas finais** — dependências externas (ex.: outra tarefa/pessoa que a implementação depende), suposições feitas ao planear (incluindo o perfil de arquitetura assumido).

Escrever no idioma do PRD/repositório.

## Passo 6 — Resumir ao utilizador

Antes de perguntar sobre execução, apresentar um resumo curto (poucas linhas): onde ficou o `PLAN.md`, quantas tarefas/fases tem, quais fases são paralelizáveis, e o perfil de arquitetura/skill de review assumidos.

## Passo 7 — Perguntar se o plano deve ser executado

Perguntar sempre, via `AskUserQuestion`, se o utilizador quer que o plano seja executado agora. Nunca assumir que sim. Opções sugeridas:
- Executar o plano agora (a implementação arranca seguindo as fases do `PLAN.md`).
- Só guardar o plano por agora, sem implementar.
- Rever/ajustar o plano antes de decidir.

Se o utilizador confirmar a execução:
1. Garantir que o trabalho decorre na branch de trabalho correta (criar a partir da branch de origem, se ainda não existir — confirmar com o utilizador antes de criar branches).
2. Usar `TodoWrite` para acompanhar o progresso pelas tarefas do plano.
3. Para tarefas da mesma fase marcadas como paralelizáveis, considerar `Agent` (com `isolation: "worktree"` quando fizer sentido) para as executar em simultâneo; para tarefas sequenciais/pequenas, implementar diretamente.
4. Respeitar sempre as boas práticas da tecnologia em causa e as convenções já confirmadas nos `CLAUDE.md`/memória — não introduzir padrões novos sem necessidade.
5. Ao fim das fases de implementação, correr os portões de qualidade pela ordem do plano: build → testes → skill de code review resolvida no Passo 4 (invocar via `Skill`, não reimplementar a lógica de review aqui).
6. Não fazer commit/push nem abrir PR sem pedido explícito do utilizador — isso é sempre uma ação à parte (ex.: skill `commit-and-sync`), mesmo depois de a implementação estar concluída.

Se o utilizador não quiser executar, terminar a skill ali — o `PLAN.md` fica disponível para retomar mais tarde.
