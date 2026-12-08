# Core

`ktor-batterypack-core` is the module every Batterypack application starts from. One function — `configureKtorServer` — boots the server: it resolves configuration profiles, starts the Koin container, and installs core's built-in Ktor plugins: global exception handling, Jackson content negotiation, and the routes of every controller.

It makes the repetitive parts of a Ktor backend someone else's problem:

- **one composition root** — `configureKtorServer` wires container, plugins, and routes in a single call,
- **bean registration is the wiring** — implement `KtorController`, `KtorPlugin` or `ReadinessCheck`, annotate with `@Singleton`, and the framework reacts; there is no registration list to maintain,
- **typed configuration** — `loadConfig<T>` binds YAML, environment variables, and system properties into data classes,
- **uniform errors** — every failure, from a rejected request body to an unhandled `Throwable`, leaves the server as an RFC 7807 `ProblemDetail`,
- **Kubernetes probes for free** — liveness and readiness endpoints are mounted before you write a single route.

The other modules — [Database](/data/database), [Redis](/redis/), [Metrics](/observability/metrics), [Validation](/validation/validation) — are add-ons. Each contributes beans to the same container through the same extension points, and none of them is required: core alone serves HTTP, JSON, health, and errors. Core does not hide its foundations, either — Ktor, Koin, Hoplite, and Jackson 3 are all still there, and plain Koin definitions remain the escape hatch whenever a convention does not fit.

What core deliberately does not do: request-scoped injection (all beans are singletons; per-request state belongs in `call.attributes`), request validation (that is the [Validation](/validation/validation) module's job), and any persistence, messaging, or metrics of its own.

## The composition root

Bootstrapping an application takes two declarations. First, the Koin application — the core module plus your own:

```kotlin
@KoinApplication(
    modules = [
        KtorBatterypackCoreModule::class,
        MyAppModule::class
    ]
)
object MyApp

@Module
@ComponentScan("com.example.myapp")
@Configuration
class MyAppModule
```

Second, the server wiring. `configureKtorServer` takes a single lambda that receives the Ktor application, the Koin application, and the resolved profiles:

```kotlin
fun Application.configureServer() {
    configureKtorServer { ktorApp, koinApp, profiles ->
        koinApp.modules(
            module {
                single { loadConfig<ConfigMap>(profiles) } // (1)
                single { ktorApp }
            }
        )
        koinApp.withConfiguration<MyApp>()                 // (2)
    }
}
```

1. The typed configuration, loaded exactly once with the active profiles.
2. Binds the Koin definitions generated from `@KoinApplication` by the Koin compiler.

The Gradle setup — version catalog, Koin compiler plugin, `application.yaml` — is covered in [Get Started](/introduction/get-started); this page assumes it.

That single call installs the Koin container and then core's three built-in [Ktor plugins](/core/ktor-plugins): `StatusPages` configured by every `KtorExceptionHandler` bean (core's own `DefaultKtorExceptionHandler` among them), `ContentNegotiation` with the shared Jackson `JsonMapper` (Kotlin module included, dates written as ISO-8601 strings rather than timestamps), and routing built from every `KtorController` bean in the container. You don't install any of these yourself. You extend them by adding beans: a controller, an exception handler, or a `KtorPlugin` of your own.

The result is immediately observable. With nothing but the two declarations above, the server already answers:

```bash
curl http://localhost:8080/actuator/health/readiness
```

```json
{
  "status": "UP",
  "checks": { "diskSpace": "UP" }
}
```

The built-in disk check reports `DOWN` when the working directory has 100 MB or less of usable space. Health endpoints, their responses, and the `ReadinessCheck` contract have a [dedicated page](/core/health).

## What's inside

Each capability has its own page:

| Capability | What it gives you |
|------------|-------------------|
| [Configuration](/core/config) | `loadConfig<T>` — typed data classes, profile-specific YAML, environment-variable overrides |
| [Dependency Injection](/core/dependency-injection) | Koin with annotations, the composition root, and the extension-point idea |
| [OpenAPI Generator](/core/openapi-generator) | the recommended pipeline for request and response DTOs and their validators |
| [Controllers](/core/controllers) | `KtorController` — implement, annotate, and routes are mounted at startup |
| [Ktor Plugins](/core/ktor-plugins) | `KtorPlugin` — install Ktor server plugins from beans; how the built-ins are installed |
| [Exception Handling](/core/exceptions) | eight built-in mappings producing RFC 7807 `ProblemDetail`, extensible with `KtorExceptionHandler` beans |
| [Lifecycle](/core/lifecycle) | `BootstrapCallback` and `InitCallback` at startup, `AutoCloseable` at shutdown — no manual wiring |
| [Request Binding](/core/request-binding) | `JsonBinder` and `QsBinder` — validate incoming data, then bind it to typed DTOs |
| [Multipart Uploads](/core/multipart) | `MultipartParser` with content-type and size limits |
| [HTTP Client](/core/http-client) | `KtorHttpClientFactory` — JSON, timeouts and logging pre-installed, extensible with `KtorHttpClientPlugin` beans |
| [Health](/core/health) | liveness and readiness endpoints under `/actuator/health` |

## The extension points

The idea the whole pack runs on: *registering a bean is the wiring*. Core defines a handful of small interfaces — implement one, make the class a Koin bean, and the framework reacts. No registration list, no configuration file, no `when` statement dispatching on type.

| Interface | What registering a bean gets you |
|-----------|----------------------------------|
| `KtorController` | its `register(Routing)` is invoked at startup; the routes are mounted |
| `KtorPlugin` | its `register(Application)` is invoked at startup; the Ktor plugins it installs apply to every call |
| `KtorExceptionHandler` | its exception mappings are added to `StatusPages` |
| `ReadinessCheck` | its `check()` is aggregated into `/actuator/health/readiness` |
| `BootstrapCallback` | its `onBootstrap()` runs once, while the application is being set up |
| `InitCallback` | its `onInit()` runs once, after the application is set up |
| `AutoCloseable` | its `close()` runs on shutdown |

Core uses the same interfaces for its own features: the built-in plugins are `KtorPlugin` beans, and they are installed by a `BootstrapCallback`.

The consequences matter more than the list:

- A failing `BootstrapCallback` or `InitCallback` aborts startup — a half-initialized application never takes traffic.
- A failing `close()` is logged and skipped, and shutdown always proceeds — one badly-behaved resource cannot leak the rest.
- Any `ReadinessCheck` reporting `DOWN` flips the readiness endpoint to `503`. The orchestrator stops routing traffic but the process keeps running; only a failing *liveness* probe gets it restarted.

All beans are singletons — if you need per-request state, keep it in `call.attributes`.

## What happens at startup

The bootstrap sequence, in the order the framework executes it:

1. **Profiles are resolved** — `app.profiles` from Ktor's own config, then the `APP_PROFILES` environment variable, falling back to `local`. Multiple profiles are comma-separated, and the result is passed to your lambda as a `List<String>`.
2. **Your lambda runs** — it loads the typed configuration and your modules into Koin.
3. **Bootstrap callbacks run** — `KoinLifecycleListener` invokes every `BootstrapCallback` bean. One of them installs every `KtorPlugin`: `StatusPages`, `ContentNegotiation`, and the routes of every `KtorController`, each controller logged by name. The optional startup banner and schema migrations run here too.
4. **Init callbacks run** — Koin starts, and the listener invokes every `InitCallback` bean.
5. **The server starts accepting requests.**

A failure in step 3 or 4 aborts startup before step 5. Shutdown is the mirror image: on stop-preparing, the listener closes every `AutoCloseable` bean, logging and continuing past failures. [Lifecycle](/core/lifecycle) has the full sequence.

Active profiles default to `local`. The default exists so the application picks up `application-local.yaml` — typically gitignored — before you configure anything else.

## Going further

Core alone is a complete HTTP service: routing, JSON, uniform errors, health probes. The other batteries become relevant when the domain does:

- [Database](/data/database) — Exposed + Hikari, monitored transactions, and its own readiness check
- [Redis](/redis/) — Lettuce client, stream publishing and consumption
- [Metrics](/observability/metrics) — Micrometer registry and Prometheus endpoints
- [Validation](/validation/validation) — declarative request validation with KSP code generation

Batteries plug into core's extension points rather than into each other. [`KtorHttpClientFactory`](/core/http-client), for example, works without metrics; add `ktor-batterypack-metrics` and its `KtorHttpClientPlugin` times every outgoing request.

For a complete working project wired with all of the above, see the [Example Application](/example/).

## Security notes

Each page has its own security notes. Three concerns cut across core:

- **The actuator endpoints are public.** Health probes and, with the metrics battery, `/actuator/prometheus` are mounted without authentication. Serve them on an internal network only, or block them at the ingress.
- **Unexpected errors echo their message.** The `Throwable` fallback copies the exception message into the response's `detail`. See [Exception Handling](/core/exceptions#security-notes).
- **A scanned class is a mounted class.** Any annotated controller or plugin under your `@ComponentScan` package is installed automatically, including one you forgot about. See [Dependency Injection](/core/dependency-injection#security-notes).
