# Gradle Plugin

The `ktor-batterypack-gradle-plugin` turns your Gradle build into a Docker packaging pipeline. Applying it registers three tasks, for a layered Docker distribution, a `Dockerfile` and a `.dockerignore`. It can also generate a JSON Schema for your `application.yaml`, which gives you autocompletion in the IDE.

## What it provides

| Task | Command | What it produces |
|------|---------|------------------|
| `dockerDist` | `./gradlew dockerDist` | A Docker-friendly distribution in `build/docker-dist` with separate `app` and `lib` layers, see [Docker Distribution](/gradle-plugin/docker-dist) |
| `bootstrapDockerfile` | `./gradlew bootstrapDockerfile` | A production-ready `Dockerfile` tuned to the `dockerDist` layout, see [Bootstrap Docker Files](/gradle-plugin/bootstrap-docker-files) |
| `bootstrapDockerignore` | `./gradlew bootstrapDockerignore` | A deny-all `.dockerignore` that admits only the build output, see [Bootstrap Docker Files](/gradle-plugin/bootstrap-docker-files) |

Beyond the tasks, the plugin applies KSP and can generate a configuration schema from your typed config class, the mechanism behind [IDE autocompletion](/core/config#ide-autocompletion).

What the plugin deliberately doesn't do: build or push images. There's no Docker daemon interaction at all. It prepares everything `docker build` needs, and running the build stays your job or your CI's. If you want a Dockerfile-free experience, tools like Jib or Cloud Native Buildpacks are the better fit. This plugin is for when you want a plain, readable `Dockerfile` you can inspect and extend.

## Setup

The plugin is published to the same repository as the libraries. If you followed [Get Started](/introduction/get-started), your `settings.gradle.kts` already has everything needed:

```kotlin
pluginManagement {
    repositories {
        maven {
            name = "KtorBatterypackMaven"
            url = uri("https://repo.repsy.io/ktor-batterypack/maven")
        }
        mavenCentral()
        gradlePluginPortal()
    }
}
```

Apply the plugin in your module's `build.gradle.kts`, via the [version catalog](/version-catalog/) or with an explicit version:

```kotlin
plugins {
    alias(batterypackLibs.plugins.ktor.batterypack)
    // or: id("ktor-batterypack-gradle-plugin") version "0.0.15-alpha"
}
```

That single line does all of the following:

1. Applies KSP (`com.google.devtools.ksp`), so you don't need to apply it yourself. This is why the [Validation Codegen](/validation/validation-codegen) processor works without extra plugin declarations.
2. Registers the three tasks under the `ktor-batterypack` group (`./gradlew tasks --group ktor-batterypack` lists them).
3. Makes `assemble` depend on `dockerDist`, so every `./gradlew build` also produces the Docker distribution. That costs little: `dockerDist` is a `Sync` task and skips files that are already current.

## The `ktorBatterypack` block

```kotlin
ktorBatterypack {
    mainClass = "com.example.ApplicationKt"
    configMetadataClass = "com.example.ConfigMap"
}
```

All properties are optional. The plugin works without the block.

### `mainClass`

The entry point written into the generated Dockerfile's `CMD`. When left unset, the plugin falls back to the `Main-Class` attribute of the `jar` task manifest, and then to Ktor's Netty default, `io.ktor.server.netty.EngineMain`. The resolution order:

1. `ktorBatterypack.mainClass` in your build script
2. the `jar` manifest `Main-Class` (usually set by the `application` plugin)
3. `io.ktor.server.netty.EngineMain`

Only override it when the defaults are wrong. A wrong main class compiles, builds an image, and fails at container startup with `ClassNotFoundException`. The resolution chain exists so you never have to think about it, not so you always set it.

### `configMetadataClass`

Activates the [configuration schema](#configuration-schema) generation described below. Setting it adds the plugin's own JAR and Jackson 3 (`jackson-databind` and `jackson-dataformat-yaml`) to the `ksp` classpath. They power the schema generator and never end up in your application. Leave it unset, and the plugin adds nothing to `ksp` and doesn't look for a version catalog at all.

### `versionCatalog`

Names the version catalog the plugin takes Jackson's version from when it adds the schema generator to `ksp`. It only matters together with `configMetadataClass`.

Left unset, the plugin looks in this order:

1. a catalog named `batterypackLibs`,
2. a catalog named `libs`,
3. no catalog: the Jackson version the plugin itself was built with, 3.1.3 in 0.0.15-alpha.

If the catalog it finds has no `jackson` version, the plugin uses the version from step 3 as well. The Batterypack catalog defines it, so builds that import it as `batterypackLibs`, as [Get Started](/introduction/get-started) does, need nothing else.

Set it when your catalog has a different name:

```kotlin
ktorBatterypack {
    versionCatalog = "bp"
    configMetadataClass = "com.example.ConfigMap"
}
```

The plugin reads the block after Gradle evaluated your build script, so the order of `plugins {}` and `ktorBatterypack {}` doesn't matter. A name that doesn't match any catalog fails the build while it configures, instead of falling back to `batterypackLibs`, `libs` or the built-in version. A typo surfaces at once rather than as a Jackson version you didn't choose.

The version must be a Jackson 3 version. The plugin builds the coordinates `tools.jackson.core:jackson-databind:<version>`, and Jackson 2 releases don't exist under that group. A catalog that pins Jackson 2, for example `jackson = "2.20.0"` in `libs`, configures fine and then fails `kspKotlin` with an unresolved dependency.

Up to 0.0.14-alpha, applying the plugin required a `batterypackLibs` or `libs` catalog with a `jackson` version even without `configMetadataClass`, and `versionCatalog` had no effect. Both are fixed in 0.0.15-alpha.

## Configuration schema

Batterypack loads configuration into typed classes, your `ConfigMap` and its nested props classes. Your IDE, however, sees `application.yaml` as plain text. A typo like `sever` instead of `server` fails at application startup, not while you type.

Setting `configMetadataClass` fixes that. Given a config class:

```kotlin
package com.example

import com.fasterxml.jackson.annotation.JsonPropertyDescription

class ConfigMap(
    val server: ServerProps,
    val database: DatabaseProps,
)

class ServerProps(
    val host: String,
    val port: Int,
)

class DatabaseProps(
    val url: String,
    @JsonPropertyDescription("Maximum connection pool size.")
    val poolSize: Int,
)
```

the plugin passes the class name to a KSP processor that walks the primary constructors. The processor writes `META-INF/config-schema.yaml` into `build/generated/ksp/main/resources`. It's a JSON Schema (draft 2020-12) written as YAML, which IntelliJ and YAML language servers use for completion and validation:

```yaml
---
"$schema": "https://json-schema.org/draft/2020-12/schema"
type: "object"
properties:
  database:
    type: "object"
    properties:
      poolSize:
        type: "integer"
        description: "Maximum connection pool size."
      url:
        type: "string"
    description: "com.example.DatabaseProps"
  server:
    type: "object"
    properties:
      host:
        type: "string"
      port:
        type: "integer"
    description: "com.example.ServerProps"
```

Keys are sorted alphabetically, and every group carries the class it was read from as its `description`.

The wiring is automatic. The plugin registers the generated directory as a resources source, makes `processResources` depend on `kspKotlin`, and tolerates duplicate resource paths, so the schema ends up packaged inside your application JAR.

To get completion while editing, reference the schema from `application.yaml`:

```yaml
$schema: ../../../build/generated/ksp/main/resources/META-INF/config-schema.yaml
```

The path is relative to the YAML file, hence the climb back to the project root.

Up to 0.0.13-alpha, the processor also wrote `META-INF/spring-configuration-metadata.json`, the Spring Boot metadata format. That file is no longer generated. If an IDE setup or a tool of yours read it, point it at `config-schema.yaml` instead.

Property types map to schema types as follows:

| Kotlin type | Schema |
|-------------|--------|
| `String` | `type: "string"` |
| `Int`, `Long` | `type: "integer"` |
| `Double`, `Float` | `type: "number"` |
| `Boolean` | `type: "boolean"` |
| an enum, Kotlin or Java | `type: "string"` with an `enum` list of the constant names |
| `java.time.Duration`, `kotlin.time.Duration` | `type: "string"`, so `timeout: 10s` validates |
| `List<T>`, `Set<T>` | `type: "array"` with `items` typed by `T` |
| `Map<String, V>` | `type: "object"` with `additionalProperties` typed by `V` |
| a class with a primary constructor | a group, walked recursively |

A `Map<String, List<String>>`, for example, becomes:

```yaml
groups:
  type: "object"
  additionalProperties:
    type: "array"
    items:
      type: "string"
```

Up to 0.0.14-alpha, enums and durations were declared as `type: "object"`, and maps were described with `items` like lists, so the IDE flagged valid values. Regenerate the schema after upgrading; it happens on the next build.

The processor has limits worth knowing:

- **Only constructor properties are read.** A property whose type is a class with a primary constructor becomes a group and is walked recursively.
- **Types outside the table above are declared as `type: "object"`.** A YAML language server that validates against the schema then marks a scalar value of such a type as an error. Completion for the key still works, so treat that warning as noise.
- **No default values are recorded.** The schema carries names, types and `@JsonPropertyDescription` texts. It can't tell the IDE what value a key falls back to.
- **One class per build.** `configMetadataClass` names a single class, and it must be visible to KSP in the same module. If it isn't, KSP reports `ConfigurationMetadataProcessor: class com.example.ConfigMap not found` as an error and the compilation fails.

## Security notes

- **The schema is packaged into your JAR.** `META-INF/config-schema.yaml` lists every config key, its type, the class names of your props classes, and every `@JsonPropertyDescription` text. It never contains values. Keep secrets and internal hostnames out of descriptions, because anyone with the image can read them.
- **The plugin adds Jackson to the build, not to the application.** The `ksp` classpath only exists at build time, so the Jackson version the plugin picks doesn't change what your application runs with.
- **The generated Dockerfile runs the application as root**, and the `.dockerignore` decides what enters the build context. See [Bootstrap Docker Files](/gradle-plugin/bootstrap-docker-files).
- **Restrict the plugin repository.** The plugin resolves from the Batterypack repository. Limit that repository to the pack's groups so it can't serve anything else (see [Version Catalog security notes](/version-catalog/#security-notes)).

## Where to go next

The three tasks form a small pipeline: `dockerDist` lays out `build/docker-dist`, the bootstrap tasks write the `Dockerfile` and `.dockerignore` that consume it, and `docker build` puts it in an image.

- [Docker Distribution](/gradle-plugin/docker-dist): the `dockerDist` layout and why it's layered
- [Bootstrap Docker Files](/gradle-plugin/bootstrap-docker-files): the generated `Dockerfile`, its JVM flags, and the deny-all `.dockerignore`
