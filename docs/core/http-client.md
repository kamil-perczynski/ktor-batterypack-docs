# HTTP Client

`ktor-batterypack-core` ships `KtorHttpClientFactory`, a factory that builds pre-configured Ktor `HttpClient`s for calling other services. One call produces a client with the pack's conventions already installed:

- **JSON parity**: the client serializes with the same `JsonMapper` bean the server uses, so outbound requests and API responses handle Kotlin types and dates identically,
- **bounded waits**: a connect timeout and a request deadline, both set per downstream service,
- **shared extensions**: every `KtorHttpClientPlugin` bean in the container is installed into every client, which is how [`ktor-batterypack-metrics`](/observability/metrics) times each request,
- **no cleanup wiring**: publish the client as a bean and the container closes it on shutdown.

The factory doesn't replace Ktor's `HttpClient`. It constructs one, on the JDK's `java.net.http` engine by default, and hands you back the standard API. The setup is fixed and curated rather than negotiated per call. Exactly what gets installed is listed in the next section.

`KtorHttpClientPlugin` is the client-side counterpart of the server's [`KtorPlugin`](/core/ktor-plugins). It configures outgoing clients, not the server, and the two are collected separately.

What the factory deliberately doesn't do: retries, circuit breaking, fallbacks, authentication and cookies. Those are yours to add.

## Setup

The factory and its dependencies come with `ktor-batterypack-core`. Core doesn't publish the factory as a bean, though, so your module publishes it once:

```kotlin
import io.github.ktor_batterypack.core.ktor.client.KtorHttpClientFactory
import io.github.ktor_batterypack.core.ktor.client.KtorHttpClientPlugin
import org.koin.core.annotation.Singleton
import tools.jackson.databind.json.JsonMapper

@Singleton
fun httpClientFactory(
    jsonMapper: JsonMapper,
    plugins: List<KtorHttpClientPlugin>
): KtorHttpClientFactory = KtorHttpClientFactory(jsonMapper, plugins)
```

Koin injects every `KtorHttpClientPlugin` bean into `plugins`. With no plugin in the container, the list is empty and the factory still works; the clients just have no metrics.

For client metrics, add the metrics battery as well:

```kotlin
implementation(batterypackLibs.ktor.batterypack.metrics)
```

List `KtorBatterypackMetricsModule` in your `@KoinApplication`. It publishes `HttpClientMetricsPlugin`, a `KtorHttpClientPlugin` that the factory then installs into every client. See [Client metrics](#client-metrics).

## The factory

`KtorHttpClientFactory` is stateless. It turns three values, a base URL and two timeouts, into a fully configured Ktor `HttpClient`. Each call to `createHttpClient` returns a new, independent client; the factory keeps no reference to what it built.

The class in full, the actual source rather than an abridgment:

```kotlin{2-4,12,18,30-32}
class KtorHttpClientFactory(
    private val jsonMapper: JsonMapper,
    private val plugins: List<KtorHttpClientPlugin>,
    private val engineFactory: HttpClientEngineFactory<*> = Java
) {

    fun createHttpClient(baseUrl: String, connectTimeoutMs: Long, readTimeoutMs: Long): HttpClient =
        HttpClient(engineFactory) {
            expectSuccess = false

            install(ContentNegotiation) {
                register(ContentType.Application.Json, JacksonConverter(jsonMapper, true))
            }

            install(Logging) {
                logger = Logger.DEFAULT
                level = LogLevel.HEADERS
                sanitizeHeader { it == HttpHeaders.Authorization }
            }

            install(HttpTimeout) {
                connectTimeoutMillis = connectTimeoutMs
                requestTimeoutMillis = readTimeoutMs
            }

            defaultRequest {
                url(baseUrl)
            }

            for (plugin in plugins) {
                plugin.register(this)
            }
        }
}
```

`jsonMapper` is the core module's shared mapper, the same bean the server's own content negotiation uses. Whatever serializes your API responses also serializes your outbound requests, including the Kotlin module and ISO-8601 dates. `plugins` run last, after the built-in setup, so a plugin can extend it.

Note the absence of defaults: all three arguments of `createHttpClient` are mandatory. Every caller states its base URL and both timeouts. The factory refuses to guess, so you never get a timeout you didn't choose.

What comes out is a client configured as follows:

| Piece | Setting | Consequence |
|-------|---------|-------------|
| Engine | `Java` (`java.net.http`) | prefers HTTP/2 and falls back to HTTP/1.1; no extra dependency |
| `expectSuccess` | `false` | non-2xx responses return normally, so status handling is explicit |
| Content negotiation | shared `JsonMapper` | outbound JSON matches the server's serialization |
| Logging | `HEADERS`, SLF4J | request and response headers logged at INFO, `Authorization` masked |
| Timeouts | `HttpTimeout` | connect deadline plus whole-request deadline |
| Base URL | `defaultRequest { url(baseUrl) }` | relative request paths resolve against the base |
| Extensions | every `KtorHttpClientPlugin` | metrics, when `ktor-batterypack-metrics` is in the container |

Three of these deserve narration.

**Status handling.** `expectSuccess` is `false`. That's the deliberate convention that status handling is a `when` at the call site, not a `try/catch` around `body()`. The common mistake is skipping the check:

```kotlin
// anti-pattern: assumes every response is a Charge
val charge = httpClient.post("/v1/charges") { setBody(request) }.body<Charge>() // [!code error]
```

On a `422`, this doesn't fail with "payment rejected". It reads the error document *as* a `Charge` and fails with a Jackson mapping error pointing at your DTO. The `when (response.status)` branch in the usage section below is the fix, and it keeps the real failure visible.

**Logging goes through SLF4J.** On the JVM, `Logger.DEFAULT` writes to the SLF4J logger `io.ktor.client.HttpClient` at INFO, so client logs land in your Logback setup next to everything else. Every request logs its method, URL and headers, and every response its status and headers. That's two log entries per call. On a busy client, raise that logger to `WARN` in `logback.xml`:

```xml
<logger name="io.ktor.client.HttpClient" level="WARN"/>
```

**The "read" timeout is the whole request.** `readTimeoutMs` maps to Ktor's `requestTimeoutMillis`: the deadline covers sending the body, waiting for the status line and reading the response. A slow download counts against it, so budget for the entire exchange, not just the read phase. `connectTimeoutMs` covers only opening the connection.

The engine is the one piece you can swap. Pass another `HttpClientEngineFactory` as the third constructor argument, for example `CIO` after adding `io.ktor:ktor-client-cio`. Engine-specific settings aren't exposed. When the box doesn't fit at all, plain `HttpClient(...)` remains available, but a hand-built client inherits nothing from the table above. Each piece you want is yours to spell out.

## The simplest working usage

With the factory published, a client is one bean definition: a name, a base URL and two timeouts.

```kotlin{12-19}
import io.github.ktor_batterypack.core.ktor.client.KtorHttpClientFactory
import io.ktor.client.HttpClient
import org.koin.core.annotation.Configuration
import org.koin.core.annotation.Module
import org.koin.core.annotation.Named
import org.koin.core.annotation.Singleton

@Module
@Configuration
class PaymentsModule {

    @Singleton
    @Named("payments")
    fun paymentsHttpClient(factory: KtorHttpClientFactory): HttpClient =
        factory.createHttpClient(
            baseUrl = "https://api.payments.example.com",
            connectTimeoutMs = 1_000,
            readTimeoutMs = 15_000
        )
}
```

The caller injects it under the same name and uses plain Ktor:

```kotlin{17-26}
import io.ktor.client.HttpClient
import io.ktor.client.call.body
import io.ktor.client.request.post
import io.ktor.client.request.setBody
import io.ktor.http.HttpStatusCode
import org.koin.core.annotation.Named
import org.koin.core.annotation.Singleton

@Singleton
class ChargesClient(@Named("payments") private val httpClient: HttpClient) {

    suspend fun charge(amountCents: Int): Charge {
        val response = httpClient.post("/v1/charges") {
            setBody(ChargeRequest(amountCents))
        }

        return when (response.status) {
            HttpStatusCode.OK, HttpStatusCode.Created ->
                response.body<Charge>()

            HttpStatusCode.UnprocessableEntity ->
                throw ChargeRefusedException("payment rejected: $amountCents cents")

            else ->
                throw IllegalStateException("Unexpected status from payments: ${response.status}")
        }
    }
}
```

The `when` is the status handling. Non-2xx responses return normally instead of throwing, so your code decides what each status means, with both paths visible at the call site. Everything else is plain Ktor, down to the relative `/v1/charges` path, which resolves against the client's base URL because `defaultRequest` is pre-installed.

Name every client from the start, even the first one. Two unnamed `HttpClient` beans leave the container unable to tell them apart, and adding the name later means touching every injection site.

An exception thrown from a wrapper like `ChargesClient` propagates like any other failure while handling a request. The global handler turns it into a `ProblemDetail` ([Exception Handling](/core/exceptions)). An `IllegalStateException` ends in the `Throwable` fallback, which answers `500` and copies the message into `detail`. Map exceptions you expect, like `ChargeRefusedException`, to a status of your choice with a [`KtorExceptionHandler`](/core/exceptions#adding-your-own-mappings).

## The recommended usage

Hard-coded URLs belong in scratch code. Production derives them from the typed config tree, following the usual convention that beans consume props beans and never read configuration files ([Configuration](/core/config), [Dependency Injection](/core/dependency-injection)):

```yaml
payments:
  baseUrl: "https://api.payments.example.com"
  connectTimeoutMs: 1000
  readTimeoutMs: 15000
```

```kotlin
data class PaymentsProps(
    val baseUrl: String = "",
    val connectTimeoutMs: Long = 1_000,   // one second to open the connection
    val readTimeoutMs: Long = 15_000      // fifteen seconds for the whole request
)
```

The module binds the props and the client next to each other:

```kotlin{6,14-16}
@Module
@Configuration
class PaymentsModule {

    @Singleton
    fun paymentsProps(@Provided configMap: ConfigMap): PaymentsProps = configMap.payments

    @Singleton
    @Named("payments")
    fun paymentsHttpClient(
        factory: KtorHttpClientFactory,
        props: PaymentsProps
    ): HttpClient = factory.createHttpClient(
        baseUrl = props.baseUrl,
        connectTimeoutMs = props.connectTimeoutMs,
        readTimeoutMs = props.readTimeoutMs
    )
}
```

`ConfigMap` is your root configuration class. The [Configuration](/core/config) page covers the pattern.

Create one client per downstream service, once at startup, and reuse it. The engine pools connections inside the client instance, so a client built per request throws the pool away and pays for connection setup, including the TLS handshake, on every call. The lifecycle side is automatic: `HttpClient` is `AutoCloseable`, the container collects it at shutdown, and the closing rules of [Lifecycle](/core/lifecycle) apply. A throwing `close()` is logged and skipped, and the rest still close.

## Extending every client: `KtorHttpClientPlugin`

A `KtorHttpClientPlugin` bean configures every client the factory builds. The interface has one method, which receives the client's configuration builder:

```kotlin
interface KtorHttpClientPlugin {
    fun register(config: HttpClientConfig<*>)
}
```

Use it for settings that hold for every downstream service. Identifying your service with a `User-Agent` header is a typical one:

```kotlin
import io.github.ktor_batterypack.core.ktor.client.KtorHttpClientPlugin
import io.ktor.client.HttpClientConfig
import io.ktor.client.plugins.UserAgent
import org.koin.core.annotation.Singleton

@Singleton
class UserAgentClientPlugin : KtorHttpClientPlugin {

    override fun register(config: HttpClientConfig<*>) {
        config.install(UserAgent) {
            agent = "invoice-service/1.4"
        }
    }
}
```

Plugins are passed to the factory when it's created, and each `createHttpClient` call applies them. A plugin bean added to the container therefore affects every client, including clients from other modules.

That's exactly why per-service settings don't belong here. An API key installed through a `KtorHttpClientPlugin` is sent to *every* downstream service, not only the one it's meant for. Configure those on the request or with a dedicated client instead (see [Security notes](#security-notes)).

## Client metrics

With `ktor-batterypack-metrics` in the container, `HttpClientMetricsPlugin` installs `ClientMicrometerMetricsPlugin` into every factory-built client. Every request is then recorded as a Micrometer timer named `ktor.http.client.requests`, published with the 0.5, 0.9, 0.95 and 0.99 quantiles.

Both classes live in `io.github.ktor_batterypack.metrics.http.client`. Without the metrics module, no timer is recorded and nothing else changes.

| Tag | Value |
|-----|-------|
| `method` | request method: `GET`, `POST`, ... |
| `status` | response code as a string, such as `200` or `503`; failure tags for exceptions, below |
| `host` | the request's host, e.g. `api.payments.example.com` |
| `uri` | the `pathPattern` value, `UNKNOWN` when not set |
| `error` | the exception's simple class name, present only on failures |

The `uri` tag is the one you control, and the only one that needs your help. Server-side metrics can derive a route pattern from the routing table. A client has no routing table, so the plugin can't know that `/v1/charges/42` and `/v1/charges/97` are the *same operation*. Without `pathPattern`, every request is recorded under `uri="UNKNOWN"`. The timer still works, but a slow `/charges` is indistinguishable from a slow `/refunds`. Tag the request:

```kotlin{1,5}
import io.github.ktor_batterypack.metrics.http.client.pathPattern

val response = httpClient.post("/v1/charges") {
    setBody(ChargeRequest(amountCents))
    pathPattern("/v1/charges")
}
```

Pass static literals. Interpolated IDs or query strings produce one Prometheus series per distinct value. See [Security notes](#security-notes).

`pathPattern` only sets a request attribute. It's harmless when the metrics module isn't in the container, so library code can call it unconditionally.

Failures are timed as well. The plugin wraps the send phase: when a request throws, it records the duration with a failure status and rethrows. The exception still reaches your code, and metrics never swallow it.

| Exception | `status` tag |
|-----------|--------------|
| `HttpRequestTimeoutException` | `TIMEOUT` |
| `ConnectTimeoutException` | `CONNECT_TIMEOUT` |
| `SocketTimeoutException` | `TIMEOUT` |
| any other `IOException` | `IO_ERROR` |
| anything else | `ERROR` |

Scraped from `/actuator/prometheus` ([Metrics](/observability/metrics)), a healthy timer looks like:

```text
ktor_http_client_requests_seconds_count{method="POST",status="200",host="api.payments.example.com",uri="/v1/charges"} 128
ktor_http_client_requests_seconds{method="POST",status="200",host="api.payments.example.com",uri="/v1/charges",quantile="0.5"} 0.113
```

The median charge round-trip takes 113 ms. To see your own series after wiring a client:

```bash
curl -s http://localhost:8080/actuator/prometheus | grep ktor_http_client
```

## Security notes

- **Headers end up in the logs.** The pre-installed logging runs at `HEADERS`. The factory masks the `Authorization` header as `***`. Every other header, such as `Cookie`, `X-API-Key` or a custom token, is logged in full at INFO and shipped wherever your logs go. Send credentials in `Authorization` when the downstream accepts it, or raise `io.ktor.client.HttpClient` to `WARN`.
- **A `KtorHttpClientPlugin` applies to every client.** Credentials installed through one, such as a default bearer token or an API-key header, are sent to every downstream service, including third parties. Keep plugins to settings that are safe to send everywhere.
- **Talk HTTPS to downstreams.** With an `http://` base URL, every request, tokens included, crosses the network in cleartext. Internal service-to-service traffic still crosses a network. Use `https://` unless the downstream sits on localhost or behind a sealed sidecar connection.
- **`pathPattern` values become Prometheus label values.** A static literal costs one series per status code. An interpolated ID or query string costs one per distinct request, so your series count grows with your traffic. Tag the operation, not the instance.
