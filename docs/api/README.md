# API Reference

At generation time, no public APIs were found in the repository. Use this section to document newly added classes, interfaces, and methods.

## Contributing a new API entry

Copy the template from `../templates/API.md` and create a new markdown file under this directory, e.g. `ClassName.md` or `package/ClassName.md`.

## Organization

- Group APIs by package (e.g., `com.example.util`).
- One file per public class or utility module.
- Include a table of contents at the top of each file for long classes.

## Example (Java)

```
package com.example.util;

public final class Strings {
	/**
	 * Joins the given parts with the given delimiter.
	 * @param delimiter non-null separator between parts
	 * @param parts list of strings to join
	 * @return concatenated string
	 * @throws NullPointerException if delimiter is null
	 */
	public static String join(String delimiter, List<String> parts) { /* ... */ }
}
```

See the template for the required documentation sections.