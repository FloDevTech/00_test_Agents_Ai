---
name: github-pr-git-best-practices
description: >
  Create clean GitHub pull requests using strong Git hygiene and conventional
  commit practices.
  Trigger: When the user asks to create/open/prepare a PR or asks for Git/GitHub
  workflow guidance for branches, commits, and review-ready pull requests.
license: Apache-2.0
metadata:
  author: gentleman-programming
  version: "1.1"
---

## When to Use

- User asks to create or open a pull request on GitHub.
- User asks how to structure commits before creating a PR.
- User needs branch naming, commit messaging, and PR checklist guidance.

## Critical Patterns

- Keep one PR focused on one goal; avoid unrelated file changes.
- Use `master` as default base branch for this repository.
- Use branch names as `type/short-description` in lowercase.
- Use Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
- Never force-push to `main`/`master`.
- Rebase or merge from base branch before opening PR if branch is stale.
- PR body must explain why, what changed, risk, and rollback plan when relevant.
- Link issue when available using `Closes #N`.

## Repository Defaults

| Setting | Value |
|------|------|
| Base branch | `master` |
| PR template file | Not present by default |
| GitHub workflow checks | Not present by default |
| Labels policy | Optional unless repository rules require them |

## Branch and Commit Rules

| Topic | Rule | Example |
|------|------|---------|
| Branch naming | `type/description` | `feat/add-pr-skill` |
| Allowed types | `feat`, `fix`, `docs`, `refactor`, `test`, `chore` | `fix/pr-template-checklist` |
| Commit format | `type(scope): short description` | `docs(skills): add PR workflow skill` |
| Commit size | Small, logical, reviewable | Separate docs from code changes |

## PR Checklist

- Branch is up to date with target base branch.
- No accidental files (secrets, temp files, local configs).
- Scope is single-purpose and diff is focused.
- Commit messages follow conventional commit format.
- Tests/lint relevant to the change were executed.
- PR description includes: Summary, Why, Risks, Validation.

## PR Body Template (inline, no file dependency)

```md
## Summary
-

## Why
-

## Changes
-

## Validation
- [ ] Relevant tests executed
- [ ] Lint/checks executed

## Risks
-

## Rollback
-

Closes #<issue-number>
```

## Commands

```bash
# 1) Start from updated base branch
git checkout master
git pull --ff-only

# 2) Create feature branch
git checkout -b docs/add-pr-workflow-skill

# 3) Review and stage changes
git status
git diff
git add <files>

# 4) Commit with conventional commit format
git commit -m "docs(skills): add GitHub PR best-practices skill"

# 5) Push and track
git push -u origin docs/add-pr-workflow-skill

# 6) Create PR with GitHub CLI (inline body)
gh pr create --base master --title "docs(skills): add GitHub PR best-practices skill" --body "$(cat <<'EOF'
## Summary
-

## Why
-

## Changes
-

## Validation
- [ ] Relevant tests executed
- [ ] Lint/checks executed

## Risks
-

## Rollback
-

Closes #<issue-number>
EOF
)"
```

## Optional Team Conventions

- If your team uses labels, add exactly one type label (`type:feature`, `type:bug`, `type:docs`, etc.).
- If your team requires issue approval, verify issue state before opening PR.

## Anti-Patterns

- Huge PRs mixing refactor + feature + formatting.
- Commit messages like "update" or "fix stuff".
- Opening PR with failing checks.
- Force-pushing shared branch history without team agreement.

## Resources

- **GitHub CLI**: `gh pr create`, `gh pr view`, `gh pr checks`
- **Conventional Commits**: https://www.conventionalcommits.org/
