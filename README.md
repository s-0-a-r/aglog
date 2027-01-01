# aglog

A local-only CLI and interactive 2-pane TUI written in Blood `v0.0.27` for indexing, searching, inspecting, and summarizing conversation logs across Claude Code, Codex, Antigravity CLI, and T3 Code Antigravity sessions.

See [docs/SPEC.md](docs/SPEC.md) for the v0.1 baseline specification and [docs/SPEC_v0.2.md](docs/SPEC_v0.2.md) for the v0.2 tool-call and error analytics specification.

## Features

- Incremental JSONL indexing into a local `bsqlite` SQLite database (`(path, mtime_ns, size, byte_offset)`).
- Fast line-level skipping of non-conversation records (`api-request-blob`, `file-history-snapshot`, `thinking`, tool stdout blobs) with zero-allocation `std.json.Cursor` scanning.
- Pure-Blood CJK bigram column indexed alongside FTS5 `unicode61` so Japanese substring queries and English word or prefix queries both work.
- Subagent awareness (`isSidechain`, child threads, Antigravity subagents), excluded by default and included with `--include-subagents`.
- Machine-readable `--json` output on every CLI command and an offline-tested 2-pane TUI (`aglog tui`).
- Cross-harness tool-call tracking across Claude Code, Codex, Antigravity CLI, and T3 Code Antigravity. Raw tool names stay intact while normalized categories (`shell`, `file_read`, `file_write`, `search`, `mcp`, `agent`, `other`) enable comparison across harnesses.
- Tool-error FTS5 index (`tool_errors_fts`) guarded by `WHEN` triggers so only non-empty error excerpts enter the index for Japanese and English search, so successful tool output stays out of SQLite.
- Automatic Schema V2 migration that backfills existing v0.1 SQLite indexes on the next sync without requiring `--full`, while keeping v0.1 `--json` output backwards-compatible.

## Setup and build

Install Blood `v0.0.27` locally through `mise.toml`, then build the native binary.

```sh
mise trust && mise install
blood build --release aglog.main -o ./aglog
```

## Commands

```sh
aglog index [--full] [--json]
aglog search [QUERY] [--harness claude|codex|agy|agy-t3] [--project SUBSTR] [--model SUBSTR] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--limit N] [--no-sync] [--json]
aglog show <SESSION_ID> [--max-chars N] [--tools] [--include-subagents] [--no-sync] [--json]
aglog stats [--by day|harness|model|project] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--no-sync] [--json]
aglog tools [--by tool|category|harness|project|day|model] [--harness claude|codex|agy|agy-t3] [--category shell|file_read|file_write|search|mcp|agent|other] [--project SUBSTR] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--sort calls|errors|rate] [--include-subagents] [--limit N] [--no-sync] [--json]
aglog errors [QUERY] [--harness claude|codex|agy|agy-t3] [--tool SUBSTR] [--category shell|file_read|file_write|search|mcp|agent|other] [--project SUBSTR] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--limit N] [--no-sync] [--json]
aglog tui [--harness claude|codex|agy|agy-t3] [--project SUBSTR] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--no-sync]
```

Every command accepts source and database overrides (`--db-path`, `--claude-dir`, `--codex-dir`, `--codex-index`, `--agy-dir`, `--agy-t3-dir`).

`search`, `show`, `stats`, `tools`, `errors`, and `tui` run an automatic incremental sync before querying unless `--no-sync` is passed. Existing v0.1 SQLite indexes migrate to Schema V2 and backfill tool calls automatically on the next sync.

## TUI keybindings

`aglog tui` opens a 2-pane browser with incremental fuzzy and FTS5 search on the left and a conversation preview with model and token totals on the right.

- `Tab` / `Shift+Tab` cycles focus across the 3 stops (`Search`, `Project`, `Preview`).
- `Enter` inside `Search` or `Project` jumps to `Preview`; `/` outside text inputs jumps back to `Search`.
- `Up` / `Down` (or `Ctrl+N` / `Ctrl+P` from any pane, `j` / `k` outside text inputs) moves session selection, or scrolls `Preview` when focused (`j` / `k`).
- `PageUp` / `PageDown` scrolls the conversation preview.
- `Ctrl+F` cycles the harness filter (`all`, `claude`, `codex`, `agy`, `agy-t3`).
- `Ctrl+D` cycles the date range preset (`all`, `1d`, `7d`, `30d`, and custom `rng` when `--since`/`--until` is set).
- `Ctrl+S` toggles subagent inclusion.
- Filter pills in the left pane also respond to mouse clicks.
- `Esc` clears the active text input when non-empty, or quits when empty. `Ctrl+C` and `Ctrl+Q` quit immediately (`q` quits outside text inputs).

## Environment variables

- `AGLOG_DB_PATH` overrides the SQLite index path (defaults to `$XDG_CACHE_HOME/aglog/index.db`, falling back to `~/.cache/aglog/index.db`).
- `XDG_CACHE_HOME` sets the default cache base directory when `AGLOG_DB_PATH` is unset.
- `AGLOG_CLAUDE_DIR` overrides `~/.claude/projects`.
- `AGLOG_CODEX_DIR` overrides `~/.codex/sessions`.
- `AGLOG_CODEX_INDEX` overrides `~/.codex/session_index.jsonl`.
- `AGLOG_AGY_DIR` overrides `~/.gemini/antigravity-cli/brain`.
- `AGLOG_AGY_T3_DIR` overrides `~/.t3/userdata/providers/antigravity`.

## Security and capabilities

- `package.blood` restricts top-level capabilities to `[.Fs, .Env, .Stdio, .Clock, .Random]` and omits `.Net` and `.Process`.
- Log sources are read from JSONL files only; `aglog` never modifies source logs or connects to live WAL SQLite databases owned by other applications.
- FFI is limited to terminal raw mode via `tui` and `terminal` (`0 c_sources, 0 libs`).
- Every external log string rendered in `aglog tui` (titles, paths, models, message bodies, headers) passes through `v.text_untrusted` to strip terminal escape sequences, C0/C1 controls, and BiDi overrides.

## Development

```sh
blood check
blood test
blood lint
blood lint --dead --entry aglog.main
```

All storage, parser, CLI, and TUI tests run deterministically offline via `std.sys.MemFs`, `sql.sqlite.Memory`, `std.sys.Stdio.Capture`, and `tui.TestApp`.

## Status

v0.2 is complete across all three milestones (`index`, `search`, `show` with `--tools`, `stats`, `tools`, `errors`, and `tui`, plus documentation, CI, and offline tests).

## License

This repository uses the MIT License. See [LICENSE](LICENSE).
