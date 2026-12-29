---
name: ai-thread-stitch
description: Local-first search, A->B->C->A topic stitching, and Markdown handoff export across 10 AI chat and coding agent formats. Use when locating past discussions across ChatGPT, Claude, Gemini, Grok, or local coding agents, reconstructing interrupted topic timelines, or importing official web chat exports.
---

# ai-thread-stitch

Offline, local-first AI conversation search and topic stitching tool (Node.js `>= 24`, zero runtime dependencies, automatic secret redaction).

## Supported Formats (10)
- **Local coding agents (read-only scan)**: `claude-code`, `codex-cli`, `antigravity`, `cursor`
- **Exports & transcripts (folder or `.zip`)**: `chatgpt-export`, `claude-export`, `gemini-takeout`, `grok-export`, `markdown-dir`, `jsonl-generic`

## Two-Stage Low-Token Workflow

### Via MCP Tools (Preferred when connected)
1. **List available sources**: `atlas_list_sources` (inspect accounts and platforms without exposing secrets).
2. **Stage 1 — compact search**: `atlas_search` with `query` and optional `account`, `source`, `since`, `until`, `cwd`, `limit`. Returns short redacted chapter cards with exact coordinates.
3. **Reconstruct interleaved topics**: `atlas_stitch_topic` to stitch `A -> B -> C -> A` discussions across turns/sessions, folding unrelated middle chapters and showing `start / evolved / jump / return` markers.
4. **Stage 2 — read targeted turns**: After locating a `sessionId`, call `atlas_chapters` or `atlas_get_turns` (`startTurn`, `endTurn`).
5. **Export handoff bundle**: `atlas_export_handoff` to produce clean redacted Markdown for the next AI or teammate.

### Via CLI (When MCP is not connected)
- Init & discover local agent logs: `ai-thread-stitch init`
- Import an export folder or `.zip`: `ai-thread-stitch import <path> --account <tag>`
- Incremental re-sync: `ai-thread-stitch sync`
- Search: `ai-thread-stitch search "<query>" --json`
- Stitch topic timeline: `ai-thread-stitch stitch "<topic>" --json`
- Read chapters / turns: `ai-thread-stitch chapters <sessionId>` or `ai-thread-stitch show <sessionId> --turns 0-40`
- Export handoff Markdown: `ai-thread-stitch export "<topic>"`
- Health check & stats: `ai-thread-stitch doctor` and `ai-thread-stitch stats`

## Assisting with Web AI Exports (Optional — Always Ask First)

When a user has not exported ChatGPT, Claude, Gemini, or Grok history yet, **ask first and offer two choices** instead of opening account pages silently:

- **Option A (Manual official export — safest default)**: Share the verified steps below and wait for the user to hand you the downloaded file path.
- **Option B (AI opens the official export page)**: Only after explicit user confirmation and if browser tools are available, navigate to the official export page. Re-confirm the `--account` label before submitting an export request or downloading files.

### Verified Official Export Paths (as of Dec 2026)
- **ChatGPT**: Profile icon -> `Settings` -> `Data controls` -> `Export data` -> `Export`. Open the emailed link within 24 hours to download `.zip`. *(Business/Enterprise workspaces do not have self-service export.)*
- **Claude**: Bottom-left profile icon -> `Settings` -> `Privacy` -> `Export data`. Select range if needed; link expires in 24 hours. *(Team/Enterprise exports require an organization owner.)*
- **Gemini (Google Takeout — avoid the Gems trap)**: Go to `https://takeout.google.com` -> click **Deselect all** -> check **`My Activity`** -> click **`All activity data included`** -> **Deselect all** -> check **only `Gemini Apps`** -> OK.
  *(Important: the standalone top-level `Gemini` checkbox only exports Gems configurations and contains zero chat logs. If "Keep Activity" was off, the export will be empty.)*
- **Grok**: `https://grok.com` -> top-right profile icon -> `Settings` -> `Data Controls` -> `Export Account Data`. xAI emails a raw `.json` archive (full account only; no single-chat export button).

*Note: Platform menus change over time. If a user reports that any path above is outdated or missing, search for that platform's latest official export instructions instead of repeating these steps.*

## Safety Guardrails
1. **Hard red lines (never violate)**: Never read, extract, or steal cookies or session tokens; never bypass login, 2FA, or CAPTCHAs; never send unredacted chat logs or secrets to external services. Hand login/2FA/CAPTCHA screens directly back to the user.
2. **Default to redaction and account isolation**: Keep outputs redacted and respect `--account` / MCP `--scope`. **Never pass `--reveal-secrets` automatically** unless the user explicitly asks to inspect unmasked text in their local terminal.
3. **Consent before account actions**: Do not open personal account pages, trigger repeated export requests, or load entire raw export archives into cloud chat context without asking first.
4. **Prefer official exports; no silent scraping**: Default to the verified official export paths above (complete history and clean `.zip` deduplication) and do not scrape web pages automatically.
5. **User-directed fallback**: If a platform lacks single-chat export or the user **explicitly asks** you to save a specific conversation already open in their visible browser, confirm the target page and output folder, save it locally as Markdown or JSONL, and ingest with `--source markdown-dir` or `--source jsonl-generic`.
6. **Cite exact coordinates**: Always quote the returned `[account | platform | workspace | date | session & turn range]` coordinates. Never fabricate missing history.
