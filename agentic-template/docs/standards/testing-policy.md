# Testing Policy

## Core Principles

1. **NEVER delete tests** — Only modify or extend them
2. **All new features must have tests**
3. **Bug fixes must include regression tests**
4. **Coverage targets must be met** before merging

This document defines testing requirements and best practices.

---

## Coverage Requirements

### Minimum Coverage Thresholds

| Component Type | Minimum Coverage |
|----------------|------------------|
| **Core domain logic** | 85% |
| **Services** | 80% |
| **Repositories/DAOs** | 75% |
| **Utilities/Helpers** | 70% |
| **API Controllers** | 70% |
| **Configuration classes** | Not required |
| **DTOs/Models** | Not required |
| **Main/Entry points** | Not required |

### Calculation

Coverage is measured by **line coverage**:
```
Covered Lines / Total Lines = Coverage %
```

### Enforcement

```bash
# Generate coverage report
./gradlew jacocoTestReport

# View report
open build/reports/jacoco/test/html/index.html
```

**CI/CD will fail if coverage drops below thresholds.**

---

## Test Types

### 1. Unit Tests

**Purpose**: Test individual functions/methods in isolation

**Characteristics**:
- Fast (< 100ms per test)
- No external dependencies (use mocks)
- Test one behavior per test
- No database, file system, or network calls

**Example**:

```kotlin
class PasswordValidatorTest : FunSpec({
    
    val validator = PasswordValidator()
    
    test("isValid returns true for strong passwords") {
        validator.isValid("SecureP@ssw0rd123") shouldBe true
    }
    
    test("isValid returns false for weak passwords") {
        validator.isValid("123") shouldBe false
        validator.isValid("nouppercasse") shouldBe false
        validator.isValid("NoSpecial123") shouldBe false
    }
})
```

**When to use mocks**:

```kotlin
class UserServiceTest : FunSpec({
    
    val repository = mockk<UserRepository>()
    val emailService = mockk<EmailService>()
    val service = UserService(repository, emailService)
    
    test("createUser saves and sends email") {
        // Arrange
        every { repository.save(any()) } returns User(id = 1L)
        every { emailService.send(any()) } just runs
        
        // Act
        service.createUser("test@example.com")
        
        // Assert
        verify { repository.save(any()) }
        verify { emailService.send(any()) }
    }
})
```

### 2. Integration Tests

**Purpose**: Test interactions between components

**Characteristics**:
- Slower (100ms - 1s per test)
- Use real database (via Testcontainers)
- Test behavior across multiple layers
- Verify database queries work

**Example**:

```kotlin
@DataJpaTest  // For Spring JPA tests
class UserRepositoryTest(
    @Autowired val repository: UserRepository,
    @Autowired val jdbcTemplate: JdbcTemplate,
) : FunSpec({
    
    test("save and retrieve user") {
        // Arrange
        val user = User(email = "test@example.com", name = "Test User")
        
        // Act
        val saved = repository.save(user)
        val retrieved = repository.findById(saved.id)
        
        // Assert
        retrieved shouldNotBe null
        retrieved!!.email shouldBe "test@example.com"
    }
})
```

With **Testcontainers**:

```kotlin
class UserServiceIntegrationTest : FunSpec({
    
    companion object {
        private val postgres = PostgreSQLContainer<Nothing>("postgres:15")
            .apply { start() }
        
        private val dataSource = HikariDataSource().apply {
            // Configure with postgres.firstMappedPort, etc.
        }
    }
    
    test("createUser persists to database") {
        val service = UserService(UserRepositoryImpl(dataSource))
        service.createUser("test@example.com")
        
        // Verify in database
        // ...
    }
})
```

### 3. End-to-End (E2E) Tests

**Purpose**: Test entire user workflows through the API

**Characteristics**:
- Slow (> 1s per test)
- Use full application context
- Test HTTP API endpoints
- Verify complete workflows

**Example**:

```kotlin
@SpringBootTest(
    webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT
)
class UserAPIE2ETest(
    @LocalServerPort val port: Int,
    @Autowired val testRestTemplate: TestRestTemplate,
) : FunSpec({
    
    test("Create user and verify in database") {
        // Arrange
        val request = CreateUserRequest(email = "test@example.com")
        
        // Act
        val response = testRestTemplate.postForEntity(
            "http://localhost:$port/api/users",
            request,
            UserResponse::class.java
        )
        
        // Assert
        response.statusCode shouldBe HttpStatus.CREATED
        response.body!!.email shouldBe "test@example.com"
    }
})
```

---

## Test Structure (AAA Pattern)

All tests should follow **Arrange → Act → Assert**:

```kotlin
class ExampleServiceTest : FunSpec({
    
    test("operation should produce expected result") {
        // === ARRANGE ===
        // Set up test data and mocks
        val input = "test data"
        val expectedOutput = "processed"
        every { dependency.process(input) } returns expectedOutput
        
        // === ACT ===
        // Execute the code being tested
        val service = ExampleService(dependency)
        val result = service.execute(input)
        
        // === ASSERT ===
        // Verify the result
        result shouldBe expectedOutput
    }
})
```

---

## Naming Conventions

### Test File Names

```
// ✓ Good
UserServiceTest.kt
UserRepositoryTest.kt
UserServiceIntegrationTest.kt
UserAPIE2ETest.kt

// ✗ Bad
UserTest.kt          // Too generic
Test.kt              // Not descriptive
UserServiceTests.kt  // Plural not needed
```

### Test Method Names

Describe **what is being tested** and **the expected behavior**:

```kotlin
// ✓ Good - Clear behavior
test("createUser persists user to database")
test("getUserById returns null when user not found")
test("validateEmail returns false for invalid formats")
test("loginWithInvalidPassword throws AuthenticationException")

// ✗ Bad - Vague
test("test1")
test("createUserTest")
test("userWorks")
test("it should work")
```

### Data Builders

For complex test data, use builder pattern or factory functions:

```kotlin
// ✓ Good - Readable test data setup
fun userBuilder(
    id: Long = 1L,
    email: String = "test@example.com",
    role: UserRole = UserRole.USER,
) = User(id = id, email = email, role = role)

test("admin user has edit permission") {
    val admin = userBuilder(role = UserRole.ADMIN)
    admin.canEdit() shouldBe true
}
```

---

## Mocking Best Practices

### When to Mock

✓ **DO mock**:
- External services (API calls, third-party libraries)
- Database (use Testcontainers for integration tests instead)
- Time-dependent code
- Anything that makes tests slow or flaky

✗ **DON'T mock**:
- Code you're testing
- Language features (Kotlin stdlib)
- Your own simple utilities
- The happy path (test real code if possible)

### Mocking Style

```kotlin
// ✓ Good - Clear mock setup with Mockk
val userRepository = mockk<UserRepository>()
every { userRepository.findById(1L) } returns User(id = 1L)

val service = UserService(userRepository)
service.getUserById(1L)

verify { userRepository.findById(1L) }

// ✗ Bad - Over-mocking
val user = mockk<User>()
every { user.id } returns 1L
every { user.email } returns "test@example.com"
// Just use: User(id = 1L, email = "test@example.com")
```

---

## Test Organization

### Per-Class Testing

One test class per production class:

```
src/main/kotlin/
├── service/
│   └── UserService.kt
│
src/test/kotlin/
├── service/
│   └── UserServiceTest.kt
```

### Test Grouping

Group related tests using nested classes or describe blocks:

```kotlin
class UserServiceTest : FunSpec({
    
    val repository = mockk<UserRepository>()
    val service = UserService(repository)
    
    describe("getUserById") {
        test("returns user when found") { }
        test("returns null when not found") { }
    }
    
    describe("createUser") {
        test("persists user to repository") { }
        test("throws error on duplicate email") { }
    }
})
```

---

## Error Testing

### Test Both Success and Failure Paths

```kotlin
class AuthServiceTest : FunSpec({
    
    test("login succeeds with correct password") {
        val result = authService.login("user@example.com", "correctPassword")
        result shouldBe AuthResult.Success
    }
    
    test("login fails with incorrect password") {
        shouldThrow<InvalidPasswordException> {
            authService.login("user@example.com", "wrongPassword")
        }
    }
    
    test("login fails with non-existent user") {
        shouldThrow<UserNotFoundException> {
            authService.login("nonexistent@example.com", "anyPassword")
        }
    }
})
```

---

## Database Testing

### Resetting State Between Tests

```kotlin
class UserRepositoryTest : FunSpec({
    
    val dataSource = TestDatabase.createDataSource()
    val repository = UserRepository(dataSource)
    
    beforeEach {
        // Clear data before each test
        dataSource.connection.use { conn ->
            conn.createStatement().execute("TRUNCATE TABLE users")
        }
    }
    
    test("save and retrieve") {
        val user = User(email = "test@example.com")
        repository.save(user)
        
        val retrieved = repository.findByEmail("test@example.com")
        retrieved shouldNotBe null
    }
})
```

### Using Testcontainers

```kotlin
class IntegrationTest : FunSpec({
    
    companion object {
        private val postgresContainer = PostgreSQLContainer<Nothing>("postgres:15")
            .apply { 
                withDatabaseName("testdb")
                withUsername("testuser")
                withPassword("testpass")
                start()
            }
    }
    
    test("test with real database") {
        // Uses postgresContainer connection
        // Database is cleaned between tests
    }
})
```

---

## Test Assertion Best Practices

### Use Fluent Assertions (Kotest)

```kotlin
// ✓ Good - Clear, readable assertions
result shouldBe expected
users.size shouldBe 3
email shouldContain "@"
exception.message shouldStartWith "User not found"

// ✓ Good - Complex assertions
users.filter { it.isActive } shouldHaveSize 5
result.fold({ it.value }, { null }) shouldBe "expected"

// ✗ Bad - JUnit style (less fluent)
assertEquals(result, expected)
assertTrue(users.size == 3)
assertThat(email).contains("@")
```

---

## CI/CD Testing

### Run Locally Before Pushing

```bash
# Run all tests
./gradlew test

# Run specific test class
./gradlew test --tests UserServiceTest

# Run with coverage report
./gradlew test jacocoTestReport

# Run integration tests separately (slower)
./gradlew test --include-integration
```

### GitHub Actions

CI pipeline automatically runs:
1. All unit tests
2. All integration tests
3. Coverage checks
4. Linting and code quality

**PR checks must pass before merge.**

---

## Anti-Patterns to Avoid

### 1. Testing Implementation, Not Behavior

```kotlin
// ✗ Bad - Tests implementation
test("getUserById calls repository.findById") {
    val userId = 1L
    service.getUserById(userId)
    verify { repository.findById(userId) }  // Tests HOW, not WHAT
}

// ✓ Good - Tests behavior
test("getUserById returns correct user") {
    every { repository.findById(1L) } returns User(id = 1L)
    val result = service.getUserById(1L)
    result.id shouldBe 1L  // Tests WHAT
}
```

### 2. Multiple Assertions Without Description

```kotlin
// ✗ Bad - Multiple unrelated assertions
test("user is valid") {
    val user = User(...)
    user.email shouldNotBeEmpty()
    user.age shouldBeGreaterThan 18
    user.name shouldContainIgnoringCase "john"
}

// ✓ Good - One assertion per test
test("user email is not empty") { }
test("user age is over 18") { }
test("user name contains 'john'") { }
```

### 3. Ignoring/Skipping Tests

```kotlin
// ✗ Bad - Skipped tests become invisible
test.skip("this test is flaky") { }

// ✓ Good - Fix or delete the test
// OR document why with @Disabled and issue link
@Disabled("TODO: Fix flaky timing issue - see #1234")
test("operation completes within timeout") { }
```

### 4. Time-Dependent Tests

```kotlin
// ✗ Bad - Flaky, depends on current time
test("today is valid date") {
    val today = LocalDate.now()
    validator.isValidDate(today) shouldBe true
}

// ✓ Good - Pass time as parameter or mock
test("valid date in past is accepted") {
    val pastDate = LocalDate.of(2020, 1, 1)
    validator.isValidDate(pastDate) shouldBe true
}
```

---

## Debugging Tests

### Running Single Test

```bash
./gradlew test --tests UserServiceTest.createUser
```

### Seeing Test Output

```bash
# Show println output during tests
./gradlew test --info

# Show detailed test report
./gradlew test --scan
```

### Adding Logging

```kotlin
test("debug example") {
    val service = UserService()
    println("=== Debug: Before operation ===")
    val result = service.doSomething()
    println("Result: $result")
    result shouldBe expected
}
```

---

## Checklist Before Committing

- [ ] All new features have tests
- [ ] All bugs have regression tests
- [ ] Tests pass locally: `./gradlew test`
- [ ] Coverage meets thresholds: `./gradlew jacocoTestReport`
- [ ] No skipped/ignored tests (except documented @Disabled)
- [ ] Test names clearly describe behavior
- [ ] No flaky tests (runs consistently)
- [ ] No test interdependencies (tests can run in any order)
- [ ] Mocks only where appropriate
- [ ] Error cases tested as well as happy path

---

## Related Documents

- **[coding-style.md](coding-style.md)** - Code standards
- **[tech-stack.md](../architecture/tech-stack.md)** - Testing frameworks used
- **[CONTRIBUTING.md](../../CONTRIBUTING.md)** - Development workflow

---

**Last Updated**: [Date]  
**Enforced By**: GitHub Actions CI/CD, JaCoCo coverage checks
