# Security Policy

Guidelines for secure development, code review, and vulnerability management.

---

## Secure Coding Practices

### Authentication & Authorization

- **Use industry-standard libraries**: Prefer Spring Security, Shiro, or equivalent
- **Never hash passwords**: Use bcrypt, Argon2, or PBKDF2
- **JWT tokens**: Sign with strong keys, set short expiration (15-30 min)
- **Refresh tokens**: Separate endpoint, longer expiration (7-30 days), rotate regularly
- **Session management**: Use secure, HttpOnly, SameSite cookies

```kotlin
// ✓ Good
val passwordHash = BCrypt.hashpw(password, BCrypt.gensalt())
val isValid = BCrypt.checkpw(password, storedHash)

// ✗ Bad
val hash = password.hashCode()  // Not secure
val hash = MessageDigest.getInstance("MD5").digest(password)  // Vulnerable
```

### Secrets Management

- **Never hardcode secrets** (passwords, API keys, tokens)
- **Use environment variables** for local development
- **Use secrets manager** for production (Vault, AWS Secrets Manager)
- **Rotate secrets regularly** (quarterly minimum)
- **Log secret usage**: Never log sensitive values

```kotlin
// ✓ Good
val databasePassword = System.getenv("DB_PASSWORD")
    ?: throw IllegalStateException("DB_PASSWORD not set")

// ✗ Bad
val databasePassword = "super_secret_123"  // Hardcoded!
logger.info("Password: $databasePassword")  // Logged!
```

### Input Validation

- **Validate all user input** at API boundaries
- **Whitelist allowed values** rather than blacklist
- **Enforce length limits** to prevent buffer overflows
- **Sanitize for injection attacks** (SQL, NoSQL, Command)

```kotlin
// ✓ Good
fun getUserById(userId: String): User {
    val id = userId.toLongOrNull()
        ?: throw IllegalArgumentException("Invalid user ID")
    
    if (id <= 0) {
        throw IllegalArgumentException("User ID must be positive")
    }
    
    return repository.findById(id)
}

// ✗ Bad
fun getUserById(userId: String): User {
    // Raw string concatenation vulnerable to injection
    val user = database.query("SELECT * FROM users WHERE id = $userId")
}
```

### SQL Injection Prevention

- **Use parameterized queries** (prepared statements)
- **Use ORM frameworks** (Hibernate, jOOQ)
- **Never concatenate SQL strings**

```kotlin
// ✓ Good - Using parameterized query
val users = repository.findByEmail(email)

// ✓ Good - Using Exposed DSL
val users = Users.select { Users.email eq email }

// ✗ Bad - String concatenation
val sql = "SELECT * FROM users WHERE email = '$email'"  // Vulnerable!
```

### Cross-Site Scripting (XSS) Prevention

- **Escape HTML output** in templates and JSON responses
- **Use Content Security Policy (CSP)** headers
- **Validate JSON input** schema

```kotlin
// ✓ Good - Framework auto-escapes JSON
fun getUserProfile(): UserProfile {
    return UserProfile(
        name = user.name,  // Auto-escaped in JSON response
        email = user.email
    )
}

// ✓ Good - CSP header
response.setHeader("Content-Security-Policy",
    "default-src 'self'; script-src 'self' cdn.example.com")
```

### Cross-Site Request Forgery (CSRF) Protection

- **Use CSRF tokens** for state-changing operations
- **Check Origin/Referer headers**
- **Use SameSite cookies** (SameSite=Strict or SameSite=Lax)

---

## Dependency Security

### Vulnerability Scanning

```bash
# Check for known vulnerabilities in dependencies
./gradlew dependencyCheck

# View report
open build/reports/dependency-check-report.html
```

### Dependency Updates

- **Check for CVEs** when updating dependencies
- **Prefer stable, well-maintained libraries**
- **Avoid deprecated libraries**
- **Regular updates** (monthly)

```kotlin
// ✓ Good - Using well-maintained library
implementation("com.zaxxer:HikariCP:5.0.1")

// ✗ Bad - Deprecated library
implementation("commons-codec:commons-codec:1.5")  // Very old
```

### Lock Files

Commit `gradle.lockfile` to ensure reproducible builds:

```bash
# Generate lock file
./gradlew dependencies --write-locks

# This prevents transitive dependency surprises
```

---

## Cryptography

### Algorithms

Use only **strong, modern algorithms**:

| Purpose | Algorithm | Key Size |
|---------|-----------|----------|
| **Hashing** | SHA-256 or SHA-512 | N/A |
| **Password hashing** | Argon2, bcrypt | N/A |
| **Symmetric encryption** | AES | 256-bit |
| **Asymmetric encryption** | RSA | 2048-bit minimum |
| **Digital signatures** | ECDSA | P-256 or stronger |
| **HMAC** | HMAC-SHA256 | Key size = output size |

### Implementation

```kotlin
// ✓ Good - Use bcrypt for passwords
val hashedPassword = BCrypt.hashpw(password, BCrypt.gensalt(12))

// ✓ Good - Use strong algorithms
val cipher = Cipher.getInstance("AES/GCM/NoPadding")
val keyGen = KeyGenerator.getInstance("AES")
keyGen.init(256)  // 256-bit key

// ✗ Bad - Weak/deprecated algorithms
val md5 = MessageDigest.getInstance("MD5")  // Vulnerable
val cipher = Cipher.getInstance("DES")      // Weak (56-bit key)
```

---

## API Security

### HTTPS Only

- **Enforce HTTPS** in production
- **Use TLS 1.2 or later**
- **Valid SSL certificates**
- **HTTP Strict-Transport-Security (HSTS)** header

### API Rate Limiting

```kotlin
// ✓ Good - Rate limit endpoints
@RateLimiter(limit = 100, duration = "1 minute")
@PostMapping("/login")
fun login(@RequestBody request: LoginRequest) { }
```

### API Key Management

- **Rotate keys regularly**
- **Use unique keys per environment**
- **Never expose in logs or error messages**
- **Use scoped/limited keys** (read-only, specific endpoints)

---

## Data Protection

### Encryption at Rest

- **Encrypt sensitive database columns**
- **Use transparent data encryption (TDE)**
- **Encrypt backups**

```kotlin
// ✓ Good - Encrypt sensitive data
@Column(columnDefinition = "BYTEA")
@Convert(converter = EncryptedStringConverter::class)
val ssn: String  // Socially sensitive number
```

### Encryption in Transit

- **HTTPS everywhere** (TLS 1.2+)
- **Mutual TLS (mTLS)** for service-to-service
- **VPN for database connections** (if not local)

### Data Retention

- **Delete data according to policy** (GDPR, compliance)
- **Implement retention policies** in code
- **Secure deletion** (overwrite before deleting)

```kotlin
// ✓ Good - Delete old data
@Scheduled(cron = "0 0 1 * * *")  // Daily at 1 AM
fun deleteOldLogs() {
    val cutoffDate = LocalDateTime.now().minusMonths(1)
    logRepository.deleteWhere { createdAt less cutoffDate }
}
```

---

## Security Review Process

### Code Review Checklist

Before approving PRs, verify:

- [ ] No hardcoded secrets
- [ ] Input validation on all external data
- [ ] SQL injections prevented (parameterized queries)
- [ ] XSS protected (proper escaping)
- [ ] CSRF protection (tokens for mutations)
- [ ] Authentication/authorization correct
- [ ] Sensitive data encrypted
- [ ] No weak cryptographic algorithms
- [ ] Dependencies checked for vulnerabilities
- [ ] Error messages don't leak sensitive info

### Security Focus Areas

When reviewing these components, pay special attention:

- **Authentication/Login** - verify password hashing, token generation
- **Authorization** - verify access controls, permission checks
- **APIs** - verify input validation, rate limiting
- **Database layer** - verify parameterized queries, encryption
- **Cryptography** - verify algorithm strength, key management
- **Third-party integrations** - verify secure communication, credential handling

---

## Incident Response

### Reporting Security Issues

If you find a vulnerability:

1. **DO NOT** publicly disclose before fix is available
2. **Report privately** to security team or use security.txt
3. **Include**:
   - Description of vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix

### Vulnerability Remediation

Once a vulnerability is reported:

1. **Confirm** and assess severity
2. **Create fix** in secure branch (not main)
3. **Test thoroughly** before release
4. **Release security patch** promptly
5. **Communicate** to users of the issue and fix
6. **Document** in security advisories

---

## Compliance & Standards

### Standards to Follow

- **OWASP Top 10**: Follow secure coding practices
- **GDPR**: If handling EU user data, comply with privacy regulations
- **PCI-DSS**: If handling payment card data
- **SOC 2**: If applicable for your organization

### Audit Trail

- **Log security events**: Logins, permissions changes, API access
- **Keep logs** for compliance period (typically 1 year minimum)
- **Monitor logs** for suspicious activity

```kotlin
// ✓ Good - Security logging
logger.info("User login attempt: email={}, ip={}, success={}",
    email, ipAddress, success)

logger.warn("Failed login attempt: email={}, ip={}, attempts={}",
    email, ipAddress, failureCount)

logger.error("Permission denied: user={}, action={}, resource={}",
    userId, action, resourceId)
```

---

## Tools & Resources

### Security Tools

- **OWASP ZAP**: Web application security scanner
- **Snyk**: Dependency vulnerability scanner
- **SonarQube**: Code quality and security analysis
- **JaCoCo**: Code coverage to find untested security-critical code

### Learning Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
- [Kotlin Security](https://kotlinlang.org/docs/jvm-get-started.html)
- [Spring Security](https://spring.io/projects/spring-security)

---

## Related Documents

- **[testing-policy.md](testing-policy.md)** - Secure test practices
- **[coding-style.md](coding-style.md)** - Code quality standards
- **[CONTRIBUTING.md](../../CONTRIBUTING.md)** - Code review process

---

**Last Updated**: [Date]  
**Reviewed By**: [Security Team/Architect]  
**Next Review**: [Quarterly/Annually]
