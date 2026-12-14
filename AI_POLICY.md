# AI Contribution Policy

Contributors may use AI coding assistants while working on this repository, provided a human contributor directs the change, verifies every behavior, and accepts full responsibility for the result.

## Core Rules

1. **Human authorship and accountability.** Every pull request, issue, and design proposal must be authored, understood, and reviewed by a human.
2. **Zero AI attribution.** Preserve the real human author and committer in git history and documentation. Omit AI author or co-author trailers, AI session identifiers, and generated-by or generated-with notices.
3. **Deterministic check verification.** Every change must pass `scripts/lint-skills.sh`, `scripts/validate-plugins.sh`, `shellcheck`, and `scripts/test-skills.sh` before landing.
4. **Public-safety boundaries.** Never commit private prompts, session transcripts, credentials, internal DNS hostnames, RFC 1918 private network addresses, personal webmail addresses, or developer home paths. Use RFC 5737 (`198.51.100.0/24`) and RFC 2606 (`example.test`) conventions.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
