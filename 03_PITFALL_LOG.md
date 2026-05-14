# Pitfall Log — microsoft/playwright-mcp

Real failure modes from the upstream issue tracker and runtime traces. Each entry has: what happens, why it happens, and how to recover.

---

## Top 3 That Will Hit You First

### P1 — Repo name ≠ npm package name

**Symptom:** Agent can't install or run `playwright-mcp` — install command silently fails or points to wrong package.

**Likely cause:** The GitHub repo is `playwright-mcp`. The npm package is `@playwright/mcp@latest`. Using the wrong name gets you a 404 or a different package.

**Recovery:** Stop. Use `npx @playwright/mcp@latest`. Do not use `playwright-mcp` as the package name.

**Source:** upstream issue tracking, identity.distribution evidence

---

### P2 — Docker entrypoint broken (upstream #1609)

**Symptom:** Docker container starts but the MCP server doesn't respond, or stdio returns parseable noise.

**Likely cause:** The Docker example in the upstream repo has a bad entrypoint that doesn't correctly start the MCP server.

**Recovery:** Try the CLI entrypoint directly: `npx @playwright/mcp@latest` outside Docker first. If Docker is required, check the upstream issue for the workaround.

**Source:** [microsoft/playwright-mcp#1609](https://github.com/microsoft/playwright-mcp/issues/1609)

---

### P3 — Windows: orphan browsers on `--isolated` mode (upstream #1607)

**Symptom:** After running parallel browser sessions in `--isolated` mode, you see browser processes that won't die. Subsequent runs behave unpredictably.

**Likely cause:** Regression introduced in v0.0.69. The `--isolated` flag on Windows doesn't cleanly teardown browser processes.

**Recovery:** Either disable `--isolated` mode (`--no-isolated`) or pin to v0.0.68. If browsers are already orphaned, kill them manually with `taskkill /F /IM chrome.exe` (or the relevant browser executable).

**Source:** [microsoft/playwright-mcp#1607](https://github.com/microsoft/playwright-mcp/issues/1607)

---

## Full Pitfall Index

| # | Category | Issue | Severity | Recovery-ready |
|---|---|---|---|---|
| 1 | Identity | Repo name ≠ install name | medium | ✅ |
| 2 | Install | Docker entrypoint broken (#1609) | medium | ✅ |
| 3 | Install | v0.0.72 release condition | medium | ⚠️ check upstream |
| 4 | Config | v0.0.69 release condition | medium | ⚠️ check upstream |
| 5 | Config | v0.0.71 release condition | medium | ⚠️ check upstream |
| 6 | Config | v0.0.73 release condition | medium | ⚠️ check upstream |
| 7 | Capability | Assumptions not verified | medium | ⚠️ run evals |
| 8 | Runtime | Orphan browsers in --isolated mode (#1607) | medium | ✅ |
| 9 | Runtime | v0.0.67 release condition | medium | ⚠️ check upstream |
| 10 | Runtime | v0.0.68 release condition | medium | ⚠️ check upstream |
| 11 | Runtime | v0.0.74 release condition | medium | ⚠️ check upstream |
| 12 | Runtime | v0.0.75 release condition | medium | ⚠️ check upstream |
| 13 | Maintenance | Last activity unknown | medium | ⚠️ check GitHub |
| 14 | Security | Downstream risk — no demo | medium | ⚠️ verify |
| 15 | Security | Scoring risk — no demo | medium | ⚠️ verify |
| 16 | Security | VS Code MCP buttons broken (#1608) | medium | ✅ use CLI |
| 17 | Security | Windows taskkill pollutes stdio (#1611) | medium | ✅ suppress or avoid Windows |
| 18 | Security | Browser/network boundary unclear (#1617) | medium | ⚠️ read docs |
| 19 | Security | mTLS client certs not supported (#1456) | low | ⚠️ not supported |
| 20 | Maintenance | Issue/PR response quality unknown | low | ⚠️ check GitHub |
| 21 | Maintenance | Release cadence unknown | low | ⚠️ check GitHub |

---

## Version-Specific Notes

These releases introduced or exposed conditions that may affect installation or runtime. "Release condition" means the release notes or associated issues suggest a specific behavior change — verify against the current latest version before assuming the issue is still active.

| Release | Known condition |
|---|---|
| v0.0.67 | Runtime behavior change — verify current version |
| v0.0.68 | Runtime behavior change — verify current version |
| v0.0.69 | Regression: orphan browsers on --isolated (Windows) |
| v0.0.71 | Config behavior change |
| v0.0.72 | Install/runtime condition |
| v0.0.73 | Config behavior change |
| v0.0.74 | Runtime behavior change |
| v0.0.75 | Runtime behavior change |

---

## Adding New Pitfalls

When you encounter a new failure:

```
### P{N} — [short title]

**Symptom:**
**Likely cause:**
**Recovery:**
**Source:** [link to upstream issue or evidence]
```

Open a [pitfall report issue](https://github.com/tangweigang-jpg/doramagic-playwright-mcp-pack/issues/new?template=pitfall_report.yml) to contribute it back.
