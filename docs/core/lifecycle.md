# Lifecycle

`ktor-batterypack-core` hooks startup and shutdown into the container's lifecycle through three interfaces:

- a bean that **sets the application up** implements `BootstrapCallback`,
- a bean that needs to **run once the application is set up** implements `InitCallback`,
- a bean that **holds a resource** implements `AutoCloseable`.

There's no registration API, no `Runtime.addShutdownHook`, and no cleanup block in `main`. Implementing the interface *is* the registration. It's the same "registering a bean is the wiring" idea that mounts [controllers](/core/controllers), installs [Ktor plugins](/core/ktor-plugins) and aggregates [readiness checks](/core/health).

It makes three things easy:

- **setup before use**: every `BootstrapCallback` finishes before the first `InitCallback` starts, so a cache warmer can rely on a migrated schema.
- **fail-fast startup**: a failing bootstrap or init callback aborts the boot, so an application that couldn't initialize never takes traffic.
- **cleanup that can't be forgotten**: resources close on shutdown by implementing a standard JDK interface, not a framework one.

What the lifecycle deliberately isn't: a scheduler (no cron and no periodic tasks; start your own loops in an `InitCallback`), a request lifecycle (per-request state lives in Ktor's `call.attributes`), or a drain coordinator (stopping in-flight connections is Ktor's own shutdown machinery). Within one phase, it makes no promises about ordering across beans. See [Ordering](#ordering).

## The machinery

`configureKtorServer` notifies a single bean at three points:

```kotlin
monitor.subscribe(KoinApplicationStarted) {
    get<LifecycleListener>().onStart()      // runs every InitCallback
}

monitor.subscribe(KoinApplicationStopPreparing) {
    get<LifecycleListener>().onStop()       // closes every AutoCloseable
}

install(Koin) {
    koinFn(this@configureKtorServer, this, profiles)
    koin.get<LifecycleListener>().onBootstrap()  // runs every BootstrapCallback
}
```

The two subscriptions are registered first, but `onBootstrap()` fires first. It runs inside the Koin configuration block, right after your lambda has loaded the modules. Koin starts after the block returns and then raises `KoinApplicationStarted`.

The `LifecycleListener` bean is `KoinLifecycleListener`, which core publishes through its component scan. Its constructor is the whole trick:

```kotlin
@Singleton
class KoinLifecycleListener(
    private val closeCallbacks: List<AutoCloseable>,
    private val initCallbacks: List<InitCallback>,
    private val bootstrapCallbacks: List<BootstrapCallback>
) : LifecycleListener
```

Koin injects *every* bean that implements each interface as a list. Your bean is never added to anything. Resolving `List<InitCallback>` at startup is the collection.

The three phases happen at fixed points relative to traffic:

```
server boot
 ├─ profiles resolved
 ├─ your configureKtorServer lambda runs
 ├─ BootstrapCallbacks run
 │    ├─ Ktor plugins installed, routes mounted
 │    └─ schema migrations, banner, your callbacks
 ├─ Koin starts ──────────────► InitCallbacks run
 └─ server accepts requests
        ⋮
shutdown
 └─ KoinApplicationStopPreparing ─► AutoCloseables closed
```

The order gives three guarantees: setup finishes before initialization starts, initialization finishes before the first request is served, and cleanup runs after the last one.

## Bootstrap: `BootstrapCallback`

`BootstrapCallback` is for work that the rest of the application depends on: installing Ktor plugins, migrating the database schema, printing the banner. Core and the batteries use it for exactly that:

- `KtorPluginsBoostrapCallback` installs every [`KtorPlugin`](/core/ktor-plugins), including the routes of every controller,
- `FlywayMigrations` and `LiquibaseMigrations` from [`ktor-batterypack-database`](/data/database) migrate the schema once you publish one of them as a bean,
- `BannerPrinter` logs the startup banner (see [below](#the-banner-a-built-in-callback)).

Your own callback looks the same. This one checks that the bucket an upload service writes to exists, before any code tries to use it:

```kotlin
import io.github.ktor_batterypack.core.di.BootstrapCallback
import org.koin.core.annotation.Singleton

@Singleton
class UploadBucketCheck(
    private val storage: ObjectStorageClient,
    private val props: UploadProps
) : BootstrapCallback {

    override fun onBootstrap() {
        check(storage.bucketExists(props.bucket)) {
            "Upload bucket '${props.bucket}' does not exist"
        }
    }
}
```

At startup, `onBootstrap` runs every collected callback in sequence and logs how many it found:

```
INFO  KoinLifecycleListener - Running <n> bootstrap callbacks
```

The count includes core's own callbacks, so it's never zero.

Bootstrap failures aren't wrapped. Unlike `InitCallback`, there's no `Initialization callback failed` log line and no `IllegalStateException` naming the callback. The original exception propagates out of `configureKtorServer` unchanged:

```
java.lang.IllegalStateException: Upload bucket 'invoices' does not exist
	at com.example.UploadBucketCheck.onBootstrap(...)
	at io.github.ktor_batterypack.core.di.KoinLifecycleListener.onBootstrap(...)
```

The boot aborts and the server never binds its port. Callbacks after the failed one don't run. Depending on the order, that can include `KtorPluginsBoostrapCallback`, so no routes are mounted. Make the exception message name the problem, because the stack trace is all you get.

Bootstrap runs before Koin has finished starting. Beans resolve normally through constructor injection, but code that reaches for the global Koin context (`GlobalContext.get()`, `KoinJavaComponent.get()`) fails at this point. Inject what you need instead.

### Bootstrap or init?

Both run once at startup, and both abort it on failure. The difference is the phase:

| | `BootstrapCallback` | `InitCallback` |
|-|---------------------|----------------|
| Runs | before Koin starts, inside `install(Koin)` | after Koin starts, on `KoinApplicationStarted` |
| Ktor plugins and routes | being installed in this phase | already installed |
| Failure | original exception, no extra logging | logged, wrapped in `IllegalStateException` |
| Typical use | plugins, schema migrations, preconditions | warming caches, starting consumers |

Use `BootstrapCallback` when other code needs your work to be done first. Use `InitCallback` for work that needs the application to be set up.

## Startup: `InitCallback`

Implement the interface and annotate the class with `@Singleton`:

```kotlin
import io.github.ktor_batterypack.core.di.InitCallback
import org.koin.core.annotation.Singleton

@Singleton
class ExchangeRateCacheWarmer(
    private val ratesClient: RatesClient,
    private val cache: ExchangeRateCache
) : InitCallback {

    override fun onInit() {
        cache.putAll(ratesClient.prefetchCurrencies())
    }
}
```

At startup, `onStart` runs every collected callback in sequence:

```
INFO  KoinLifecycleListener - Application has started. Running 1 initialization callbacks...
```

Core itself registers no `InitCallback`, so in an application with only core, the count is your own callbacks. The [Redis Streams](/redis/redis-streams) fetchers are `InitCallback`s too: consumers start only after the application is set up.

The failure path is why this interface exists. When a callback throws, the failure is logged with the original exception and startup aborts:

```
ERROR KoinLifecycleListener - Initialization callback failed
java.net.ConnectException: rates service unreachable
	at com.example.ExchangeRateCacheWarmer.onInit(...)
...
IllegalStateException: Initialization callback=com.example.ExchangeRateCacheWarmer failed
```

The consequences are deliberate:

- the `IllegalStateException` naming the failed callback propagates and aborts the boot, so the server never binds its port,
- callbacks after the failed one don't run.

Throw from `onInit` only when the application must not start. Survivable problems, such as a degraded cache or an unreachable optional dependency, belong in a log line, not an exception.

## Shutdown: `AutoCloseable`

Cleanup reuses the JDK interface. HTTP clients, connection pools and executors already implement `AutoCloseable`, so your bean is often just the resource itself. When it isn't, implement `close()`:

```kotlin
import org.koin.core.annotation.Singleton
import java.util.concurrent.Executors
import java.util.concurrent.ScheduledExecutorService

@Singleton
class MailDispatcher : AutoCloseable {

    private val executor: ScheduledExecutorService =
        Executors.newSingleThreadScheduledExecutor()

    override fun close() {
        executor.shutdown()
    }
}
```

When the resource lives inside another bean and can't be closed from the outside, publish an ad-hoc closer bean instead. That pattern is shown in [Dependency Injection](/core/dependency-injection#lifecycle-management).

On stop, the listener closes every collected resource:

```
INFO  KoinLifecycleListener - Application is stopping. Closing resources...
```

The failure semantics are the deliberate opposite of startup's:

- a throwing `close()` is logged (`Failed to close resource`) and skipped,
- the remaining resources are still closed, so one broken closer can't strand the others.

Make `close()` idempotent and quick. A failure here is swallowed by design, so `close()` must not carry work the application depends on.

## Ordering

The phases are ordered: every `BootstrapCallback` finishes before the first `InitCallback` starts. Within a phase, the order across beans isn't a contract. It follows the container's definition order, which is an implementation detail.

Use the phases for sequencing across beans. A cache warmer that reads from the database can be an `InitCallback`, because the schema is migrated by a `BootstrapCallback`:

```kotlin
@Singleton
class ProductCacheWarmer(private val products: ProductRepository) : InitCallback {

    override fun onInit() {
        products.findFeatured()  // the schema was migrated during bootstrap
    }
}
```

Sequencing within a phase goes into a single callback:

```kotlin
@Singleton
class SearchIndexBootstrapper(private val search: SearchClient) : BootstrapCallback {

    override fun onBootstrap() {
        search.createIndexIfMissing("products")
        search.putMapping("products", PRODUCT_MAPPING)  // needs the index created above
    }
}
```

The same rule applies to Ktor plugins, which all run inside one bootstrap callback. See [Ordering and duplicates](/core/ktor-plugins#ordering-and-duplicates).

## `LifecycleListener`

The aggregate itself is a three-method interface:

```kotlin
interface LifecycleListener {
    fun onBootstrap()
    fun onStart()
    fun onStop()
}
```

Core publishes exactly one implementation, `KoinLifecycleListener`, and `configureKtorServer` delegates all three phases to it. The interface is the seam, not a user-facing hook. Your beans implement `BootstrapCallback`, `InitCallback` and `AutoCloseable`, and the listener is the piece that runs them.

A bean that needs several phases in one class implements several interfaces and is collected into each list:

```kotlin
@Singleton
class ImageStore : InitCallback, AutoCloseable {

    override fun onInit() { /* acquire the resource */ }

    override fun close() { /* release it */ }
}
```

## The banner: a built-in callback

The simplest example of the pattern ships in the module itself: the startup banner is a `BootstrapCallback`. Set `ktor.banner` in `application.yaml`:

```yaml
ktor:
  banner: |
    MyApp 0.1.0
```

`KtorBatterypackCoreModule` publishes `BannerPrinter`, a `BootstrapCallback` that lands in the same list as your callbacks and logs the banner during bootstrap:

```
INFO  BannerPrinter -
  MyApp 0.1.0
```

The banner is optional. With no `ktor.banner` key, the callback does nothing. The value reaches the printer through the typed `KtorProps` bean, so it follows the usual convention: beans consume props beans and never read configuration files themselves (see [Dependency Injection](/core/dependency-injection) and [Configuration](/core/config)).

## Security notes

- **Startup failures are logged with full stack traces.** A failing bootstrap or init callback logs the original exception. Driver and client exceptions often include hostnames, database names and user names. Send logs to a store with access control, and don't put secrets in exception messages of your own callbacks.
- **The banner is logged as-is.** Anything in `ktor.banner` ends up in every log aggregator that receives your startup logs. Keep it to a name and a version, and don't build it from environment variables that might hold credentials.
- **Swallowed `close()` failures can lose data.** A resource that flushes on close, such as a buffered audit log, logs `Failed to close resource` and loses whatever it didn't flush. Flush security-relevant data as it is written, not only on shutdown.
