# Contributing

Start with [README.md](README.md) and [AGENTS.md](AGENTS.md). Keep changes focused, offline-verifiable, and backwards-compatible for downstream consumers pinning commits.

## Before You Start

1. Branch from `main` and keep changes scoped to one outcome.
2. Keep `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` byte-identical when updating agent instructions.
3. Run local checks before opening a pull request:
   - `scripts/lint-skills.sh`
   - `scripts/validate-plugins.sh`
   - `shellcheck scripts/*.sh plugins/*/skills/*/scripts/*.sh`
   - `scripts/test-skills.sh`
4. Confirm zero credentials, RFC 1918 literals, internal DNS hostnames, personal webmail addresses, developer home paths, or AI attribution trailers appear in diffs or commit messages.
5. Land all changes through a pull request; never push directly to `main`.
