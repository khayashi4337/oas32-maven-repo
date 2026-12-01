# OpenAPI 3.2 builds of swagger-core and swagger-parser (unofficial)

This is a Maven repository with **unofficial** builds of [swagger-core](https://github.com/swagger-api/swagger-core) and [swagger-parser](https://github.com/swagger-api/swagger-parser) that can read OpenAPI 3.2 documents.

It is a stopgap. The OpenAPI 3.2 support in these builds comes from pull requests that are open upstream but not merged yet. When swagger-core and swagger-parser release OpenAPI 3.2 support, use the official releases and stop using this repository.

These builds are not made, reviewed or supported by SmartBear or the swagger-api maintainers. Please do not report problems with them to the upstream projects; open an issue in this repository instead.

## What is in it

| Artifact | Version | Built from |
|---|---|---|
| `io.swagger.core.v3:*` | `2.2.57-oas32.1` | [khayashi4337/swagger-core](https://github.com/khayashi4337/swagger-core), tag `v2.2.57-oas32.1` (branch `oas32-integration`) |
| `io.swagger.parser.v3:*` | `2.1.50-oas32.1` | [khayashi4337/swagger-parser](https://github.com/khayashi4337/swagger-parser), tag `v2.1.50-oas32.1` (branch `oas32-integration`) |

Each `oas32-integration` branch is the upstream `master` at the time of the build plus these open pull requests:

- swagger-core: [#5326](https://github.com/swagger-api/swagger-core/pull/5326) (OpenAPI 3.2 model), [#5369](https://github.com/swagger-api/swagger-core/pull/5369) (`const: null`)
- swagger-parser: [#2401](https://github.com/swagger-api/swagger-parser/pull/2401) (recognize 3.2 version strings), [#2402](https://github.com/swagger-api/swagger-parser/pull/2402) (bind the 3.2 fields), [#2413](https://github.com/swagger-api/swagger-parser/pull/2413) (`const: null` test)

The group IDs, artifact IDs and package names are the same as upstream, so these builds replace the official ones. Do not put both on the same classpath.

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
  <version>2.1.50-oas32.1</version>
</dependency>
```

Gradle:

```groovy
repositories {
    mavenCentral()
    maven { url 'https://khayashi4337.github.io/oas32-maven-repo' }
}
dependencies {
    implementation 'io.swagger.parser.v3:swagger-parser:2.1.50-oas32.1'
}
```

swagger-parser pulls in the matching swagger-core build (`2.2.57-oas32.1`) from this repository.

## License

swagger-core and swagger-parser are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) by their authors (SmartBear Software and contributors). These builds keep that license and the original notices; the changes in the pull requests above are under the same license.
