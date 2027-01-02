# aglog v0.2 specification

`aglog` v0.2 extends the local-only CLI with cross-harness tool-call and error analytics across Claude Code, Codex, Antigravity CLI, and T3 Code Antigravity sessions. It keeps every v0.1 invariant intact: JSONL-only reads, no `.Net` or `.Process` capabilities, zero storage of large tool stdout blobs, and backwards-compatible v0.1 `--json` output.

## Goals

- Track tool invocations, normalized categories, completion status, exit codes, compact argument summaries, and bounded error excerpts across all four harnesses.
- Expose human-readable and `--json` analytics through `aglog tools`, `aglog errors`, and `aglog show --tools`.
- Enable Japanese and English FTS5 search across error excerpts without bloating the index on successful tool calls.
- Automatically backfill existing v0.1 SQLite indexes during Schema V2 migration without requiring manual `--full`.

## Preserved v0.1 invariants

- Read JSONL files only; never connect to live WAL SQLite databases owned by other applications.
- Keep `package.blood` `caps` at `[.Fs, .Env, .Stdio, .Clock, .Random]` with `.Net` and `.Process` omitted.
- Skip large successful tool stdout payloads via zero-allocation `std.json.Cursor` scanning, guarded by `@budget(max_heap_allocs: 0)` tests.
- Keep v0.1 `--json` schemas backwards-compatible (additive fields only, no breaking renames).

## Schema V2

Apply migration version 2 (`tool_calls_and_error_fts`) through `sql.migrate`.

### `indexed_files` change

- Add `next_tool_seq INTEGER NOT NULL DEFAULT 0` to track incremental tool-call sequence numbers across appends.

### `tool_calls` table

| Column | Type | Notes |
|---|---|---|
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` | Rowid backing `tool_errors_fts` |
| `session_id` | `TEXT NOT NULL` | Owning session ID |
| `call_seq` | `INTEGER NOT NULL` | Monotonic per-session index (`UNIQUE(session_id, call_seq)`) |
| `call_id` | `TEXT NOT NULL DEFAULT ''` | Harness call ID (`tool_use.id`, `call_id`, or `step:<N>` for Antigravity `step_index` correlation; empty falls back to FIFO) |
| `tool_name` | `TEXT NOT NULL` | Raw harness tool name |
| `tool_category` | `TEXT NOT NULL` | Normalized category: `shell`, `file_read`, `file_write`, `search`, `mcp`, `agent`, `other` |
| `arg_summary` | `TEXT NOT NULL DEFAULT ''` | Single-line summary truncated to 160 characters |
| `status` | `TEXT NOT NULL DEFAULT 'pending'` | `pending`, `ok`, `error`, or `running` |
| `exit_code` | `INTEGER` | Nullable process exit code when reported |
| `error_excerpt` | `TEXT NOT NULL DEFAULT ''` | Bounded excerpt (max 500 characters) populated only on errors |
| `error_cjk_bigrams` | `TEXT NOT NULL DEFAULT ''` | Pure-Blood CJK bigram expansion for `tool_errors_fts` |
| `timestamp` | `TEXT NOT NULL DEFAULT ''` | ISO-8601 timestamp when present |
| `is_sidechain` | `INTEGER NOT NULL DEFAULT 0` | `1` for subagent or sidechain tool calls |

Indexes: `(session_id, call_id)`, `(session_id, status)`, `(status, timestamp)`, `(tool_name)`, and `(tool_category)`.

### `tool_errors_fts` virtual table

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS tool_errors_fts USING fts5(
    error_excerpt,
    error_cjk_bigrams,
    content='tool_calls',
    content_rowid='id',
    tokenize='unicode61'
);
```

Maintain `tool_errors_fts` through `WHEN`-guarded triggers so only rows with non-empty `error_excerpt` enter the FTS index.

### V1 to V2 auto-backfill

Migration 2 clears `messages`, `sessions`, and `indexed_files` once so the next automatic incremental sync repopulates tool calls and messages for all existing local logs cleanly.

### Schema V3 backfill (v0.2.1)

Migration 3 (`rebackfill_tool_pairing_v021`) clears `tool_calls`, `messages`, `sessions`, and `indexed_files` once so existing v0.2.0 indexes repopulate with Claude `advisor_tool_result` pairing, Antigravity `step_index` correlation, and updated tool categories on the next sync.

## Tool categories

Preserve the raw `tool_name` while mapping known names and prefixes into seven categories for cross-harness comparison:

- `mcp`: `mcp__*`, `mcp_*`, `ToolSearch`
- `shell`: `Bash`, `exec`, `run_command`, `shell`, `shell_command`, `command_status`, `send_command_input`
- `file_read`: `Read`, `read_file`, `view_file`, `view_file_outline`, `view_code_item`, `list_dir`, `NotebookRead`, `LS`
- `file_write`: `Edit`, `MultiEdit`, `Write`, `NotebookEdit`, `edit_file`, `write_file`, `write_to_file`, `replace_file_content`, `multi_replace_file_content`, `apply_patch`
- `search`: `Grep`, `Glob`, `WebSearch`, `WebFetch`, `search_web`, `grep_search`, `find_by_name`, `read_url_content`
- `agent`: `Agent`, `Task`, `TaskCreate`, `TaskUpdate`, `TaskList`, `TaskGet`, `SubagentHandback`, `SendMessage`, `TaskStop`, `advisor`, `spawn_agent`, `wait_agent`, `invoke_subagent`, `define_subagent`, `manage_subagents`, `send_message`, `swarm`, `run_workflow`, `delegate_task`
- `other`: all other tool names

## Harness extraction and pairing

- **Claude Code**: Extract `tool_use` and `server_tool_use` blocks from `assistant` records (`id`, `name`, compact `input` summary). Extract `tool_result` blocks from `user` records (`tool_use_id`, `is_error`, and `content` excerpt only when `is_error` is `true`), skipping successful `tool_result` content without allocating. Extract `advisor_tool_result` blocks from `assistant` records (`advisor_redacted_result` maps to `ok` without reading `encrypted_content`; `advisor_tool_result_error` maps to `error` with `error_code` excerpt).
- **Codex**: Extract `custom_tool_call` and `function_call` (`call_id`, `name`, compact `input`/`arguments` summary). Pair `custom_tool_call_output` and `function_call_output` by `call_id`, inspecting `.Array` outputs per element, honoring `Script failed`, `Script error:`, and `Script running with cell ID `, prioritizing non-zero/zero plain-text header exit markers (`Exit code: ` / `Process exited with code `) before payload JSON, unwrapping `status: "fulfilled"` `value` objects, and detecting errors from `status: "rejected"`, `exit_code != 0` (top-level or `metadata.exit_code`), `isError: true`, `status` in `{"error", "failed"}`, or non-zero plain-text exit markers.
- **Antigravity (`agy` and `agy-t3`)**: Extract `PLANNER_RESPONSE.tool_calls[]` (`name`, compact `args` summary) with `call_id` set to `step:<step_index + 1 + idx>` (empty when `step_index` is absent). Scan `GENERIC` and legacy typed result records (`RUN_COMMAND`, `VIEW_FILE`, `LIST_DIRECTORY`, `CODE_ACTION`, `GREP_SEARCH`, `SEARCH_WEB`, `ASK_QUESTION`, `READ_URL_CONTENT`, `INVOKE_SUBAGENT`) for `status`, `exit_code`, `error`, and `created_at` while skipping `content` completely. Treat `INVALID` as `error` and skip `CANCELED` with zero allocation. Pair results by `step:<step_index>` against the latest matching `call_seq` (preserving pre-rewind rows), defer result-before-call records until their `PLANNER_RESPONSE` arrives, and fall back to FIFO only when `call_id` is empty.

## CLI commands (Milestone 2)

- `aglog tools [--by tool|category|harness|project|day|model] [--harness ...] [--category ...] [--project SUBSTR] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--sort calls|errors|rate] [--include-subagents] [--limit N] [--no-sync] [--json]`
- `aglog errors [QUERY] [--harness ...] [--tool SUBSTR] [--category ...] [--project SUBSTR] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--limit N] [--no-sync] [--json]`
- `aglog show <SESSION_ID> [--max-chars N] [--tools] [--include-subagents] [--no-sync] [--json]` (adds additive `tool_calls` array to JSON output; empty when `--tools` is omitted)
- Share one aligned table formatter between `aglog stats` and `aglog tools`, fixing the extra blank line between rows in `aglog stats`.

## Non-goals for v0.2

- TUI layout changes in `aglog tui`.
- Cost estimation from token pricing tables.
- Additional harness adapters.
- Storing full tool stdout blobs or reading live WAL SQLite databases.
- Release binary packaging workflows.

## Milestones

1. **Milestone 1 (Spec, Schema V2, parsers, and incremental backfill).** Add `docs/SPEC_v0.2.md`, tool domain types, Schema V2 migration with `WHEN`-guarded `tool_errors_fts`, tool/error extraction across all three parser families (`@budget` guarded), `verify` idempotency tests, and real-log validation.
2. **Milestone 2 (Queries, CLI commands, shared table formatter, and real-log measurements).** Implement `aglog tools`, `aglog errors`, `aglog show --tools`, fix `aglog stats` row spacing, add offline tests, and measure query latency and DB growth against real local logs.
3. **Milestone 3 (Docs, OSS audit, and v0.2.0 release).** Update `README.md`, run comment/leak audits, verify CI green, publish `v0.2.0`, and upgrade `~/.local/bin/aglog`.
