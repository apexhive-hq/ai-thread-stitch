# Changelog

## 1.0.0 — 2026-12-30

Renamed from `chatatlas` to `ai-thread-stitch` (to avoid name overlap with `hnt504/chatatlas-local`) and added a bundled AI agent skill (`SKILL.md`).

- Renamed package, binary commands (`ai-thread-stitch`, `ai-thread-stitch-mcp`), repository metadata, and MCP registry identifier (`io.github.apexhive-hq/ai-thread-stitch`).
- Preserved backward compatibility with legacy `~/.chatatlas` storage directory and `CHATATLAS_DIR` env var when `~/.ai-thread-stitch` does not yet exist.
- Added `SKILL.md` with two-stage low-token MCP/CLI instructions, verified official web export paths (including the Google Takeout `My Activity -> Gemini Apps` distinction), and consent-gated safety guardrails.
- Includes read-only parsers for local AI coding agents (`claude-code`, `codex-cli`, `antigravity`, `cursor` JSON & `state.vscdb`, `markdown-dir`, `jsonl-generic`) and web AI exports (`chatgpt-export`, `claude-export`, `gemini-takeout`, `grok-export`) including built-in zero-dependency `.zip` ingestion.
- Includes fingerprint-based idempotent deduplication (`atlas.db` on `node:sqlite`), automatic topic chaptering with evolution transition markers (`start` / `evolved` / `jump` / `return` + turning-point cues), `A -> B -> C -> A` topic stitching, tolerant FTS5 + Latin/CJK indexing, optional loopback Ollama / LM Studio bindings, fail-closed MCP secret redaction, and `--scope <account>` isolation.
- Security and vulnerability reports: ApexHive Labs `<apexhive.hq@proton.me>`.
