---
name: github
description: GitHub engineering workflow for PRs, issues, code review, Actions CI triage, releases, and repository search via gh CLI or GitHub MCP
version: 1.0.0
author: octos-org
---

# GitHub Workflow Skill

Use this skill when interacting with GitHub repositories, pull requests, issues, Actions CI runs, releases, or code reviews.

## Preferred Tooling Order

1. **GitHub MCP (`github-mcp` / `https://api.githubcopilot.com/mcp/`)** when connected for read/write API queries.
2. **`gh` CLI** via `exec_command` for fast terminal workflows, diffs, merge queues, and failed CI logs (`gh auth status` to verify login).

## Common Workflows

### 1. Pull Requests & Code Review
```bash
# Inspect open PRs and CI checks
gh pr list --limit 20
gh pr view <num> --json title,state,mergeStateStatus,files,commits,reviews
gh pr diff <num>
gh pr checks <num>

# Create a focused PR with clear summary and verification steps
gh pr create --base <base> --title "<type>(<scope>): <summary>" --body "<summary + verification>"

# Merge cleanly (prefer squash; omit --delete-branch when GitHub Merge Queue is enabled)
gh pr merge <num> --squash
# Or queue for merge once required checks pass:
gh pr merge <num> --auto --squash
```

### 2. CI / GitHub Actions Failure Triage
```bash
# List recent workflow runs on current branch
gh run list --branch "$(git branch --show-current)" --limit 10

# Inspect only the failing job logs (avoid dumping huge passing logs)
gh run view <run-id> --log-failed
```
Always identify the root cause from the failing step log, fix it locally, re-run the corresponding local check, and push a clean fix commit before re-checking CI.

### 3. Issues & Repository Search
```bash
gh issue list --state open --limit 20
gh issue view <num> --comments
gh search code "<query>" --repo <owner>/<repo>
gh search prs "<query>" --owner <org>
```

### 4. Releases & Tags
```bash
gh release list --limit 10
gh release view <tag>
```

## Safety & Hygiene Rules

- **Never commit or print secrets**: never echo tokens, `.env` values, or private keys into PR bodies, comments, or logs.
- **No destructive history rewrites on shared branches**: never `git push --force` to `main` / default branches; never delete branches or close/merge PRs unless the user asked for it.
- **Check `git status` and `git diff --stat` before committing** so unrelated local work or build artifacts are never staged accidentally.
- **Respect Merge Queues & branch protection**: when a repo enforces a merge queue, use `gh pr merge <num> --squash` or `--auto --squash` without `--delete-branch`.
