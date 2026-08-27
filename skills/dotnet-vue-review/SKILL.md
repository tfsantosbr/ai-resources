---
name: dotnet-vue-review
description: Code review de um monorepo com backend .NET e frontend Vue 3 — combina as convenções da empresa (lidas dos ficheiros CLAUDE.md, global e do projeto) com as melhores práticas atuais de .NET/EF Core e Vue/TypeScript pesquisadas online. No final lista as alterações propostas e pergunta ao utilizador quais aplicar antes de mexer em código.
argument-hint: [source-branch] [target-branch] | pr <id> | ficheiro(s)...
allowed-tools: [Read, Glob, Grep, Bash, PowerShell, Edit, Write, WebSearch, WebFetch, AskUserQuestion, TodoWrite]
---

# dotnet-vue-review

Revisão de código para monorepos com backend .NET (ASP.NET Core / EF Core) e frontend Vue 3 + TypeScript. É uma skill **genérica**: não assume um projeto, repositório ou organização específicos — descobre a estrutura e as convenções do repositório em que é invocada.

Esta skill nunca aplica alterações sem antes as listar e obter confirmação explícita do utilizador (Passo 8).

## Argumentos

O utilizador invocou com: $ARGUMENTS

A revisão compara duas branches: a **source** (onde as alterações foram feitas) e a **target** (a branch contra a qual essas alterações serão integradas). Interpretar:

- Vazio → source = branch atual do repositório (Passo 3); target = por enviar, logo perguntar ao utilizador antes de prosseguir (ver Passo 3).
- Um único nome de branch (ex.: `main`, `develop`) → tratar como **target**; source = branch atual do repositório.
- Dois nomes de branch (ex.: `feat/xyz main`) → o primeiro é a **source**, o segundo é a **target**.
- `pr <id>` → se existir uma ferramenta MCP do Azure DevOps (ou equivalente GitHub/GitLab) ligada, buscar o diff dessa PR (a PR já define source e target); caso contrário avisar o utilizador que precisa de indicar as branches ou ficheiros.
- Um ou mais caminhos de ficheiro/pasta → limitar a revisão a esses caminhos (ignora a deteção de diff e as branches source/target).

## Passo 1 — Mapear a estrutura do monorepo

Não presumir nomes de pastas fixos. Descobrir:

- Soluções/projetos .NET: `**/*.sln`, `**/*.csproj`.
- Raiz(es) do frontend: pastas com `package.json` que dependam de `vue` (procurar `"vue":` no `package.json` via Grep).
- Ficheiros `CLAUDE.md` em todo o repositório (`**/CLAUDE.md`) — normalmente há um na raiz e um dentro da pasta do frontend, mas pode haver mais.

Se só existir backend ou só existir frontend nas alterações em revisão, seguir apenas os passos aplicáveis (Passo 5 ou Passo 6) — não forçar comentários sobre a stack que não foi tocada.

## Passo 2 — Reunir as convenções da empresa

Ler, por esta ordem de prioridade (do mais para o menos específico):

1. `CLAUDE.md` na pasta do frontend (ou mais próximo dos ficheiros em revisão).
2. `CLAUDE.md` na raiz do repositório.
3. `CLAUDE.md` global do utilizador (`~/.claude/CLAUDE.md`).

Extrair para uma checklist mental as regras **concretas e verificáveis** (não intenções vagas). Exemplos do tipo de regra a extrair — mas a lista real depende sempre do que os CLAUDE.md efetivamente disserem neste repositório, não desta lista:

- EF Core: uso de `.AsNoTracking()`, proibição de navigation properties/`HasOne`/`HasMany` implícitas, padrão de subquery antes de left join.
- Handlers/Mediator: não injetar `ILogger` sem pedido explícito.
- Controllers: formatação de parâmetros de domínio vs. metadados.
- Riok.Mapperly: uso de `[Mapper]`/`static partial`, type aliases C# 12 em vez de alias de namespace.
- Vue: `watchDebounced` em vez de `watch` + `setTimeout`, `useExecute()`/`useApiClient()`, regras de `DataTable` (nunca `v-for` em `<Column>`), contrato de `Dialog` (fetch próprio, `v-model:visible` via computed getter/setter), Tailwind vs. `style=`, `base-text-color`, ViewModel local + `toViewModel`.

Se um CLAUDE.md contradisser outro, o mais específico ao repositório/pasta vence sobre o global.

## Passo 3 — Determinar o âmbito da revisão

Se o argumento não especificou ficheiros nem `pr <id>`:

1. **Source branch**: se não foi enviada nos argumentos, usar a branch atual (`git branch --show-current`).
2. **Target branch**: se não foi enviada nos argumentos, **perguntar ao utilizador** com `AskUserQuestion` antes de prosseguir (sugerir como opções a branch base detetada por `git symbolic-ref refs/remotes/origin/HEAD`, mais `main`/`master` se existirem localmente, e uma opção "Other" para o utilizador indicar outra branch). Não assumir uma branch target por omissão — este passo é bloqueante.
3. Validar que ambas as branches existem (`git rev-parse --verify <branch>` local ou `origin/<branch>`); se alguma não existir, avisar o utilizador e parar.
4. `git diff <target>...<source> --name-only` (diff a partir do merge-base) para listar apenas os ficheiros alterados na source desde que divergiu da target.
5. Se não houver diferenças, informar o utilizador e parar — não há nada para rever.

Separar os ficheiros alterados em dois grupos: backend (`*.cs`) e frontend (`*.vue`, `*.ts`, `*.css`). Ignorar ficheiros gerados automaticamente (ex.: `apiClient/index.ts`, migrations do EF Core geradas) — assinalar a sua existência mas não os revisar linha a linha.

## Passo 4 — Pesquisar as melhores práticas atuais

O conhecimento interno sobre versões específicas de frameworks fica desatualizado. Antes de sugerir uma "boa prática" que não esteja explicitamente coberta por um CLAUDE.md, confirmar com pesquisa (`WebSearch`/`WebFetch`) quando o padrão em causa for:

- Sensível à versão (ex.: comportamento do EF Core 8, minimal APIs vs. controllers no ASP.NET Core 8, Composition API vs Options API no Vue 3.5+).
- Controverso ou com múltiplas escolas de pensamento (ex.: uso de `record` vs `class`, `ref` vs `reactive`).
- Relacionado com uma biblioteca de terceiros usada no projeto (ex.: PrimeVue, Mapperly, MediatR/SimpleSoft.Mediator, `@vueuse/core`) — verificar a documentação oficial atual em vez de assumir a API de memória.

Pesquisar apenas o necessário para as tecnologias/padrões realmente tocados pelo diff — não pesquisar temas fora do âmbito da revisão, para não desperdiçar tempo.

**Ordem de prioridade quando há conflito entre fontes:**

1. Regra explícita num `CLAUDE.md` do repositório/pasta específica.
2. Regra explícita no `CLAUDE.md` global do utilizador.
3. Padrão já estabelecido noutro sítio do mesmo módulo/pasta (procurar código semelhante com Grep antes de sugerir algo diferente do que já existe).
4. Boa prática oficial atual, confirmada por pesquisa.
5. Boa prática geral da comunidade, sem confirmação por pesquisa (usar com menos confiança, marcar como tal).

## Passo 5 — Rever o backend (.NET)

Para cada ficheiro `.cs` alterado, verificar contra a checklist do Passo 2 e, adicionalmente, contra práticas gerais de qualidade backend:

- **EF Core / queries**: tracking desnecessário, N+1, joins que filtram o lado errado, uso correto de `IQueryable` vs. materialização prematura (`.ToList()` cedo demais).
- **Camadas/arquitetura**: se o repositório seguir um fluxo em camadas (ex.: Controller → Contracts → Handler → Database), esse fluxo não deve ser saltado; um controller não deve conter lógica de negócio nem aceder à `DbContext` diretamente.
- **Mediator/Handlers**: handlers de leitura não alteram estado; commands/queries devem herdar das bases corretas do padrão já estabelecido no repositório.
- **Nulabilidade e tratamento de erros**: coerente com as flags `Nullable`/warnings-as-errors já configuradas no projeto — não introduzir `!` desnecessários nem suprimir avisos sem motivo.
- **Segurança**: SQL/queries interpoladas com input do utilizador, exposição de dados sensíveis em DTOs, falta de validação em endpoints.
- **Mapperly** (se usado no repositório): mapeamentos manuais que deveriam usar `[Mapper]`, colisões de nome de namespace/tipo resolvidas com alias de namespace em vez de type alias C# 12.
- **Rotas/autorização**: convenções já estabelecidas no repositório para prefixos de rota, nomes de policy/role, e qualquer bypass indevido de permissões elevadas.

## Passo 6 — Rever o frontend (Vue)

Para cada ficheiro `.vue`/`.ts` alterado:

- **Composables**: debounce manual em vez de `watchDebounced`; chamadas API fora dos composables/wrappers já estabelecidos no repositório; tratamento de erro duplicado que já é coberto centralmente.
- **PrimeVue DataTable**: colunas geradas com `v-for` em vez de declaradas individualmente.
- **PrimeVue Dialog**: fetch feito no componente pai em vez de dentro da própria dialog; ausência de spinner interno; `v-model:visible` sem o padrão computed getter/setter.
- **Estilos**: `style=` inline onde uma classe Tailwind resolveria; classes de cor que contradizem a convenção do repositório para texto/ícones.
- **Arquitetura de componente**: tipos do cliente API a vazar para o template ou para `ref`s fora da função de mapeamento; interfaces/tipos locais não colocados na posição convencionada.
- **Reatividade/TypeScript geral**: desestruturação que quebra reatividade, uso de `any`, `key` ausente/instável em `v-for`, tipagem fraca em props/emits.
- **Router/Store**: guards `beforeEnter` que não usam a store de autenticação corretamente; novas permissões sem a entrada correspondente na store/enum de roles.

## Passo 7 — Consistência cross-stack

- Contrato de API: mudanças nos contratos backend refletidas no cliente API gerado (nunca editado à mão) e nos componentes que o consomem.
- Strings visíveis ao utilizador consistentes em idioma e tom com o resto da aplicação.
- Nomes de permissões/roles coerentes entre backend e frontend.

## Passo 8 — Listar as alterações propostas e perguntar ao utilizador

Não aplicar nada ainda. Apresentar a lista completa de achados como texto numerado, agrupado por ficheiro, cada item com:

- Categoria: 🔴 Bug/Correção · 🟠 Violação de convenção (citar o CLAUDE.md e a regra exata) · 🟡 Boa prática (citar a fonte, se veio de pesquisa) · 🔵 Nito/estilo opcional
- Ficheiro:linha
- Descrição curta do problema
- Sugestão concreta (snippet antes/depois quando útil)

Excluir da lista (para não gerar ruído):
- Problemas que um linter/compilador/build já apanha (erros de tipo, imports em falta, formatação).
- Nitpicks que um engenheiro sénior não levantaria.
- Alterações em linhas que não fazem parte do diff em revisão.
- Regras do CLAUDE.md explicitamente desativadas no código (ex.: comentário de lint-ignore com justificação).

Depois de mostrar a lista completa, usar `AskUserQuestion` para confirmar o que aplicar:

> "Estas são as alterações propostas pela revisão. Quais devo aplicar?"

Opções sugeridas (a primeira como recomendada apenas se não houver itens 🔴):
- Aplicar todas as sugeridas
- Aplicar apenas as críticas (🔴 Bug/Correção e 🟠 Violação de convenção)
- Escolher manualmente (o utilizador indica os números da lista via "Other")
- Não aplicar nenhuma — ficar só pela revisão

**Não avançar para o Passo 9 sem esta confirmação.**

## Passo 9 — Aplicar as alterações selecionadas

Aplicar apenas os itens confirmados, um a um, com `Edit`/`Write`. Para cada um, mostrar um resumo antes/depois breve.

Depois de aplicar alterações de backend, correr `dotnet build --no-restore` no projeto afetado e corrigir erros de compilação introduzidos. Depois de aplicar alterações de frontend, correr `npm run type-check` (ou `npm run lint` se só houve mudanças de estilo/lint) na pasta do frontend. Só correr o que for rápido e relevante ao que foi alterado — não correr a suite completa de testes de integração automaticamente.

## Passo 10 — Resumo final

Listar:
- O que foi aplicado (ficheiro + alteração).
- O que ficou por aplicar (itens não selecionados), para o utilizador poder retomar mais tarde.
- Quaisquer avisos de build/lint que tenham ficado por resolver.

Não fazer commit automaticamente — isso só deve acontecer se o utilizador pedir explicitamente.
