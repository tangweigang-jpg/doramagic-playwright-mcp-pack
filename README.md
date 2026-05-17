# Playwright MCP AI Context Pack for Claude Code, Codex, Cursor, and Aider

Pack version: `v1.0.0` · Last updated: `2026-05-14`

[![Pack v1.0.0](https://img.shields.io/badge/pack-v1.0.0-blue)](./CHANGELOG.md)
[![License](https://img.shields.io/github/license/tangweigang-jpg/doramagic-playwright-mcp-pack)](./LICENSE)
[![Issues](https://img.shields.io/github/issues/tangweigang-jpg/doramagic-playwright-mcp-pack)](https://github.com/tangweigang-jpg/doramagic-playwright-mcp-pack/issues)

Languages: English | [中文](./README.zh-CN.md)

## The Problem

This is an independent AI context resource pack for microsoft/playwright-mcp.: host instructions, prompt preview, evals, pitfalls, and recovery rules you can load into Claude Code, Codex, Cursor, Aider, and other AI coding agents.

Your AI coding agent goes off-script during browser tests — clicking wrong elements, assuming DOM state, or silently skipping assertions you actually needed. The root cause: agents don't know the specific failure modes of `playwright-mcp` until they've already wasted time on them.

## Copy / Run / Verify

```bash
# 1. Drop this into your AI coding host (Claude Code, Codex, Cursor, etc.)
copy AGENTS.md  # → tells the agent how to handle playwright-mcp safely

# 2. Run the smoke check to verify the pack is loaded
# → see 06_EVALS/smoke_check.md for the exact prompt

# 3. If something breaks (it will), recover from 03_PITFALL_LOG.md
```

Quick links:
[Start](./AGENTS.md) · [Prompt](./01_PROMPT_PREVIEW.md) · [Evals](./06_EVALS/) · [Pitfalls](./03_PITFALL_LOG.md) · [Manual](./05_HUMAN_MANUAL.md)

## Who This Is For

- **Claude Code / Codex / Cursor users** who want an agent that can work with `playwright-mcp` without breaking browser sessions or making blind UI assumptions
- **AI coding agent authors** building browser-test workflows that need pre-verified recovery paths for the most common `playwright-mcp` failure modes

## What You Get

- **`AGENTS.md` / `CLAUDE.md`** — loadable instructions that tell your AI host how to handle `playwright-mcp` sessions safely
- **`01_PROMPT_PREVIEW.md`** — a copyable prompt to test the workflow before installing anything
- **`06_EVALS/`** — three executables: smoke check (does the agent understand the boundary?), boundary check (does it ask before acting?), failure check (can it recover?)
- **`03_PITFALL_LOG.md`** — 21 real failure modes from the upstream repo's issue tracker, each with a recovery path
- **`04_BOUNDARY_RISK_CARD.md`** — explicit permissions, hard boundaries, and stop conditions
- **`SOURCE_MAP.md`** — every claim is traced back to an upstream source

## microsoft/playwright-mcp Pitfalls and Recovery

Start with `03_PITFALL_LOG.md` when setup, permissions, runtime behavior, or verification fails. The top 3 most actionable pitfalls:

1. **Repo name ≠ install name** — GitHub repo is `playwright-mcp`; npm package is `@playwright/mcp@latest`. Getting this wrong breaks the first install.
2. **Docker entrypoint is broken** (upstream issue #1609) — `--isolated` mode may leave orphan browsers on parallel runs.
3. **Windows `taskkill` output pollutes MCP stdio** (upstream issue #1611) — breaks JSON parsing if you're on Windows.

Full list with version-specific conditions in `03_PITFALL_LOG.md`.

## AGENTS.md for Claude Code and AI Coding Agents

`AGENTS.md` — for agent hosts that load repository-level instructions (Claude Code, Codex, etc.)
`CLAUDE.md` — for Claude Code specifically; shorter, no repeating of AGENTS.md rules

> This is an independent capability pack. It is not affiliated with or endorsed by microsoft/playwright-mcp unless explicitly stated.

## Source Attribution

Assembled by [Doramagic](https://doramagic.ai) · Upstream: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) · License: Apache-2.0

If this pack saves you time, star it; if you find a new pitfall, open an issue — both help the log stay current.
