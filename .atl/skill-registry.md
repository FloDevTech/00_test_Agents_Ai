# Skill Registry

Project: `00_test`
Updated: `2026-05-01`

## User Skills Trigger Table

| Skill | Source | Trigger |
|---|---|---|
| `github-pr-git-best-practices` | project | Create/open/prepare PRs, Git/GitHub branch/commit workflow guidance |
| `python-docstring-assistant` | project | Writing/updating Python functions or improving docstrings/help/autodoc |
| `branch-pr` | user | Creating a pull request or preparing changes for review |
| `issue-creation` | user | Creating GitHub issues, bug reports, or feature requests |
| `go-testing` | user | Writing Go tests, teatest/Bubbletea TUI testing, adding Go test coverage |
| `skill-creator` | user | Creating a new skill or documenting reusable AI instructions |
| `judgment-day` | user | Trigger phrases: judgment day / adversarial dual review |

## Compact Rules

### `github-pr-git-best-practices`
- One PR = one goal; keep diffs focused.
- Use conventional commits.
- Do not force-push to `main`/`master`.
- PR body should include why, changes, validation, risk, rollback.

### `python-docstring-assistant`
- Use Google-style docstrings for Python functions.
- Include `Args` for all parameters.
- Include `Returns` when applicable.
- Include `Raises` when meaningful.
- Include at least one realistic `Example`.

### `branch-pr`
- Every PR must link an approved issue.
- Every PR must have exactly one `type:*` label.
- Branch names must use `type/description` pattern.
- Use conventional commit format.

### `issue-creation`
- Use issue templates, not blank issues.
- Ensure required fields are completed.
- Approval label is required before PR.

### `go-testing`
- Prefer table-driven tests in Go.
- Use deterministic test setup and explicit assertions.
- Use `go test` plus coverage when relevant.

### `skill-creator`
- Create reusable skills only for repeated patterns.
- Keep `SKILL.md` concise with frontmatter + triggers.

### `judgment-day`
- Run two independent blind reviewers in parallel.
- Synthesize confirmed vs suspect findings.
- Re-judge after fixes before approval.

## Project Conventions Sources

- `AGENTS.md` (project root)
- `README.md` (project context and structure)
