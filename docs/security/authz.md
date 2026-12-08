# Authorization

`ktor-batterypack-authz` decides what an authenticated caller may do. It reads the caller's id and groups from a verified JWT, maps groups to permissions from your configuration, and turns a denied permission into a `403 Forbidden` problem detail.

It makes these things easy:

- **permissions in configuration**: groups and the permissions they grant live in YAML, so granting a group a new permission is a config change, not a code change,
- **one line per route**: `permissionChecker.checkPermission(call.principal, WALLET_TOPUP)` as the first statement of a handler,
- **consistent errors**: a denied permission answers `403` with a `PERMISSION_DENIED` problem detail, and a missing or invalid token answers `401` through [core's exception handling](/core/exceptions),
- **group claims from any provider**: the claim names are configurable, so Cognito's `cognito:groups` works the same as a plain `groups` claim.

The module doesn't authenticate anyone. Verifying the token, its signature, issuer, audience and expiry is the job of Ktor's authentication. The module works on the principal that authentication produced. The [OIDC browser login recipe](/recipes/oidc-browser-login) shows both together.

What it deliberately doesn't do: verify tokens, log users in, check ownership of individual records ("may Alice edit *this* wallet"), support wildcards or hierarchies in permissions, or load permissions from a database. For any of those, keep the abstractions and replace the checker (see [Replacing the permission model](#replacing-the-permission-model)).

## Dependency

The module isn't in the version catalog in 0.0.14-alpha, so add it by coordinates. It compiles against Ktor's OIDC plugin without bringing it, so add that too if you build `JwtAuth` from OIDC tokens:

```kotlin
dependencies {
    implementation("io.github.ktor_batterypack:ktor-batterypack-authz:0.0.14-alpha")
    implementation(ktorLibs.server.auth.oidc)
}
```

Why `ktor-server-auth-oidc` is `compileOnly`, and what happens without it, is covered in [Without Ktor's OIDC plugin](#without-ktor-s-oidc-plugin).

List the module in your `@KoinApplication` and publish an `AuthzProps` bean from your configuration, the same convention as for [Database](/data/database) and [Redis](/redis/):

```kotlin
@KoinApplication(
    modules = [
        KtorBatterypackCoreModule::class,
        KtorBatterypackAuthzModule::class,
        MyAppModule::class
    ]
)
object MyApp

@Module
@ComponentScan("com.example")
@Configuration
class MyAppModule {

    @Singleton
    fun authzProps(configMap: ConfigMap): AuthzProps = configMap.authz
}
```

```kotlin
data class ConfigMap(
    val authz: AuthzProps = AuthzProps(),
    // ...
)
```

Without an `AuthzProps` bean, Koin can't create the module's beans and the boot fails. The module publishes three beans:

| Bean | Role |
|------|------|
| `JwtAuthFactory` | turns a verified OIDC access token into a `JwtAuth` |
| `PermissionChecker` | answers whether an `Auth` has a permission |
| `AuthzExceptionHandler` | maps `PermissionDeniedException` to `403` (a [`KtorExceptionHandler`](/core/exceptions#adding-your-own-mappings)) |

## Concepts

Three types carry the model:

- **`Auth`** is the authenticated caller: an `id` and a set of `groups`. It's an interface, so any principal type can implement it.
- **`JwtAuth`** is the implementation built from JWT claims, a plain data class `JwtAuth(id, groups)`.
- **Permissions** are strings. The convention is `noun:action`, such as `plant:read` or `wallet:topup`, but the module compares them as plain strings.

A caller's permissions are the union of the permissions of all its groups. A group the configuration doesn't know grants nothing.

## Configuration

Permissions are granted to groups under `authz.groups`:

```yaml
authz:
  jwt:
    groupsClaim: "cognito:groups"
  groups:
    readers:
      permissions:
        - "plant:list"
        - "plant:read"
    admins:
      permissions:
        - "plant:list"
        - "plant:read"
        - "plant:create"
        - "wallet:topup"
```

| Property (`authz.`) | Default | Meaning |
|---------------------|---------|---------|
| `jwt.idClaim` | `sub` | the claim holding the caller's id |
| `jwt.groupsClaim` | `groups` | the claim holding the caller's groups |
| `groups.<name>.permissions` | empty | the permissions granted to group `<name>` |

**With no groups configured, every permission check fails.** The default `groups` is empty, so a protected route answers `403` to everyone, including admins. That's the safe failure: a missing configuration locks the application down instead of opening it.

**Permissions match exactly.** `plant:*` is a permission named `plant:*`, not a wildcard. A typo, in the YAML or in the code, means nobody has the permission, and the route answers `403` to everyone. Keep permission names in constants, as the example application does in `Permissions.kt`:

```kotlin
const val PLANT_READ = "plant:read"
const val WALLET_TOPUP = "wallet:topup"
```

## From token to `JwtAuth`

`JwtAuthFactory.create(token)` reads two claims from a verified `OidcToken.Access`:

- the id from `jwt.idClaim`, which must be a string,
- the groups from `jwt.groupsClaim`, as an array of strings or a single string. Non-string entries are skipped. A missing claim means no groups.

You connect it to Ktor's authentication by mapping the principal of the OIDC bearer scheme. The example application keeps the mapped scheme in a bean so that every controller uses the same one:

```kotlin
@OptIn(ExperimentalKtorApi::class)
@Singleton
class OidcAuthScheme(oidcProvider: OidcProvider, jwtAuthFactory: JwtAuthFactory) {

    val jwt: SimpleAuthenticationScheme<JwtAuth> =
        oidcProvider.jwtBearer.mapPrincipal { token -> jwtAuthFactory.create(token) }
}
```

`jwtBearer` verifies the token before `mapPrincipal` runs, so `create` only sees tokens whose signature, issuer, audience and expiry are valid. Setting up the `OidcProvider` is shown in the [OIDC browser login recipe](/recipes/oidc-browser-login#configure-the-provider).

**A valid token without the id claim answers `400`, not `401`.** `create` throws `IllegalArgumentException("Missing 'sub' claim")`, Ktor lets the exception propagate out of `mapPrincipal`, and core maps `IllegalArgumentException` to [`400 BAD_REQUEST`](/core/exceptions#the-built-in-mappings) with that message. Service tokens from a client-credentials flow often have no `sub`. If you accept them, point `idClaim` at a claim they do carry, such as `client_id`.

## Checking permissions

Inject `PermissionChecker` and call `checkPermission` as the first statement of each handler. Ktor's `authenticateWith` makes the mapped principal available as `call.principal`:

```kotlin{10,12}
@Singleton
class WalletController(
    private val walletService: WalletService,
    private val authScheme: OidcAuthScheme,
    private val permissionChecker: PermissionChecker,
) : KtorController {

    @OptIn(ExperimentalKtorApi::class)
    override fun register(routing: Routing) {
        routing.authenticateWith(authScheme.jwt) {
            get("/api/wallets/{id}") {
                permissionChecker.checkPermission(call.principal, WALLET_READ)
                val id = call.parameters["id"]?.toUIntOrNull()
                    ?: throw IllegalArgumentException("Invalid wallet ID")
                call.respond(HttpStatusCode.OK, walletService.find(id))
            }
        }
    }
}
```

`call.principal` uses Kotlin context parameters, so the module that calls it needs `-Xcontext-parameters`:

```kotlin
kotlin {
    compilerOptions.freeCompilerArgs.add("-Xcontext-parameters")
}
```

`authenticateWith`, `mapPrincipal` and the `Oidc` plugin are marked `@ExperimentalKtorApi` in Ktor 3.6, so they may change in a later Ktor release.

`PermissionChecker` has three methods:

| Method | Returns | Use it for |
|--------|---------|------------|
| `checkPermission(auth, permission)` | nothing, or throws `PermissionDeniedException` | guarding a route |
| `hasPermission(auth, permission)` | `Boolean` | branching, such as hiding a field from callers without `user:read` |
| `findPermissions(auth)` | `Set<String>` | telling a UI what the caller may do |

### What the caller sees

A request with a token whose groups lack the permission gets a `403`, written by `AuthzExceptionHandler`:

```json
{
  "type": "PERMISSION_DENIED",
  "title": "Forbidden",
  "status": 403,
  "detail": "Permission 'user:delete' denied",
  "instance": "/users/42",
  "permission": "user:delete"
}
```

A request without a token, or with an expired, forged or wrongly addressed one, never reaches the handler. Ktor's bearer scheme answers `401` with a `WWW-Authenticate: Bearer` header, and core's [401 status mapping](/core/exceptions#the-built-in-mappings) fills in the body:

```json
{
  "type": "UNAUTHORIZED",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Authentication is required to access this resource",
  "instance": "/api/plants"
}
```

The two are easy to tell apart: `401` means "who are you?", and `403` means "I know who you are, and you may not".

### `Authentication` and plugin order

`authenticateWith` registers its provider with Ktor's `Authentication` plugin when the route is created, and installs the plugin if it isn't there yet. Routes defined with it therefore don't depend on plugin order.

The classic `authenticate("name") { }` is different. It looks up an already installed `Authentication` plugin and fails the boot with `MissingApplicationPluginException` if the plugin comes later. If you use the classic API, install `Authentication` in the `configureKtorServer` lambda, as described in [Ordering and duplicates](/core/ktor-plugins#ordering-and-duplicates).

## Replacing the permission model

`KtorBatterypackAuthzModule` is a convenience. It builds the three beans from `AuthzProps`, and nothing else depends on it. When groups-to-permissions in YAML isn't enough, for example because grants live in a database or depend on the record being accessed, leave the module out and publish your own beans. `Auth`, `JwtAuth`, `JwtAuthFactory`, `PermissionDeniedException` and `AuthzExceptionHandler` are all public and can be used without it:

```kotlin
@Module
class MyAuthzModule {

    @Singleton
    fun jwtAuthFactory(): JwtAuthFactory = JwtAuthFactory(JwtAuthProps(groupsClaim = "cognito:groups"))

    @Singleton(binds = [KtorExceptionHandler::class])
    fun authzExceptionHandler(): AuthzExceptionHandler = AuthzExceptionHandler()  // keeps the 403 format
}

@Singleton
class GrantChecker(private val grants: GrantRepo) {  // GrantRepo is your own code

    suspend fun checkPermission(auth: Auth, permission: String) {
        if (!grants.isGranted(auth.id, permission)) {
            throw PermissionDeniedException(permission)
        }
    }
}
```

Throwing `PermissionDeniedException` keeps the `403` response identical to the built-in one, so clients don't notice the switch. Without `AuthzExceptionHandler` registered, the exception falls through to core's `Throwable` fallback and answers `500`.

### Without Ktor's OIDC plugin

`ktor-server-auth-oidc` is a `compileOnly` dependency of the module. Only `JwtAuthFactory.create(OidcToken.Access)` needs it, and an application that authenticates with sessions, API keys or `ktor-server-auth-jwt` shouldn't have to carry the OIDC plugin. The consequence is that the dependency isn't on your classpath unless you add it. Using `JwtAuthFactory` without it fails at runtime with a `NoClassDefFoundError` for Ktor's `OidcToken` class.

With another authentication method, skip `JwtAuthFactory` and build `JwtAuth` yourself, or implement `Auth` on your own principal. `PermissionChecker` only needs `id` and `groups`.

## Security notes

- **A route without `checkPermission` is open to every authenticated caller.** Authentication only proves who the caller is. Any valid token, including one for a user in no group at all, passes `authenticateWith`. Review new routes for the check, and consider a test per route that calls it with a token without groups and expects `403`, as the example's `AuthorizationIT` does.
- **Check before you work.** Code that runs before `checkPermission` runs for callers who aren't allowed, including database writes and calls to other services. Make the check the first statement of the handler.
- **Groups come from the token.** Anyone who can issue tokens your application accepts can grant themselves any group. Accept tokens only from your own issuer and for your own audience, which Ktor's OIDC bearer scheme enforces, and make sure users can't edit their own group membership at the identity provider.
- **Permission changes apply at the next token.** Removing a user from a group takes effect when their current access token expires; access tokens commonly live for an hour. Changing a group's permissions in YAML takes effect at the next restart. For immediate revocation, check grants against a store you control (see [Replacing the permission model](#replacing-the-permission-model)).
- **The 403 body names the missing permission.** That tells an attacker which permission to aim for, and tells a legitimate client what to request. If your permission names reveal more than you'd like, register your own `KtorExceptionHandler` for `PermissionDeniedException`.
- **Record-level access isn't covered.** `wallet:read` lets the caller read *any* wallet. When users may only see their own records, compare `auth.id` with the record's owner in the handler.

## See also

- [OIDC Browser Login](/recipes/oidc-browser-login): logging users in and protecting routes, end to end
- [Exception Handling](/core/exceptions): the `401` mapping and the problem detail format
- [Ktor Plugins](/core/ktor-plugins): plugin order and `Authentication`
- [Configuration](/core/config): the `ConfigMap` pattern used for `AuthzProps`
