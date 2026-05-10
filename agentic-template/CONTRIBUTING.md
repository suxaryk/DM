# Contributing to This Project

Thank you for contributing! This guide explains how to set up your development environment, follow our standards, and contribute effectively.

## 📋 Table of Contents

1. [Development Setup](#development-setup)
2. [Development Workflow](#development-workflow)
3. [Code Standards](#code-standards)
4. [Testing Requirements](#testing-requirements)
5. [Commit Messages](#commit-messages)
6. [Pull Request Process](#pull-request-process)
7. [Reporting Issues](#reporting-issues)
8. [Tasks and Planning](#tasks-and-planning)

---

## 🛠️ Development Setup

### Prerequisites

- **JDK 17 or later** (LTS recommended)
  ```bash
  java -version
  ```
- **Gradle 8.0+** (included via wrapper, no install needed)
- **Git**
- **IDE**: IntelliJ IDEA (recommended) or VS Code with Kotlin/Java extensions

### Clone and Setup

```bash
# Clone the repository
git clone https://github.com/YOUR-ORG/your-project.git
cd your-project

# Build the project
./gradlew build

# Run tests
./gradlew test

# Run linting
./gradlew ktlintCheck  # For Kotlin projects

# Format code
./gradlew ktlintFormat
```

### IDE Setup

**IntelliJ IDEA:**
- Import project as Gradle project
- Go to Settings → Languages & Frameworks → Kotlin → Code Style
- Import code style from `.idea/codeStyleSettings.xml` if it exists

**VS Code:**
- Install "Kotlin Language" and "Gradle for Java" extensions
- Install "Spotless Toggle" extension for formatting (optional)

---

## 🔄 Development Workflow

### 1. Create a Feature Branch

```bash
# Update main
git checkout main
git pull origin main

# Create feature branch (use descriptive names)
git checkout -b feature/user-authentication
git checkout -b fix/login-timeout-issue
```

Branch naming convention:
- `feature/description` - New features
- `fix/description` - Bug fixes
- `refactor/description` - Code refactoring
- `docs/description` - Documentation updates
- `chore/description` - Build, CI, dependency updates

### 2. Work on Your Feature

```bash
# Make changes, commit regularly
git add .
git commit -m "feat: add user login endpoint"

# Keep up with main
git fetch origin
git rebase origin/main  # or merge if rebasing causes issues
```

### 3. Test Before Pushing

```bash
# Run all tests
./gradlew test

# Run specific test class
./gradlew test --tests com.example.LoginServiceTest

# Check code quality
./gradlew ktlintCheck
./gradlew detekt  # If detekt is configured

# Run all checks (recommended before push)
./gradlew check
```

### 4. Push and Create PR

```bash
git push origin feature/user-authentication
```

Then create a Pull Request on GitHub using the [PR Template](.github/PULL_REQUEST_TEMPLATE.md).

---

## 📝 Code Standards

### Follow These Documents

1. **[docs/standards/coding-style.md](docs/standards/coding-style.md)** - Naming, formatting, structure
2. **[docs/standards/testing-policy.md](docs/standards/testing-policy.md)** - Test requirements
3. **[docs/standards/commit-messages.md](docs/standards/commit-messages.md)** - Git commit format

### Quick Checklist

- ✅ Follows Kotlin coding style (or Java conventions if Java project)
- ✅ Code is formatted (run `./gradlew ktlintFormat`)
- ✅ Meaningful variable and function names
- ✅ No commented-out code
- ✅ No `println()` debugging left in (use proper logging)
- ✅ KDoc comments on public APIs (when non-obvious)

### Code Review Expectations

Reviewers will check:
- Code follows standards in `docs/standards/`
- Tests cover the new code (see testing policy)
- No security issues (especially for crypto/auth code)
- Architecture aligns with `docs/architecture/system-design.md`
- Commits are logical and well-described

---

## 🧪 Testing Requirements

**Read**: [docs/standards/testing-policy.md](docs/standards/testing-policy.md)

### Key Rules

1. **Never delete tests** - Only modify or extend them
2. **New features must have tests** - Minimum coverage as defined in testing-policy.md
3. **Bug fixes need tests** - Write a test that fails with the old code
4. **Test naming**: `test_<function>_<scenario>_<expected>` or descriptive names
5. **Run locally before pushing**: `./gradlew test`

### Example Test (Kotlin with Kotest)

```kotlin
class LoginServiceTest {
    private val userRepository = mockk<UserRepository>()
    private val service = LoginService(userRepository)

    @Test
    fun `loginWithEmail returns user when credentials valid`() {
        // Arrange
        val user = User(email = "test@example.com", password = "hashed")
        every { userRepository.findByEmail("test@example.com") } returns user

        // Act
        val result = service.loginWithEmail("test@example.com", "password")

        // Assert
        assertThat(result).isEqualTo(user)
    }
}
```

---

## 📮 Commit Messages

Follow [docs/standards/commit-messages.md](docs/standards/commit-messages.md).

**Format**:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`

**Examples**:
```
feat(auth): add OAuth2 provider support

fix(api): handle null pointers in user endpoint

test(login): add test for invalid email validation

docs(architecture): add C4 diagram
```

---

## 🔀 Pull Request Process

1. **Create PR using template** (`.github/PULL_REQUEST_TEMPLATE.md`)
2. **Fill in all sections**:
   - Description of changes
   - Related issues (e.g., Closes #123)
   - Type of change (feature/fix/refactor)
   - Testing checklist
   - Breaking changes (if any)

3. **Wait for reviews**:
   - At least one approval required
   - All CI checks must pass (GitHub Actions)
   - No conflicts with main branch

4. **Address feedback**:
   - Respond to review comments
   - Make requested changes in new commits
   - Request re-review after changes

5. **Merge**:
   - Squash or rebase merge (prefer squash for small PRs)
   - Delete branch after merging

---

## 🐛 Reporting Issues

Use GitHub Issues with the appropriate template:

### Bug Reports
- Use [.github/ISSUE_TEMPLATE/bug_report.md](.github/ISSUE_TEMPLATE/bug_report.md)
- Include **steps to reproduce**, **expected behavior**, **actual behavior**
- Attach logs, screenshots, or error traces

### Feature Requests
- Use [.github/ISSUE_TEMPLATE/feature_request.md](.github/ISSUE_TEMPLATE/feature_request.md)
- Describe the problem you're solving
- Suggest a solution
- Link to related architecture docs if applicable

### Documentation Issues
- Use [.github/ISSUE_TEMPLATE/documentation.md](.github/ISSUE_TEMPLATE/documentation.md)
- Point out what's missing or unclear
- Suggest improvements

---

## 📂 Tasks and Planning

### Active Work

Current tasks are in **[docs/tasks/active/](docs/tasks/active/)** - one file per task.

When starting work on a task:
1. Move it from `docs/tasks/backlog.md` to a file in `docs/tasks/active/`
2. Create a branch for the task
3. Update the task file with your progress
4. Move to `docs/tasks/completed/` when done

### Roadmap

Long-term planning in [docs/tasks/roadmap.md](docs/tasks/roadmap.md).

### Architecture Decisions

When making significant technical decisions:
1. Document in `docs/decisions/` as an ADR
2. Use template: `NNNN-short-title.md`
3. Include: Context, Decision, Consequences, Alternatives

Example: [docs/decisions/0001-template-structure.md](docs/decisions/0001-template-structure.md)

---

## 🚀 Continuous Integration

GitHub Actions runs automatically on:
- **Push to any branch** - Run tests, linting
- **Pull requests** - Same checks + code quality analysis
- **Tags** - Build and create release (optional)

Check `.github/workflows/` for configuration.

Workflow status is shown in PR checks. All must pass before merge.

---

## ❓ Questions?

- **Architecture questions** → Ask in [docs/decisions/](docs/decisions/) context
- **Code style questions** → See [docs/standards/coding-style.md](docs/standards/coding-style.md)
- **Test policy** → See [docs/standards/testing-policy.md](docs/standards/testing-policy.md)
- **Agent roles** → See [AGENTS.md](AGENTS.md)

---

**Thank you for contributing!** 🎉
