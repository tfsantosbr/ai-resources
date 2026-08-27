# ai-resources

Recursos de AI como Skills, Comandos, Rules, etc., versionados para reutilização entre computadores, repositórios e projetos.

## Skills

Skills do Claude Code (`~/.claude/skills/<nome>/SKILL.md`), extraídas para aqui para terem histórico de versões e poderem ser reaproveitadas noutros projetos/organizações.

| Skill | Descrição | Dependências / âmbito |
|---|---|---|
| [commit-and-sync](skills/commit-and-sync/SKILL.md) | Commit em Conventional Commits + sincronização (pull/push) com o remoto. | Genérica — qualquer repositório Git. |
| [create-jira-prd](skills/create-jira-prd/SKILL.md) | Gera um PRD em Markdown a partir de uma tarefa do Jira e do estado atual do código. | Requer o MCP do Atlassian (Jira). Pasta do PRD e site Atlassian são detetados/configuráveis, não fixos. |
| [dotnet-vue-review](skills/dotnet-vue-review/SKILL.md) | Code review para monorepos .NET + Vue 3, cruzando `CLAUDE.md` com boas práticas atuais pesquisadas online. | Genérica para qualquer repositório .NET + Vue — descobre estrutura e convenções, não assume um projeto específico. |
| [fix-pr-comments](skills/fix-pr-comments/SKILL.md) | Corrige comentários ativos de uma PR do Azure DevOps e prepara respostas a perguntas dos revisores. | Requer Azure DevOps (MCP ou PAT). Idioma das respostas e convenção de "corrigido" (marcador, comentário, status) são configuráveis via argumentos (`--lang`, `--done-marker`, `--fix-comment`, `--fix-status`), com valores por omissão. |
| [plan-prd](skills/plan-prd/SKILL.md) | Transforma um PRD num plano de implementação (`PLAN.md`) com fases, dependências e paralelização. | Modelo de decomposição por omissão assume um monorepo .NET (padrão Mediator) + Vue sem testes automatizados de frontend — configurável via `--stack` e `--review-skill` quando o repositório for diferente. |

### Instalar/atualizar uma skill numa máquina

O Claude Code lê skills globais de `~/.claude/skills/<nome>/SKILL.md`. Para usar uma skill deste repositório numa máquina:

**Opção A — link simbólico (recomendado, mantém-se sincronizado com o repo):**

```powershell
New-Item -ItemType SymbolicLink -Path "$HOME\.claude\skills\commit-and-sync" -Target "C:\caminho\para\ai-resources\skills\commit-and-sync"
```

(pode ser necessário correr como administrador ou ativar o "Developer Mode" no Windows para criar symlinks sem privilégios elevados)

**Opção B — cópia manual:**

```powershell
Copy-Item -Recurse "C:\caminho\para\ai-resources\skills\commit-and-sync" "$HOME\.claude\skills\commit-and-sync"
```

Neste caso, é preciso repetir a cópia sempre que a skill for atualizada no repositório.

### Contribuir com uma nova skill

1. Desenvolver/afinar a skill normalmente em `~/.claude/skills/<nome>/SKILL.md`.
2. Copiar a pasta para `skills/<nome>/` neste repositório.
3. Rever se a skill assume algo específico de um repositório, projeto ou organização em particular (nomes de pastas fixos, convenções de idioma, nomes de classes concretos, etc.) — se assumir, extrair esse pressuposto como argumento/parâmetro configurável (`argument-hint`) com um valor por omissão sensato, em vez de deixá-lo hardcoded.
4. Fazer commit (`/commit-and-sync` ou manualmente) e atualizar a tabela acima.
