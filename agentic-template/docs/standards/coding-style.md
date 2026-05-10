# Coding Style Guide

This guide defines code formatting, naming conventions, and structural patterns for this project. **All code must follow these standards.**

**Enforcement**: Use `./gradlew ktlintCheck` to verify, and `./gradlew ktlintFormat` to auto-fix.

---

## Kotlin Formatting

### Automatic Formatting

Use **ktlint** for all Kotlin code. It enforces a single, opinionated style.

```bash
# Auto-format all code
./gradlew ktlintFormat

# Check without modifying
./gradlew ktlintCheck
```

### Key Formatting Rules (ktlint defaults)

| Rule | Standard | Example |
|------|----------|---------|
| **Indentation** | 4 spaces (no tabs) | ✓ Enforced by ktlint |
| **Line Length** | 120 characters max | `// Comments and strings can exceed if needed` |
| **Trailing Comma** | Use trailing commas in multi-line | ✓ Enforced |
| **Import Ordering** | Alphabetical | ✓ Enforced |

---

## Naming Conventions

### Packages

- **Lowercase**, dot-separated
- Follows domain structure
- Avoid consecutive capitals

```kotlin
// ✓ Good
package com.example.user.service
package com.example.auth.dto

// ✗ Bad
package com.example.User.Service  // Capitals
package com.exampleauth           // Not dot-separated
```

### Classes & Interfaces

- **PascalCase**
- Nouns (classes) or adjectives (interfaces)
- One public class per file (optional: inner classes OK)

```kotlin
// ✓ Good
class UserRepository
class AuthenticationService
interface UserStore
class CreateUserRequest

// ✗ Bad
class user_repository        // snake_case
class User_Repository        // Mixed case
class user                    // Too generic
class CreateUserRequestDTO    // Avoid "DTO" suffix in class name
```

### Functions & Methods

- **camelCase**
- Action verbs (do something)
- Clear about return type from name

```kotlin
// ✓ Good
fun getUserById(userId: Long): User
fun createUser(request: CreateUserRequest): User
fun isValidEmail(email: String): Boolean
fun getUsersByRole(role: UserRole): List<User>

// ✗ Bad
fun get_user_by_id()         // snake_case
fun GetUser()                // PascalCase for function
fun getUserByUserId()        // Redundant "user" + "userId"
fun func()                   // Not descriptive
```

### Variables & Properties

- **camelCase**
- Descriptive, but concise
- Boolean: prefix with `is`, `has`, `can`, `should`

```kotlin
// ✓ Good
val userId: Long
var userName: String
val isActive: Boolean
val hasPermission: Boolean
val itemCount: Int

// ✗ Bad
val USER_ID              // SCREAMING_SNAKE_CASE (only for constants)
val user_name            // snake_case
val userIDValue          // Redundant
val b: Boolean           // Not descriptive
```

### Constants

- **SCREAMING_SNAKE_CASE**
- Only for truly immutable module-level values
- Prefer `const val` in objects or companion

```kotlin
// ✓ Good
const val MAX_RETRY_ATTEMPTS = 3
const val DEFAULT_TIMEOUT_MS = 5000L

object Defaults {
    const val PAGE_SIZE = 20
}

// ✗ Bad
const val max_retry_attempts = 3  // Not SCREAMING
val MAX_RETRY_ATTEMPTS = 3        // Should use 'const val'
```

### Enum Values

- **SCREAMING_SNAKE_CASE**

```kotlin
// ✓ Good
enum class UserRole {
    ADMIN,
    USER,
    GUEST
}

// ✗ Bad
enum class UserRole {
    admin,
    User
}
```

### Type Parameters

- **Single uppercase letter** if simple, or **PascalCase**

```kotlin
// ✓ Good
fun <T> parse(data: String): T
fun <E : Entity> store(entity: E): E
fun <RESPONSE> execute(request: Request): RESPONSE

// ✗ Bad
fun <type> parse(data: String)
fun <Entity_Type> store(entity: Entity_Type)
```

---

## Code Structure

### File Organization

```kotlin
// 1. Package declaration
package com.example.user.service

// 2. Imports (alphabetically ordered)
import com.example.user.domain.User
import org.slf4j.LoggerFactory
import kotlin.math.abs

// 3. Type aliases (if needed)
typealias UserId = Long

// 4. Top-level constants
const val DEFAULT_PAGE_SIZE = 20

// 5. Top-level functions (if any)
fun getUserFullName(first: String, last: String) = "$first $last"

// 6. Classes (primary class first)
class UserService(
    private val userRepository: UserRepository,
    private val authService: AuthService,
) {
    // ...
}

// 7. Extensions (if in same file)
fun User.isAdmin(): Boolean = this.role == UserRole.ADMIN
```

### Class Organization

```kotlin
class UserService(
    private val userRepository: UserRepository,
) {
    // 1. Companion object (if needed)
    companion object {
        private val logger = LoggerFactory.getLogger(UserService::class.java)
    }

    // 2. Properties
    private val cache = mutableMapOf<Long, User>()

    // 3. Constructor body (if secondary constructors used)
    init {
        // Initialization logic
    }

    // 4. Public methods (in logical order)
    fun getUserById(userId: Long): User? {
        return cache[userId] ?: userRepository.findById(userId)
    }

    fun createUser(request: CreateUserRequest): User {
        // Implementation
    }

    // 5. Protected/internal methods
    internal fun validateEmail(email: String): Boolean {
        // Implementation
    }

    // 6. Private methods
    private fun hashPassword(password: String): String {
        // Implementation
    }
}
```

---

## Function & Parameter Styling

### Function Declarations

```kotlin
// ✓ Good - Clear, readable, properly formatted
fun processUserData(
    userId: Long,
    includeArchived: Boolean = false,
    limit: Int = 10,
): List<UserData> {
    // Implementation
}

// ✓ Good - Single-line if short
fun getUserId(user: User): Long = user.id

// ✗ Bad - Parameters not aligned
fun processUserData(userId: Long, includeArchived: Boolean = false, 
    limit: Int = 10): List<UserData> {
    // Inconsistent formatting
}
```

### Parameter Formatting

```kotlin
// ✓ Good - Multi-line with trailing comma
fun createUser(
    email: String,
    name: String,
    role: UserRole = UserRole.USER,
    metadata: Map<String, String> = emptyMap(),
) {
}

// ✓ Good - Single line if short
fun getUserId(user: User): Long = user.id

// ✗ Bad - Mixed formatting
fun createUser(email: String,
    name: String, role: UserRole = UserRole.USER) {
}
```

---

## Type Declarations

### Nullable vs Non-nullable

```kotlin
// ✓ Good - Explicit about nullability
fun getUserById(userId: Long): User?
fun requireUserById(userId: Long): User
fun getUsersByRole(role: UserRole): List<User>

// ✗ Bad - Ambiguous
fun getUser(): User              // What if not found?
fun getUser(): User!             // Don't use ! operator
```

### When to Use Nullability

```kotlin
// ✓ Good - Optional data
data class User(
    val id: Long,
    val email: String,
    val middleName: String? = null,  // Optional field
    val biography: String? = null,    // Optional field
)

// ✗ Bad - Nullable when shouldn't be
data class User(
    val id: Long?,                    // ID should never be null
    val email: String?,               // Email required
)
```

---

## Comments & Documentation

### When to Comment

✓ **DO comment**:
- Non-obvious business logic or algorithms
- Why a specific approach was chosen
- Workarounds for bugs or limitations
- Critical assumptions

✗ **DON'T comment**:
- What the code does (the code should be clear)
- Obvious implementations
- Every line or every function

### Comment Style

```kotlin
// ✓ Good - Single line comment for brief notes
fun processUser(user: User): Result {
    // Check if user has required permissions before proceeding
    if (!user.hasPermission(EDIT_PERM)) {
        return Result.Forbidden
    }
    
    // Implementation
}

// ✓ Good - Multi-line for complex explanation
fun calculateOptimalBatch(items: List<Item>): Int {
    // We use exponential backoff here because rapid batches
    // were causing database lock contention under load.
    // See: https://github.com/example/issues/456
    val baseSize = 10
    return (baseSize * Math.pow(1.5, items.size / 100.0)).toInt()
}

// ✗ Bad - Obvious comments
fun getName(): String {
    return name  // Returns the name
}

// ✗ Bad - Stale comments
fun processData() {
    // TODO: Add error handling (added in 2021, never done)
    // ...
}
```

### KDoc (API Documentation)

Use KDoc for **public APIs** and complex internal functions:

```kotlin
/**
 * Retrieves a user by their ID.
 *
 * @param userId The unique identifier of the user
 * @return The user if found, or null if not found
 * @throws IllegalArgumentException if userId is invalid
 */
fun getUserById(userId: Long): User? {
    if (userId <= 0) {
        throw IllegalArgumentException("userId must be positive")
    }
    return repository.findById(userId)
}

// ✓ Good - Document only public methods
```

---

## Collections & Loops

### Use Functional APIs

```kotlin
// ✓ Good - Functional style
val activeUsers = users
    .filter { it.isActive }
    .sortedBy { it.name }
    .take(10)

// ✓ Good - For complex logic
val grouped = users.groupBy { it.role }
    .mapValues { (_, users) -> users.size }

// ✗ Bad - Imperative loops
val activeUsers = mutableListOf<User>()
for (user in users) {
    if (user.isActive) {
        activeUsers.add(user)
    }
}
Collections.sort(activeUsers, compareBy { it.name })
```

### Immutability

```kotlin
// ✓ Good - Use val and immutable collections
val users: List<User> = getUsersFromDb()
val count: Int = users.size

// ✓ Good - Use data structures that prevent modification
val config: Map<String, String> = mapOf(...)

// ✗ Bad - Unnecessary mutability
var users: MutableList<User> = mutableListOf()  // var + mutable

// Only use MutableList when actually needed for modification
val userList: MutableList<User> = mutableListOf()
userList.add(user)
```

---

## String Formatting

### Prefer String Templates

```kotlin
// ✓ Good - String interpolation
val message = "User $name logged in at $timestamp"
val formatted = "Total: ${items.size} items"

// ✓ Good - Multi-line strings
val query = """
    SELECT * FROM users
    WHERE role = ?
    ORDER BY created_at DESC
""".trimIndent()

// ✗ Bad - String concatenation
val message = "User " + name + " logged in"
val formatted = "Total: " + items.size + " items"
```

---

## Error Handling

### Exceptions

```kotlin
// ✓ Good - Specific exception types
fun requireUser(userId: Long): User {
    return userRepository.findById(userId)
        ?: throw IllegalArgumentException("User $userId not found")
}

// ✓ Good - Clear error messages
fun parseDate(dateString: String): LocalDate {
    return try {
        LocalDate.parse(dateString)
    } catch (e: DateTimeParseException) {
        throw IllegalArgumentException(
            "Invalid date format: '$dateString'. Expected: yyyy-MM-dd"
        )
    }
}

// ✗ Bad - Generic Exception
fun getUser(): User {
    throw Exception("Not found")  // Too generic
}

// ✗ Bad - Caught and ignored
try {
    result = risky()
} catch (e: Exception) {
    // Silently ignore
}
```

---

## Testing Code Style

### Test Naming

Follow **AAA pattern**: Arrange → Act → Assert

```kotlin
// ✓ Good - Clear test name describing behavior
class UserServiceTest : FunSpec({
    
    test("getUserById returns user when found") {
        // Arrange
        val userId = 1L
        val expected = User(id = userId, email = "test@example.com")
        every { repository.findById(userId) } returns expected
        
        // Act
        val result = service.getUserById(userId)
        
        // Assert
        result shouldBe expected
    }
    
    test("getUserById returns null when not found") {
        // Arrange
        every { repository.findById(any()) } returns null
        
        // Act
        val result = service.getUserById(999L)
        
        // Assert
        result shouldBe null
    }
})

// ✗ Bad - Unclear test names
test("test1") { }
test("getUserById works") { }  // Too vague
```

---

## Import Statements

```kotlin
// ✓ Good - Organized and alphabetical
import com.example.auth.AuthService
import com.example.user.User
import com.example.user.UserRepository
import org.slf4j.LoggerFactory
import kotlin.math.abs

// ✗ Bad - Wildcard imports
import com.example.user.*
import java.util.*

// ✗ Bad - Unused imports
import java.time.LocalDate  // Not used in this file
```

---

## Quick Checklist

Before committing, verify:

- [ ] Code runs `./gradlew ktlintFormat` without errors
- [ ] Code follows naming conventions in this guide
- [ ] No unnecessary comments (only "why", not "what")
- [ ] Functions are reasonably sized (max 40 lines, prefer <20)
- [ ] Classes follow single responsibility principle
- [ ] Tests pass: `./gradlew test`
- [ ] No commented-out code left behind
- [ ] Error messages are clear and helpful

---

## Related Documents

- **[testing-policy.md](testing-policy.md)** - Test quality standards
- **[commit-messages.md](commit-messages.md)** - Git commit format
- **[tech-stack.md](../architecture/tech-stack.md)** - Tools used for enforcement
- **[ktlint Rules](https://pinterest.github.io/ktlint/)** - Full ktlint documentation

---

**Last Updated**: [Date]  
**Enforced By**: ktlint + Detekt in CI/CD pipeline
