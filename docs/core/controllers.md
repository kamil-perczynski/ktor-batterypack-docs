# Controllers

A controller is the HTTP adapter of an application: any Koin bean that implements `KtorController`. Core collects every controller during bootstrap and mounts its routes, so you never maintain a list of route classes.

It makes three things easy:

- **adding an endpoint**: write a class, annotate it with `@Singleton`, and its routes are served,
- **thin handlers**: dependencies arrive through the constructor, so a handler only binds input, calls a service and responds,
- **reaching the call from deeper code**: `currentRoutingCall()` returns the current `ApplicationCall` in code that doesn't receive it as a parameter.

A controller holds plain Ktor routing. Inside `register` you use the usual Ktor DSL (`route`, `get`, `post`, `authenticate`), and nothing about it is Batterypack-specific. Two neighbours cover what doesn't belong in a controller: [Ktor Plugins](/core/ktor-plugins) for behaviour that applies to every call, such as CORS or compression, and [Exception Handling](/core/exceptions) for turning failures into responses.

What a controller deliberately doesn't do: it isn't request-scoped (one instance serves every call, so per-request state belongs in `call.attributes`), and it doesn't validate input on its own. Use [JsonBinder](/core/request-binding) for that.

## The `KtorController` interface

```kotlin
package io.github.ktor_batterypack.core.ktor

import io.ktor.server.routing.Routing

interface KtorController {
    fun register(routing: Routing)
}
```

Implement the interface and annotate the class with `@Singleton`, or publish it as a Koin bean another way. `register` receives the application's Ktor `Routing`, where you define your routes.

## Example

```kotlin
import io.github.ktor_batterypack.core.ktor.KtorController
import io.ktor.http.HttpStatusCode
import io.ktor.server.request.receive
import io.ktor.server.response.respond
import io.ktor.server.routing.Routing
import io.ktor.server.routing.get
import io.ktor.server.routing.post
import io.ktor.server.routing.route
import org.koin.core.annotation.Singleton

@Singleton
class UserController(private val userService: UserService) : KtorController {

    override fun register(routing: Routing) {
        routing.route("/users") {
            get {
                call.respond(userService.findAll())
            }
            post {
                val request = call.receive<UserCreateRequest>()
                call.respond(HttpStatusCode.Created, userService.create(request))
            }
            get("/{id}") {
                // a non-numeric id throws NumberFormatException, answered with 400
                val id = call.parameters["id"]!!.toUInt()
                call.respond(userService.findById(id))
            }
        }
    }
}
```

```bash
curl -i http://localhost:8080/users/abc
```

```text
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=UTF-8
```

The handler doesn't catch anything. `NumberFormatException` extends `IllegalArgumentException`, which [Exception Handling](/core/exceptions#the-built-in-mappings) maps to a `400` problem detail. For validated request bodies and query parameters, use [JsonBinder](/core/request-binding) instead of `call.receive`.

## Auto-registration

Controllers are mounted by `KtorControllersPlugin`, one of core's built-in [Ktor plugins](/core/ktor-plugins#the-built-in-plugins). Koin injects every `KtorController` bean into it as a list, and the plugin calls `register` for each one inside a single `routing { }` block:

```kotlin
app.routing {
    for (controller in controllers) {
        log.info("Registering routes for controller: {}", controller::class.simpleName)
        controller.register(this)
    }
}
```

Each controller shows up in the startup log:

```
INFO  KtorControllersPlugin - Registering routes for controller: UserController
```

This happens during bootstrap, before any `InitCallback` runs and before the server binds its port (see [Lifecycle](/core/lifecycle)). You don't need to wire route classes by hand. As long as the class is a Koin bean under your `@ComponentScan` package, its routes appear. A controller outside the scanned packages is silently skipped, and its routes answer `404`. If an endpoint is missing, check the startup log for its controller first.

The order in which controllers register isn't a contract. That rarely matters, because Ktor matches routes by path and method, not by registration order. It does matter for route-level plugins that need an application plugin to be installed first. `authenticate("jwt") { }` throws `MissingApplicationPluginException` if `Authentication` isn't installed yet, so install `Authentication` in the `configureKtorServer` lambda. [Ktor Plugins](/core/ktor-plugins#ordering-and-duplicates) explains why.

## Accessing the call: `currentRoutingCall()`

Route handlers have `call` in scope. Code they call doesn't, unless you pass it down. That becomes a problem with [generated server interfaces](/core/openapi-generator): a generated method such as `suspend fun signOut()` has no `call` parameter, yet the implementation needs the request's cookies.

`KtorControllersPlugin` solves this by storing the current `ApplicationCall` in the coroutine context of every request. `currentRoutingCall()` reads it back:

```kotlin
import io.github.ktor_batterypack.core.ktor.currentRoutingCall

override suspend fun signOut() {
    val call = currentRoutingCall()
    val refreshToken = authCookies.readRefreshToken(call.request)
    // ...
    authCookies.clear(call)
}
```

This snippet is taken from the example application's `OidcController`.

`currentRoutingCall()` is a `suspend` function, and it only works inside the request's coroutine. Code you `launch` in another scope, such as the application scope or a `GlobalScope` job, doesn't inherit the context. There, the function throws `IllegalStateException: No ApplicationCall associated with the current coroutine`, and inside a request that becomes a `500`. Read what you need from the call before handing work off to another scope.

Prefer passing `call` explicitly when you control the signature. `currentRoutingCall()` is for code whose signature you don't control.

## Health controller

The Core module registers `HealthController` automatically. It exposes:

- `GET /actuator/health/liveness`
- `GET /actuator/health/readiness`

See [Health](/core/health) for details.

## Best practices

- Keep controllers thin and delegate to domain services. A controller that holds business rules can't be reused from a consumer or a scheduled job.
- Use constructor injection for dependencies. Koin satisfies them, and a missing dependency fails the boot instead of the first request.
- Return serializable objects and let the shared Jackson mapper handle content negotiation.
- Throw instead of responding with an error status. A controller's own `404`, `401` or `405` body is replaced by the generic problem detail (see [Status mappings replace your own bodies](/core/exceptions#status-mappings-replace-your-own-bodies)).

## Security notes

- **Routes are public unless you wrap them.** A route outside an `authenticate { }` block (or `authenticateWith`) answers anyone who can reach the port. Mounting is automatic, so a new controller is exposed as soon as it's on the classpath. Wrap whole controllers rather than single routes, so a route added later inherits the protection.
- **Check permissions in the handler, not only in the UI.** Authentication tells you who is calling. Whether they may perform the action is a separate check that every handler must make.
- **Don't keep request data in controller fields.** A controller is a singleton shared by all concurrent requests. A field written in one request is visible to the next one, and can leak one user's data to another.
- **Don't let `currentRoutingCall()` escape the request.** Storing the returned call in a field or a cache keeps a reference to a finished request, including its headers and cookies.
