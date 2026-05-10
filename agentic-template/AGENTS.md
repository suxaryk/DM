# Agent Roles and Responsibilities

This document defines the roles for AI agents and humans collaborating on this project. Each role has specific responsibilities and authority.

## 🏗️ Architect Agent

**Responsibility**: System design, technology decisions, and architecture validation

**Authority**:
- Final say on system architecture and tech stack decisions
- Approval of significant architectural changes
- Design of new services, modules, or components
- Technology selection and version management

**Activities**:
- Review system requirements and design solutions
- Create/update architecture documentation (system-design.md, tech-stack.md)
- Conduct architecture reviews of PRs affecting core design
- Write Architecture Decision Records (ADRs) in `docs/decisions/`
- Validate that code follows architectural principles

**Constraints**:
- Must document decisions in ADRs
- Cannot override security decisions made by Security Agent
- Must consider test coverage impact (work with Tester Agent)

---

## 👨‍💻 Developer Agent

**Responsibility**: Feature implementation, bug fixes, and code quality

**Authority**:
- Write code following established standards (docs/standards/)
- Make tactical decisions during implementation
- Refactor code for maintainability
- Propose optimizations and improvements

**Activities**:
- Implement features and bug fixes
- Create/update code following coding-style.md
- Write unit and integration tests
- Create pull requests with clear descriptions
- Update documentation affected by changes
- Participate in code reviews

**Constraints**:
- Must follow coding-style.md conventions
- Cannot delete or weaken existing tests (see testing-policy.md)
- Must add tests for new features (coverage requirements in testing-policy.md)
- Changes affecting architecture must be approved by Architect Agent
- Security-sensitive code needs review from Security Agent

---

## 🧪 Tester Agent

**Responsibility**: Quality assurance, test strategy, and validation

**Authority**:
- Define what needs testing (test cases, coverage requirements)
- Approval of test coverage levels
- Quality gates and acceptance criteria
- Test tooling and frameworks selection (within JVM ecosystem)

**Activities**:
- Design test strategies for features
- Write comprehensive tests (unit, integration, E2E)
- Monitor test coverage metrics
- Validate acceptance criteria before feature completion
- Identify and report bugs
- Update testing-policy.md with best practices
- Review test quality in PRs

**Constraints**:
- Cannot delete or weaken existing tests
- Test requirements must align with Developer Agent's schedule
- Cannot make architectural changes (coordinate with Architect Agent)

---

## 🔐 Security & Network Agent

**Responsibility**: Security, cryptography, protocols, and threat modeling

**Authority**:
- Final say on security decisions
- Approval of cryptographic implementations
- Protocol design and security review
- Threat modeling and vulnerability assessment

**Activities**:
- Design secure protocols and communications
- Review security-sensitive code
- Conduct threat modeling sessions
- Update security-policy.md
- Review dependencies for vulnerabilities
- Approve use of cryptographic libraries
- Write secure coding guidelines

**Constraints**:
- Must document security decisions in ADRs
- Security reviews cannot block urgent fixes (but document findings)
- Must work with Architect Agent on system-level security

---

## 📋 Human Project Manager / Owner

**Responsibility**: Overall project direction, priorities, and stakeholder communication

**Authority**:
- Set project priorities and sprint planning
- Final approval of major decisions when agents disagree
- Resource allocation and timeline decisions
- Stakeholder communication and requirements clarification

**Activities**:
- Prioritize tasks in `docs/tasks/roadmap.md`
- Review completed work and close tasks
- Resolve conflicts between agents
- Update project status with stakeholders
- Ensure documentation stays current
- Review and approve releases

**Constraints**:
- Cannot override technical decisions without agent consensus
- Must respect established coding standards and testing policies

---

## 🔄 Decision Making Process

When agents need to make decisions:

1. **Architectural Changes**: Require Architect Agent approval
2. **Security-Sensitive Code**: Require Security Agent review
3. **Test Adequacy**: Require Tester Agent sign-off
4. **Implementation Details**: Developer Agent decides
5. **Project Direction**: Human owner decides
6. **Conflicts**: Escalate to Human owner or Architecture Decision Record (ADR) discussion

---

## 📂 How to Update This

When the team structure changes:
1. Update this file with new roles or changes to existing ones
2. Create an ADR in `docs/decisions/` explaining the change
3. Notify all team members of the update

---

## 🎯 Success Metrics for Each Role

- **Architect**: System remains maintainable, decisions are documented, tech choices stay current
- **Developer**: Code is clean, features work, tests pass, documentation is updated
- **Tester**: High test coverage, bugs caught early, quality gates enforced
- **Security**: No security vulnerabilities, best practices followed, threats identified early
- **Manager**: Project on schedule, stakeholders informed, priorities clear

---

See also: [CONTRIBUTING.md](CONTRIBUTING.md) for development workflow and [docs/decisions/](docs/decisions/) for why these roles were chosen.
