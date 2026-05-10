# Bug Backlog

Centralized list of known issues, their status, and severity.

---

## Severity Levels

| Level | Definition | Example |
|-------|-----------|---------|
| **Critical** | System down, data loss, security breach | Application crashes on startup |
| **High** | Major feature broken, security risk | Payment processing fails |
| **Medium** | Feature works but with issues | Login takes 10 seconds |
| **Low** | Minor issue, cosmetic, edge case | Button slightly misaligned |

---

## Bug Template

When adding bugs, use this structure:

```markdown
## [Bug ID]: Short Title

**Severity**: [Critical/High/Medium/Low]  
**Status**: [Open/In Progress/Fixed/Closed]  
**Reporter**: [Name]  
**Assigned To**: [Name]  
**Created**: [Date]  
**Last Updated**: [Date]

### Description
What is the issue?

### Steps to Reproduce
1. Do this
2. Then do this
3. Result: This happens

### Expected Behavior
What should happen instead?

### Actual Behavior
What actually happens?

### Environment
- OS: [Windows/Mac/Linux]
- Browser: [Chrome/Firefox/Safari]
- App Version: [v1.2.3]
- Database: [PostgreSQL 15]

### Logs/Traces
```
Paste error logs or stack traces here
```

### Related Issues
Links to related bugs or PRs

### Reproduction Guide
See: [docs/bugs/repro-guides/bug-id-title.md]
```

---

## Open Issues

### [BUG-001]: User Login Timeout on Slow Networks

**Severity**: High  
**Status**: In Progress  
**Assigned To**: [Developer Name]  
**Created**: 2024-01-15

Users on slow networks experience login timeout (>30s).

**Steps to Reproduce**:
1. Access login page on connection < 500kbps
2. Enter credentials
3. Wait for response

**Expected**: Login completes within 5 seconds  
**Actual**: Times out after 30 seconds

**Environment**:
- Browser: Chrome 121
- OS: All platforms
- Network: < 500kbps

**Logs**:
```
[2024-01-15 10:23:45] ERROR: Authentication request timeout
java.net.SocketTimeoutException: Read timed out
```

**Related**:
- PR #456 (attempted fix)
- Issue #789 (similar problem in older version)

**Reproduction Guide**: See [repro-guides/BUG-001-login-timeout.md]

---

## In Progress

| Bug ID | Title | Severity | Assigned To | Started |
|--------|-------|----------|------------|---------|
| BUG-001 | User Login Timeout | High | Dev A | 2024-01-15 |
| BUG-012 | Null pointer in reports | High | Dev B | 2024-01-14 |

---

## Pending Triage

### Unconfirmed Reports

- [Report 1]: Describe issue
- [Report 2]: Describe issue

---

## Fixed (Awaiting Release)

| Bug ID | Title | Severity | Fixed Date | Release |
|--------|-------|----------|-----------|---------|
| BUG-005 | Cache not invalidating | Medium | 2024-01-10 | v1.2.0 |
| BUG-008 | Email notification delay | Low | 2024-01-12 | v1.2.0 |

---

## Closed

### Recently Closed

| Bug ID | Title | Severity | Closed Date | Fix |
|--------|-------|----------|------------|-----|
| BUG-003 | Search returning empty | High | 2024-01-09 | PR #445 |
| BUG-004 | UI glitch in dashboard | Low | 2024-01-08 | PR #440 |

### Closed in Last Month

[Search backlog for bugs closed in the last 30 days]

---

## Statistics

### By Severity

- **Critical**: 0 open
- **High**: 2 open
- **Medium**: 5 open
- **Low**: 12 open

### By Component

| Component | Open | Fixed | Total |
|-----------|------|-------|-------|
| Auth | 2 | 8 | 10 |
| API | 3 | 5 | 8 |
| UI | 4 | 12 | 16 |
| Database | 1 | 3 | 4 |
| Infrastructure | 1 | 2 | 3 |

### Trend

- **Week of Jan 15**: 5 new bugs, 3 fixed
- **Week of Jan 8**: 2 new bugs, 5 fixed
- **Week of Jan 1**: 8 new bugs, 2 fixed (post-launch spike)

---

## Quality Metrics

### Mean Time to Resolution (MTTR)

| Severity | Target | Actual |
|----------|--------|--------|
| Critical | 4 hours | 2.5 hours |
| High | 24 hours | 18 hours |
| Medium | 1 week | 4 days |
| Low | 2 weeks | 1 month |

### Bug Escape Rate

Bugs found by customers (not caught in testing): [X%]

Goal: < 2%

---

## Triage Criteria

**When to prioritize**:
- Affects production users
- Blocks other development
- Security vulnerability
- Easy to fix (< 1 hour)

**When to defer**:
- Edge case, rare scenario
- Workaround available
- Low user impact
- Complex fix (> 1 day)

---

## Reproduction Guides

Complex bugs have detailed reproduction guides in `repro-guides/`:

- [BUG-001-login-timeout.md](repro-guides/BUG-001-login-timeout.md)
- [BUG-012-null-pointer-reports.md](repro-guides/BUG-012-null-pointer-reports.md)

---

## How to Report a Bug

1. Check this backlog to avoid duplicates
2. Create detailed reproduction steps
3. Include environment (OS, browser, version)
4. Attach logs/screenshots if available
5. Use GitHub Issues with [bug template](.github/ISSUE_TEMPLATE/bug_report.md)
6. Link issue to this backlog

---

## For Developers

When fixing bugs:
1. Create regression test (test that fails with bug, passes with fix)
2. Reference bug ID in commit message (e.g., "fix: resolve BUG-001 login timeout")
3. Update this backlog when moving to "In Progress"
4. Update when fix is merged (status: Fixed)
5. Verify fix in QA before closing

---

## Related Documents

- [Testing Policy](../standards/testing-policy.md) - Regression test requirements
- [Coding Standards](../standards/coding-style.md) - Code quality expectations
- [CONTRIBUTING.md](../../CONTRIBUTING.md) - Bug report template
- [Reproduction Guide Template](repro-guides/TEMPLATE.md)

---

**Maintained By**: [QA Lead/Test Lead]  
**Last Updated**: [Date]  
**Next Review**: [Daily/Weekly]
