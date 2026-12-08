# Get Started

New to Batterypack? Read [What is Batterypack](/introduction/what-is-batterypack) first: the why, the opinions, and the honest costs. This page is the hands-on part.

You'll build a Ktor server with the **Core** battery and one controller. Core bootstraps the server: it starts the Koin container, installs Jackson content negotiation, global exception handling and routing, and mounts health probes. At the end, the server answers `GET /hello`, reports its readiness, and turns errors into RFC 7807 problem details.

## Prerequisites

- **JDK 25.** The batteries are built with a Java 25 toolchain, and older JDKs aren't a supported target.
- **Gradle** with the Kotlin DSL. The batterypack repository itself builds with Gradle 9.7.
- **An empty Gradle project.** The steps below create every file you need.

## Bootstrap

### 1. Add the repository and version catalog

Artifacts are published to Repsy. Add the repository and the Batterypack version catalog to `settings.gradle.kts`:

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
        create("batterypackLibs").from("io.github.ktor_batterypack:ktor-batterypack-versions-catalog:0.0.14-alpha")
    }
}
```

The catalog pins every battery and the stack it was tested against. See [Version Catalog](/version-catalog/) for what that buys you and how to use it well.

Keep the catalog name `batterypackLibs`. The Gradle plugin from step 2 reads the Jackson version for its KSP processor from a catalog with that name. If it doesn't find one, it falls back to a catalog named `libs`, and the build fails when that catalog is missing or has no `jackson` version.

### 2. Apply plugins and add the Core dependency

In your module's `build.gradle.kts`:

```kotlin
plugins {
    alias(batterypackLibs.plugins.kotlin.jvm)
    alias(batterypackLibs.plugins.koin.compiler)
    alias(batterypackLibs.plugins.ktor.batterypack)
    application
}

kotlin {
    jvmToolchain(25)
}

application {
    mainClass = "io.ktor.server.netty.EngineMain" // (1)
}

dependencies {
    implementation(batterypackLibs.ktor.batterypack.core)
}
```

1. Ktor's Netty entry point. It reads `application.yaml` and calls the module function you name there in step 6. Core brings Netty and YAML support with it.

The Koin compiler plugin is required. Batterypack declares its beans with Koin annotations, and without the compiler plugin no definitions are generated: the container starts empty and the boot fails on the first bean core looks up. The Batterypack plugin applies KSP for you and adds the Docker packaging tasks described in [Gradle Plugin](/gradle-plugin/).

## Code

The snippets below live in the `com.example` package, under `src/main/kotlin/com/example/`.

### 3. Declare the configuration and the Koin application

`MyConfig` is your application's root configuration class. It's a data class whose shape mirrors the `application.yaml` from step 6, and `loadConfig` binds the YAML tree into it. With only Core installed, it holds the core-provided `KtorProps`. Every battery you add later contributes its own props class to this root (see [Configuration](/core/config)):

```kotlin
// MyConfig.kt
import io.github.ktor_batterypack.core.ktor.KtorProps

data class MyConfig(
    val ktor: KtorProps = KtorProps()
)
```

The Koin application lists the modules your app is made of: the core battery's `KtorBatterypackCoreModule` and a module of your own.

```kotlin
// MyApp.kt
import io.github.ktor_batterypack.core.KtorBatterypackCoreModule
import io.github.ktor_batterypack.core.ktor.KtorProps
import org.koin.core.annotation.ComponentScan
import org.koin.core.annotation.Configuration
import org.koin.core.annotation.KoinApplication
import org.koin.core.annotation.Module
import org.koin.core.annotation.Singleton

@KoinApplication(modules = [KtorBatterypackCoreModule::class, MyAppModule::class])
object MyApp

@Module
@ComponentScan("com.example") // (1)
@Configuration
class MyAppModule {

    @Singleton
    fun ktorProps(config: MyConfig): KtorProps = config.ktor // (2)
}
```

1. Picks up every `@Singleton` class in your package, such as the controller from step 5.
2. Core expects its settings as a `KtorProps` bean. Without this function, the boot aborts with an unresolved `KtorProps` before the server binds its port. Every battery follows the same convention: you hand it its props bean, taken from your root configuration.

### 4. Configure the Ktor server

Use `configureKtorServer` in your `Application` module function. The lambda receives the Ktor application, the Koin application, and the active profiles as a `List<String>`:

```kotlin
// Application.kt
import io.github.ktor_batterypack.core.config.loadConfig
import io.github.ktor_batterypack.core.configureKtorServer
import io.ktor.server.application.Application
import org.koin.dsl.module
import org.koin.plugin.module.dsl.withConfiguration

fun Application.configureServer() {
    configureKtorServer { ktorApp, koinApp, profiles ->
        koinApp.modules(
            module {
                single { loadConfig<MyConfig>(profiles) } // (1)
                single { ktorApp }                        // (2)
            }
        )
        koinApp.withConfiguration<MyApp>()                // (3)
    }
}
```

1. Loads the typed configuration once, with the active profiles. `profiles` defaults to `[local]`.
2. Publishes the Ktor `Application` as a bean. Core installs its Ktor plugins on this bean. Without the line, Koin can't resolve them and the boot aborts before any plugin is installed.
3. Hooks in the definitions generated from the `@KoinApplication` object in step 3.

There's no `install(ContentNegotiation)`, `install(StatusPages)` or `routing { }` here. Core contributes them as built-in [`KtorPlugin`](/core/ktor-plugins) beans, which are installed while the container boots. You extend them with beans of your own, such as the controller in the next step.

### 5. Write a controller

Implement `KtorController` and annotate the class with `@Singleton`. Its `register` function is called once during bootstrap:

```kotlin
// HelloController.kt
import io.github.ktor_batterypack.core.ktor.KtorController
import io.ktor.server.response.respondText
import io.ktor.server.routing.Routing
import io.ktor.server.routing.get
import org.koin.core.annotation.Singleton

@Singleton
class HelloController : KtorController {
    override fun register(routing: Routing) {
        routing.get("/hello") {
            call.respondText("Hello, world!")
        }
    }
}
```

There's no list of controllers to maintain. A `@Singleton` class implementing `KtorController` inside the scanned package is mounted. One outside `com.example` isn't scanned, and its routes answer `404`. See [Controllers](/core/controllers).

### 6. Add configuration

Create `src/main/resources/application.yaml`:

```yaml
ktor:
  deployment:
    port: 8080
  application:
    modules:
      - com.example.ApplicationKt.configureServer
  banner: |
    MyApp started
```

`ktor.application.modules` tells Ktor which function to call at startup: the `configureServer` function from `Application.kt`. If the name is wrong, Ktor can't find the function and the server doesn't start. The `ktor` block also binds to the `KtorProps` inside `MyConfig`, and `banner` is what Core prints at startup.

Active profiles come from the `APP_PROFILES` environment variable and default to `local`, so `application-local.yaml` is picked up when it exists. Don't set `app.profiles` in a committed `application.yaml`: it takes precedence over `APP_PROFILES`, which is then ignored in every environment. See [Configuration](/core/config) for the full rules.

For completion and validation of `application.yaml` in your editor, the Gradle plugin can generate a schema from `MyConfig`. See [Gradle Plugin](/gradle-plugin/).

## Run

```bash
./gradlew run
```

The startup log prints the banner and names the active profiles, in a line ending with `Loading application configuration with profiles: [local]`. Check that line first when a configuration value isn't what you expected.

Your controller answers:

```bash
curl http://localhost:8080/hello
```

```text
Hello, world!
```

So does the readiness probe, with core's built-in disk-space check. It reports `DOWN`, with status `503`, when the working directory has 100 MB or less of usable space:

```bash
curl http://localhost:8080/actuator/health/readiness
```

```json
{"status":"UP","checks":{"diskSpace":"UP"}}
```

The liveness probe is at `/actuator/health/liveness`. Errors leave the server as RFC 7807 problem details, including a request to a route that doesn't exist:

```bash
curl -i http://localhost:8080/nope
```

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "The requested static resource was not found",
  "instance": "/nope"
}
```

Validation failures, missing resources and unhandled exceptions get the same shape. [Exception Handling](/core/exceptions) lists every mapping.

## Go further

- [Core](/core/): configuration, controllers, lifecycle, and the extension points behind this walkthrough.
- [Modules at a Glance](/introduction/modules): every battery and when to reach for it.
- [Database](/data/database) and [Migrations](/data/migrations), [Redis](/redis/), [Metrics](/observability/metrics), [Authorization](/security/authz) or [Validation](/validation/validation), when the domain needs them.
- [Example Application](/example/): a complete backend wired with every battery.
