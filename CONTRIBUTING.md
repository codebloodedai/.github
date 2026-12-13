# Contributing to CodeBloodedAI

These standards apply to every CodeBloodedAI repository. A repo's own `CONTRIBUTING.md` can add to them (setup steps, test commands) but doesn't relax them.

## Project status

Every repo is labeled on the [org profile](https://github.com/codebloodedai):
🟢 **Active** projects get reviews and releases. 🧪 **Experimental** projects are shared as-is, so PRs may wait or be declined.
📦 **Archived** projects are read-only. Fork them instead.

## Before you start

- **Search first.** Check open issues and PRs so you don't duplicate work.
- **Open an issue for anything non-trivial.** Typos and small fixes can go straight to a PR. New features, behavior changes and refactors need an issue first so we agree on the approach before you write code.
- **Security bugs never go in public issues.** See [SECURITY.md](SECURITY.md).

## Development workflow

1. Fork the repo and create a branch from `main`:
   `feature/<short-name>`, `fix/<short-name>`, `docs/<short-name>` or `chore/<short-name>`.
2. Keep each PR to one logical change. Two unrelated fixes means two PRs.
3. Run the repo's lint and tests locally before pushing (each README says how).
4. Open a PR using the template and fill in every section.
5. CI must be green before review. A maintainer reviews, and the PR is squash-merged.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional scope>): <imperative summary, 72 chars max>

<optional body: what changed and why, not how>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `chore`, `ci`. Mark breaking changes with `!` after the type (`feat!: ...`) and explain them in the body.

## Code standards

### All languages

- Readable beats clever. Code should be small enough to read in one sitting.
- No new runtime dependency without a reason stated in the PR. Zero dependencies is the default.
- No secrets, tokens, personal data or machine-specific paths in code, tests, fixtures or examples.
- Public functions and commands get a short doc comment or help text.
- Every behavior change comes with a test, or a note in the PR explaining why one isn't practical.

### Shell

- `#!/usr/bin/env bash` with `set -euo pipefail`.
- Must pass [ShellCheck](https://www.shellcheck.net/) with no warnings.
- Quote every variable expansion. Prefer POSIX tools plus `jq`.

### Python

- Supports the oldest Python version listed in the repo's `pyproject.toml`.
- Must pass `ruff check` and `ruff format --check`.
- Type hints on public interfaces; tests with `pytest`.

### Markdown and docs

- Must pass `markdownlint-cli2`.
- Update the README and CHANGELOG in the same PR as the change they describe.

## Versioning and releases

- Projects follow [Semantic Versioning](https://semver.org/).
- Releases are cut by maintainers by pushing a `vX.Y.Z` tag, which runs the shared release workflow.
- User-facing changes go under `## [Unreleased]` in `CHANGELOG.md` ([Keep a Changelog](https://keepachangelog.com/) format).

## Shared CI

Repos reuse the org workflows in this repository instead of copying CI around. See [workflows/README](.github/workflows/README.md).

## Conduct

Be direct, be respectful, critique the code and not the person. Harassment or bad-faith behavior gets you removed.

## License

By contributing, you agree your contributions are licensed under the repository's license (MIT unless stated otherwise).
