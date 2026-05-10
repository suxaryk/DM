# ADR 0001: Agentic Template Directory Structure

**Date**: 2024-01-15  
**Status**: Accepted  
**Context**: Need a standardized template for AI-assisted software development projects

---

## Problem Statement

Development teams working with AI agents need a clear, organized structure for:
- Managing system architecture and design decisions
- Tracking tasks and project progress
- Managing bugs and issues
- Enforcing coding standards
- Recording architectural decisions

Without a consistent structure, projects become disorganized and agent context becomes fragmented.

---

## Solution: Agentic Template Structure

We adopt a **docs/-based directory structure** that separates concerns into five main areas:

```
docs/
├── architecture/    # System design and technology decisions
├── tasks/          # Project planning and progress tracking
├── bugs/           # Issue management and reproduction guides
├── standards/      # Coding standards and policies
└── decisions/      # Architecture Decision Records (ADRs)
```

### Why This Structure?

**Separation of Concerns**:
- Each directory has a specific purpose agents understand
- Reduces cognitive load when reading project docs
- Agents can focus on relevant context

**Scalability**:
- Works for projects from 1 person to large teams
- Can be extended without breaking existing structure
- Clear naming prevents conflicts

**AI-Friendly**:
- Hierarchical structure matches how agents process information
- Metadata (status, dates) helps agents prioritize work
- Clear file naming enables searching and referencing

**Best Practices**:
- Inspired by industry standards (C4 model, ADRs, RFC formats)
- Aligns with agile and distributed development practices
- Supports both human and AI collaboration

---

## Structure Details

### 1. Architecture (`docs/architecture/`)

**Purpose**: System design and technology decisions

**Key Files**:
- `system-design.md`: Components, services, databases, relationships
- `tech-stack.md`: Languages, frameworks, versions, rationale

**Why Separate**:
- System design can be large and complex
- Tech stack needs version pinning and regular updates
- Separate from task/bug tracking (immutable design docs)

### 2. Tasks (`docs/tasks/`)

**Purpose**: Project planning and progress tracking

**Structure**:
- `active/`: Current work items (one file per task)
- `completed/`: Historical completed tasks (for agent memory)
- `roadmap.md`: High-level planning document

**Why This Approach**:
- Agents need clear visibility into active work
- Historical context helps agents understand decisions
- Separating active from completed keeps focus
- Roadmap provides long-term direction

### 3. Bugs (`docs/bugs/`)

**Purpose**: Issue management and reproduction

**Files**:
- `backlog.md`: List of known issues, status, severity
- `repro-guides/`: Step-by-step guides for complex bugs

**Why Separate**:
- Bug tracking is different from feature tracking
- Reproduction guides help agents debug more efficiently
- Centralized backlog provides visibility
- Prevents bugs getting lost in task lists

### 4. Standards (`docs/standards/`)

**Purpose**: Coding standards and development policies

**Files**:
- `coding-style.md`: Naming, formatting, structure conventions
- `testing-policy.md`: Test requirements and coverage minimums
- `commit-messages.md`: Git commit message format
- `security-policy.md`: Secure coding practices

**Why Comprehensive**:
- Agents need clear rules to follow
- Standards prevent inconsistent code style
- Testing policy ensures quality gates
- Security policy integrates security from the start

### 5. Decisions (`docs/decisions/`)

**Purpose**: Architecture Decision Records (ADRs)

**Format**: `NNNN-short-title.md`

**Content**:
- Context: Why decision was needed
- Decision: What was chosen
- Consequences: What changed because of this
- Alternatives: Other options considered

**Why ADRs**:
- Documents WHY decisions were made
- Prevents re-litigation of settled decisions
- Helps new agents understand project history
- Numbered sequence for easy reference

---

## Implementation

### Creating a New Project

1. Clone this template
2. Update:
   - `README.md` with project description
   - `AGENTS.md` with team roles
   - `docs/architecture/system-design.md` with actual design
   - `docs/architecture/tech-stack.md` with your stack
3. Create initial ADR if project-specific decisions exist
4. Start filling `docs/tasks/roadmap.md`

### Maintaining the Structure

- Keep `docs/architecture/` current with design changes
- Move completed tasks to `docs/tasks/completed/`
- Update `docs/standards/` if new rules emerge
- Create ADRs for significant technical decisions
- Review and archive old completed tasks periodically

---

## Consequences

### Positive

✓ **Clear organization**: Agents and humans know where to find information  
✓ **Scalability**: Works for small teams and large projects  
✓ **AI-friendly**: Structured docs work well with AI context windows  
✓ **Standards enforcement**: Policies kept with standards, not scattered  
✓ **Decision history**: ADRs create organizational memory  

### Negative

✗ **Requires discipline**: Structure only works if maintained  
✗ **Multiple places to check**: Must check multiple docs for full context  
✗ **Can become stale**: Outdated docs worse than no docs  

### Mitigation

- Use CI/CD to validate structure (check files exist)
- Set up reminders to review and update quarterly
- Include documentation updates in definition of done
- Have agents note when docs are inconsistent

---

## Alternatives Considered

### Alternative 1: Flat Structure
**All documentation in root `docs/` directory**

Rejected because:
- Gets cluttered quickly
- Agents have trouble prioritizing context
- Mixed concerns (architecture + tasks + bugs)

### Alternative 2: GitHub Wiki
**Use GitHub Wiki for all documentation**

Rejected because:
- Wiki doesn't version control well
- Harder to review in PRs
- Separate from code repository
- Not AI-friendly (no easy programmatic access)

### Alternative 3: Single Architecture Document
**One monolithic design document**

Rejected because:
- Becomes outdated quickly
- Hard to navigate
- Discourages updates (too much context)

### Alternative 4: Separate GitHub Issues Only
**No docs, use GitHub Issues for everything**

Rejected because:
- GitHub Issues not designed for architecture docs
- No history/decisions recording
- Issues get closed/archived, losing context
- Hard to provide context to agents

---

## Related ADRs

- ADR 0002: (Future) Tool stack and automation decisions
- ADR 0003: (Future) Deployment and infrastructure choices

---

## References

- [Architectural Decision Records](https://adr.github.io/)
- [C4 Model](https://c4model.com/)
- [RFC Template](https://tools.ietf.org/html/rfc2119)
- [12 Factor App](https://12factor.net/)

---

## Approval

| Role | Name | Date | Status |
|------|------|------|--------|
| Architect | - | 2024-01-15 | ✓ Accepted |
| Team Lead | - | - | Pending |

---

**Last Updated**: 2024-01-15  
**Next Review**: 2025-01-15 (annually)
