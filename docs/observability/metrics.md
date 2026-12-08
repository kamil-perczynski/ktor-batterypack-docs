# Metrics

`ktor-batterypack-metrics` gives your application a Micrometer `MeterRegistry` and serves its contents in Prometheus format at `/actuator/prometheus`. Adding the module is enough to get HTTP server timings and JVM metrics. Other batteries report into the same registry.

It makes four things easy:

- **metrics without setup**: request timings per route, JVM memory, GC, threads and CPU, available as soon as the module is listed,
- **one registry for everything**: the database pool, the HTTP client and your own counters all land in the same scrape,
- **custom metrics**: inject `MeterRegistry` and record counters, gauges and timers with the plain Micrometer API,
- **timed repositories**: one annotation and one function call time every method of a repository, including `suspend` methods.

The module is a thin layer over Micrometer and Ktor's `MicrometerMetrics` plugin. Anything Micrometer can do, you can do with the injected registry. The battery chooses Prometheus as the format and `/actuator/prometheus` as the path.

What it deliberately doesn't do: push metrics (Prometheus scrapes them), tracing (no spans and no trace IDs), or protect the endpoint (see [Security notes](#security-notes)).

## Dependency

```kotlin
dependencies {
    implementation(batterypackLibs.ktor.batterypack.metrics)
}
```

List the module in your `@KoinApplication`:

```kotlin
@KoinApplication(
    modules = [
        KtorBatterypackCoreModule::class,
        KtorBatterypackMetricsModule::class,
        MyAppModule::class
    ]
)
object MyApp
```

The module installs Ktor's `MicrometerMetrics` plugin on the Ktor `Application` bean, so the composition root must publish it with `single { ktorApp }`, as in every Batterypack application. [Database](/data/database) depends on this module, because the connection pool reports to the same registry.

## The Prometheus endpoint

Once the module is listed, `MetricsController` serves the scrape:

```bash
curl http://localhost:8080/actuator/prometheus
```

```text
# HELP ktor_http_server_requests_seconds
# TYPE ktor_http_server_requests_seconds summary
ktor_http_server_requests_seconds{address="0.0.0.0:8080",method="GET",route="/users/{id}",status="200",throwable="n/a",quantile="0.5"} 0.004
ktor_http_server_requests_seconds_count{address="0.0.0.0:8080",method="GET",route="/users/{id}",status="200",throwable="n/a"} 42
ktor_http_server_requests_seconds_sum{address="0.0.0.0:8080",method="GET",route="/users/{id}",status="200",throwable="n/a"} 0.231
```

The response is the Prometheus text format, served as `text/plain`. Point your Prometheus scrape config, or a `ServiceMonitor` on Kubernetes, at this path.

## What gets measured out of the box

| Metric (Prometheus name) | Source | What it tells you |
|--------------------------|--------|-------------------|
| `ktor_http_server_requests_seconds` | Ktor `MicrometerMetrics` | request duration per `method`, `route`, `status` and `throwable`, with 0.5, 0.9, 0.95 and 0.99 quantiles |
| `ktor_http_server_requests_active` | Ktor `MicrometerMetrics` | requests in flight right now |
| `jvm_memory_*`, `jvm_gc_*`, `jvm_threads_*`, `process_cpu_*`, `process_uptime_*` | Ktor `MicrometerMetrics` | JVM and process health |
| `hikaricp_connections_*` | [Database](/data/database) | pool usage: active, idle and pending connections |
| `ktor_http_client_requests_seconds` | [HTTP Client](/core/http-client#client-metrics) | outgoing request duration per downstream host |
| `repo_operation_seconds` | [timed repositories](#timing-repository-methods) | duration of each repository method |

The `route` tag holds the route *template*, such as `/users/{id}`, not the requested path. A thousand different user IDs produce one series, not a thousand. Requests that match no route are all recorded under `route="n/a"`, so a scanner probing random URLs doesn't create new series either.

The quantiles are computed inside each instance. They can't be averaged across replicas. For a fleet-wide p99, query the slowest instance's quantile, or configure histogram buckets with a [`MeterRegistryInit`](#advanced-configuring-the-registry-with-meterregistryinit).

## Recording custom metrics

Inject the `MeterRegistry` anywhere:

```kotlin
import io.micrometer.core.instrument.MeterRegistry
import org.koin.core.annotation.Singleton

@Singleton
class OrderService(private val meterRegistry: MeterRegistry) {

    private val placed = meterRegistry.counter("orders.placed")  // created once, not per call

    fun placeOrder(order: Order) {
        // ...
        placed.increment()
    }
}
```

Micrometer names use dots. The Prometheus registry converts them, so `orders.placed` appears as `orders_placed_total`.

Tags multiply series. `meterRegistry.counter("orders.placed", "country", order.country)` creates one series per country, which is fine. A tag holding an order ID creates one series per order, which grows the scrape with your traffic until Prometheus struggles. Tag by category, never by identifier.

## Timing repository methods

Repository calls are usually where request time goes, and they're tedious to time by hand. The module can wrap every repository bean in a proxy that times each method call.

Annotate the implementation with Micrometer's `@Timed`:

```kotlin
import io.micrometer.core.annotation.Timed
import org.koin.core.annotation.Singleton

@Singleton
@Timed
class ExposedUserRepo(private val database: Database) : UserRepo {
    override suspend fun find(id: UInt): User = suspendTransaction(database) { /* ... */ }
    override suspend fun create(user: UserCreate): User = suspendTransaction(database) { /* ... */ }
}
```

Then call `enableTimedMethodsSampling` in the `configureKtorServer` lambda, **after** `withConfiguration`:

```kotlin
import io.github.ktor_batterypack.metrics.reflect.enableTimedMethodsSampling

configureKtorServer { ktorApp, koinApp, profiles ->
    koinApp.modules(module {
        single { loadConfig<ConfigMap>(profiles) }
        single { ktorApp }
    })
    koinApp.withConfiguration<MyApp>()
    enableTimedMethodsSampling(koinApp)  // must see the definitions loaded above
}
```

The function looks at the bean definitions already loaded, so the order matters. Called before `withConfiguration`, it finds no beans, and nothing is timed. There's no error.

Every call through `UserRepo` is now recorded as a `repo.operation` timer:

```text
repo_operation_seconds_count{methodId="UserRepo.find",throwable="n/a"} 128
repo_operation_seconds{methodId="UserRepo.find",throwable="n/a",quantile="0.99"} 0.012
repo_operation_seconds_count{methodId="UserRepo.find",throwable="ResourceMissingException"} 3
```

`methodId` is `Interface.method`. `throwable` is the simple class name of the exception the call ended with, or `n/a` on success, so failed calls get their own series. `suspend` methods are timed until they resume, not just until they first suspend, so the duration includes the time spent waiting on the database.

### How it works, and its rules

`enableTimedMethodsSampling` finds every definition whose class carries `@Timed`. For each one, it registers a JDK dynamic proxy under the class's interface, overriding the original binding. The proxy times each call and forwards it to the real bean. That mechanism sets the rules:

- **The class must implement an interface.** A dynamic proxy can only implement interfaces. A `@Timed` class without one fails the boot with `IllegalArgumentException: Interface is missing on ...`.
- **Only the first interface is proxied.** Beans injected by that interface get the proxy. A bean injected by its concrete class, or by a second interface, gets the original object, and its calls aren't timed.
- **`@Timed`'s attributes are ignored.** The metric is always named `repo.operation`. `@Timed("users.find")` doesn't rename it, and `percentiles` doesn't change the quantiles.
- **The annotation must be on the class the definition creates.** For `@Singleton` classes that's automatic. For a factory function, it works only if the function's return type is the annotated class, not the interface.

Each call pays for a reflective `Method.invoke` and a timer record. That's negligible next to a database round-trip, but it adds up on in-memory hot paths. Use it for repositories and remote calls, not for code that runs millions of times per request.

## Advanced: configuring the registry with `MeterRegistryInit`

Some registry settings must be in place before the first meter is created: common tags, meter filters, histogram buckets. A meter created earlier keeps its old configuration. Micrometer warns about the filter in the log, and the meter stays unchanged.

`MeterRegistryInit` is the hook for those settings. The module collects every `MeterRegistryInit` bean and runs it while the registry is being created, before anything else can record into it. Ktor's own plugin is installed this way.

Adding a `service` tag to every metric:

```kotlin
import io.github.ktor_batterypack.metrics.MeterRegistryInit
import io.micrometer.core.instrument.MeterRegistry
import org.koin.core.annotation.Singleton

@Singleton
class CommonTagsInit : MeterRegistryInit {

    override fun init(meterRegistry: MeterRegistry) {
        meterRegistry.config().commonTags("service", "invoice-service")
    }
}
```

A `MeterRegistryInit` can't inject `MeterRegistry` itself: the registry is being built from the list of inits, so the dependency would be circular and the boot fails. Use the registry passed to `init`.

## Security notes

- **`/actuator/prometheus` is public.** The route has no authentication. It reveals your route templates, request rates, error rates, exception class names and JVM details. That's useful to an attacker mapping your API. Expose it only on an internal network or behind your ingress's access rules, and scrape it from inside the cluster.
- **Unbounded tag values can take down your monitoring.** Every distinct tag value is a new series kept in memory by the registry and by Prometheus. Never tag with IDs, emails, raw paths or query strings, from your own meters or from [`pathPattern`](/core/http-client#client-metrics).
- **Exception names are recorded, messages aren't.** `throwable` tags hold class names only, so exception messages with user data never reach the scrape.
