---
name: commit-and-sync
description: Cria um commit Git seguindo o padrão Conventional Commits (type(scope): descrição), depois sincroniza com o remoto — pull para integrar alterações de outros, e push do commit criado. Nunca reescreve histórico já publicado sem confirmação explícita, e não adiciona o rodapé "Co-Authored-By: Claude" a menos que pedido.
argument-hint: [mensagem opcional | --amend]
allowed-tools: [Bash, PowerShell, Read, Grep, AskUserQuestion]
---

# commit-and-sync

Cria um commit seguindo o padrão [Conventional Commits](https://www.conventionalcommits.org/): `tipo(âmbito opcional): descrição`, e depois sincroniza a branch atual com o remoto (`pull` + `push`).

Só avançar se o utilizador pediu explicitamente para fazer commit — a invocação desta skill já conta como esse pedido, e implica também sincronizar com o remoto (pull + push fazem parte do fluxo normal desta skill, não é preciso pedir cada um separadamente). Nunca correr esta skill de forma proativa no meio de outra tarefa.

Esta skill é genérica: não assume um repositório, projeto ou organização específicos. Idioma da mensagem, referência de tarefa (se aplicável) e convenção de scope são sempre inferidos do próprio repositório em que a skill corre (Passo 1), nunca fixos.

## Argumentos

O utilizador invocou com: $ARGUMENTS

Interpretar:
- Vazio → gerar a mensagem automaticamente a partir do diff.
- Texto livre → usar como conteúdo/orientação para a descrição, mas ainda assim formatar como Conventional Commit (não assumir que o utilizador já formatou corretamente).
- `--amend` → alterar o último commit em vez de criar um novo (ver Passo 7).

## Passo 1 — Reunir contexto

Correr em paralelo:
- `git status` (nunca `-uall`)
- `git diff` (unstaged) e `git diff --staged` (staged)
- `git log --oneline -10` — para confirmar se o repositório já segue Conventional Commits e para replicar o tom/idioma das mensagens anteriores (o idioma predominante do histórico deste repositório — não assumir um idioma fixo entre projetos diferentes).
- `git branch --show-current` e `git status -sb` — para detetar a branch atual, se tem upstream configurado, e uma eventual referência de tarefa no nome (ex.: `ABC-123`), útil para o rodapé `Refs:`.

Se não houver alterações staged nem unstaged, informar o utilizador e parar — não há nada para sincronizar por esta via (ainda assim, se a branch estiver atrasada em relação ao remoto, pode fazer sentido só perguntar se o utilizador quer um pull isolado).

## Passo 2 — Decidir o que entra no commit

- Nunca usar `git add -A` ou `git add .`. Listar os ficheiros modificados/untracked relevantes e adicioná-los por nome.
- Se houver ficheiros staged e outros só modificados (unstaged) que pareçam pertencer à mesma alteração lógica, perguntar ao utilizador se devem ser incluídos — não presumir.
- Se as alterações misturarem claramente mais do que uma preocupação lógica (ex.: uma funcionalidade nova + uma correção de bug não relacionada), sugerir dividir em commits separados antes de prosseguir (`AskUserQuestion`): "Continuar num único commit" vs. "Dividir em N commits" (Conventional Commits funciona melhor com commits atómicos).
- Nunca incluir ficheiros que pareçam conter segredos (`.env`, `credentials.json`, chaves privadas) sem confirmar primeiro com o utilizador — avisar se detetados.

## Passo 3 — Inferir o tipo (Conventional Commits)

Com base no diff, escolher um `type`:

| type | quando usar |
|---|---|
| `feat` | nova funcionalidade visível para o utilizador/consumidor da API |
| `fix` | correção de um bug |
| `refactor` | reestruturação de código sem alterar comportamento externo |
| `perf` | melhoria de performance |
| `docs` | apenas documentação (README, comentários de documentação, ficheiros `.md`) |
| `style` | formatação pura, sem alteração de lógica |
| `test` | adição ou correção de testes |
| `build` | sistema de build, dependências, scripts de empacotamento |
| `ci` | configuração de pipelines/CI |
| `chore` | manutenção que não se encaixa nas anteriores (config, tooling) |
| `revert` | reverte um commit anterior |

Se o diff tocar simultaneamente em `src/` (produção) e testes/docs, o `type` reflete a alteração principal (normalmente `feat` ou `fix`), não `test`/`docs`.

## Passo 4 — Inferir o âmbito (scope)

Opcional, mas preferir incluir quando há um módulo/área claro:
- Derivar de pastas de domínio do próprio repositório, do nome do projeto/pacote alterado, ou da área do frontend (`views/...`).
- Manter curto (1–2 palavras, kebab-case).
- Se o diff tocar em múltiplas áreas sem uma unificadora clara, omitir o âmbito em vez de forçar um genérico como `geral`.

## Passo 5 — Redigir a mensagem

Formato:

```
tipo(âmbito): descrição curta, foco no porquê, não no o quê

Corpo opcional com mais contexto — só se a descrição curta não bastar
para explicar a motivação da alteração. Não repetir o que o diff já
mostra linha a linha.

Refs: ABC-123
```

Regras:
- Cabeçalho (`tipo(âmbito): descrição`) até ~72 caracteres, no imperativo, sem ponto final.
- Descrição no idioma predominante do histórico do repositório (Passo 1) — o `type` mantém-se sempre em inglês (`feat`, `fix`, etc., são tokens fixos do Conventional Commits, não se traduzem).
- Se a alteração for *breaking* (quebra compatibilidade de API pública/contrato), usar `tipo(âmbito)!:` no cabeçalho e acrescentar um parágrafo `BREAKING CHANGE: <explicação>` no rodapé.
- `Refs: <TICKET>` no rodapé apenas se houver uma referência de tarefa clara (branch ou pedido do utilizador) — não inventar uma.
- **Não adicionar `Co-Authored-By: Claude` (nem variantes)** a menos que o utilizador peça explicitamente nesta invocação. Isto diverge da prática por omissão do Claude Code por preferência deste utilizador — se um repositório específico pedir o contrário, essa instrução local (ex.: `CLAUDE.md` do projeto) prevalece.

## Passo 6 — Criar o commit

Usar sempre um heredoc para preservar a formatação:

```bash
git add <ficheiros específicos>
git commit -m "$(cat <<'EOF'
tipo(âmbito): descrição

corpo opcional
EOF
)"
```

Nunca usar `--no-verify` ou `-c commit.gpgsign=false`. Se o pre-commit hook (ex.: husky/lint-staged) falhar:
1. Ler o erro e corrigir a causa raiz.
2. Re-adicionar os ficheiros corrigidos.
3. Criar um **novo** commit — nunca `--amend` para "consertar" um commit que na verdade nunca chegou a ser criado por falha do hook.

Se o hook só reformatar ficheiros (prettier/eslint --fix) sem falhar, isso é esperado — o commit final já inclui essas alterações.

Depois, confirmar com `git log -1`.

## Passo 7 — `--amend` (só se pedido explicitamente)

Só alterar o último commit se o utilizador pedir explicitamente (`--amend`, "muda a mensagem do último commit", "corrige o último commit"). Antes de o fazer:

1. Verificar se o commit já foi publicado: `git status -sb` (se aparecer `...origin/<branch>` e o commit atual já lá estiver, está publicado).
2. Se **não** estiver publicado, `git commit --amend` é seguro — aplicar diretamente.
3. Se **já estiver publicado**, o amend vai reescrever o histórico remoto. Fazer o amend localmente, mas isso implica que o Passo 9 (push) terá de ser `--force`/`--force-with-lease` — não avançar para esse push sem antes perguntar explicitamente ao utilizador, mesmo esta skill fazendo push por omissão. Reescrever histórico partilhado é sempre confirmado à parte.

## Passo 8 — Sincronizar com o remoto: pull

Depois do commit criado (ou do amend confirmado):

1. `git fetch origin` (ou remoto equivalente) para saber o estado real do remoto sem alterar a working tree.
2. Comparar com `git status -sb` / `git rev-list --left-right --count HEAD...@{u}` para perceber se a branch local está atrás, à frente, ou divergiu do remoto.
3. Se a branch local não estiver atrás (só à frente, ou igual), avançar diretamente para o Passo 9 — não há nada para integrar.
4. Se estiver atrás ou tiver divergido, correr `git pull` (respeitando a estratégia já configurada no repositório/global — `git config pull.rebase` — sem forçar `--rebase` nem `--no-rebase` por cima de uma configuração existente).
5. Se o pull gerar conflitos:
   - Nunca resolver destrutivamente (`checkout --ours`/`--theirs` em massa, `reset --hard`) sem que o utilizador escolha.
   - Listar os ficheiros em conflito e parar, pedindo ao utilizador para indicar como resolver (ou resolver manualmente antes de continuar). Não prosseguir para o push com conflitos por resolver.

## Passo 9 — Sincronizar com o remoto: push

- Se a branch não tiver upstream configurado (primeiro push): `git push -u origin <branch>`.
- Caso contrário: `git push`.
- Só usar `--force`/`--force-with-lease` se houve um `--amend` sobre um commit já publicado (Passo 7) **e** o utilizador confirmou explicitamente essa operação nesta interação. Nunca forçar push para `main`/`master` sem avisar claramente os riscos primeiro, mesmo com confirmação.

## Passo 10 — Resumo

Mostrar o hash e a mensagem final do commit, o resultado do pull (nada a integrar / merge feito / conflitos pendentes) e o resultado do push. Se alguma alteração ficou de fora do commit (por decisão do Passo 2) ou algum conflito ficou por resolver, listar claramente o que ainda está pendente.
