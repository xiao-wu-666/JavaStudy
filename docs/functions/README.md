# Function Documentation

This section provides comprehensive documentation for all public functions in the JavaStudy project, following JavaDoc standards and best practices.

## Documentation Standards

All functions are documented using the standard JavaDoc format with the following elements:

- **Description**: Clear, concise explanation of what the function does
- **@param**: Description of each parameter including type and constraints
- **@return**: Description of the return value and its type
- **@throws**: All possible exceptions that may be thrown
- **@since**: Version when the function was introduced
- **@see**: References to related functions or documentation
- **@example**: Practical usage examples

## Utility Functions

### String Manipulation

#### `StringUtils.isEmpty(String str)`

**Description**: Checks if a string is null or empty.

```java
/**
 * Checks if a string is null or empty (length 0).
 * 
 * This method is null-safe and will return true for null strings.
 * Empty strings (length 0) will also return true.
 * 
 * @param str the string to check, may be null
 * @return true if the string is null or empty, false otherwise
 * @since 1.0.0
 * @see #isNotEmpty(String)
 * @see #isBlank(String)
 * 
 * @example
 * <pre>
 * StringUtils.isEmpty(null)      // returns true
 * StringUtils.isEmpty("")        // returns true
 * StringUtils.isEmpty(" ")       // returns false
 * StringUtils.isEmpty("hello")   // returns false
 * </pre>
 */
public static boolean isEmpty(String str) {
    return str == null || str.length() == 0;
}
```

**Parameters**:
- `str` (String): The string to check, may be null

**Returns**: 
- `boolean`: true if the string is null or empty, false otherwise

**Examples**:
```java
// Basic usage
if (StringUtils.isEmpty(userInput)) {
    System.out.println("Please enter a value");
}

// In validation
public void validateUsername(String username) {
    if (StringUtils.isEmpty(username)) {
        throw new IllegalArgumentException("Username cannot be empty");
    }
}

// Conditional processing
String result = StringUtils.isEmpty(input) ? "default" : input.trim();
```

#### `StringUtils.capitalize(String str)`

**Description**: Capitalizes the first character of a string.

```java
/**
 * Capitalizes the first character of a string, making it uppercase.
 * 
 * The rest of the string remains unchanged. If the string is null or empty,
 * it returns the original string without modification.
 * 
 * @param str the string to capitalize, may be null
 * @return the capitalized string, or null if input was null
 * @throws IllegalArgumentException if the string contains only whitespace
 * @since 1.0.0
 * @see #uncapitalize(String)
 * @see #toTitleCase(String)
 * 
 * @example
 * <pre>
 * StringUtils.capitalize(null)       // returns null
 * StringUtils.capitalize("")         // returns ""
 * StringUtils.capitalize("hello")    // returns "Hello"
 * StringUtils.capitalize("HELLO")    // returns "HELLO"
 * StringUtils.capitalize("hELLO")    // returns "HELLO"
 * </pre>
 */
public static String capitalize(String str) {
    if (isEmpty(str)) {
        return str;
    }
    
    if (str.trim().isEmpty()) {
        throw new IllegalArgumentException("String cannot contain only whitespace");
    }
    
    return Character.toUpperCase(str.charAt(0)) + str.substring(1);
}
```

**Parameters**:
- `str` (String): The string to capitalize, may be null

**Returns**: 
- `String`: The capitalized string, or null if input was null

**Throws**:
- `IllegalArgumentException`: If the string contains only whitespace

**Examples**:
```java
// Basic usage
String name = StringUtils.capitalize("john");  // "John"

// Processing user input
public String formatName(String input) {
    return StringUtils.capitalize(input.toLowerCase());
}

// Safe handling of null values
String displayName = StringUtils.capitalize(user.getName());
// No null check needed - method handles null safely
```

### Collection Utilities

#### `CollectionUtils.isNullOrEmpty(Collection<?> collection)`

**Description**: Checks if a collection is null or empty.

```java
/**
 * Checks if a collection is null or contains no elements.
 * 
 * This method is null-safe and provides a convenient way to check
 * for both null and empty collections in a single call.
 * 
 * @param collection the collection to check, may be null
 * @return true if the collection is null or empty, false otherwise
 * @since 1.0.0
 * @see #isNotEmpty(Collection)
 * @see #size(Collection)
 * 
 * @example
 * <pre>
 * CollectionUtils.isNullOrEmpty(null)                    // returns true
 * CollectionUtils.isNullOrEmpty(new ArrayList<>())       // returns true
 * CollectionUtils.isNullOrEmpty(Arrays.asList("item"))   // returns false
 * </pre>
 */
public static boolean isNullOrEmpty(Collection<?> collection) {
    return collection == null || collection.isEmpty();
}
```

**Parameters**:
- `collection` (Collection<?>): The collection to check, may be null

**Returns**: 
- `boolean`: true if the collection is null or empty, false otherwise

**Examples**:
```java
// Validation in service methods
public void processItems(List<String> items) {
    if (CollectionUtils.isNullOrEmpty(items)) {
        throw new IllegalArgumentException("Items list cannot be empty");
    }
    
    items.forEach(this::processItem);
}

// Conditional processing
if (!CollectionUtils.isNullOrEmpty(results)) {
    return results.get(0);
}

// Safe iteration
List<String> names = getNames();
if (!CollectionUtils.isNullOrEmpty(names)) {
    for (String name : names) {
        System.out.println(name);
    }
}
```

## Mathematical Functions

### `MathUtils.factorial(int n)`

**Description**: Calculates the factorial of a non-negative integer.

```java
/**
 * Calculates the factorial of a non-negative integer.
 * 
 * The factorial of n (denoted as n!) is the product of all positive integers
 * less than or equal to n. By definition, 0! = 1.
 * 
 * This implementation uses an iterative approach for better performance
 * and to avoid stack overflow for large values.
 * 
 * @param n the non-negative integer to calculate factorial for
 * @return the factorial of n
 * @throws IllegalArgumentException if n is negative
 * @throws ArithmeticException if the result would overflow
 * @since 1.0.0
 * @see #factorialBigInteger(int)
 * @see #permutation(int, int)
 * 
 * @example
 * <pre>
 * MathUtils.factorial(0)   // returns 1
 * MathUtils.factorial(1)   // returns 1
 * MathUtils.factorial(5)   // returns 120
 * MathUtils.factorial(10)  // returns 3628800
 * </pre>
 */
public static long factorial(int n) {
    if (n < 0) {
        throw new IllegalArgumentException("Factorial is not defined for negative numbers: " + n);
    }
    
    if (n > 20) {
        throw new ArithmeticException("Factorial of " + n + " would overflow long type");
    }
    
    long result = 1;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    
    return result;
}
```

**Parameters**:
- `n` (int): The non-negative integer to calculate factorial for

**Returns**: 
- `long`: The factorial of n

**Throws**:
- `IllegalArgumentException`: If n is negative
- `ArithmeticException`: If the result would overflow

**Performance Notes**:
- Time Complexity: O(n)
- Space Complexity: O(1)
- Maximum safe input: 20 (to avoid long overflow)

**Examples**:
```java
// Basic usage
long result = MathUtils.factorial(5);  // 120

// Error handling
try {
    long factorial = MathUtils.factorial(userInput);
    System.out.println("Factorial: " + factorial);
} catch (IllegalArgumentException e) {
    System.err.println("Invalid input: " + e.getMessage());
} catch (ArithmeticException e) {
    System.err.println("Number too large: " + e.getMessage());
}

// Use in combinatorics
public static long combination(int n, int r) {
    return MathUtils.factorial(n) / 
           (MathUtils.factorial(r) * MathUtils.factorial(n - r));
}
```

## Date and Time Functions

### `DateUtils.formatDate(LocalDate date, String pattern)`

**Description**: Formats a LocalDate using the specified pattern.

```java
/**
 * Formats a LocalDate using the specified pattern.
 * 
 * This method provides a convenient way to format dates with custom patterns.
 * It uses the DateTimeFormatter internally and handles null inputs gracefully.
 * 
 * @param date the date to format, may be null
 * @param pattern the pattern to use for formatting, must not be null
 * @return the formatted date string, or null if date was null
 * @throws IllegalArgumentException if pattern is null or invalid
 * @throws DateTimeException if the date cannot be formatted with the given pattern
 * @since 1.0.0
 * @see #parseDate(String, String)
 * @see #formatDateTime(LocalDateTime, String)
 * 
 * @example
 * <pre>
 * LocalDate date = LocalDate.of(2025, 9, 24);
 * DateUtils.formatDate(date, "yyyy-MM-dd")     // returns "2025-09-24"
 * DateUtils.formatDate(date, "dd/MM/yyyy")     // returns "24/09/2025"
 * DateUtils.formatDate(date, "EEEE, MMMM d")   // returns "Wednesday, September 24"
 * DateUtils.formatDate(null, "yyyy-MM-dd")     // returns null
 * </pre>
 */
public static String formatDate(LocalDate date, String pattern) {
    if (pattern == null) {
        throw new IllegalArgumentException("Pattern cannot be null");
    }
    
    if (date == null) {
        return null;
    }
    
    try {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(pattern);
        return date.format(formatter);
    } catch (IllegalArgumentException e) {
        throw new IllegalArgumentException("Invalid pattern: " + pattern, e);
    } catch (DateTimeException e) {
        throw new DateTimeException("Cannot format date with pattern: " + pattern, e);
    }
}
```

**Parameters**:
- `date` (LocalDate): The date to format, may be null
- `pattern` (String): The pattern to use for formatting, must not be null

**Returns**: 
- `String`: The formatted date string, or null if date was null

**Throws**:
- `IllegalArgumentException`: If pattern is null or invalid
- `DateTimeException`: If the date cannot be formatted with the given pattern

**Common Patterns**:
- `"yyyy-MM-dd"`: ISO date format (2025-09-24)
- `"dd/MM/yyyy"`: European format (24/09/2025)
- `"MM/dd/yyyy"`: US format (09/24/2025)
- `"EEEE, MMMM d, yyyy"`: Full format (Wednesday, September 24, 2025)

**Examples**:
```java
// Basic formatting
LocalDate today = LocalDate.now();
String isoDate = DateUtils.formatDate(today, "yyyy-MM-dd");

// User-friendly display
public String getDisplayDate(LocalDate date) {
    return DateUtils.formatDate(date, "EEEE, MMMM d, yyyy");
}

// Null-safe formatting
String formattedDate = DateUtils.formatDate(user.getBirthDate(), "MM/dd/yyyy");
// No null check needed - method handles null gracefully

// Error handling
try {
    String formatted = DateUtils.formatDate(date, userPattern);
    return formatted;
} catch (IllegalArgumentException e) {
    logger.warn("Invalid date pattern: " + userPattern);
    return DateUtils.formatDate(date, "yyyy-MM-dd"); // fallback
}
```

## Validation Functions

### `ValidationUtils.isValidEmail(String email)`

**Description**: Validates if a string is a properly formatted email address.

```java
/**
 * Validates if a string is a properly formatted email address.
 * 
 * This method performs comprehensive email validation including:
 * - Basic format validation (local@domain)
 * - Character set validation
 * - Length constraints
 * - Domain validation
 * 
 * The validation follows RFC 5322 standards but is practical for
 * common use cases rather than strictly academic.
 * 
 * @param email the email address to validate, may be null
 * @return true if the email is valid, false otherwise
 * @since 1.0.0
 * @see #isValidDomain(String)
 * @see #normalizeEmail(String)
 * 
 * @example
 * <pre>
 * ValidationUtils.isValidEmail("user@example.com")     // returns true
 * ValidationUtils.isValidEmail("test.email@domain.co.uk") // returns true
 * ValidationUtils.isValidEmail("invalid.email")        // returns false
 * ValidationUtils.isValidEmail(null)                   // returns false
 * ValidationUtils.isValidEmail("")                     // returns false
 * </pre>
 */
public static boolean isValidEmail(String email) {
    if (email == null || email.trim().isEmpty()) {
        return false;
    }
    
    // Basic length check
    if (email.length() > 254) { // RFC 5321 limit
        return false;
    }
    
    // Must contain exactly one @ symbol
    int atIndex = email.indexOf('@');
    if (atIndex == -1 || atIndex != email.lastIndexOf('@')) {
        return false;
    }
    
    String localPart = email.substring(0, atIndex);
    String domainPart = email.substring(atIndex + 1);
    
    return isValidLocalPart(localPart) && isValidDomainPart(domainPart);
}
```

**Parameters**:
- `email` (String): The email address to validate, may be null

**Returns**: 
- `boolean`: true if the email is valid, false otherwise

**Validation Rules**:
- Must contain exactly one @ symbol
- Local part (before @) must be 1-64 characters
- Domain part (after @) must be valid domain format
- Total length must not exceed 254 characters
- Follows RFC 5322 standards for practical use

**Examples**:
```java
// User registration validation
public void registerUser(String email, String password) {
    if (!ValidationUtils.isValidEmail(email)) {
        throw new IllegalArgumentException("Invalid email format");
    }
    // proceed with registration
}

// Form validation
public boolean isValidRegistrationForm(RegistrationForm form) {
    return ValidationUtils.isValidEmail(form.getEmail()) &&
           !StringUtils.isEmpty(form.getPassword()) &&
           form.getPassword().length() >= 8;
}

// Batch email validation
public List<String> filterValidEmails(List<String> emails) {
    return emails.stream()
        .filter(ValidationUtils::isValidEmail)
        .collect(Collectors.toList());
}
```

## Performance Guidelines

### Function Categories by Performance

**O(1) - Constant Time**:
- `StringUtils.isEmpty()`
- `CollectionUtils.isNullOrEmpty()`
- Most validation functions

**O(n) - Linear Time**:
- `StringUtils.capitalize()`
- `MathUtils.factorial()`
- `DateUtils.formatDate()`

**O(n log n) - Logarithmic**:
- Complex validation functions
- Pattern matching operations

### Best Practices

1. **Null Safety**: All utility functions handle null inputs gracefully
2. **Exception Handling**: Clear, specific exceptions with descriptive messages
3. **Performance**: Optimized implementations with documented complexity
4. **Documentation**: Comprehensive JavaDoc with examples
5. **Testing**: All functions include unit tests with edge cases

### Memory Considerations

- String operations create new objects - consider StringBuilder for multiple operations
- Large collections should be processed in streams when possible
- Date formatting creates temporary formatter objects - cache when used repeatedly

---

For more examples and advanced usage patterns, see the [Examples Documentation](../examples/README.md).