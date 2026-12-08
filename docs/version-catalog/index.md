# Version Catalog

The Batterypack publishes a Gradle version catalog, `ktor-batterypack-versions-catalog`, that hands your build every battery together with the libraries those batteries were built and tested against. You import it once, and your dependency declarations become aliases.

It makes three things easy:

- **no coordinates to hunt**: `batterypackLibs.ktor.batterypack.core` instead of a group, an artifact and a version,
- **no versions to reconcile**: the Exposed, Jackson, Koin or Flyway version in the catalog is the one the batteries were compiled against,
- **one-line upgrades**: batteries, library pins and plugin versions move together with the catalog version.

It doesn't replace Gradle's version catalog mechanism. It's an import that sits next to Ktor's official catalog and your own local `libs`. The whole set is declared in one file, [`gradle/libs.versions.toml`](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.15-alpha/gradle/libs.versions.toml), and published as is.

What it deliberately doesn't carry: Ktor's server and client artifacts, and your application's own dependencies. Both gaps are covered [below](#what-the-catalog-doesn-t-do-for-you).

## How to use it

If you followed [Get Started](/introduction/get-started), your `settings.gradle.kts` already looks like this. It declares two catalogs side by side:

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

dependencyResolutionManagement {
    repositories {
        maven {
            name = "KtorBatterypackMaven"
            url = uri("https://repo.repsy.io/ktor-batterypack/maven")
        }
        mavenCentral()
    }
    versionCatalogs {
        create("ktorLibs").from("io.ktor:ktor-version-catalog:3.6.0")
        create("batterypackLibs").from("io.github.ktor_batterypack:ktor-batterypack-versions-catalog:0.0.15-alpha")
    }
}
```

The repository declaration isn't optional. The catalog, the batteries and the [Gradle plugin](/gradle-plugin/) resolve from Repsy, not Maven Central. Without it, Gradle fails to resolve the catalog before it even reads your build scripts.

Ktor 3.6.0 is the Ktor release the 0.0.15-alpha batteries are compiled against, and they declare their Ktor dependencies with that version. Gradle therefore resolves Ktor 3.6.0 whatever `ktorLibs` version you pick. An older `ktorLibs` doesn't downgrade anything, it only gives you test host and client artifacts from a different Ktor release than the server they run against.

Name the import `batterypackLibs`. The manuals use that name in every snippet, and the Gradle plugin looks for it first when it needs the Jackson version for its schema generator (see [`versionCatalog`](/gradle-plugin/#versioncatalog)). Another name works too, but then you set `versionCatalog` and translate every snippet you copy.

In `build.gradle.kts`, split dependencies by who owns the version:

```kotlin
plugins {
    alias(batterypackLibs.plugins.kotlin.jvm)
    alias(batterypackLibs.plugins.koin.compiler)
    alias(batterypackLibs.plugins.ktor.batterypack)
}

dependencies {
    // batteries and the libraries around them: aliases, no versions
    implementation(batterypackLibs.ktor.batterypack.core)
    implementation(batterypackLibs.ktor.batterypack.validation)
    implementation(batterypackLibs.ktor.batterypack.database)
    implementation(batterypackLibs.exposed.jdbc)
    implementation(batterypackLibs.flyway.core)
    implementation(batterypackLibs.logstash.logback.encoder)

    // application-specific libraries: plain coordinates, your choices
    implementation("org.eclipse.jgit:org.eclipse.jgit:7.7.0")

    // Ktor server and client artifacts: Ktor's own catalog
    testImplementation(ktorLibs.server.testHost)
}
```

Three registries, three responsibilities: `batterypackLibs` for what the pack owns, `ktorLibs` for Ktor's surface, and plain coordinates (or a local `libs` catalog) for everything your application is about.

Why isn't Ktor's server and client stack simply inside the pack's catalog? Ktor's catalog is upstream and published for every Ktor release. Duplicating a subset here would give you two places to look and one more thing to drift. The two-catalog pattern costs one extra line, and in exchange each catalog stays authoritative for its own artifacts.

## What's in it

The aliases fall into five groups. We won't list every entry here; the [TOML file](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.15-alpha/gradle/libs.versions.toml) is short and is the reference.

| Group | Examples | Why you'd use the alias |
|-------|----------|-------------------------|
| Batteries | `ktor.batterypack.core`, `.authz`, `.database`, `.redis`, `.metrics`, `.validation`, `.validation.ksp`, `.annotations`, `.database.testing`, `.redis.testing` | the batteries themselves, all at `0.0.15-alpha` |
| Libraries the batteries leave to you | `flyway.core`, `liquibase.core`, `liquibase.slf4j`, `aws.rds` | the database battery compiles against them but doesn't bring them; you add the one you use, see [Migrations](/data/migrations) and [RDS IAM Authentication](/data/rds-iam) |
| Libraries you call directly | `exposed.core`, `exposed.jdbc`, `exposed.dao`, `exposed.java.time`, `exposed.json` (1.5.0), `postgresql`, `jackson.databind`, `lettuce.core`, `webjars.swagger.ui` | the battery uses them internally, so your own code should use the same version |
| Test libraries | `testcontainers`, `junit.bom`, `assertj.core`, `wiremock` | the versions the pack's own tests run with |
| Gradle plugins | `plugins.kotlin.jvm`, `plugins.koin.compiler`, `plugins.ksp`, `plugins.ktor.batterypack`, `plugins.openapi.generator` | Kotlin 2.3.20, KSP 2.3.10, the Koin compiler plugin, the [Gradle plugin](/gradle-plugin/) and the [OpenAPI generator](/core/openapi-generator) |

The second group is the one people miss. A `compileOnly` dependency isn't passed on to your application, so the database battery runs migrations only if you add Flyway or Liquibase yourself. Take them from the catalog, and the version is the one the battery was compiled against.

## How it helps

The batteries are only half the product. The other half is a known-good combination of library versions: which Kotlin works with which KSP, which Jackson the batteries serialize with, which Exposed the database battery was tested against. Pin that combination yourself, and every pack upgrade means re-deriving it by hand: read the release notes, bump a dozen versions, fix whatever broke.

The catalog moves that work to the pack's side of the fence. It pins about 35 library versions, ten batteries and five plugins as one set, and the pack's own build compiles and tests against exactly that set. Your build states *what* it depends on, and the catalog answers *at which version*. The [Gradle Plugin](/gradle-plugin/) and every module manual assume you arrived here: aliases like `batterypackLibs.ktor.batterypack.core` are the catalog speaking.

## Upgrading

An upgrade is one coordinate. `0.0.15-alpha` becomes the next release tag, and batteries, library pins and plugin versions move together. That's the design, not a limitation: the set is tested as a whole, so it upgrades as a whole. If a release bumps Exposed, the database battery in the same catalog version already accounts for it.

Coming from 0.0.14-alpha, these entries changed:

| Change | Entries |
|--------|---------|
| Bumped | `ktor-batterypack` 0.0.14-alpha → 0.0.15-alpha, `ktor` 3.5.2 → 3.6.0 |
| Added | `ktor-batterypack-authz` |

In 0.0.14-alpha, the `ktor` entry said 3.5.2 while the batteries were built against Ktor 3.6.0. It now matches. If you added `ktor-batterypack-authz` by coordinates, switch to `batterypackLibs.ktor.batterypack.authz` so its version moves with the catalog.

Coming from 0.0.13-alpha, also apply the changes of 0.0.14-alpha:

| Change | Entries |
|--------|---------|
| Bumped | `ktor-batterypack` 0.0.13-alpha → 0.0.14-alpha, `exposed` 1.2.0 → 1.5.0, `ktor` 3.4.0 → 3.5.2 |
| Added | `flyway-core`, `liquibase-core`, `liquibase-slf4j`, `aws-rds`, `exposed-dao`, `webjars-swagger-ui`, `kotlinpoet`, `kotlinpoet-ksp`, `netty-bom`, `classgraph`, and the `ksp` and `openapi-generator` plugins |
| Removed | `handlebars`, `guava` |

The removals break builds that used them. `batterypackLibs.handlebars` and `batterypackLibs.guava` no longer exist, so a build script that references them stops compiling with an unresolved reference. The pack dropped both because the [validation code generator](/validation/validation-codegen-advanced) no longer uses them. If your own code does, declare them by coordinates.

Bump `ktorLibs` to 3.6.0 in the same change, for the reason given in [How to use it](#how-to-use-it).

## What the catalog doesn't do for you

- **Ktor server and client artifacts.** Use [Ktor's own catalog](https://ktor.io), as in the example above. The pack's catalog covers what the batteries wrap, not Ktor's full surface.
- **Your application's dependencies.** The catalog has no aliases for libraries the pack knows nothing about. Keep those as plain coordinates or in a small local `libs` catalog.
- **Transitive alignment.** The catalog fills in versions only where you use its aliases. Whatever arrives transitively resolves by Gradle's normal conflict rules: the highest requested version wins, and it isn't forced back to the catalog's pin.
- **Selective upgrades.** All batteries share one version. You can't take a newer database battery while pinning the core battery. If you need that granularity, you're back to manual coordinates. And if a single pin must move before the next release, that's an issue on the pack's repository, not a version override in your build.

## Security notes

- **The Batterypack repository is asked for everything.** Gradle tries repositories in the order they're declared, for every dependency. With Repsy listed first, Gradle also asks it for Jackson, Netty and the rest, and a compromised or squatted repository could answer. Restrict it to the pack's groups with repository content filtering:

  ```kotlin
  maven {
      name = "KtorBatterypackMaven"
      url = uri("https://repo.repsy.io/ktor-batterypack/maven")
      content {
          includeGroup("io.github.ktor_batterypack")
          includeGroup("ktor-batterypack-gradle-plugin") // the plugin marker, in pluginManagement
      }
  }
  ```

  Gradle then asks Repsy only for those groups and resolves everything else from Maven Central.
- **A catalog is a list of versions, not a lockfile.** It doesn't record checksums, and transitive dependencies aren't pinned at all. For reproducible, verified builds, add [dependency locking](https://docs.gradle.org/current/userguide/dependency_locking.html) and [dependency verification](https://docs.gradle.org/current/userguide/dependency_verification.html) on top.
- **Upgrade for security fixes as a set.** When a pinned library has a vulnerability, a newer catalog release is the supported fix. Overriding one version in your build takes you outside the tested set, so run your full test suite when you do it.

## See also

- [Get Started](/introduction/get-started): the first project, with both catalogs
- [Gradle Plugin](/gradle-plugin/): the plugin behind `plugins.ktor.batterypack`
- [Modules at a Glance](/introduction/modules): what each battery does
