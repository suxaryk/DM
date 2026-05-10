# Agentic Template

A golden-standard template for AI-assisted development projects with structured documentation, GitHub workflows, and best practices from the JVM ecosystem.

## 🎯 Purpose

This template provides a proven structure for organizing complex software projects where AI agents collaborate with humans. It separates concerns into architecture, active tasks, bug tracking, coding standards, and architectural decisions.

Perfect for:
- AI-assisted development workflows
- Agentic projects and multi-role development
- JVM ecosystem projects (Kotlin, Java, Gradle)
- Teams that value documentation and decision history

## 📁 Directory Structure

```
docs/
├── architecture/       # System design and tech stack
├── tasks/             # Active, completed, and roadmap
├── bugs/              # Bug backlog and reproduction guides
├── standards/         # Coding style, testing, commit messages
└── decisions/         # Architecture Decision Records (ADRs)
```

## 🚀 Quick Start

1. **Clone this template**
   ```bash
   git clone https://github.com/suxaryk/agentic-template.git my-project
   cd my-project
   ```

2. **Customize for your project**
   - Edit `README.md`, `AGENTS.md`, and `CONTRIBUTING.md`
   - Update `docs/architecture/tech-stack.md` with your actual stack
   - Configure `.claude/settings.json` for your team

3. **Set up development environment**
   ```bash
   # For JVM projects with Gradle:
   ./gradlew build
   ./gradlew test
   ```

4. **Enable GitHub workflows**
   - Workflows are in `.github/workflows/` and enabled by default
   - Customize CI/CD for your specific build system

## 📚 Key Documentation

- **[AGENTS.md](AGENTS.md)** - AI agent roles and responsibilities
- **[CONTRIBUTING.md](CONTRIBUTING.md)** - Development setup and guidelines
- **[docs/architecture/system-design.md](docs/architecture/system-design.md)** - System overview
- **[docs/architecture/tech-stack.md](docs/architecture/tech-stack.md)** - Technology choices
- **[docs/standards/coding-style.md](docs/standards/coding-style.md)** - Code conventions
- **[docs/standards/testing-policy.md](docs/standards/testing-policy.md)** - Quality requirements

## 🤖 For AI Agents

This template is designed to help AI agents understand and work on projects effectively:

1. Read **AGENTS.md** to understand your role
2. Check **docs/standards/** for coding conventions
3. Review **docs/tasks/active/** for current work
4. Refer to **docs/decisions/** to understand why choices were made
5. Update **docs/tasks/completed/** as you finish work

See **[.claude/CLAUDE.md](.claude/CLAUDE.md)** for detailed agent guidance.

## 🔧 Technology Stack (JVM Ecosystem)

- **Language**: Kotlin/Java (JDK 17+)
- **Build System**: Gradle or Maven
- **Testing**: JUnit 5, Kotest/Mockk
- **Code Quality**: ktlint, spotless
- **CI/CD**: GitHub Actions
- **Documentation**: Markdown + Diagrams

Customize these for your project!

## 📋 GitHub Features

- **Issue Templates** - Bug reports, feature requests, documentation
- **PR Template** - Structured pull request reviews
- **CI/CD Workflows**:
  - `ci.yml` - Build, test, lint pipeline
  - `codeql.yml` - Security scanning
  - `release.yml` - Release automation

## 📝 License

This template is provided as-is. Customize the LICENSE file for your project.

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to set up development and contribute to projects using this template.

---

**Made for AI-assisted development** | Built with principles from Spring, Gradle, and JVM ecosystem best practices
