---
name: fix-pr-comments
description: Fix all active comments on an Azure DevOps PR — fetches threads via the Azure DevOps MCP server when available (falling back to the REST API / az cli otherwise), applies code changes, drafts replies to reviewer questions, and commits
argument-hint: <pr-id> [repository-name] [--lang=<idioma>] [--done-marker=<texto>] [--fix-comment=<texto>] [--fix-status=<status>]
allowed-tools: [Read, Edit, Write, Glob, Grep, Bash, PowerShell]
---

# fix-pr-comments

Fix all active review comments on an Azure DevOps pull request.

This skill assumes only that the target is an **Azure DevOps** repository — it does not assume any specific codebase, language, or organizational convention for how threads get marked "done". Those bits are configurable (Step 0) and default to values that match a common Portuguese-speaking-team convention, but override them per repository/organization as needed.

## Arguments

The user invoked this with: $ARGUMENTS

Parse arguments:
- First argument: PR ID (required)
- Second argument: repository name (optional — if omitted, detect from `git remote get-url origin`)
- `--lang=<idioma>` (optional): language for drafted replies to reviewer questions and for the fix confirmation comment. Default: detect from Step 0.
- `--done-marker=<texto>` (optional): the exact text (case-insensitive, trimmed) that, as the last non-system comment on a thread, means "already handled, skip it". Default: `feito`.
- `--fix-comment=<texto>` (optional): the comment posted on a thread after applying its fix. Default: `Corrigido`.
- `--fix-status=<status>` (optional): the thread status set after posting the fix comment (`Pending`, `Fixed`, `Closed`, ...). Default: `Pending` (this repo-family's convention is that the PR author sets threads to Pending after fixing, so the reviewer re-checks and closes them — confirm this matches the target repo before relying on it; if unsure, ask the user in Step 4).

## Step 0 — Determine conventions

Before fetching anything, resolve the four configurable values above:

1. If passed explicitly as arguments, use those verbatim.
2. Otherwise, try to infer from the repository itself:
   - `--lang`: check the language of recent commit messages (`git log --oneline -10`) and/or of existing PR thread comments fetched in Step 3.
   - `--done-marker` / `--fix-comment`: look at a few recent **resolved/pending** threads on this same repo (if reachable cheaply) for a recurring short comment the author leaves after fixing something — reuse it if found.
   - `--fix-status`: if unclear, surface it as a question to the user in Step 4 rather than guessing silently.
3. If nothing can be inferred, fall back to the defaults listed above and state clearly in the Step 4 summary which values are defaults vs. detected vs. user-supplied, so the user can correct them before anything is posted.

## Step 1 — Setup

Determine which data source to use for the rest of this skill: the **Azure DevOps MCP server** (preferred) or the **PAT + az cli / REST API** (fallback).

1. Check whether any `mcp__azure-devops__*` tools are listed as available in this session (they show up as deferred tools). If none are listed, skip straight to the fallback setup below.
2. If they are listed, confirm the MCP server is actually connected and authorized by making a cheap probe call, e.g. `mcp__azure-devops__core_list_projects` with `top: 1`. Load its schema via `ToolSearch` first if it hasn't been fetched yet.
   - If the call succeeds, use the **MCP path** for Steps 2–3 below.
   - If the call errors (no server configured, auth failure, timeout, etc.), fall back to the **CLI/REST path**.
3. Determine `project` and `repositoryId` (repository name) needed by the MCP tools:
   - Repository name: from the second argument, or detected from `git remote get-url origin` (last path segment before `.git`/`_git/`).
   - Project name: the path segment right before `_git` in the remote URL (e.g. `https://dev.azure.com/{org}/{project}/_git/{repo}`), or ask the user if it can't be inferred.

**Fallback setup (only if MCP is unavailable):**

Load the PAT from the environment:

```powershell
$env:AZURE_DEVOPS_EXT_PAT = [System.Environment]::GetEnvironmentVariable("AZURE_DEVOPS_EXT_PAT", "User")
```

Read the current Azure DevOps defaults:

```bash
az devops configure --list
```

If the repository name was not passed as an argument, detect it from the git remote URL:

```bash
git remote get-url origin
```

Extract the repository name from the URL (last segment before `.git` or end of URL).

## Step 2 — Fetch PR metadata

**MCP path:**

```
mcp__azure-devops__repo_pull_request({
  action: "get",
  repositoryId: <repo>,
  project: <project>,
  pullRequestId: <PR_ID>
})
```

**Fallback path:**

```powershell
az repos pr show --id <PR_ID> --detect false -o json
```

Show the PR title, author, and status to the user.

## Step 3 — Fetch all active comment threads

**MCP path:**

```
mcp__azure-devops__repo_pull_request_thread({
  action: "list",
  repositoryId: <repo>,
  project: <project>,
  pullRequestId: <PR_ID>,
  status: "Active",
  fullResponse: true
})
```

`fullResponse: true` is needed so each thread includes `threadContext.filePath` (used in Step 5) and the full comment list. If a thread's comments look truncated, call `mcp__azure-devops__repo_pull_request_thread` with `action: "list_comments"` and the `threadId` per thread to fill in the rest.

If the response is too large to fit inline (saved to a file instead), don't skim it — parse it programmatically (e.g. `node -e "..."`) to extract `id`, `status`, `threadContext.filePath`, and comment content for every thread, per the verification rule below.

**Fallback path:**

```powershell
$pat = $env:AZURE_DEVOPS_EXT_PAT
$b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))
$url = "https://dev.azure.com/{org}/{project}/_apis/git/repositories/{repo}/pullRequests/{prId}/threads?api-version=7.1"
$response = Invoke-RestMethod -Uri $url -Headers @{Authorization="Basic $b64"} -Method Get
```

**Never trust the `status: "Active"` request parameter as the sole filter** — it has been observed to still return threads whose actual `status` field is `Pending` (numeric `6`). Always re-check the `status` field on each returned thread object explicitly:

- Azure DevOps thread status codes: `0`=Unknown, `1`=Active, `2`=Fixed, `3`=WontFix, `4`=Closed, `5`=ByDesign, `6`=Pending.
- Keep only threads whose actual status is `Active` (`1`). Discard threads with any other status — in particular discard `Pending` (`6`) whenever the resolved `--fix-status` convention (Step 0) is `Pending`: that means the author already marks a thread Pending after fixing it, awaiting the reviewer's re-check, so treating it as still-open would mean redoing work that's already done.
- If the raw JSON is too large to inspect by eye (tool result saved to a file), parse it programmatically (e.g. `node -e "..."` or a small script) rather than skimming — print `id`, `status` (mapped to its name), and `threadContext.filePath` for every thread so nothing is missed.

In both cases, filter threads where:
- The thread's actual `status` field is `Active` (see verification rule above — do not rely on the request-level filter alone)
- At least one comment has `commentType != "system"`
- The **last** non-system comment's content is **not exactly** the resolved `--done-marker` value (case-insensitive, trimmed) — skip threads whose last reply is literally that marker.

## Step 4 — Classify threads and confirm with the user

For each thread that passed the filter in Step 3, classify it using the **last non-system comment** as:

- **Fix** — the reviewer is requesting a concrete code change: an instruction, an imperative, a spotted bug, a naming/convention nit.
- **Question** — the reviewer is asking something and expects a reply, not a code change: ends with "?", asks for justification or clarification, or is a discussion point rather than an order.

When unsure, read the surrounding replies for context (a question that already got answered earlier in the thread, then followed by "ok, muda para Y" is a **Fix**, not a **Question**).

List the two groups separately. For each thread print:
- Thread number, file path (or "general comment")
- Author, date, full comment text (all replies too)

Also show the resolved Step 0 conventions (language, done-marker, fix-comment text, fix-status) so the user can correct any that were guessed rather than explicitly supplied.

After listing both groups and the conventions, ask the user (in the resolved `--lang`):

> "These are the threads that will be fixed and the questions I'll prepare answers for. Do the conventions above look right, and shall I proceed?"

**Do not proceed to Step 5 until the user explicitly confirms.**

## Step 5 — Apply fixes and draft answers

### 5a — Code fixes

For each **Fix** thread:

1. Read the file mentioned in `threadContext.filePath`.
2. Understand what the reviewer is requesting.
3. Before writing anything, check this repository's own conventions: the `CLAUDE.md` file(s) (repo root, and any folder closer to the changed file), and any established pattern nearby in the same module (`Grep` for similar code). Apply the fix in line with those — never assume a fixed set of class/file names from a different codebase.
4. Apply the necessary changes using Edit, Write, or file deletion.

Common categories of reviewer requests to expect (the concrete fix always depends on this repo's actual architecture, discovered in step 3 above — not on a fixed template):

- **Data-access layer conventions** (e.g. EF Core): removing improper navigation properties, tightening tracking, fixing join order — whatever the repo's own data-access conventions dictate.
- **Nullability / defaults**: returning `null` instead of a sentinel value (`0`, `""`, empty collection) where the domain calls for "unknown" rather than "zero".
- **Rename / move files to a new namespace or folder**: create new files in the requested location, delete the old ones, update every usage (interfaces, callers, generated API clients, frontend imports).
- **Endpoint / route restructuring**: whatever this repo's own pattern is for adding or moving an endpoint (routing, authorization policies, generated API client, frontend consumers) — follow the existing pattern for a sibling endpoint in the same codebase rather than inventing one.
- **Local config changes committed by mistake**: ports, URLs, or paths in local dev config files — restore to the value established in the repo's git history.

### 5b — Draft answers to questions

For each **Question** thread:

1. Read the file/code mentioned in `threadContext.filePath` (if any) for context, and check the relevant `CLAUDE.md` conventions when the question is about a coding pattern.
2. Draft a reply in the resolved `--lang` that is friendly and technical:
   - Answer the actual question directly in the first sentence — don't bury the answer.
   - Back it up with the concrete technical reason: point at the specific code, line, convention, or design constraint that justifies it.
   - Keep it short (2–4 sentences). Only use a list if the question genuinely has multiple distinct parts.
   - Match the reviewer's tone (informal/direct vs. formal) and don't repeat back the question.
3. Keep the drafted text attached to its thread — do not post anything yet.

## Step 6 — Build verification

After all changes, run this repository's own build command (e.g. `dotnet build --no-restore`, `npm run build`, or whatever `CLAUDE.md`/`package.json`/the project files indicate). Fix any compilation/build errors introduced by the changes before proceeding. Skip this step entirely if no **Fix** threads produced changes.

## Step 7 — Summary

Print a detailed report:

For every **Fix** thread:
- What the reviewer requested
- Which files were changed
- What changed (before → after code snippets where relevant)

For every **Question** thread:
- The reviewer's question (last comment)
- The drafted reply, in full, ready to be edited

## Step 8 — Confirm before committing and posting

Ask the user, in the resolved `--lang`: "Do you confirm the changes, so I can commit, mark the fixed threads as `<fix-status>` with the comment `<fix-comment>`, and post the drafted answers to the question threads?" (substitute the resolved Step 0 values).

Invite the user to edit any drafted reply text before confirming. Do not commit or post anything until the user explicitly confirms — treat approval of one group (fixes vs. answers) as independent from the other if the user only confirms one.

## Step 9 — Commit and push

If there are confirmed **Fix** threads: stage all modified, deleted, and new files. Read `git log --oneline -5` to follow the project's commit message style. Create a commit that summarises the fixes. Then push to the remote branch.

## Step 10 — Mark fixed threads: fix-comment + fix-status

For **every** confirmed **Fix** thread — including ones where no new code change was needed because the file already matched the expected state (e.g. it was fixed by an earlier commit) — do both of the following once the push in Step 9 has completed:

1. Reply with the resolved `--fix-comment` text.
2. Update the thread status to the resolved `--fix-status`.

Unless the resolved `--fix-status` is explicitly `Fixed`/`Closed` (i.e. the user confirmed that's this repo's convention), do not set it to `Fixed`/`Closed` directly — that is typically the reviewer's call to make after re-checking.

**MCP path:**

```
mcp__azure-devops__repo_pull_request_thread_write({
  action: "reply",
  repositoryId: <repo>,
  project: <project>,
  pullRequestId: <PR_ID>,
  threadId: <thread id>,
  content: <resolved fix-comment>
})

mcp__azure-devops__repo_pull_request_thread_write({
  action: "update_status",
  repositoryId: <repo>,
  project: <project>,
  pullRequestId: <PR_ID>,
  threadId: <thread id>,
  status: <resolved fix-status>
})
```

**Fallback path:**

```powershell
$pat = $env:AZURE_DEVOPS_EXT_PAT
$b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))

# 1. Post the fix-comment
$commentUrl = "https://dev.azure.com/{org}/{project}/_apis/git/repositories/{repo}/pullRequests/{prId}/threads/{threadId}/comments?api-version=7.1"
$commentBody = @{ content = "<resolved fix-comment>" } | ConvertTo-Json
Invoke-RestMethod -Uri $commentUrl -Headers @{Authorization="Basic $b64"} -Method Post -ContentType "application/json" -Body $commentBody

# 2. Set the thread status to the resolved fix-status
$statusUrl = "https://dev.azure.com/{org}/{project}/_apis/git/repositories/{repo}/pullRequests/{prId}/threads/{threadId}?api-version=7.1"
$statusBody = @{ status = "<resolved fix-status, lowercase>" } | ConvertTo-Json
Invoke-RestMethod -Uri $statusUrl -Headers @{Authorization="Basic $b64"} -Method Patch -ContentType "application/json" -Body $statusBody
```

## Step 11 — Post answers to question threads

For each confirmed **Question** thread, post the final reply text as a new comment on the existing thread (do not resolve/close the thread — leave that to the reviewer). Question threads never get the `--fix-status`/`--fix-comment` treatment — that only applies to Fix threads (Step 10), since a question doesn't get "fixed", it gets answered.

**MCP path:**

```
mcp__azure-devops__repo_pull_request_thread_write({
  action: "reply",
  repositoryId: <repo>,
  project: <project>,
  pullRequestId: <PR_ID>,
  threadId: <thread id>,
  content: <drafted reply text>
})
```

**Fallback path:**

```powershell
$pat = $env:AZURE_DEVOPS_EXT_PAT
$b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))
$url = "https://dev.azure.com/{org}/{project}/_apis/git/repositories/{repo}/pullRequests/{prId}/threads/{threadId}/comments?api-version=7.1"
$body = @{ content = "<drafted reply text>" } | ConvertTo-Json
Invoke-RestMethod -Uri $url -Headers @{Authorization="Basic $b64"} -Method Post -ContentType "application/json" -Body $body
```

Confirm to the user which Fix threads were marked with the fix-comment/fix-status and which Question replies were posted.
