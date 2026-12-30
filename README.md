# aglog

A local-only CLI and TUI written in Blood `v0.0.27` for indexing, searching, inspecting, and summarizing conversation logs across Claude Code, Codex, Antigravity CLI, and T3 Code Antigravity sessions.

See [docs/SPEC.md](docs/SPEC.md) for the v0.1 requirements, architecture, non-goals, and milestones.

## Setup

Install Blood `v0.0.27` locally through `mise.toml`.

```sh
mise trust && mise install
```

## Status

Repository initialized with the v0.1 specification. Implementation starts at Milestone 1 (foundation, JSONL parsers, `bsqlite` incremental index with CJK bigram FTS5, and `aglog index`).

## License

This repository uses the MIT License. See [LICENSE](LICENSE).
