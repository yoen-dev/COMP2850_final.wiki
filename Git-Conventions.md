# Git Conventions

**NourishWell — Good Food & Healthy Eating — COMP2850**

This page records the Git workflow and conventions agreed by the team during the project.

---

## Branching Strategy

The team used a feature branch workflow:

- **`main` branch** — production-ready code only
- **Feature branches** — all development work happens on separate branches
- **Pull requests** — required before merging into `main`

### Branch Naming

Feature branches should use descriptive names:

```
feature/food-diary
feature/recipe-search
feature/professional-dashboard
bugfix/login-validation
```
---

## Workflow

### 1. Starting New Work

```bash
# Pull latest main
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/your-feature-name
```

### 2. During Development

```bash
# Commit regularly with clear messages
git add .
git commit -m "Add food diary logging functionality"

# Push to remote
git push origin feature/your-feature-name
```

### 3. Merging to Main

1. Create a pull request on GitHub
2. Request review from at least one other team member
3. Address any review comments
4. Merge only after approval and passing checks

---

## Commit Message Guidelines

Commit messages should be clear and descriptive:

**Good examples:**
- `Add authentication API endpoints`
- `Fix recipe search validation bug`
- `Update professional dashboard client list`
- `Improve accessibility contrast for dark mode`

**Avoid:**
- `update`
- `fix bug`
- `changes`
- `wip`

---

## Code Review Rules

Before merging a pull request:

- At least one team member must review the code
- All discussions must be resolved
- Code must follow agreed standards (see below)
- Tests should pass (if applicable)

---

## Code Standards

### Frontend

- Consistent indentation (2 spaces)
- Meaningful variable and function names
- Comments for complex logic
- No console.log statements in production code

### Backend

- Follow Kotlin coding conventions
- Use KDoc for public methods
- Meaningful commit messages for API changes

---

## Protected Branches

The `main` branch is protected:

- No direct commits allowed
- Must use pull requests
- Requires at least one approval
- Must pass automated checks (if configured)

---

## When Things Go Wrong

If you accidentally commit to `main`:

```bash
# Don't push! Create a new branch instead
git branch feature/accidental-commit
git reset --hard origin/main
git checkout feature/accidental-commit
```

If you need to undo a pushed commit, ask the team before using `git revert` or `git reset`.

---

## GitHub Project Board

The team used the GitHub Project Board to track:

- User stories (as issues)
- Bugs and issues
- Task assignments
- Progress status

Each issue should be linked to the relevant branch or pull request.

---

## Summary

These conventions helped the team:

- Keep `main` stable and deployable
- Track who made which changes
- Review code before integration
- Avoid merge conflicts
- Maintain code quality

The conventions were agreed during Meeting 2 (11 March 2025) and documented in the GitHub collaboration guide published on 19 March 2025.