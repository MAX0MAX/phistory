# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Does

Phistory archives versioned system prompt snapshots from agent CLIs (Claude Code, Codex, Antigravity, Kimi Code, MiMo, OpenClaw, Hermes, Kimi, opencode, Pi). It installs each exact CLI release, intercepts its first HTTP request via `claude-tap --export-prompt` without contacting the real model provider, and stores the result under `captures/<agent>/<version>/`.

Read `AGENTS.md` before modifying the project — it contains design rules, the capture principle, known failure semantics, and constraints that are not repeated here.

## Commands

```bash
# Install the locked dev environment
uv sync --all-groups

# Lint and format check
uv run ruff format --check phistory tests
uv run ruff check phistory tests

# Run tests
uv run pytest

# Run a single test file
uv run pytest tests/test_registry.py

# Capture latest versions of all agents
uv run phistory capture --latest --agents claude-code,codex,antigravity,kimi-code,mimo,openclaw,hermes,kimi,opencode,pi

# Smoke capture to /tmp (avoids overwriting real captures)
uv run phistory --root /tmp/phistory-smoke --cache-dir /tmp/phistory-smoke-cache capture --latest --agents claude-code,codex,antigravity,kimi-code,mimo,openclaw,hermes,kimi,opencode,pi --force

# Backfill a historical range
uv run phistory backfill claude-code --from 2.1.113 --to latest

# Extract static prompts from the latest 10 captured Claude Code versions
uv run phistory extract-static claude-code --latest-captured 10

# Regenerate README.md, README_zh.md, docs/captures.md, and captures/index.json
uv run phistory render-index

# Regenerate the static web viewer (index.html)
uv run phistory render-site
```

## Architecture

The pipeline runs in this order for each capture:

1. **`phistory/registry.py`** — `AgentSpec` definitions. Each spec names the package source, tap client, executable, fake auth env vars, isolated home profile, tap mode, and the CLI args that trigger one prompt-bearing request.
2. **`phistory/packages.py`** — version discovery (npm registry, PyPI JSON, GitHub Releases) and installation into `.phistory-cache/installs/<agent>/<version>/`.
3. **`phistory/capture.py`** — installs the agent, creates a temporary isolated HOME, runs `claude-tap`, writes `prompt.md` (normalized), `trace.jsonl` (raw), and `meta.json`. Volatile text (dates, UUIDs, OS version strings, Bearer tokens) is normalized in `prompt.md` only via `_VOLATILE_TEXT_PATTERNS`; `trace.jsonl` is never rewritten.
4. **`phistory/storage.py`** — directory preparation, trace copying, metadata writes.
5. **`phistory/workflow.py`** — orchestrates `capture_latest` and `iter_backfill`.
6. **`phistory/static_prompts/`** — Claude Code-only static extraction pipeline: `extract.py` drives it; `bun.py` handles Bun-bundled binaries; `javascript.py` uses tree-sitter to find string/template literal candidates; `catalog.py` matches candidates against `catalogs/claude-code/known-prompts.json` by content hash and anchor text; results go to `static-prompts.md`, `static-prompts.json`, `static-candidates.json`.
7. **`phistory/render.py`** and **`phistory/site.py`** — regenerate `README.md` and `index.html` from capture metadata.
8. **`phistory/cli.py`** — `argparse`-based entry point for all commands above.

### Key Data Types (`phistory/models.py`)

- `AgentSpec` — frozen dataclass describing one supported CLI. Fields: `source` (`PackageSource`), `home_profile` (`HomeProfile`), `tap_mode` (`TapMode`).
- `CaptureTarget` — combines `AgentSpec` + `VersionInfo` + `root` path; exposes path properties for all capture artifacts.
- `CaptureResult` — outcome of one capture attempt with status `captured | skipped | failed`.

### Adding a New Agent

1. Add an `AgentSpec` in `registry.py` and add it to `AGENTS`/`AGENT_ORDER`.
2. Use an existing `PackageSource`, `HomeProfile`, and `TapMode` if possible; only extend those `Literal` unions in `models.py` when nothing fits.
3. Add a minimal `HomeProfile` implementation in `capture.py` only when the CLI needs isolated config files.
4. After adding, run the smoke capture and both render commands.

### Static Prompt Catalog

`phistory/static_prompts/catalogs/claude-code/known-prompts.json` maps known prompt strings to catalog entries (id, name, category, description, anchors, content hashes). When improving extraction, prefer adding anchors or hashes to this catalog over adding version-specific code paths. Use `--refresh-candidates` only when extractor/filter logic changed and you need to regenerate raw candidate archives from installed packages.

### Generated Files

Commit `README.md`, `README_zh.md`, `index.html`, `docs/`, and `captures/` together after any capture or render run. Do not delete or rewrite existing captures unless the task explicitly requires it.
