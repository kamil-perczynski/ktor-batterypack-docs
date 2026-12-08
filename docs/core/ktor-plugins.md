# Ktor Plugins

`KtorPlugin` is core's extension point for installing Ktor server plugins. Any bean that implements it has its `register(Application)` called once during bootstrap, before the server binds its port. Core installs its own Ktor plugins this way: content negotiation, exception handling and routing. Your own plugins use the same mechanism.

It makes three things easy:

- **plugins that need beans**: a `KtorPlugin` is a Koin bean, so its constructor receives typed props, clients and other beans. There is no `koin.get()` in `Application.module`.
- **plugins that ship with a module**: a battery or a shared library adds server behaviour by contributing a bean. Applications that depend on it don't need an extra `install` call.
- **a short composition root**: the `configureKtorServer` lambda stays focused on wiring the container, not on a growing list of `install` calls.

`KtorPlugin` is a thin wrapper. `register` receives the plain Ktor `Application`, and inside it you call the ordinary Ktor `install(...)`. Three neighbours have similar jobs:

- [`KtorController`](/core/controllers) registers routes. Use it for anything that answers a URL, and `KtorPlugin` for anything that applies to the whole application.
- [`KtorHttpClientPlugin`](/core/http-client) configures every Ktor *client* built by `KtorHttpClientFactory`. It isn't a server plugin and isn't collected by the mechanism on this page.
- [`BootstrapCallback`](/core/lifecycle#bootstrap-bootstrapcallback) is the general bootstrap hook that `KtorPlugin` is built on. Use it for bootstrap work that doesn't touch Ktor, such as schema migrations.

What `KtorPlugin` deliberately doesn't do: it doesn't order plugins relative to each other (see [Ordering and duplicates](#ordering-and-duplicates)), it can't switch off or reconfigure a built-in plugin, and it doesn't install route-scoped plugins. Install a route-scoped plugin inside a controller's `route { }` block.

## How plugins are registered

Core publishes one `BootstrapCallback` that does all the work. Koin injects every `KtorPlugin` bean into it as a list, and the callback registers each one against the Ktor application:

```kotlin
@Singleton
class KtorPluginsBoostrapCallback(
    @Provided private val ktorApp: Application,
    private val plugins: List<KtorPlugin>
) : BootstrapCallback {

    override fun onBootstrap() {
        for (plugin in plugins) {
            plugin.register(ktorApp)
        }
    }
}
```

The class is shown in full; there is no other registration step. Implementing `KtorPlugin` on a `@Singleton` class puts it in that list.

Here's where this runs during `configureKtorServer`:

```
configureKtorServer
 ├─ profiles resolved
 ├─ your lambda runs: modules, config, the ktorApp bean
 ├─ LifecycleListener.onBootstrap()
 │    └─ every BootstrapCallback runs, among them
 │         KtorPluginsBoostrapCallback ─► KtorPlugin.register(app), for each plugin
 ├─ Koin starts ─► every InitCallback runs
 └─ the server binds its port and accepts requests
```

Plugins are installed before the first `InitCallback` runs and before the first request arrives. [Lifecycle](/core/lifecycle) documents the full sequence.

`KtorPluginsBoostrapCallback` needs the Ktor `Application` as a bean. The [composition root](/core/dependency-injection#the-composition-root) publishes it with `single { ktorApp }`. If that line is missing, Koin can't resolve the callback and the boot aborts before any plugin is installed.

## The built-in plugins

Core ships three `KtorPlugin` beans. They're `@Singleton` classes in `io.github.ktor_batterypack.core.ktor`, picked up by the component scan of `KtorBatterypackCoreModule`. Listing that module in `@KoinApplication` is the only setup.

| Bean | Installs | Extend it with |
|------|----------|----------------|
| `ContentNegotiationKtorPlugin` | `ContentNegotiation` with a Jackson 3 converter for `application/json`, built from the `JsonMapper` bean | nothing; the converter always uses the `JsonMapper` bean |
| `KtorExceptionHandlerPlugin` | `StatusPages`, configured by every `KtorExceptionHandler` bean | a `KtorExceptionHandler` bean, see [Exception Handling](/core/exceptions) |
| `KtorControllersPlugin` | `routing`, with the routes of every `KtorController` bean | a `KtorController` bean, see [Controllers](/core/controllers) |

`KtorControllersPlugin` also installs an interceptor that stores the current `ApplicationCall` in the coroutine context. That's what makes `currentRoutingCall()` work in code called from a route handler.

Before 0.0.14-alpha, `configureKtorServer` made these three `install` calls inline. If you upgraded and are looking for them, they now live in the beans above.

## Writing a plugin

Let's start with a plugin that has no dependencies. It adds a security header to every response:

```kotlin
import io.github.ktor_batterypack.core.ktor.KtorPlugin
import io.ktor.server.application.Application
import io.ktor.server.application.install
import io.ktor.server.plugins.defaultheaders.DefaultHeaders
import org.koin.core.annotation.Singleton

@Singleton
class SecurityHeadersKtorPlugin : KtorPlugin {

    override fun register(app: Application) {
        app.install(DefaultHeaders) {
            header("X-Content-Type-Options", "nosniff")  // stops browsers from guessing a response's type
        }
    }
}
```

The class needs the `io.ktor:ktor-server-default-headers` dependency. Place it in a package covered by your module's `@ComponentScan`. Otherwise Koin never sees it and the plugin is silently not installed.

You can verify it with `curl`:

```bash
curl -s -o /dev/null -D - http://localhost:8080/actuator/health/liveness
```

```text
HTTP/1.1 200 OK
X-Content-Type-Options: nosniff
```

On its own, this plugin could be one line in `Application.module`. Making it a bean starts to pay off once the plugin needs configuration.

### Configured plugins

A typical example is CORS: the allowed origins differ between local development and production, so they belong in configuration. Declare a props class and add it to your configuration root:

```kotlin
data class CorsProps(
    val allowedHosts: List<String> = emptyList()
)
```

Publish it as a bean, the same way as any other props class (see [Configuration](/core/config)):

```kotlin
@Singleton
fun corsProps(config: MyConfig): CorsProps = config.cors
```

The plugin then receives `CorsProps` through its constructor:

```kotlin
import io.github.ktor_batterypack.core.ktor.KtorPlugin
import io.ktor.http.HttpHeaders
import io.ktor.server.application.Application
import io.ktor.server.application.install
import io.ktor.server.plugins.cors.routing.CORS
import org.koin.core.annotation.Singleton

@Singleton
class CorsKtorPlugin(private val props: CorsProps) : KtorPlugin {

    override fun register(app: Application) {
        app.install(CORS) {
            props.allowedHosts.forEach { host ->
                allowHost(host, schemes = listOf("https"))  // (1)
            }
            allowHeader(HttpHeaders.ContentType)            // (2)
        }
    }
}
```

1. Only `https` origins are allowed, so a page served over plain HTTP can't call the API even from an allowed host.
2. Required for JSON request bodies. Browsers send `Content-Type: application/json` only after a successful preflight.

```yaml
cors:
  allowedHosts:
    - app.example.com
```

`allowedHosts` is empty by default, so no cross-origin request is allowed until you configure one. Ktor rejects a request from an origin that isn't on the list with `403 Forbidden`:

```bash
curl -i -H "Origin: https://elsewhere.example" http://localhost:8080/actuator/health/liveness
```

```text
HTTP/1.1 403 Forbidden
```

The same request with `Origin: https://app.example.com` returns `200 OK` with an `Access-Control-Allow-Origin` header.

### When `register` fails

An exception thrown from `register` isn't caught. It propagates out of bootstrap, the boot aborts, and the server never binds its port. Plugins registered after the failing one are not installed.

Throw from `register` only for configuration the application can't run without. A plugin that is optional should check its props and return early instead.

## Ordering and duplicates

Two Ktor behaviours matter once you have more than one plugin.

**The order of plugins isn't a contract.** `KtorPluginsBoostrapCallback` registers plugins in the order Koin returns them, and that follows the container's definition order, which is an implementation detail. That's fine for most plugins. It breaks for a plugin that routes depend on while they're being defined. The usual case is `Authentication`: Ktor's `authenticate("jwt") { }` looks up the `Authentication` plugin when the route is registered, and throws `MissingApplicationPluginException` if it isn't installed yet. If `Authentication` lives in a `KtorPlugin`, the boot succeeds or fails depending on whether it happens to be registered before `KtorControllersPlugin`.

Install such plugins in the `configureKtorServer` lambda instead. The lambda runs before every `BootstrapCallback`, so the plugin is guaranteed to be there when routes are defined:

```kotlin
configureKtorServer { ktorApp, koinApp, profiles ->
    koinApp.modules(module {
        single { loadConfig<MyConfig>(profiles) }
        single { ktorApp }
    })
    koinApp.withConfiguration<MyApp>()

    // routes registered by KtorControllersPlugin call authenticate("jwt")
    install(Authentication) { /* providers */ }
}
```

The lambda can't receive beans through a constructor. If the plugin's configuration needs beans, fetch them from `koinApp.koin` after `withConfiguration`. When two of your own plugins depend on each other, install both in one `KtorPlugin` so their order is explicit.

**Installing a plugin twice silently drops the second configuration.** Ktor's `install` checks whether the plugin is already installed. If it is, `install` returns the existing instance and never runs your configuration block. Nothing is logged.

```kotlin
// core has already installed ContentNegotiation with a JSON converter
app.install(ContentNegotiation) {
    register(ContentType.Application.Xml, xmlConverter)  // never runs
}
```

The consequence is a bug without an error: the XML converter is never registered, and requests with `Content-Type: application/xml` fail with `415 Unsupported Media Type`. The same applies to `StatusPages`. Core installs both, so extend them through the beans listed under [The built-in plugins](#the-built-in-plugins) and don't install them yourself. `routing { }` is the exception: it adds routes to the existing routing, so calling it again is safe.

## Security notes

- **A plugin sees every request.** A `KtorPlugin` can install interceptors on the whole application pipeline, including the `Authorization` header and cookies of every call. Adding a module to `@KoinApplication` adds its plugins to your pipeline. Review a third-party module's beans before you list it.
- **Restrict CORS to explicit hosts and `https`.** `anyHost()` lets any website call your API from a visitor's browser. Combined with `allowCredentials = true`, that website can make the calls with the visitor's session cookies.
- **A second `install` doesn't override the first.** Configuration you meant to tighten, such as a replacement `StatusPages` that hides exception messages, is dropped without a warning (see [Ordering and duplicates](#ordering-and-duplicates)). Check that a hardening change actually took effect with a request, not by reading the code. The exception mappings themselves are covered in [Exception Handling](/core/exceptions).
