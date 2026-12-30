# aglog

A local-only CLI and TUI written in Blood `v0.0.27` for indexing, searching, inspecting, and summarizing conversation logs across Claude Code, Codex, Antigravity CLI, and T3 Code Antigravity sessions.

See [docs/SPEC.md](docs/SPEC.md) for the v0.1 requirements, architecture, non-goals, and milestones.

## Setup

Install Blood `v0.0.27` locally through `mise.toml`.

```sh
mise trust && mise install
```

## Commands

```sh
aglog index [--full] [--json]
aglog search [QUERY] [--harness claude|codex|agy|agy-t3] [--project SUBSTR] [--model SUBSTR] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--limit N] [--no-sync] [--json]
aglog show <SESSION_ID> [--max-chars N] [--include-subagents] [--no-sync] [--json]
aglog stats [--by day|harness|model|project] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--include-subagents] [--no-sync] [--json]
```

## Status

Milestone 2 is complete (`index`, `search`, `show`, `stats` with `--json`, automatic incremental sync, and `--no-sync`). Milestone 3 (`aglog tui` and OSS readiness checks) is next.

## License

This repository uses the MIT License. See [LICENSE](LICENSE).
