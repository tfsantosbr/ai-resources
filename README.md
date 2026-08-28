# ai-resources

Recursos de AI como Skills, Comandos, Rules, etc., versionados para reutilização entre computadores, repositórios e projetos.

## Skills

Cada skill é uma pasta com um `SKILL.md` (frontmatter `name`/`description`, mais `argument-hint` e `allowed-tools` quando faz sentido). Este formato é lido tanto pelo **Claude Code** (`~/.claude/skills/<nome>/SKILL.md`) como pelo **Codex** (`$CODEX_HOME/skills/<nome>/SKILL.md`, por omissão `~/.codex/skills`) — os campos que uma das duas ferramentas não reconhece são simplesmente ignorados, por isso a mesma pasta serve para as duas sem manutenção separada.

| Skill | Descrição | Dependências / âmbito |
|---|---|---|
| [commit-and-sync](skills/commit-and-sync/SKILL.md) | Commit em Conventional Commits + sincronização (pull/push) com o remoto. | Genérica — qualquer repositório Git. |
| [create-jira-prd](skills/create-jira-prd/SKILL.md) | Gera um PRD em Markdown a partir de uma tarefa do Jira e do estado atual do código. | Requer o MCP do Atlassian (Jira). Pasta do PRD e site Atlassian são detetados/configuráveis, não fixos. |
| [dotnet-vue-review](skills/dotnet-vue-review/SKILL.md) | Code review para monorepos .NET + Vue 3, cruzando `CLAUDE.md`/`AGENTS.md` com boas práticas atuais pesquisadas online. | Genérica para qualquer repositório .NET + Vue — descobre estrutura e convenções, não assume um projeto específico. |
| [fix-pr-comments](skills/fix-pr-comments/SKILL.md) | Corrige comentários ativos de uma PR do Azure DevOps e prepara respostas a perguntas dos revisores. | Requer Azure DevOps (MCP ou PAT). Idioma das respostas e convenção de "corrigido" (marcador, comentário, status) são configuráveis via argumentos (`--lang`, `--done-marker`, `--fix-comment`, `--fix-status`), com valores por omissão. |
| [plan-prd](skills/plan-prd/SKILL.md) | Transforma um PRD num plano de implementação (`PLAN.md`) com fases, dependências e paralelização. | Modelo de decomposição por omissão assume um monorepo .NET (padrão Mediator) + Vue sem testes automatizados de frontend — configurável via `--stack` e `--review-skill` quando o repositório for diferente. |

### Instalar/atualizar uma skill numa máquina

A instalação é sempre por **cópia** — não usar links simbólicos. Um link fica frágil em máquinas sem "Developer Mode"/privilégios de administrador (necessários no Windows para criar symlinks) e um link partido falha em silêncio; a cópia funciona sempre da mesma forma em qualquer máquina e ferramenta.

Por ser cópia, uma alteração feita aqui só chega à instalação global depois de repetir o comando abaixo — não há sincronização automática.

**Claude Code** (`~/.claude/skills/<nome>/`):

```powershell
$source = "C:\caminho\para\ai-resources\skills"
$destination = "$HOME\.claude\skills"
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Get-ChildItem -Directory $source | ForEach-Object {
  Copy-Item -Recurse -Force $_.FullName (Join-Path $destination $_.Name)
}
```

```bash
source="/caminho/para/ai-resources/skills"
destination="$HOME/.claude/skills"
mkdir -p "$destination"
cp -r "$source"/* "$destination"/
```

**Codex** (`$CODEX_HOME/skills/<nome>/`, por omissão `~/.codex/skills`):

```powershell
$source = "C:\caminho\para\ai-resources\skills"
$destination = if ($env:CODEX_HOME) { "$env:CODEX_HOME\skills" } else { "$HOME\.codex\skills" }
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Get-ChildItem -Directory $source | ForEach-Object {
  Copy-Item -Recurse -Force $_.FullName (Join-Path $destination $_.Name)
}
```

```bash
source="/caminho/para/ai-resources/skills"
destination="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$destination"
cp -r "$source"/* "$destination"/
```

Para instalar nas duas ferramentas, basta correr os dois blocos relevantes ao sistema operativo em uso.

#### Diferenças de comportamento entre as duas ferramentas

O `SKILL.md` é o mesmo ficheiro para as duas, mas cada ferramenta invoca-o de forma diferente:

- **Claude Code** trata estas skills como comandos explícitos: `/nome-da-skill argumentos`, onde `argumentos` substitui `$ARGUMENTS` dentro da skill. `argument-hint` e `allowed-tools` só têm efeito aqui.
- **Codex** não tem esse mecanismo de substituição — descobre e aciona a skill automaticamente a partir da `description` (ou explicitamente com `$nome-da-skill` na mensagem), e o texto depois do nome é lido apenas como parte do pedido normal, não substitui `$ARGUMENTS`. Na prática, ao usar uma destas skills no Codex, descrever o que é preciso diretamente na mensagem em vez de depender da sintaxe posicional de argumentos.

Isto não impede a skill de funcionar nas duas ferramentas — só muda a forma de a invocar.

### Contribuir com uma nova skill

1. Desenvolver/afinar a skill normalmente na instalação global de uma das ferramentas (`~/.claude/skills/<nome>/SKILL.md` ou `~/.codex/skills/<nome>/SKILL.md`).
2. Copiar a pasta para `skills/<nome>/` neste repositório.
3. Rever se a skill assume algo específico de um repositório, projeto ou organização em particular (nomes de pastas fixos, convenções de idioma, nomes de classes concretos, etc.) — se assumir, extrair esse pressuposto como argumento/parâmetro configurável (`argument-hint`) com um valor por omissão sensato, em vez de deixá-lo hardcoded.
4. Ao referir ficheiros de convenções do projeto (ex.: `CLAUDE.md`), considerar também o equivalente `AGENTS.md` usado pelo Codex, para a skill continuar genérica nas duas ferramentas.
5. Fazer commit (`/commit-and-sync` ou manualmente) e atualizar a tabela acima.
