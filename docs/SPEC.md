# aglog v0.1 specification

`aglog` is a local-only CLI and TUI written in Blood `v0.0.27` that indexes, searches, displays, and summarizes conversation logs across Claude Code, Codex, Antigravity CLI, and T3 Code Antigravity sessions. It is designed for open-source distribution with no hardcoded personal paths and no network or subprocess capabilities.

## Goal

- Provide one native binary to incrementally index, search, inspect, and aggregate multi-harness AI agent logs stored in JSONL files.
- Serve both humans (terminal output and a 2-pane interactive TUI) and other AI agents (`--json` output on every CLI command).
- Keep all log data strictly on the local machine by excluding `.Net` and `.Process` from `package.blood` `caps`.

## Log sources

Read JSONL files only. Do not connect to live WAL SQLite databases owned by other applications (such as Codex `state_5.sqlite` or T3 Code `statev2.sqlite`). Auto-discover standard paths and allow overriding each source via environment variables or CLI flags.

| Source | Default path | Key extracted fields |
|---|---|---|
| `claude` (Claude Code) | `~/.claude/projects/*/*.jsonl` | `sessionId`, `cwd`, `gitBranch`, `aiTitle` or `customTitle`, `user` and `assistant` visible text, `model`, token counts, `isSidechain` |
| `codex` (Codex) | `~/.codex/sessions/**/*.jsonl` and `~/.codex/session_index.jsonl` | `session_id`, `cwd`, `thread_name`, `user_message` and assistant visible text, `model`, `token_count` |
| `agy` (Antigravity CLI) | `~/.gemini/antigravity-cli/brain/*/.system_generated/logs/transcript.jsonl` | Conversation ID, `USER_INPUT.content`, `PLANNER_RESPONSE` text, `model`, `input_tokens`, `cache_read_tokens`, `output_tokens` |
| `agy-t3` (Antigravity via T3 Code) | `~/.t3/userdata/providers/antigravity/*/antigravity-acp/brain/*/.system_generated/logs/transcript.jsonl` | Same schema as `agy`, with wrappers stripped |

## Normalization and indexing

- Index user prompts and assistant visible text only. Skip `api-request-blob`, `file-history-snapshot`, `thinking`, and large tool stdout blobs at the line level before full JSON decoding.
- Strip harness wrapper tags (for example `<USER_REQUEST>` and `<t3_code_instructions>`) during normalization.
- Record subagent metadata (Claude `isSidechain`, Codex child threads, Antigravity subagents). Exclude subagents from default search, listing, and stats output; include them when `--include-subagents` is passed.
- Store the incremental index in `bsqlite` at `$XDG_CACHE_HOME/aglog/index.db` (falling back to `~/.cache/aglog/index.db`). Track `(path, mtime_ns, size, byte_offset)` per source file.
- Automatically run incremental sync before `search`, `stats`, and `tui`. Provide explicit `aglog index` and `--no-sync` to control syncing.
- Detect file shrinkage or replacement and re-index that session cleanly from offset 0.
- `bsqlite` FTS5 ships `unicode61` and `porter` tokenizers without `trigram`. Expand CJK text into a pure-Blood bigram column indexed by FTS5 alongside `unicode61` so Japanese substring queries and English word or prefix queries both work. Use `fuzzy` in the TUI for picker filtering.

## CLI and TUI commands

Use `@derive(cli.Command)`. Every CLI command supports `--json` and `--no-sync`.

- `aglog index [--full] [--json]` runs incremental (or full) sync and reports processed files, skipped files, indexed messages, and elapsed time.
- `aglog search [QUERY] [--harness claude|codex|agy|agy-t3] [--project SUBSTR] [--model SUBSTR] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--limit N] [--no-sync] [--json]` performs full-text search and filtering across Japanese and English messages.
- `aglog show <SESSION_ID> [--max-chars N] [--include-subagents] [--no-sync] [--json]` prints one session's metadata and turns in human-readable text or structured JSON.
- `aglog stats [--by day|harness|model|project] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--no-sync] [--json]` aggregates session counts, message counts, and token breakdowns.
- `aglog tui [--harness ...] [--project ...] [--include-subagents] [--no-sync]` opens a 2-pane browser. The left pane shows incremental search plus harness, date range, and project filters. The right pane shows the selected conversation preview plus model and token summary. Statistics charts stay in `aglog stats`.

## Blood design choices

- **Capability isolation (`caps`).** Omit `.Net` and `.Process` from `package.blood` `caps`. Use `std.sys.Fs` for directory traversal instead of `walk` (which requires `ffi`), keeping `ffi` limited to terminal raw mode in `tui`.
- **Large JSONL handling.** Scan 400 MB+ JSONL files line by line with `std.json.Cursor` to skip ignored event types without allocating. Lock hot skip paths down with `@budget` wrappers in tests.
- **Types and resource safety.** Use refinement types (`where`) for validated domain bounds and `linear` types for file/index handles where lifecycle cleanup matters.
- **Terminal safety.** Render all external log text in the TUI through `v.text_untrusted` so terminal escape sequences are sanitized.
- **Deterministic tests.** Test storage, parsing, and TUI flows offline with `std.sys.MemFs`, `sql.sqlite.Memory`, and `tui.TestApp`. Use `verify` to check incremental offset resume, append, and truncation idempotency.

## Non-goals for v0.1

- Tool-call and error deep analytics (deferred to v0.2).
- Reading live WAL SQLite databases (`state_5.sqlite`, `statev2.sqlite`).
- Multi-harness config diagnostics (`doctor` or `diff`).
- Editing or deleting source logs.
- Statistics charts inside the TUI.
- HTTP servers, web UIs, or cloud sync.

## Milestones

1. **Milestone 1 (Foundation and incremental indexer).** Initialize package, unified domain types, three JSONL parser families (`@budget` guarded), `bsqlite` incremental schema with CJK bigram FTS5, `verify` idempotency tests, and `aglog index`.
2. **Milestone 2 (CLI core and real-log measurement).** Implement `search`, `show`, and `stats` (with `--json`, automatic incremental sync, and `--no-sync`) and measure index time and search latency against real local logs.
3. **Milestone 3 (2-pane TUI and OSS polish).** Implement `aglog tui` (`pkg/tui` with `tui.TestApp` tests), finish documentation, and run OSS readiness checks.
