# CLAUDE.md — playwright-mcp for Claude Code

Use this file when Claude Code is your AI coding host and the task involves `playwright-mcp`.

## Quick Start

1. Read `00_QUICK_START.md` for the two-minute path
2. Read `AGENTS.md` for the full operational context
3. Run the smoke check from `06_EVALS/smoke_check.md` before claiming success

## Claude-Specific Rules

- Keep every tool call explicit — do not summarize, skip, or "pre-digest" browser actions
- Ask before using browser, network, filesystem, or credentials — even if you think they're implied
- Run `06_EVALS/smoke_check.md` prompt before claiming the pack works
- Use accessibility snapshots (MCP's `snapshot` tool) over screenshots unless the user explicitly requests screenshots
- If blocked, open `03_PITFALL_LOG.md` and report the matching entry — do not guess

## Install Name Trap

The GitHub repo is `playwright-mcp`. The npm package is `@playwright/mcp@latest`.

Any install command that uses just `playwright-mcp` is wrong. If you see an install failure, check this first.

## MCP Transport

`playwright-mcp` uses stdio transport. It is not an HTTP API. Do not try to curl it or send REST requests to it.

## Boundary Rule

Before any action that touches browser, network, or filesystem:

```text
Tool use proposed: [tool name]
Reason: [why it's needed]
Boundary check: [from 04_BOUNDARY_RISK_CARD.md — which permission does this need?]
User approval: [pending / approved]
```

Do not proceed without approval.
