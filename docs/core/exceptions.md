# Exception Handling

Exception handling is part of the Core bootstrap. The built-in `KtorExceptionHandlerPlugin` installs Ktor's `StatusPages` plugin and lets every `KtorExceptionHandler` bean add its mappings. Core's own handler, `DefaultKtorExceptionHandler`, turns every failure into an RFC 7807 `ProblemDetail` JSON response: a rejected request body, a missing resource, a broken business rule, a missing login, or an unhandled `Throwable`.

It makes four things easy:

- **Throwing from anywhere.** Services, repositories and controllers throw typed exceptions. No route needs a try/catch.
- **Stable error codes.** Every response carries a machine-readable `type` field (`INVALID_USER_AGE`, `RESOURCE_MISSING`) that clients can branch on.
- **One error shape.** Every endpoint fails the same way, so client-side error handling is written once.
- **Mappings for your own exceptions.** A `KtorExceptionHandler` bean adds exception-to-response mappings next to the built-in ones.

The handler set is built on Ktor's own `StatusPages`, which Batterypack installs during bootstrap like any other [Ktor plugin](/core/ktor-plugins). Validation errors originate in [JsonBinder](/core/request-binding) and the [Validation](/validation/validation) module. What it deliberately doesn't do: message localization, and replacing a built-in mapping. See [Advanced: precedence and limits](#advanced-precedence-and-limits).

## How it is wired

A `KtorExceptionHandler` is a bean that registers mappings on a `StatusPagesConfig`:

```kotlin
interface KtorExceptionHandler {
    fun register(it: StatusPagesConfig)
}
```

Koin collects every implementation into `KtorExceptionHandlerPlugin`, which installs `StatusPages` once and hands the configuration to each handler in turn:

```kotlin
@Singleton
class KtorExceptionHandlerPlugin(private val handlers: List<KtorExceptionHandler>) : KtorPlugin {

    override fun register(app: Application) {
        app.install(StatusPages) {
            handlers.forEach { handler -> handler.register(this) }
        }
    }
}
```

Core contributes one handler, `DefaultKtorExceptionHandler`. Its `register` installs eight mappings: four exception mappings, three status mappings (401, 404 and 405) and a `Throwable` fallback. The sections below cover each of them. Other modules contribute their own handlers the same way: `ktor-batterypack-authz` adds `AuthzExceptionHandler`, which maps a denied permission to `403 Forbidden`.

Exception handling is on as soon as you bootstrap with `configureKtorServer`. There is no setup step and no configuration.

## The error response format

All error responses are `ProblemDetail` — the RFC 7807 "Problem Details for HTTP APIs" model:

| Field | Meaning |
|-------|---------|
| `type` | Stable error identifier — an `ErrorCode` code such as `INVALID_USER_AGE`, or a fixed token such as `RESOURCE_MISSING` |
| `title` | Short human summary, e.g. `"Not Found"` |
| `status` | HTTP status, repeated so problem-details clients don't need to parse headers |
| `detail` | Human-readable explanation of this occurrence |
| `instance` | URI of the failed request |
| *extensions* | Extra fields, flattened into the top level — e.g. `identifier` on missing-resource errors |

For a request to a route that doesn't exist:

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

Two serialization details are worth knowing:

- Extension data is serialized with Jackson's `@JsonAnyGetter`, so it lands as top-level JSON properties — `identifier`, not `extension_data.identifier`. See the [missing resources](#missing-resources-resourcemissingexception) example below.
- `ProblemDetail` is annotated `@JsonInclude(NON_NULL)`: fields with no value are omitted entirely. Different error types produce different shapes.

`about:blank` is the RFC 7807 default for `type` — it means "no specific error code for this".

## Business rules: `ErrorCode` and `ErrorCodeException`

This is the mapping you use for your own error cases. Define the error as an `ErrorCode` — a stable `code` plus a human-readable `message` template:

```kotlin
interface ErrorCode {
    val code: String
    val message: String
}
```

The [example application](/example/) implements it on an enum. The message is a `String.format` template; the code is the enum constant name:

```kotlin
enum class UserErrorCode(override val message: String) : ErrorCode {
    INVALID_USER_AGE("User age must be greater than 0, lower than 100, current is %s");

    override val code: String get() = name
}
```

Throw it from anywhere in the call stack — here, a domain service guarding a business rule:

```kotlin
private fun checkAge(age: Int) {
    if (age !in 1..<100) {
        throw ErrorCodeException(INVALID_USER_AGE, age)
    }
}
```

`ErrorCodeException` formats the template with the arguments and carries the code:

```kotlin
class ErrorCodeException(val errorCode: ErrorCode, vararg args: Any) :
    RuntimeException(errorCode.message.format(*args))
```

Posting an age outside the allowed range:

```bash
curl -i -X POST http://localhost:8080/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Eve","age":150}'
```

```json
{
  "type": "INVALID_USER_AGE",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "User age must be greater than 0, lower than 100, current is 150",
  "instance": "/users"
}
```

No route, controller, or handler mentions this exception — the service throws, `StatusPages` catches, the response is written.

The `type` field is your public API. Renaming `INVALID_USER_AGE` breaks every client that branches on it.

The formatted `message` is serialized verbatim into `detail` — write it for clients, not for logs.

## Missing resources: `ResourceMissingException`

Adapters throw this when a looked-up entity does not exist:

```kotlin
class ResourceMissingException(
    val clazz: Class<out Any>,
    val identifier: Any,
    val identifierType: String = "id"
) : RuntimeException("${clazz.simpleName} with $identifierType: $identifier is missing")
```

The find-or-throw pattern in the example's repository:

```kotlin
override suspend fun find(id: UInt): User {
    return suspendTransaction(database) {
        val entity = UserEntity.findById(id)
            ?: throw ResourceMissingException(User::class.java, id)
        toUser(entity)
    }
}
```

Requesting a user that was never created:

```bash
curl -i http://localhost:8080/users/99999
```

```json
{
  "type": "RESOURCE_MISSING",
  "title": "Not Found",
  "status": 404,
  "detail": "User with id: 99999 is missing",
  "instance": "/users/99999",
  "entity_type": "User",
  "identifier": 99999,
  "identifier_type": "id"
}
```

The last three fields are the exception's properties, flattened into the top level by `@JsonAnyGetter`.

The 404 for a missing entity and the 404 for a nonexistent route are distinguishable by `type`: `RESOURCE_MISSING` vs `about:blank`.

## The built-in mappings

`DefaultKtorExceptionHandler` maps the following exceptions and statuses:

| Exception | Status | `type` | Extensions |
|-----------|--------|--------|------------|
| `ResourceMissingException` | 404 | `RESOURCE_MISSING` | `entity_type`, `identifier`, `identifier_type` |
| `ErrorCodeException` | 422 | the `ErrorCode` code | — |
| `ValidationException` | 400 | `VALIDATION_ERROR` | `validation` |
| `IllegalArgumentException` | 400 | `BAD_REQUEST` | — |
| Any `401` response | 401 | `UNAUTHORIZED` | — |
| No matching route | 404 | `about:blank` | — |
| Wrong HTTP method | 405 | `about:blank` | — |
| Any other `Throwable` | 500 | `INTERNAL_SERVER_ERROR` | — |

**`IllegalArgumentException` → 400.** The standard JVM exception for unparseable input. Kotlin's `NumberFormatException` extends it, so failed conversions land on this mapping too. The example's controller parses a path parameter:

```kotlin
routing.get("/users/{id}") {
    val id = call.parameters["id"]?.toUInt() ?: throw IllegalArgumentException("Invalid ID")
    ...
}
```

`GET /users/abc` fails in `"abc".toUInt()` with a `NumberFormatException`, which produces:

```json
{
  "type": "BAD_REQUEST",
  "title": "Bad Request",
  "status": 400,
  "detail": "For input string: \"abc\"",
  "instance": "/users/abc"
}
```

**`ValidationException` → 400.** Thrown by [JsonBinder](/core/request-binding) when a validator rejects the request body or query parameters. The constraint errors ride along under `validation`:

```json
{
  "type": "VALIDATION_ERROR",
  "title": "Validation Failed",
  "status": 400,
  "detail": "Invalid request body",
  "instance": "/users",
  "validation": {
    "name": [
      { "constraint": "NotBlank" }
    ]
  }
}
```

The error tree mirrors the shape of the submitted object. See [Validation Codegen](/validation/validation-codegen#error-output-shape) for the full structure.

400 means the request itself is malformed — validation failed or an argument couldn't be parsed. 422 means the request was well-formed and the domain rejected it.

**`401 Unauthorized` → `UNAUTHORIZED`.** This is a status mapping, not an exception mapping. It fires for any response that leaves with status 401 and wasn't produced by an exception handler. In practice, that's Ktor's authentication challenge when a protected route is called without valid credentials:

```bash
curl -i http://localhost:8080/users/1
```

```json
{
  "type": "UNAUTHORIZED",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Authentication is required to access this resource",
  "instance": "/users/1"
}
```

Headers set by the challenge, such as `WWW-Authenticate`, are kept. The body is the same whether the credentials were missing, expired or forged, so the response doesn't tell a caller which of them to fix.

### Status mappings replace your own bodies

The 401, 404 and 405 mappings react to the *status* of a response, not to an exception. That includes responses your own controllers send:

```kotlin
// the client never sees this body
call.respond(HttpStatusCode.NotFound, mapOf("reason" to "no such invoice"))
```

The response leaves with status 404, so `StatusPages` replaces the body with the generic `about:blank` problem detail, `"The requested static resource was not found"`. The same happens to a hand-written 401 or 405. Throw instead: `ResourceMissingException` for a missing entity, or your own exception with its own mapping (see [Adding your own mappings](#adding-your-own-mappings)). A response written by an exception handler is never replaced.

## Unexpected errors: the `Throwable` fallback

Everything not in the table above ends in the fallback. The client receives a 500 `ProblemDetail` whose `detail` carries the exception's message, or `"An unexpected error occurred"` when it has none:

```json
{
  "type": "INTERNAL_SERVER_ERROR",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "…",
  "instance": "/users"
}
```

You get the full picture on the `DefaultKtorExceptionHandler` logger — the request URI plus the stack trace, at ERROR level:

```
2026-09-08 14:03:22.481 ERROR  4123 --- [DefaultDispatche] i.g.k.c.ktor.DefaultKtorExceptionHandler : Unhandled exception occurred while processing request to /users
java.lang.IllegalStateException: ...
```

Only unexpected errors are logged. The seven 4xx mappings are silent — they are normal outcomes, not incidents. If you need an audit trail of those, add logging where you throw.

## Adding your own mappings

`ErrorCodeException` covers most business rules, but it always answers `422`. When a failure needs a different status, map the exception yourself. Let's say a payment provider times out and you want clients to see `502 Bad Gateway`:

```kotlin
class PaymentProviderException(val provider: String, cause: Throwable) :
    RuntimeException("Payment provider $provider failed", cause)
```

Implement `KtorExceptionHandler` and annotate the class with `@Singleton`:

```kotlin
import io.github.ktor_batterypack.core.ktor.KtorExceptionHandler
import io.github.ktor_batterypack.core.problemdetail.ProblemDetail
import io.ktor.http.HttpStatusCode
import io.ktor.server.plugins.statuspages.StatusPagesConfig
import io.ktor.server.request.uri
import io.ktor.server.response.respond
import org.koin.core.annotation.Singleton

@Singleton
class PaymentExceptionHandler : KtorExceptionHandler {

    override fun register(it: StatusPagesConfig) {
        it.exception<PaymentProviderException> { call, cause ->
            val problemDetail = ProblemDetail(
                type = "PAYMENT_PROVIDER_UNAVAILABLE",
                title = "Bad Gateway",
                status = 502,
                detail = "The payment provider did not respond",  // (1)
                instance = call.request.uri,
                extensionData = mapOf("provider" to cause.provider)
            )
            call.respond(HttpStatusCode.BadGateway, problemDetail)
        }
    }
}
```

1. A fixed message instead of `cause.message`. The provider's own error text stays in your logs, not in the response.

Throwing `PaymentProviderException` from any service now produces:

```json
{
  "type": "PAYMENT_PROVIDER_UNAVAILABLE",
  "title": "Bad Gateway",
  "status": 502,
  "detail": "The payment provider did not respond",
  "instance": "/payments",
  "provider": "stripe"
}
```

Unlike the `Throwable` fallback, your mapping logs nothing. If the failure is worth an alert, log it in the handler.

Build the body as a `ProblemDetail`, so the response has the same shape as every other error. Nothing enforces it: a handler that responds with a plain string or a custom DTO breaks the "one error shape" promise for that exception.

## Advanced: precedence and limits

All handlers write into one `StatusPagesConfig`, so their mappings share one table. Two rules decide which mapping runs:

- **The most specific exception type wins.** `StatusPages` picks the mapping whose type is the nearest parent of the thrown exception, regardless of which handler registered it. That's why your `PaymentProviderException` mapping beats the `Throwable` fallback, and why a mapping for a subclass of `IllegalArgumentException` beats the built-in `BAD_REQUEST` one.
- **For the same type, the last registration wins.** Mapping a type that another handler already maps, such as `IllegalArgumentException`, `Throwable` or status 404, overwrites the earlier mapping. Handlers run in Koin's definition order, which isn't a contract (see [Ordering and duplicates](/core/ktor-plugins#ordering-and-duplicates)). Whether your mapping or the built-in one wins can change between builds.

That makes the built-in mappings effectively fixed. There is no switch to turn `DefaultKtorExceptionHandler` off, and installing `StatusPages` yourself does nothing, because Ktor silently ignores a second `install` of the same plugin. To change how a built-in case is answered, throw a more specific exception and map that.

`DefaultKtorExceptionHandler` is a Koin `@Singleton` in `io.github.ktor_batterypack.core.ktor`, picked up by the `@ComponentScan("io.github.ktor_batterypack.core")` of `KtorBatterypackCoreModule`. Responses are serialized by the [content negotiation plugin](/core/ktor-plugins#the-built-in-plugins), with the same `JsonMapper` bean the rest of the application uses, so error bodies and success bodies follow identical rules.

Exceptions you catch inside a route never reach `StatusPages`. If you catch and `call.respond` yourself, you lose the uniform shape unless you build the `ProblemDetail` by hand.

## Security notes

- **The `Throwable` fallback echoes the exception message.** `detail` carries `cause.message` of any unmapped exception. Driver and client exceptions can include SQL fragments, hostnames or internal identifiers. Map exceptions you expect to a fixed message, and don't put secrets in your own exception messages.
- **`IllegalArgumentException` messages reach the client too.** `"abc".toUInt()` answers with `For input string: "abc"`, which only echoes the caller's own input. A library's `require` message can say more about your internals, so check what the libraries you call put in theirs.
- **The 401 body doesn't distinguish missing, expired and forged credentials.** Keep it that way in your own handlers. Telling a caller which check failed helps an attacker more than a legitimate client.
- **Mapping a type someone else already maps is a race.** A handler for `Throwable` meant to hide messages can lose to the built-in one (see [Advanced: precedence and limits](#advanced-precedence-and-limits)). Check with a request that a hardening change actually took effect.

## See also

- [Core](/core/) — bootstrap, `configureKtorServer`, and the module overview
- [Ktor Plugins](/core/ktor-plugins) — how `StatusPages` and the other built-in plugins are installed
- [Controllers](/core/controllers) — where routes live
- [Request Binding](/core/request-binding) — where `ValidationException` originates
- [Validation](/validation/validation) — constraints, error types, `ValidationException`
- [Validation Codegen](/validation/validation-codegen) — generated validators and the error output shape
