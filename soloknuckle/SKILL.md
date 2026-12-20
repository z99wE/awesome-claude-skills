---
name: soloknuckle
description: Run local production-hygiene checks (secret/PII scanning, risky-command guard, lint/typecheck/test gates) before committing or pushing AI-generated code.
---

# Soloknuckle

Pre-flight production hygiene gate for AI coding agents and CI. Runs locally with zero config and no API key.

## When to Use This Skill

- Before `git commit` or `git push` when an AI agent has edited code
- When you need to scan a diff for leaked secrets, tokens, or PII
- Before running a risky shell command (`rm -rf`, force-push, `curl | sh`, etc.)
- When you want a quick local quality gate (lint, typecheck, tests, a11y) in CI or agent workflows

## What This Skill Does

1. **Pre-flight check**: Runs lint, typecheck, tests, and diff secret/PII scanning in one command.
2. **Secret/PII scan**: Scans staged/working diffs for API keys, tokens, credentials, and PII.
3. **Command firewall**: Checks a shell command against destructive/risky patterns before execution.
4. **Hygiene score**: Reports a local 0–100 score across quality, testing, security, efficiency, and accessibility.

## How to Use

### Basic Usage

```
Run Soloknuckle before I commit. Use `npx soloknuckle check --strict` and report any blockers.
```

### Advanced Usage

```
Scan my current diff for secrets with `npx soloknuckle scan`, then verify `git push --force` is safe with `npx soloknuckle intercept "git push --force"`.
```

## Example

**User**: "Check this repo before committing."

**Output**:
```text
$ npx soloknuckle check --strict
- Secrets/PII scan: clean
- Lint: passed
- Typecheck: passed
- Tests: passed
Result: ready to commit
```

## Prerequisites

- Node.js 20+
- Run inside a git repository

## Notes

- Open source (ISC): https://github.com/z99wE/soloknuckle
- MCP server also available: `npx -y -p soloknuckle@latest soloknuckle-mcp`
