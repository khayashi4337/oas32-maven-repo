# OpenAPI 3.2 builds of swagger-core, swagger-parser and springdoc-openapi (unofficial)

This is a Maven repository with **unofficial** builds of [swagger-core](https://github.com/swagger-api/swagger-core), [swagger-parser](https://github.com/swagger-api/swagger-parser) and [springdoc-openapi](https://github.com/springdoc/springdoc-openapi) that can read and write OpenAPI 3.2 documents.

It is a stopgap. The OpenAPI 3.2 support in these builds comes from pull requests that are open upstream but not merged yet. When swagger-core and swagger-parser release OpenAPI 3.2 support, use the official releases for new work. The pinned builds published here (including the springdoc `3.2.1-oas32.1` line, which has no upstream counterpart) will remain available so existing builds stay resolvable.

These builds are not made, reviewed or supported by SmartBear or the swagger-api maintainers. Please do not report problems with them to the upstream projects; open an issue in this repository instead.

## What is in it

| Line | Artifact | Version |
|---|---|---|
| Jackson 3 (requires Java 17+) | `io.swagger.core.v3:*` | `3.0.1-oas32.1` |
| Jackson 3 (requires Java 17+) | `io.swagger.parser.v3:*` | `2.1.50-oas32.2` |
| springdoc (Jackson 3 / Spring Boot 4.x) | `org.springdoc:*` | `3.2.1-oas32.1` |
| Jackson 2 | `io.swagger.core.v3:*` | `2.2.57-oas32.1` |
| Jackson 2 | `io.swagger.parser.v3:*` | `2.1.50-oas32.1` |

The Jackson 3 builds combine the upstream Jackson 3 branches with the OpenAPI 3.2 pull requests below and additional integration fixes. `swagger-parser` `2.1.50-oas32.2` depends on `swagger-core` `3.0.1-oas32.1` and uses Jackson `3.2.3`.

The earlier Jackson 2 builds were made from [khayashi4337/swagger-core](https://github.com/khayashi4337/swagger-core), tag `v2.2.57-oas32.1` (branch `oas32-integration`), and [khayashi4337/swagger-parser](https://github.com/khayashi4337/swagger-parser), tag `v2.1.50-oas32.1` (branch `oas32-integration`).

The OpenAPI 3.2 support comes from these open pull requests:

- swagger-core: [#5326](https://github.com/swagger-api/swagger-core/pull/5326) (OpenAPI 3.2 model), [#5369](https://github.com/swagger-api/swagger-core/pull/5369) (`const: null`)
- swagger-parser: [#2401](https://github.com/swagger-api/swagger-parser/pull/2401) (recognize 3.2 version strings), [#2402](https://github.com/swagger-api/swagger-parser/pull/2402) (bind the 3.2 fields), [#2413](https://github.com/swagger-api/swagger-parser/pull/2413) (`const: null` test)

The group IDs, artifact IDs and package names are the same as upstream, so these builds replace the official ones. Do not put both on the same classpath.

## springdoc-openapi builds

`org.springdoc:*` `3.2.1-oas32.1` is a build of springdoc-openapi 3.2.1 (upstream commit `4951052`) plus OpenAPI 3.2 output and QUERY method support, made from [khayashi4337/springdoc-openapi](https://github.com/khayashi4337/springdoc-openapi), branch `oas32` (commit `ca7f4d3`). To emit OpenAPI 3.2 documents, set `springdoc.api-docs.version=openapi_3_2`. QUERY handlers (`@RequestMapping(method = RequestMethod.QUERY)` or a composed annotation) are then emitted as `query` operations. The default output (3.1) is unchanged. These artifacts depend on the `io.swagger.core.v3` `3.0.1-oas32.1` builds in this repository.

Known limitations: QUERY in `@Callback` operations is not supported; `@RequestMapping` without an explicit method does not imply QUERY; builds based on swagger-core `3.0.1` may order tags differently from `3.0.0`-based output.

## Using the springdoc build

```xml
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <version>3.2.1-oas32.1</version>
</dependency>
```

Then enable OpenAPI 3.2 output:

```
springdoc.api-docs.version=openapi_3_2
```

Requires Spring Boot 4.x (Spring Framework 7) and Java 17+. With the default settings (no `api-docs.version` property), output stays at OpenAPI 3.1 as before.

## How to use it

Maven:

```xml
<repositories>
  <repository>
    <id>oas32-maven-repo</id>
    <url>https://khayashi4337.github.io/oas32-maven-repo</url>
  </repository>
</repositories>

<dependency>
  <groupId>io.swagger.parser.v3</groupId>
  <artifactId>swagger-parser</artifactId>
  <version>2.1.50-oas32.2</version>
</dependency>
```

Gradle:

```groovy
repositories {
    mavenCentral()
    maven { url 'https://khayashi4337.github.io/oas32-maven-repo' }
}
dependencies {
    implementation 'io.swagger.parser.v3:swagger-parser:2.1.50-oas32.2'
}
```

swagger-parser pulls in the matching Jackson 3 swagger-core build (`3.0.1-oas32.1`) from this repository. If you need the Jackson 2 line instead, use swagger-parser `2.1.50-oas32.1`, which pulls in swagger-core `2.2.57-oas32.1`.

## License

swagger-core and swagger-parser are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) by their authors (SmartBear Software and contributors). These builds keep that license and the original notices; the changes in the pull requests above are under the same license.
