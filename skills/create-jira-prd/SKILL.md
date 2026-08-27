---
name: create-jira-prd
description: Pesquisa uma tarefa do Jira (e tarefas relacionadas/epic) via MCP do Atlassian, explora o código do repositório para perceber o estado atual, esclarece com o utilizador as regras de negócio em aberto, e escreve um PRD em Markdown. Esta skill APENAS gera o PRD — nunca implementa a tarefa nem altera código-fonte; a execução fica para um pedido explícito e separado, mais tarde.
argument-hint: <CODIGO-TAREFA> [--prd-path=<pasta>] (ex.: ABC-123)
allowed-tools: [Read, Glob, Grep, Bash, PowerShell, Write, WebSearch, WebFetch, AskUserQuestion, TodoWrite, Agent]
---

# create-jira-prd

Gera um PRD (Product Requirements Document) para uma tarefa do Jira, combinando o contexto de negócio do Jira com o estado atual do código. **Não implementa nada** — o resultado desta skill é sempre e apenas um ficheiro Markdown. A implementação da tarefa fica para um pedido explícito e separado do utilizador, noutro momento.

Esta skill assume apenas que o projeto usa **Jira** (via MCP Atlassian) como sistema de tarefas — não assume nenhum repositório, stack, organização ou convenção de pastas específica: a localização do PRD e o site Atlassian a usar são sempre detetados ou perguntados (Passos 1 e 5), nunca fixos.

Se, a meio desta skill, o utilizador pedir para "já ir implementando" ou "podes começar o código", recusar educadamente e lembrar que esta skill serve só para gerar o PRD — sugerir que a implementação seja pedida à parte depois de o PRD estar pronto.

## Argumentos

O utilizador invocou com: $ARGUMENTS

- Se vazio ou o código da tarefa não for reconhecível (padrão tipo `ABC-123`), perguntar qual é o código da tarefa antes de continuar.
- `--prd-path=<pasta>` (opcional) — força a pasta onde o PRD é escrito, sobrepondo-se à deteção automática do Passo 5.

## Passo 1 — Obter acesso ao Jira

1. Verificar se já existe uma memória de referência com o `cloudId`/URL do site Atlassian deste projeto (evita uma chamada desnecessária). Caso não exista:
   - Chamar `mcp__atlassian__getAccessibleAtlassianResources` para obter o `cloudId`.
   - Guardar essa informação como memória de tipo `reference` (site + cloudId), para reutilizar em invocações futuras desta skill neste repositório.
2. Se houver mais que um site/recurso acessível e não for óbvio qual usar, perguntar ao utilizador.

## Passo 2 — Obter a tarefa principal

Chamar `mcp__atlassian__getJiraIssue` com o `cloudId` e o código da tarefa, pedindo os campos relevantes (`summary`, `description`, `status`, `issuetype`, `parent`, `assignee`, `issuelinks`, `comment` se existirem comentários). Extrair:
- Título, descrição completa (pressupostos + critérios de aceitação, se existirem nesse formato).
- Epic/parent (para contexto do objetivo maior).
- Estado atual (para perceber se já está "Em andamento"/"Pronto" — não impede continuar, só dá contexto).

## Passo 3 — Determinar as branches de origem e destino

Todo PRD desta skill deve deixar explícito, logo no topo, o fluxo de branches da tarefa:

1. **Branch de origem (base)**: a branch já existente a partir da qual a branch de trabalho desta tarefa deve ser criada.
2. **Branch de trabalho**: o nome da branch a criar (ou já criada) onde a tarefa vai ser implementada.
3. **Branch de destino do PR**: a branch para onde o Pull Request desta tarefa deve apontar no final. Não assumir que é igual à branch de origem — repositórios diferentes podem ter fluxos de branching diferentes (trunk-based, sub-branches de feature/epic, gitflow, etc.) — confirmar sempre com o utilizador.

Como obter esta informação:
- Se o utilizador já a tiver indicado no pedido (ex.: "a branch X deve ser criada a partir de Y"), usar essa informação diretamente — não voltar a perguntar.
- Caso contrário, verificar `git branch --show-current` / `git status` para perceber a branch atual do working directory, e perguntar ao utilizador (`AskUserQuestion`) se essa é a branch de origem, a branch de trabalho, ou nenhuma das duas — não assumir isto silenciosamente, já que a tarefa pode estar a ser planeada a partir de uma branch diferente daquela onde será implementada.
- Confirmar a branch de destino do PR mesmo quando parecer óbvia, pois pode não ser assim em todos os repositórios.

Esta informação é obrigatória no cabeçalho do PRD (Passo 7).

## Passo 4 — Explorar tarefas relacionadas

Descrições de tarefas no Jira costumam referenciar outras tarefas via smartlinks (URLs `.../browse/ABC-123` embutidos no texto). Extrair esses códigos com regex, juntar ao `parent`/epic e a quaisquer `issuelinks`, e para cada um (até um limite razoável, ~6–8 tarefas, priorizando o epic e as ligações diretas na descrição) chamar `mcp__atlassian__getJiraIssue` (só `summary`, `description`, `status` — não é preciso `*all`).

Objetivo: reconstruir o contexto de negócio mais amplo (ex.: outra tarefa da mesma área que já define uma estrutura de tabela, um fluxo de estados, ou uma regra que a tarefa atual dá por adquirida sem repetir).

Se `getTeamworkGraphContext`/`getTeamworkGraphObject` estiverem disponíveis e a tarefa tiver relações não óbvias, considerar usá-los — mas não é obrigatório para o fluxo normal.

## Passo 5 — Explorar o código do repositório

Sem alterar nada:

1. Ler os `CLAUDE.md` relevantes (raiz do repositório e, se existir, o do frontend/pasta mais próxima da funcionalidade) para conhecer as convenções da equipa.
2. Se a exploração for ampla (procurar um ecrã, entidade, endpoint por nome ainda não confirmado), delegar a um agente `Explore` em vez de gastar o contexto principal com múltiplas buscas — pedir-lhe que reporte paths de ficheiro exatos, nomes de classes/componentes, e trechos relevantes, organizados por secção (backend/frontend).
3. Identificar:
   - Onde vive a funcionalidade hoje (ficheiros, camadas, padrões já estabelecidos a seguir).
   - Se algo já está implementado como placeholder (ex.: botão `disabled` à espera desta tarefa).
   - Gaps ou inconsistências que a tarefa vai expor (ex.: uma query que falta filtrar um caso que a nova regra de negócio precisa) — vale a pena assinalar no PRD mesmo que não peçam explicitamente.
4. Determinar a pasta onde o PRD vai ser escrito, por esta ordem de prioridade:
   1. Argumento `--prd-path=<pasta>`, se foi passado.
   2. Uma convenção já documentada no `CLAUDE.md` do repositório (ex.: uma secção "PRDs" ou "Specs").
   3. Uma pasta de specs já existente no repositório (`Glob` por `**/PRD.md`, `**/*.specs/**`, `docs/prd/**`, etc.) — reutilizar o padrão encontrado.
   4. Por omissão, `.specs/tasks/<CODIGO>/PRD.md` — só usar este valor por omissão se nenhuma das opções acima se aplicar.

## Passo 6 — Identificar decisões em aberto

Comparar o que a tarefa e as tarefas relacionadas já definem explicitamente contra o que exige uma decisão de implementação não derivável nem do Jira nem do código. Antes de perguntar ao utilizador, eliminar da lista tudo o que já está respondido por:
- Texto literal da tarefa (critérios de aceitação, pressupostos).
- Convenções explícitas nos `CLAUDE.md` (ex.: cor/ordem de botões numa confirmação, padrão de nomenclatura, etc.).
- Um padrão já estabelecido no mesmo módulo do código (encontrado no Passo 5).

Só perguntar (`AskUserQuestion`, no máximo ~3–4 perguntas, cada uma com opções concretas e uma recomendação marcada quando fizer sentido) sobre ambiguidades genuínas que mudam o desenho da solução — por exemplo: estratégia de remoção (soft vs. hard delete), texto exato de uma mensagem de feedback não especificada, convenção de endpoint quando o repositório ainda não tem precedente. Não perguntar sobre detalhes que são decisão de implementação de baixo risco e sem impacto de negócio (esses ficam para serem resolvidos com o compilador/testes durante a implementação, não aqui).

## Passo 7 — Escrever o PRD

Criar o ficheiro Markdown (pasta determinada no Passo 5) com, pelo menos, estas secções:

1. **Cabeçalho** — logo a seguir ao título, uma secção "Branches" com branch de origem/base, branch de trabalho a criar e branch de destino do PR (Passo 3); depois código da tarefa, link Jira, epic/parent, tarefas relacionadas usadas como contexto.
2. **Objetivo** — user story / motivação.
3. **Pressupostos** (se existirem na tarefa).
4. **Critérios de aceitação** — transcritos/organizados a partir do Jira.
5. **Decisões de implementação esclarecidas com o utilizador** — tabela decisão / escolha / justificação, só com o que foi de facto perguntado e respondido no Passo 6.
6. **Estado atual do código (levantamento)** — separado por backend/frontend (ou pela arquitetura do repositório em causa), com paths de ficheiro concretos e o que já existe vs. o que falta.
7. **Solução técnica proposta** — desenho concreto (nomes de classes/ficheiros a criar ou alterar, assinaturas, endpoints, componentes) suficientemente detalhado para outra pessoa (ou outra sessão) implementar sem ambiguidade — **mas sem o implementar aqui**.
8. **Fora de âmbito** — o que esta tarefa explicitamente não cobre.
9. **Plano de testes manuais** — passos para validar depois da implementação.

Escrever no idioma da tarefa/repositório (o idioma predominante detetado na descrição da tarefa e nos ficheiros do repositório).

## Passo 8 — Parar

Depois de o PRD estar escrito, terminar a skill. Não criar, editar, nem propor diffs de código-fonte, não correr builds, não fazer commit. Informar o utilizador:
- Onde ficou o PRD.
- Um resumo de 3–5 linhas do que ele cobre.
- Que a implementação fica para um pedido explícito e separado, quando o utilizador estiver pronto.
