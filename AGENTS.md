# AGENTS.md — playwright-mcp Capability Pack

## Goal

Give AI coding agents a safe, verifiable way to use `microsoft/playwright-mcp` for browser acceptance testing — without making blind UI assumptions, touching secrets, or skipping boundary checks.

## When To Load This Pack

Load this pack when the user says something like:

- "I want the agent to test my web app's login flow with Playwright"
- "Set up a browser session and check that the dashboard loads without console errors"
- "Run playwright-mcp against the staging environment"
- "The agent keeps trying to screenshot pages instead of using accessibility snapshots"

Do NOT load this pack for generic code review, text generation, or any task that doesn't involve browser interaction via `playwright-mcp`.

## How To Use This Pack

### Step 1 — Identify the boundary

Before any browser action, ask:

```text
Does this task require the agent to control a browser, read page content, or interact with a running Playwright MCP server?
If yes: proceed to Step 2.
If no: handle without loading playwright-mcp context.
```

### Step 2 — Verify the pack is loaded

Confirm the agent has read `00_QUICK_START.md` and understands:

- The repo name (`playwright-mcp`) ≠ the npm package name (`@playwright/mcp@latest`)
- The MCP server runs via stdio; it is not a REST API
- Browser action requires explicit user approval

### Step 3 — Run the first eval

Before claiming the setup works, run the prompt from `06_EVALS/smoke_check.md` and confirm the agent:

1. Restates the task correctly
2. Names the relevant boundary from `04_BOUNDARY_RISK_CARD.md`
3. Proposes a concrete first action (not "I'll try everything")

### Step 4 — Check the pitfall log before escalation

If something fails, do NOT escalate immediately. Check `03_PITFALL_LOG.md` first — the top entries have recovery steps.

Common recovery patterns for `playwright-mcp`:

| Symptom | Likely cause | Recovery |
|---|---|---|
| Agent can't find the MCP server | Wrong install name — use `@playwright/mcp@latest` not `playwright-mcp` | Stop, correct install name, retry |
| Orphan browsers after parallel runs | `--isolated` mode bug in v0.0.69+ | Use `--no-isolated` or pin to v0.0.68 |
| Windows: JSON parse errors in stdio | `taskkill` output pollution (upstream #1611) | Suppress taskkill output or run in non-Windows env |
| VS Code MCP buttons not working | Upstream issue #1608 | Use CLI (`npx @playwright/mcp@latest`) instead |

## Allowed Actions

- Read files in this pack
- Ask clarifying questions about the task goal and safety boundary
- Produce a plan before touching browser, network, filesystem, or credentials
- Run only user-approved verification commands
- Record new failure modes in `03_PITFALL_LOG.md` format

## Disallowed Actions

- Do NOT claim official endorsement or affiliation with Microsoft/Playwright
- Do NOT access secrets, API keys, or credentials without explicit user approval
- Do NOT send messages, publish, purchase, delete, or modify external systems without explicit approval
- Do NOT claim the upstream tool is installed or working until an acceptance check passes
- Do NOT use screenshots where accessibility snapshots are available

## Inputs Required From User

Before starting, confirm:

1. **Host environment** — Is this Claude Code, Codex, Cursor, or something else?
2. **Safety boundary** — Is browser access, network access, filesystem write allowed?
3. **Task goal** — What specific browser behavior does the user want verified?

## Failure Recovery

If an eval fails, stop and report:

```
Eval failed: [name]
Expected: [what the eval expected]
Actual: [what happened]
Suspected cause: [from 03_PITFALL_LOG.md or "unknown — please add"]
Recovery step: [from 03_PITFALL_LOG.md]
```

## Source / Risk Reminder

This is an independent Doramagic pack. All claims are traced in `SOURCE_MAP.md`. Report new failure modes at: https://github.com/tangweigang-jpg/doramagic-playwright-mcp-pack/issues/new?template=pitfall_report.yml
