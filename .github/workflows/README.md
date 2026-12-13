# Shared workflows

Reusable GitHub Actions workflows for every CodeBloodedAI repo. Call them instead of copying CI between projects, so a fix here lands everywhere.

| Workflow | Does | Inputs |
| --- | --- | --- |
| `reusable-lint.yml` | ShellCheck, ruff, markdownlint-cli2 | `shell`, `python`, `markdown`, `python-version` |
| `reusable-test.yml` | Test matrix across OSes and Python versions; pytest, bats or npm | `language` (required), `python-versions`, `node-version`, `os`, `test-command` |
| `reusable-release.yml` | On a `vX.Y.Z` tag: validates SemVer, pulls notes from `CHANGELOG.md` (or auto-generates them), creates the GitHub release, optionally attaches Python builds | `python-build` |

## Example: a shell project

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
jobs:
  lint:
    uses: codebloodedai/.github/.github/workflows/reusable-lint.yml@main
    with:
      shell: true
  test:
    uses: codebloodedai/.github/.github/workflows/reusable-test.yml@main
    with:
      language: shell
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    uses: codebloodedai/.github/.github/workflows/reusable-release.yml@main
    permissions:
      contents: write
```

Starter versions of these files appear in each repo's **Actions → New workflow** page under "By CodeBloodedAI" (from [`workflow-templates/`](../../workflow-templates)).
