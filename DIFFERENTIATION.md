# Differentiation

## What Already Exists

The upstream [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) provides:

- Installation instructions (`npx @playwright/mcp@latest`)
- Basic usage examples in the README
- An issue tracker (21 open issues at time of analysis)

What the upstream does NOT provide: recovery paths for known failure modes, eval-based verification protocols for AI agents, or host-level instructions for AI coding agents.

## Why This Doramagic Pack Is Different

The upstream [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) provides installation instructions and basic examples. It does not give AI agents explicit rules to follow, recovery paths for known failure modes, or eval-based verification. This pack adds those.

## What This Pack Adds

| Layer | Upstream | This Pack |
|---|---|---|
| Install guidance | Command only | Repo name ≠ package name trap documented |
| Agent instructions | None | AGENTS.md + CLAUDE.md ready to load |
| Failure recovery | Community issues | 21 pitfall entries with recovery steps |
| Verification | Manual | 3 executable evals (smoke, boundary, failure) |
| Source tracing | README only | SOURCE_MAP.md with evidence-linked claims |
| Safety | Not addressed | Explicit boundaries, permission rules, stop conditions |

## Why Not Use the Official Docs Instead?

- Official docs assume a human is reading and deciding. This pack gives an AI coding agent explicit rules it can follow.
- Official docs don't call out the 21 known failure modes documented here.
- Official docs have no eval mechanism — you can't verify the agent is handling the tool correctly.
- This pack doesn't replace the official docs; it adds an AI-native layer on top of them.

## What This Pack Does NOT Do

- Not an official mirror or fork
- Not a generic starter template
- Not an awesome list
- Not an SEO backlink repo
- Not endorsed by or affiliated with Microsoft or the playwright-mcp team

## Why "Recovery Pack" as the Pack Type

Most MCP capability packs focus on getting started. This pack is scoped around what happens when something goes wrong — because with browser automation, something always goes wrong eventually, and the difference between a useful session and a wasted one is whether the agent has a recovery path.
