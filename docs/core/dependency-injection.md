# Dependency injection

ktor-batterypack uses Koin with Koin Annotations as its DI stack. This page does not teach Koin; it covers what ktor-batterypack adds on top:

- a single composition root (`configureKtorServer`) that boots the container and wires the server,
- extension-point interfaces — the core idea, where *registering a bean is the wiring*,
- a startup/shutdown lifecycle driven entirely by the container.

The container is not hidden. If a convention does not fit, plain Koin definitions are the escape hatch, and you can always add them in `configureKtorServer`. What the pack does not provide: request-scoped injection. All beans are singletons; per-request state belongs in `call.attributes`.

## Setup

`ktor-batterypack-core` exposes the Koin runtime transitively (`koin-core`, `koin-ktor`, `koin-annotations` — Koin 4.2.1), so you only add the compile-time generator:

```kotlin
plugins {
    alias(libs.plugins.koin.compiler) // Koin compiler plugin, version 1.0.0-RC2
}
```

Without the compiler plugin, `@Singleton`, `@Module`, and `@KoinApplication` are inert annotations — no definitions are generated and the container starts empty.

## The composition root

`configureKtorServer` is the single entry point. It resolves configuration profiles (from `app.profiles`, then `APP_PROFILES`, defaulting to `local`), installs the container, and invokes your lambda before the server starts accepting requests:

```kotlin
fun Application.configureServer() {
    configureKtorServer { ktorApp, koinApp, profiles ->
        koinApp.modules(
            module {
                single { loadConfig<ConfigMap>(profiles) } // (1)
                single { ktorApp }                          // (2)
            }
        )
        koinApp.withConfiguration<KtorFrameApp>()           // (3)
    }
}
```

1. The whole typed configuration is loaded once, with the resolved profiles, and published as a single bean. Everything downstream derives its properties from it.
2. The Ktor `Application` itself becomes a bean, available for injection anywhere in the container.
3. Hooks in the generated annotation-based composition — see below.

The composition is declared as an object listing the modules that make up the application:

```kotlin
@KoinApplication(
    modules = [
        KtorBatterypackCoreModule::class,
        AppModule::class
    ]
)
object KtorFrameApp
```

Your own module scans your packages and turns the config bean into the typed props beans that batteries expect:

```kotlin
@Module
@ComponentScan("com.example")
@Configuration
class AppModule {

    @Singleton
    fun ktorProps(configMap: ConfigMap): KtorProps = configMap.ktor
}
```

The convention: **beans never read configuration themselves**. `loadConfig` runs once at the root; modules consume typed props beans. Include a battery without publishing the props bean it declares, and startup fails with an unresolved dependency.

Batteries themselves are plain annotated modules — including one in the composition is all the installation it needs. The core module, for instance, publishes the `JsonMapper`, the lifecycle listener, the health endpoints and the built-in [Ktor plugins](/core/ktor-plugins), and collects the extension-point beans described next.

## Extension points: registering a bean is the wiring

This is the design idea of ktor-batterypack. You never call a framework API to register a controller, a Ktor plugin, a health check, or a startup hook. You publish a bean implementing an interface, and another bean receives every implementation as a constructor-injected `List`:

| Interface | Collected by | When it runs |
|---|---|---|
| `KtorController` | `KtorControllersPlugin` | once, during bootstrap; `register(routing)` mounts the routes |
| `KtorPlugin` | `KtorPluginsBoostrapCallback` | once, during bootstrap; `register(app)` installs Ktor plugins |
| `KtorExceptionHandler` | `KtorExceptionHandlerPlugin` | once, during bootstrap; `register(config)` adds `StatusPages` mappings |
| `BootstrapCallback` | `KoinLifecycleListener` | once, while the application is being set up |
| `InitCallback` | `KoinLifecycleListener` | once, after the application is set up |
| `AutoCloseable` | `KoinLifecycleListener` | once, on application stop |
| `ReadinessCheck` | `ReadinessEndpoint` | on every readiness probe |
| `KtorHttpClientPlugin` | `KtorHttpClientFactory` | every time the factory builds a client |

Core uses the same mechanism for itself. `KtorControllersPlugin` and `KtorExceptionHandlerPlugin` are `KtorPlugin` beans, and `KtorPluginsBoostrapCallback` is a `BootstrapCallback`. The chain from `configureKtorServer` to mounted routes is three collected lists, described in [Ktor Plugins](/core/ktor-plugins).

An annotated class under your scanned package is enough:

```kotlin
@Singleton
class ReportController(
    private val reportService: ReportService
) : KtorController {
    override fun register(routing: Routing) {
        routing.get("/reports") {
            call.respond(reportService.list())
        }
    }
}
```

No route registration exists anywhere else; the routes are served. Constructor dependencies are satisfied by the container, so `ReportService` needs nothing but its own `@Singleton`.

`BootstrapCallback`, `InitCallback` and `AutoCloseable` are the lifecycle half of the same idea: startup and shutdown behavior is not registered anywhere — it is *resolved* from the container.

## Lifecycle management

`configureKtorServer` delegates three moments to the `LifecycleListener` bean — `KoinLifecycleListener`, published by the core module, which holds the collected `List<BootstrapCallback>`, `List<InitCallback>` and `List<AutoCloseable>`.

At runtime:

- **Bootstrap**: every `BootstrapCallback` runs in sequence, right after your `configureKtorServer` lambda has loaded the modules. Ktor plugins are installed and routes mounted in this phase. A failure propagates unchanged and aborts the boot.
- **Start**: every `InitCallback` runs in sequence, after every `BootstrapCallback` has finished. If any callback throws, startup is aborted with an `IllegalStateException` naming the failed callback. This is deliberate: an application that could not initialize must not accept traffic.
- **Stop**: every `AutoCloseable` is closed. A failure is logged and the remaining resources are still closed — one broken closer cannot strand the others.

The phases are ordered, but the order of callbacks within a phase is not guaranteed. If two steps must run in sequence, put them in different phases or in one callback.

To run code on startup, implement `InitCallback`:

```kotlin
@Singleton
class CacheWarmer : InitCallback {
    override fun onInit() {
        // warm caches, preload data
    }
}
```

To release a resource on shutdown, implement `AutoCloseable` — or, when the resource itself is not closeable and lives inside another bean, publish an ad-hoc closer bean:

```kotlin
@Singleton
fun executorCloser(executor: ExecutorService): AutoCloseable =
    AutoCloseable { executor.shutdown() }
```

A bean may implement several of these interfaces at once; it is collected into each list and called in each phase. `LifecycleListener` itself is not a hook for your beans — core publishes exactly one implementation. See [Lifecycle](/core/lifecycle) for when to choose `BootstrapCallback` over `InitCallback`.

When you need several beans of the same type, qualify them with `@Named`. HTTP clients are the usual case. Core doesn't publish `KtorHttpClientFactory` itself, so your module publishes it once, with every collected `KtorHttpClientPlugin`, and then derives one named client per downstream service:

```kotlin
@Singleton
fun httpClientFactory(
    jsonMapper: JsonMapper,
    plugins: List<KtorHttpClientPlugin>
): KtorHttpClientFactory = KtorHttpClientFactory(jsonMapper, plugins)

@Singleton
@Named("payments")
fun paymentsHttpClient(factory: KtorHttpClientFactory, props: PaymentsProps): HttpClient =
    factory.createHttpClient(
        baseUrl = props.baseUrl,
        connectTimeoutMs = props.connectTimeoutMs,
        readTimeoutMs = props.readTimeoutMs
    )
```

Build HTTP clients with `KtorHttpClientFactory` rather than constructing them directly, so they inherit the shared `JsonMapper` and every `KtorHttpClientPlugin` in the container. Client metrics are one of those plugins: `ktor-batterypack-metrics` publishes `HttpClientMetricsPlugin`, so with the metrics module in the composition, every client is timed. Without it, the `plugins` list is simply shorter. See [HTTP Client](/core/http-client).

## Testing

The test composition root uses the same annotations with swapped modules:

```kotlin
@KoinApplication
object TestApp

@Module(
    includes = [
        KtorBatterypackCoreModule::class,
        TestBatteryModule::class // stands in for the production module
    ]
)
@ComponentScan("com.example")
@Configuration
class TestAppModule
```

Because batteries depend only on interfaces — the extension points and the types they publish — a test module that republishes the same types replaces the whole battery. Swapping a module is the entire override; no per-bean mocking is needed.

## Security notes

- **A scanned class is a mounted class.** `@ComponentScan("com.example")` picks up every annotated class in that package tree. A debug controller left in `src/main` is mounted and served like any other, with no extra step to forget. Keep debug-only beans out of the main source set, and keep the scan on your application's root package.
- **Batteries add routes too.** Listing a module in `@KoinApplication` adds its `KtorController` beans. `ktor-batterypack-metrics`, for example, mounts `/actuator/prometheus` without authentication. Serve actuator paths on an internal network only, or block them at the ingress.
- **Inject narrow props, not the whole configuration.** The configuration bean loaded in the composition root holds every secret the application has: database passwords, client secrets. Publish typed props beans from it and inject those, so a bean that needs a base URL doesn't also receive the database password.
