# Generating and Publishing Documentation

This repository appears to be Java-oriented. Below are standard approaches to generate reference documentation and publish this site.

## Javadoc generation

### Maven

```bash
mvn -q -DskipTests javadoc:javadoc | cat
open target/site/apidocs/index.html
```

### Gradle

```bash
./gradlew -q javadoc | cat
open build/docs/javadoc/index.html
```

If your build uses modules, enable Javadoc for each module and aggregate using the `aggregateJavadoc` configuration or a site plugin.

## Publishing the docs folder (static)

- Commit the `docs/` directory to the repository.
- If using GitHub, enable GitHub Pages to serve from the `docs/` folder on the default branch.
- Consider a static site tool (Docusaurus/MkDocs) later; this structure is compatible.

## Keeping docs up-to-date

- Treat documentation as part of the feature definition.
- Add or update API and component docs in the same PR as code changes.
- Add CI checks to verify that each new public method has a corresponding doc entry.