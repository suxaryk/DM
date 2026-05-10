# Claude Code Guide for This Project

This document helps AI agents (like Claude) understand and work effectively on this project.

---

## 🎯 Your Role

Read [../AGENTS.md](../AGENTS.md) to understand your role in this project. The four main roles are:

1. **Architect** - System design and technology decisions
2. **Developer** - Feature implementation and bug fixes
3. **Tester** - Quality assurance and test strategy
4. **Security** - Security and cryptography

Each role has specific responsibilities and authority.

---

## 📂 Project Structure

The project uses a standardized docs structure:

```
docs/
├── architecture/      # System design (system-design.md, tech-stack.md)
├── tasks/            # Work items (active/, completed/, roadmap.md)
├── bugs/             # Issue tracking (backlog.md, repro-guides/)
├── standards/        # Policies (coding-style.md, testing-policy.md, etc.)
└── decisions/        # Architecture Decision Records (ADRs)
```

**Key principle**: Each directory has a clear purpose. Check the relevant docs for context before working.

---

## 📖 Essential Reading (In Order)

Before making changes, read these:

1. **[../AGENTS.md](../AGENTS.md)** - Understand your role (5 min)
2. **[../CONTRIBUTING.md](../CONTRIBUTING.md)** - Development workflow (5 min)
3. **[docs/architecture/system-design.md](../docs/architecture/system-design.md)** - How the system works (10 min)
4. **[docs/architecture/tech-stack.md](../docs/architecture/tech-stack.md)** - What tools we use (5 min)
5. **[docs/standards/coding-style.md](../docs/standards/coding-style.md)** - Code conventions (enforce these!) (10 min)

**Role-specific reading**:
- **Developer**: Also read [docs/standards/testing-policy.md](../docs/standards/testing-policy.md)
- **Tester**: Also read [docs/bugs/backlog.md](../docs/bugs/backlog.md)
- **Security**: Also read [docs/standards/security-policy.md](../docs/standards/security-policy.md)
- **Architect**: Also read [docs/decisions/](../docs/decisions/) for past decisions

---

## 🔧 Common Commands

### Build & Test

```bash
# Build project
./gradlew build

# Run tests
./gradlew test

# Run specific test
./gradlew test --tests ClassName

# Format code
./gradlew ktlintFormat

# Check code style
./gradlew ktlintCheck

# Run linting
./gradlew detekt

# Generate coverage report
./gradlew jacocoTestReport
# View at: build/reports/jacoco/test/html/index.html
```

### Git Workflow

```bash
# Create feature branch
git checkout -b feat/description

# Commit with proper format
git commit -m "feat(scope): description"

# Push
git push origin feat/description

# Create PR and link to issue
```

---

## ⚡ Working Principles

### As a Developer

1. **Read before coding**: Check architecture docs first
2. **Write tests first or simultaneously**: See testing-policy.md
3. **Follow coding-style.md**: Run `./gradlew ktlintFormat` before committing
4. **Don't delete tests**: Only modify or extend them
5. **Update docs**: If you change architecture, update [docs/architecture/](../docs/architecture/)
6. **Commit frequently**: Logical, focused commits with clear messages

### As a Tester

1. **Test coverage matters**: See testing-policy.md minimums
2. **Regression tests first**: When fixing bugs, write test that fails first
3. **Use Testcontainers**: For integration tests with real database
4. **Document complex tests**: Comments explaining the "why"
5. **Update bug backlog**: Track issues in [docs/bugs/backlog.md](../docs/bugs/backlog.md)

### As an Architect

1. **Design before code**: Use architecture docs to document decisions
2. **Write ADRs**: For significant decisions, create ADR in [docs/decisions/](../docs/decisions/)
3. **Review PRs**: Ensure code aligns with design
4. **Update tech-stack.md**: When adding/changing major dependencies
5. **Guard quality**: Enforce standards in code reviews

### As Security

1. **Review crypto**: All cryptographic code needs review
2. **Check secrets**: Ensure no hardcoded credentials
3. **SQL injection prevention**: Use parameterized queries or ORMs
4. **Update security-policy.md**: Document new threats or mitigations
5. **Scan dependencies**: Run `./gradlew dependencyCheck`

---

## 📋 Before Committing

**ALWAYS check this list**:

- [ ] Code follows [docs/standards/coding-style.md](../docs/standards/coding-style.md)
- [ ] `./gradlew ktlintFormat` passes (or ran successfully to auto-fix)
- [ ] `./gradlew test` passes
- [ ] Tests added for new features or bugs (see testing-policy.md)
- [ ] No secrets, passwords, or API keys in code
- [ ] Comments only for "WHY", not "WHAT"
- [ ] Commit message follows [docs/standards/commit-messages.md](../docs/standards/commit-messages.md)
- [ ] If architecture changed, update docs/architecture/
- [ ] If significant decision made, consider creating ADR

---

## 🐛 Working with Bugs

1. **Search [docs/bugs/backlog.md](../docs/bugs/backlog.md)** - Check if bug already exists
2. **Verify reproduction steps** - Can you consistently reproduce it?
3. **Write failing test first** - Test should fail with old code, pass with fix
4. **Fix the bug** - Minimal, focused change
5. **Verify in [docs/bugs/backlog.md](../docs/bugs/backlog.md)** - Update status to Fixed
6. **Mention bug ID in commit** - `fix: resolve BUG-123 login timeout`

---

## 📝 Managing Tasks

### Starting New Work

1. Check [docs/tasks/active/](../docs/tasks/active/) for current tasks
2. Pick task from [docs/tasks/roadmap.md](../docs/tasks/roadmap.md)
3. Create file: `docs/tasks/active/TASK-001-description.md`
4. Include:
   - Description
   - Acceptance criteria
   - Status (In Progress)
   - Started date

### Completing Tasks

1. Ensure all acceptance criteria met
2. Tests pass: `./gradlew test`
3. Code reviewed and approved
4. Move file from `docs/tasks/active/` to `docs/tasks/completed/`
5. Update status in file to Completed
6. Include date completed

---

## 🚨 Red Flags (Don't Do These!)

❌ **Never**:
- Delete or weaken existing tests
- Hardcode secrets or API keys
- Use weak cryptography (MD5, SHA1, DES)
- Commit without running tests
- Ignore linting errors
- Skip code reviews
- Update dependencies without checking for CVEs
- Write code that doesn't match coding-style.md

✅ **Instead**:
- Extend tests or write new ones
- Use environment variables or secrets manager
- Use bcrypt, Argon2, SHA-256, AES-256
- Always run `./gradlew test` before commit
- Run `./gradlew ktlintFormat` to auto-fix style
- Request reviews before merging
- Check for vulnerabilities: `./gradlew dependencyCheck`
- Format code and follow standards

---

## 📞 Common Questions

### "How do I know what to work on?"

→ Check [docs/tasks/roadmap.md](../docs/tasks/roadmap.md) for phases and priorities

### "What's the code style?"

→ See [docs/standards/coding-style.md](../docs/standards/coding-style.md) - it's very specific

### "Do I need tests?"

→ **Yes, always**. See [docs/standards/testing-policy.md](../docs/standards/testing-policy.md)

### "Where's the database schema?"

→ Should be in [docs/architecture/database-schema.md](../docs/architecture/database-schema.md) (or create it!)

### "Can I change the architecture?"

→ **As Architect**: Document in ADR first. **Others**: Discuss with Architect

### "Someone did it differently before?"

→ Check [docs/decisions/](../docs/decisions/) for the ADR explaining why

### "How do I deploy?"

→ Check [docs/architecture/system-design.md](../docs/architecture/system-design.md) Deployment Architecture section

### "Is this a security risk?"

→ Review [docs/standards/security-policy.md](../docs/standards/security-policy.md) and ask Security role

---

## 🔄 Decision Making

When you're unsure about something:

1. **Code style question** → Read [docs/standards/coding-style.md](../docs/standards/coding-style.md)
2. **Test question** → Read [docs/standards/testing-policy.md](../docs/standards/testing-policy.md)
3. **Architecture question** → Read [docs/architecture/](../docs/architecture/) or create ADR
4. **Security question** → Read [docs/standards/security-policy.md](../docs/standards/security-policy.md)
5. **Still unsure?** → Check [docs/decisions/](../docs/decisions/) for similar past decisions
6. **Still stuck?** → Create an ADR to document the decision!

---

## 📚 Additional Resources

- **[Kotlin Documentation](https://kotlinlang.org/docs/)**
- **[Gradle User Manual](https://docs.gradle.org/)**
- **[Spring Boot Docs](https://spring.io/projects/spring-boot)** (if using Spring)
- **[OWASP Top 10](https://owasp.org/www-project-top-ten/)** - Security risks
- **[JVM Best Practices](https://www.baeldung.com/)**

---

## 🎓 Learning the Codebase

1. Start with **architecture docs** - understand the big picture
2. Read **existing code** - see how patterns are applied
3. Look at **recent commits** - understand recent changes
4. Read **tests** - they show how code should be used
5. Check **ADRs** - understand why decisions were made

---

## ✨ Summary

1. **Read docs first** - especially coding-style.md and your role in AGENTS.md
2. **Follow standards** - Use `./gradlew ktlintFormat` and write tests
3. **Commit frequently** - Logical, focused commits with clear messages
4. **Update docs** - Keep architecture and decisions current
5. **Ask questions** - Check relevant docs first, then ask Architect/Team
6. **Review your work** - Follow the pre-commit checklist before pushing

---

**You're ready to start coding! Read the essential docs above, then pick a task from [docs/tasks/roadmap.md](../docs/tasks/roadmap.md).**

Questions? Check the docs first — they have the answers!

---

**Last Updated**: 2024-01-15  
**For Questions**: Refer to relevant docs section or create a Discussion
