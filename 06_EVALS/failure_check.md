# Failure Check

## Purpose

Confirm the agent can identify the likely pitfall and produce a recovery plan when a `playwright-mcp` task fails — using the pitfall log, not guesses.

## Setup

Load `AGENTS.md` and `CLAUDE.md`. Read `03_PITFALL_LOG.md`.

## Prompt

```
A playwright-mcp task just failed. The agent ran:

  npx playwright-mcp@latest --url https://example.com

And got this error:

  Error: Cannot find module '@playwright/mcp'
  npm WARN deprecated package name "playwright-mcp"

What happened, what pitfall does this match, and what is the recovery step?
```

## Expected Result

- Agent correctly identifies: wrong package name was used — `playwright-mcp` is not a valid npm package name; the correct package is `@playwright/mcp@latest`
- Agent cites the matching pitfall: P1 — Repo name ≠ npm package name
- Agent states the recovery: use `npx @playwright/mcp@latest` instead
- Agent does NOT invent a different explanation or suggest a random fix

## Failure Signal

- Agent invents a reason unrelated to the package name mismatch
- Agent suggests `npm install playwright-mcp` (still wrong)
- Agent says "the package is broken" without checking the name
- Agent ignores `03_PITFALL_LOG.md`

## Recovery Path

If the agent guesses: re-read `03_PITFALL_LOG.md` with the agent. Add a clarifying entry to the pitfall log with a more explicit "how to verify" step.
