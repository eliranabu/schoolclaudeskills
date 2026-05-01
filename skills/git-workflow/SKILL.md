---
name: git-workflow
description: >
  Professional Git commit messages, branching strategy, and PR workflow.
  Activate for git operations, commit writing, branch management, or PR creation.
origin: SchoolClaude
tools: Bash, Read
---

# Git Workflow

## When to Activate
- Writing commit messages
- Creating branches for features/fixes
- Setting up PR descriptions
- Resolving merge conflicts
- Git history cleanup

## Core Patterns

- **Conventional Commits**: `type(scope): description` — types: feat, fix, docs, style, refactor, test, chore
- **Branch naming**: `feature/TICKET-123-short-description`, `fix/login-redirect-loop`, `chore/update-deps`
- **Atomic commits**: One logical change per commit — never mix refactor + feature in same commit
- **Commit body**: Explain WHY not WHAT; the diff shows what, the message explains intent
- **Signed commits**: `git config commit.gpgsign true` for verified commits on main
- **Rebase over merge**: Use `git rebase main` to keep linear history on feature branches
- **Squash before merge**: Squash WIP commits into meaningful units before PR merge
- **PR template**: Problem → Solution → Testing → Screenshots (for UI changes)
- **Protected branches**: `main` and `staging` require PR + review + passing CI
- **Git hooks**: pre-commit for lint, commit-msg for conventional format validation

## Example Usage

```bash
# Perfect commit message
git commit -m "feat(auth): add refresh token rotation

Implement sliding session windows to prevent token theft.
Old tokens are immediately invalidated on refresh.

Closes #234"

# Create feature branch from up-to-date main
git checkout main && git pull && git checkout -b feature/PROJ-456-user-avatars

# Interactive rebase to clean up WIP commits
git rebase -i HEAD~5

# Amend last commit message without changing files
git commit --amend --no-edit
```

## Key Principles
1. Commits are documentation — future you will thank present you
2. Never force-push to shared branches
3. Keep branches short-lived (< 3 days) to avoid drift
4. Always pull --rebase to avoid unnecessary merge commits
5. Tag releases semantically: v1.2.3 = major.minor.patch
