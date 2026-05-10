# Commit Message Guidelines

Follow these conventions for all commit messages. This ensures clear project history and enables automated changelog generation.

---

## Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

---

## Type

Must be one of:

| Type | Purpose |
|------|---------|
| **feat** | New feature |
| **fix** | Bug fix |
| **refactor** | Code refactoring (no behavior change) |
| **perf** | Performance improvement |
| **docs** | Documentation changes |
| **test** | Adding/updating tests |
| **chore** | Build process, dependencies, tooling |
| **ci** | CI/CD configuration changes |
| **style** | Code style (formatting, whitespace) |

---

## Scope

Optional, but recommended. Indicates what part of the system changed:

```
feat(auth): add OAuth2 provider
fix(api): handle null user reference
docs(architecture): add C4 diagram
test(repository): add edge case tests
```

**Examples of good scopes**:
- `auth`, `user`, `email`, `payment` - Feature areas
- `api`, `service`, `repository`, `model` - Layers
- `gradle`, `docker`, `github-actions` - Tooling

---

## Subject

- Imperative mood ("add", not "adds" or "added")
- Don't capitalize first letter
- No period (.) at end
- Max 50 characters
- Describe WHAT changed, not WHY

```
✓ Good
feat(user): add password reset functionality
fix(api): prevent null pointer in user endpoint
docs: update deployment instructions

✗ Bad
feat(user): adds password reset functionality  # "adds" not imperative
fix(api): Fixed NullPointerException  # Capitalized, unnecessary detail
docs: Updated the documentation files  # Too detailed
```

---

## Body

Optional but recommended for non-trivial changes.

- Use imperative mood ("add" not "added")
- Explain WHAT and WHY, not HOW
- Wrap at 72 characters
- Separate from subject with blank line
- Use bullet points for multiple changes

```
feat(auth): add JWT token refresh mechanism

Add automatic token refresh to prevent session timeouts.
Tokens are refreshed when expired, and old tokens are
invalidated to prevent token reuse attacks.

- Generate refresh tokens with 7-day expiration
- Validate refresh token before issuing new access token
- Log token refreshes for audit trail
```

---

## Footer

Optional. Use for references to issues and breaking changes.

### Issue References

```
Closes #123
Closes #456, #789
```

### Breaking Changes

```
BREAKING CHANGE: The API endpoint /api/users has been moved to /api/v2/users
```

### Full Example

```
feat(api): add user search endpoint

Implement full-text search for users by name and email.
Uses PostgreSQL full-text search for performance.

- Create search_users stored procedure
- Add endpoint POST /api/users/search
- Return paginated results (default 20 per page)

Closes #234
```

---

## Examples

### Feature

```
feat(payment): add Stripe payment integration

Integrate Stripe API for payment processing.
- Create Stripe service wrapper
- Add payment endpoint
- Store payment records in database

Closes #145
```

### Bug Fix

```
fix(auth): prevent session fixation vulnerability

Sessions were not being invalidated after password change,
allowing attackers to maintain access with old session IDs.

Closes #456
```

### Refactoring

```
refactor(service): extract user validation logic

Move user validation to separate UserValidator class
to improve testability and reusability.
```

### Documentation

```
docs: add API reference guide

Add comprehensive REST API documentation including
request/response examples and error codes.
```

### Test

```
test(repository): add edge case tests for user queries

Add tests for:
- Null email handling
- Special characters in names
- Empty result sets
```

### Chore

```
chore(gradle): upgrade Kotlin to 1.9.0

Bump Kotlin compiler version for latest language features
and performance improvements.

Also updates JVM target to 17.
```

---

## Tools

### Git Hooks (Optional)

Use a pre-commit hook to validate commit messages:

```bash
#!/bin/bash
# .git/hooks/commit-msg

msg=$(cat "$1")

# Check type
if [[ ! $msg =~ ^(feat|fix|refactor|perf|docs|test|chore|ci|style) ]]; then
    echo "❌ Commit type must be one of: feat, fix, refactor, perf, docs, test, chore, ci, style"
    exit 1
fi

# Check subject length
if [[ ! $msg =~ ^[a-z]+(\([^)]+\))?: .{1,50}$ ]]; then
    echo "❌ Subject must be max 50 characters and lowercase"
    exit 1
fi

echo "✓ Commit message is valid"
exit 0
```

### Conventional Commits

This guide follows [Conventional Commits](https://www.conventionalcommits.org/) standard.

---

## Commit Frequency

### Good Practices

✓ **DO**:
- Commit frequently (multiple times per feature)
- Keep commits focused on a single logical change
- Write meaningful commit messages
- Group related changes in a single commit

✗ **DON'T**:
- Commit entire features in one massive commit
- Use generic messages like "fixes" or "updates"
- Mix unrelated changes in one commit
- Commit without a descriptive message

### Example Workflow

```bash
# Start feature branch
git checkout -b feat/user-authentication

# Commit 1: Set up authentication service
git commit -m "feat(auth): create AuthenticationService class"

# Commit 2: Add JWT token generation
git commit -m "feat(auth): add JWT token generation logic"

# Commit 3: Add tests
git commit -m "test(auth): add token generation tests"

# Commit 4: Add API endpoint
git commit -m "feat(api): add POST /auth/login endpoint"

# All related but logical, separate commits
```

---

## Reviewing Commits

When reviewing a PR, check commit messages:

- [ ] Type is one of the valid types
- [ ] Subject is imperative mood and under 50 chars
- [ ] Message explains the WHY, not just the WHAT
- [ ] Each commit is a logical unit of change
- [ ] Footer references related issues or breaking changes

---

## Amending Commits

If you need to fix a commit message:

```bash
# Amend the latest commit message
git commit --amend -m "fix(api): correct endpoint path"

# Push with force (only if not yet pushed)
git push --force

# If already pushed, create a new commit instead
git commit -m "fix: update previous commit message"
```

---

## Changelog Generation

These commit messages can be used to auto-generate changelogs:

```
## [v1.2.0] - 2024-03-15

### Features
- add JWT token refresh mechanism (auth)
- add user search endpoint (api)

### Bug Fixes
- prevent null pointer in user endpoint (api)
- prevent session fixation vulnerability (auth)

### Refactoring
- extract user validation logic (service)

### Documentation
- add API reference guide
```

Tools like [commitizen](https://commitizen-tools.github.io/commitizen/) can automate this.

---

**Related**: [coding-style.md](coding-style.md) | [CONTRIBUTING.md](../../CONTRIBUTING.md)

Last Updated: [Date]
