# API Documentation Template

Use this template for each public class or top-level utility. Copy into `docs/api/<package>/<ClassName>.md`.

## Name

- Fully qualified: `com.example.package.ClassName`

## Summary

A 1-2 sentence description of what this API provides and when to use it.

## Public surface

- Class signature
- Constructors
- Public fields (if any)
- Public methods

## Method details

For each public method:

### `returnType methodName(paramType paramName, ...)`

- Parameters:
	- `paramName` (type): what it represents, constraints, defaults
- Returns: what is returned and any invariants
- Throws:
	- `ExceptionType`: when it is thrown and how to handle it
- Thread-safety: if applicable
- Performance notes: complexity or caveats

#### Example

```java
// Minimal, runnable example
var value = Example.doThing("input");
```

## See also

- Related classes or utilities
- Links to guides