# Example Application

`ktor-batterypack-example` is a complete Ktor backend built from the batterypack modules: a plant-care API with users, wallets and plant identification, backed by PostgreSQL and Redis, protected by OpenID Connect, and tested against real containers. It lives in the [library repository](https://github.com/kamil-perczynski/ktor-batterypack/tree/0.0.15-alpha/ktor-batterypack-example) and is the code most snippets in this documentation are taken from.

It shows how these pieces fit together in one application:

- **wiring**: one `@KoinApplication` listing the batterypack modules, a `ConfigMap` for all configuration, and controllers found by component scanning,
- **persistence**: Exposed DAO entities, `suspendTransaction` and Liquibase migrations,
- **security**: browser login through Amazon Cognito, access tokens in `HttpOnly` cookies, and a permission check on every route,
- **events**: three Redis streams, including a wallet top-up that's handled asynchronously by a listener,
- **a browser UI**: htmx pages over the JSON API, and Swagger UI for the OpenAPI spec,
- **integration tests**: Testcontainers PostgreSQL and Redis, and locally signed access tokens instead of a real identity provider.

Each topic has its own manual or recipe, linked from the sections below. This page shows where each one appears in the example and how they connect.

The example isn't a starter template. Several endpoints are stubs that return fixed data or aren't implemented, and its OIDC settings point at the author's Cognito user pool. Copy patterns from it, not the whole module.

## What you need

- JDK 25,
- Docker with Docker Compose, for PostgreSQL and Redis, and for the integration tests,
- for browser login: a Cognito app client secret and a 32-character state encryption key (see [OIDC Browser Login](/recipes/oidc-browser-login#configure-the-provider)).

## Running the example

Start PostgreSQL 17 and Redis 8 from the repository root:

```bash
docker-compose up -d postgres redis
```

The committed `application.yaml` already points at them: `jdbc:postgresql://localhost:5432/ktordb` with user `ktor`, and Redis on `localhost:6379`.

The two OIDC secrets come from the environment. `main` also loads a `.env` file from the working directory into system properties, so during development they can live in the repository root:

```bash
# .env, never commit it
COGNITO_CLIENT_SECRET=...
OIDC_STATE_ENCRYPTION_KEY=...   # exactly 32 characters
```

The state key is used for AES-256-GCM. A key of any other length makes Ktor's `OidcStateEncryptionKey` throw while the OIDC provider is created, and the boot fails.

Then start the application from the repository root:

```bash
./gradlew :ktor-batterypack-example:run
```

The module applies Gradle's `application` plugin with `io.github.kperczynski.MainKt` as the main class and `--enable-native-access=ALL-UNNAMED` as a JVM flag. The `run` task's working directory is the repository root, so `main` finds the `.env` file there. To start `MainKt` (`src/main/kotlin/main.kt`) from an IDE instead, set the working directory to the repository root too. Otherwise the `.env` file isn't loaded, the state key is empty, and the boot fails.

On startup, Liquibase applies the migrations and the stream consumers join their groups. Then the server listens on port 8080:

| URL | What's there |
|-----|--------------|
| `http://localhost:8080/` | the htmx UI; sign in through **Login** |
| `http://localhost:8080/swagger-ui.html` | Swagger UI for `schema/api.yaml` |
| `http://localhost:8080/actuator/health/readiness` | readiness, with the `database`, `diskSpace` and `redis` checks |
| `http://localhost:8080/actuator/prometheus` | metrics |

Every API route requires a signed-in user. Without the `access_token` cookie, it answers `401`:

```bash
curl -i http://localhost:8080/api/plants
# HTTP/1.1 401 Unauthorized
# WWW-Authenticate: Bearer
```

## Layout

```
controllers/   HTTP routes: KtorController beans, permission constants, validator interfaces
domain/        services, models, repository interfaces, event publishers and listeners
infra/         Koin modules, ConfigMap, Exposed repositories, OIDC, the Florin HTTP client
libs/          a custom validation constraint
```

The dependency rule is `controllers → domain ← infra`: services depend on repository interfaces such as `UserRepo`, and `infra/persistence` implements them with Exposed. The rule isn't strict. Domain classes use batterypack types directly, `RedisStreamPublisher` and `RedisStreamListener` for events and `ErrorCodeException` for errors, because wrapping them would add code without changing behaviour.

## Wiring

`KtorFrameApplicationServer.kt` is the Ktor module named in `application.yaml`. It hands the profiles to `loadConfig`, registers the Koin application, turns on `@Timed` sampling, trusts the `X-Forwarded-*` headers of one reverse proxy, and serves the static UI and the webjars:

```kotlin
fun Application.configureServer() {
    configureKtorServer { ktorApp, koinApp, profiles ->
        koinApp.modules(
            module {
                single { loadConfig<ConfigMap>(profiles) }
                single { ktorApp }
            }
        )
        koinApp.withConfiguration<KtorFrameApp>()
        enableTimedMethodsSampling(koinApp)

        install(XForwardedHeaders) {
            useLastProxy()
        }
        install(Webjars)

        routing {
            staticResources(remotePath = "/", basePackage = "static")
        }
    }
}
```

With `XForwardedHeaders`, `request.origin` reports the scheme and host the browser used instead of those of the TLS-terminating proxy in front of the application. The auth cookies' `Secure` flag and Ktor's OIDC callback URL are derived from it (see [Behind a reverse proxy](/recipes/oidc-browser-login#behind-a-reverse-proxy)).

`KtorFrameApp.kt` lists the modules:

```kotlin
@KoinApplication(
    modules = [
        KtorBatterypackCoreModule::class,
        KtorFrameModule::class,
        FlorinModule::class,
        KtorBatterypackAuthzModule::class,
        KtorBatterypackDatabaseModule::class,
        KtorBatterypackMetricsModule::class,
        KtorBatterypackRedisModule::class,
        KtorBatterypackRedisStreamsModule::class
    ]
)
object KtorFrameApp
```

`KtorFrameModule` scans `io.github.kperczynski` for `@Singleton` classes and publishes the beans the batterypack modules expect from the application: one props bean per module (`DatabaseProps`, `LiquibaseProps`, `RedisProps`, `KtorProps`, `AuthzProps`), each taken from the `ConfigMap` as described in [Configuration](/core/config#recommended-usage-the-configmap-pattern). It also creates the Exposed `Database`, the OIDC provider, and `LiquibaseMigrations` bound as a `BootstrapCallback`, so migrations run before the server accepts requests (see [Migrations](/data/migrations#when-migrations-run)).

## Persistence

Each table is an Exposed `UIntIdTable` with a DAO entity next to it:

```kotlin
object UserTable : UIntIdTable(name = "users") {
    val name = varchar("name", length = 50)
    val age = integer("age")
}

class UserEntity(id: EntityID<UInt>) : UIntEntity(id) {
    companion object : UIntEntityClass<UserEntity>(UserTable)

    var name by UserTable.name
    var age by UserTable.age
}
```

The repositories open a `suspendTransaction` per method and map entities to domain models before returning, so no entity escapes the transaction:

```kotlin
@Singleton
@Timed
class ExposedUserRepo(private val database: Database) : UserRepo {

    override suspend fun find(id: UInt): User {
        return suspendTransaction(database) {
            val entity = UserEntity.findById(id)
                ?: throw ResourceMissingException(User::class.java, id)
            toUser(entity)
        }
    }
}
```

`ResourceMissingException` becomes a `404` problem detail (see [Exception Handling](/core/exceptions)). `@Timed` records every public method as a timer, which is what `enableTimedMethodsSampling` in the wiring is for (see [Timing repository methods](/observability/metrics#timing-repository-methods)). The plant table stores nested structures, such as care instructions and identifications, in `jsonb` columns.

Liquibase creates the schema from `db/changelog/changelog.xml`, the default path of `LiquibaseProps`, which includes plain SQL files. See [Database](/data/database) and [Migrations](/data/migrations#liquibase).

## Authentication and permissions

Ktor's OIDC plugin handles the browser login against Cognito. After the callback, the access and refresh tokens are stored in `HttpOnly` cookies, and API routes read the access token from the `access_token` cookie. The whole flow is the [OIDC Browser Login](/recipes/oidc-browser-login) recipe.

Every API controller wraps its routes in the same authentication scheme and checks one permission per route:

```kotlin
routing.authenticateWith(authScheme.jwt) {
    delete("/users/{id}") {
        permissionChecker.checkPermission(call.principal, USER_DELETE)
        // ...
    }
}
```

`authScheme.jwt` verifies the token and maps it to a `JwtAuth` with the user's groups from the `cognito:groups` claim. `checkPermission` looks the groups up in `authz.groups` (see [Authorization](/security/authz)). The example defines three groups:

| Group | Can |
|-------|-----|
| `readers` | list and read plants, read wallets and users |
| `editors` | everything readers can, plus create and identify plants, update care tasks, create invoices |
| `admins` | everything editors can, plus top up wallets and create, update and delete users |

A missing or invalid token gives `401`. A valid token without the permission gives `403` with the permission named:

```json
{
  "type": "PERMISSION_DENIED",
  "title": "Forbidden",
  "status": 403,
  "detail": "Permission 'user:delete' denied",
  "instance": "/users/7",
  "permission": "user:delete"
}
```

A token without groups gets `403` on every route, because no group grants it anything.

## The HTTP API

All routes below require the permission in the last column.

**Users.** CRUD over the `users` table. The request body is checked by a generated `@JsonValidator` before it's bound (see [Validation Codegen](/validation/validation-codegen#the-recommended-usage-jsonvalidator-with-jsonbinder)), and the service rejects ages outside 1 to 99 with `422`.

| Method | Path | Response | Permission |
|--------|------|----------|------------|
| POST | `/users` | `201` with the user | `user:create` |
| GET | `/users/{id}` | `200` with the user | `user:read` |
| PUT | `/users/{id}` | `204` | `user:update` |
| DELETE | `/users/{id}` | `204` | `user:delete` |

**Wallets.** A top-up doesn't change the balance in the request. It publishes an event, and a listener applies it (see [Events](#events)).

| Method | Path | Response | Permission |
|--------|------|----------|------------|
| GET | `/api/wallets/{id}` | `200` with the wallet | `wallet:read` |
| POST | `/api/wallets/topup` | `202` with the wallet before the top-up | `wallet:topup` |

The top-up takes a JSON body:

```bash
curl -i -X POST http://localhost:8080/api/wallets/topup \
  --cookie "access_token=eyJ..." \
  -H "Content-Type: application/json" \
  -d '{"walletId": 1, "amount": 25.50}'
# HTTP/1.1 202 Accepted
```

`amount` is required, must be at least `0.01`, and is rounded to two decimal places. `walletId` and `userId` are optional, each between 0 and 4294967295. The generated `WalletApiValidator` checks these rules before the body is bound, and a violation answers `400` with the failed constraints. When `walletId` doesn't exist and `userId` is given, a new wallet with a zero balance and that id is created for the user. When neither id is given, or only an unknown `walletId`, the response is `422`.

**Plants.** Plants are created by identification: the uploaded images, at most three, go to the external Florin service through the [HTTP client](/core/http-client), and the result is stored. Uploads are parsed with [`MultipartParser`](/core/multipart).

| Method | Path | Response | Permission |
|--------|------|----------|------------|
| GET | `/api/plants` | `200` with the listing | `plant:list` |
| GET | `/api/plants/{id}` | `200` with the plant | `plant:read` |
| POST | `/api/plant-identification?tempIdentityId=` | `200` with the stored plant | `plant:identify` |

**Generated API stubs.** `PlantsController` and `CareTaskController` implement interfaces generated from `api.yaml` by the [OpenAPI generator](/core/openapi-generator), to show query and body binding with generated validators. Their responses are fixed: `POST /api/plants` (`plant:create`) echoes the bound body and query, and `POST /api/care-tasks/{taskId}/snooze` (`care-task:snooze`) and `PATCH /api/care-tasks/{taskId}/status` (`care-task:update`) return a made-up task.

**Invoices.** `POST /invoices` (`invoice:create`) validates a large nested document and echoes it. It's the example for polymorphic JSON validation: a contract party is one of five types, selected by its `type` property, and the receiver and producer parties share one `Address` type.

**Auth.** `GET /auth/user-info`, `POST /auth/refresh-auth` and `GET /auth/sign-out` are implemented and described in the [OIDC recipe](/recipes/oidc-browser-login#refresh-and-sign-out). They read the token cookies themselves instead of using the authentication scheme. The other `/auth/*` operations in `api.yaml`, such as `classic-auth` or `register-user-init`, are routed but not implemented. They call Kotlin's `TODO()`, which throws `NotImplementedError`, and the example's `NotImplementedExceptionHandler` turns that into a `501`:

```json
{
  "type": "NOT_IMPLEMENTED",
  "title": "Not Implemented",
  "status": 501,
  "detail": "This operation is not implemented in the example application",
  "instance": "/auth/auth-init"
}
```

A few plant and care-task operations in `api.yaml` have no route at all, such as `DELETE /api/plants/{plantId}`. Their summary in the spec says so.

## Events

The services publish to three streams with [`RedisStreamPublisher`](/redis/redis-streams), and each stream has a listener in `domain/`:

| Stream | Published by | Events |
|--------|--------------|--------|
| `user_events` | `UserService` | `USER_CREATED` on create, `USER_READ` on every read |
| `wallet_events` | `WalletService` | `WALLET_TOPUP_REQUESTED`, `WALLET_BALANCE_CHANGED` |
| `plant_events` | `PlantService` | `PLANT_CREATED` on identification, `PLANT_READ` on every read |

The user and plant listeners only log. The wallet top-up is where the stream does real work:

1. `POST /api/wallets/topup` publishes `WALLET_TOPUP_REQUESTED` with the requested amount and answers `202` with the unchanged wallet.
2. `WalletEventsListener` receives the event and adds the amount to the balance in the database.
3. It publishes `WALLET_BALANCE_CHANGED`, whose `amount` is the new balance, not the top-up.

The balance therefore changes a few milliseconds after the response. A client that reads the wallet right after `202` can still see the old balance. If the instance stops between steps 1 and 2, the event isn't lost: it stays in the stream, and an event that was already delivered is reclaimed by another instance after about a minute (see [delivery guarantees](/redis/redis-streams#delivery-guarantees)).

All three listeners join the `ktor-example` consumer group, set in `application.yaml` with `redis.streams.fetcher.consumerGroup`. Every instance joins the same group, so each event is handled by one instance only (see [consumer groups](/redis/redis-streams#consumer-groups)).

## Browser UI

`src/main/resources/static` holds a small htmx UI: plants, plant identification with image upload, wallets, users, and a signed-in page with the user's info and a token refresh button. The pages call the same JSON API as everything else, with the cookie the browser already has. The [htmx UI](/recipes/htmx-ui) recipe builds the same setup step by step.

**API docs** in the navigation opens `swagger-ui.html`, which renders `schema/api.yaml` with the Swagger UI webjar. See the [Swagger UI](/recipes/swagger-ui) recipe. The spec declares its authentication as `CookieAuth`, the `access_token` cookie, because that's where the API reads the token from. "Try it out" therefore runs as whoever is signed in in that browser.

## Integration tests

```bash
./gradlew :ktor-batterypack-example:test
```

The tests extend `KtorBatteriesIT`. Its companion object starts a `PostgresTestContainer` and a `RedisTestContainer` once per JVM, sets their URLs and credentials as `config.override.` system properties, and boots the application with the `test` profile (see [Database Testing](/data/database-testing) and [Redis Testing](/redis/redis-testing)).

No test talks to Cognito. `application-test.yaml` sets the issuer to `https://idp.test`, and the test module creates RSA keys for that issuer with Ktor's `OpenIdTestKeys`:

```kotlin
@Singleton
fun openIdTestKeys(props: OidcProps): OpenIdTestKeys {
    return OpenIdTestKeys.rsa(issuer = props.issuer, audience = props.audience.first())
}
```

`TestOidcProviderCustomizer` replaces the provider's discovery metadata and its key set with these keys. The provider then verifies tokens without any network call, and a test signs a token for the groups it needs:

```kotlin
val response = httpClient.delete("/users/${user.id}") {
    cookie(ACCESS_TOKEN_COOKIE, accessToken(READERS))
}

assertThat(response.status).isEqualTo(HttpStatusCode.Forbidden)
```

`accessToken(vararg groups)` puts the groups into the `cognito:groups` claim. `AuthorizationIT` also covers an expired token and a token signed with a foreign key, both `401`. The [OIDC recipe](/recipes/oidc-browser-login#testing-without-the-provider) explains the customizer.

Event assertions use collectors in the `test` consumer group, such as `WalletEventsMessageCollector`. They receive a copy of every event while the production listeners keep handling them, so the wallet tests see both events of a top-up and then check the balance in the database.

The test application differs from the real one in two ways: its module, `TestKtorFrameAppModule`, also includes `TestRedisModule`, and the `configureKtorServer` lambda in `KtorBatteriesIT` only registers Koin. It doesn't call `enableTimedMethodsSampling`, install `XForwardedHeaders` or serve the static UI. `SwaggerUiPageTest` serves the static files on its own and checks that every webjar asset the Swagger UI page references resolves.

## Building the image

```bash
./gradlew :ktor-batterypack-example:build
cd ktor-batterypack-example
docker build -t ktor-batterypack:latest .
```

`build` runs the integration tests too, so it needs Docker. It also produces `build/docker-dist` (see [Docker Distribution](/gradle-plugin/docker-dist)), which the committed `Dockerfile` copies. That `Dockerfile` was generated by `bootstrapDockerfile`; running the task again overwrites it (see [Bootstrap Docker Files](/gradle-plugin/bootstrap-docker-files)).

The `ktor-batterypack` service in `docker-compose.yml` runs this image with the `docker` profile on port 18080, with a 256 MB memory limit, after the `postgres` and `redis` services. `application-docker.yaml` points the database and Redis at the Compose service names. The service passes `COGNITO_CLIENT_SECRET` and `OIDC_STATE_ENCRYPTION_KEY` through from your shell, or from the `.env` file next to `docker-compose.yml`. Without them, both are empty, and the boot fails on the empty state key.

## Security notes

- **The committed secrets are development values.** `application.yaml` holds the local database password, and `application-test.yaml` holds a state encryption key and a client secret for tests. None of them may reach a deployed environment. Production secrets belong in environment variables, as the OIDC secrets already are.
- **Keep `.env` out of version control.** It holds the Cognito client secret, and `main` loads it from the working directory without complaint.
- **Sign-out is a `GET`.** The access token travels in a `SameSite=Lax` cookie, which browsers send on top-level `GET` navigations from other sites, so a link on another site can sign a user out. That's an annoyance, not a data change. Every route that changes data, including the wallet top-up and the token refresh, takes `POST`, `PUT`, `PATCH` or `DELETE`, and Lax cookies don't go with those cross-site.
- **`XForwardedHeaders` trusts whoever sends the headers.** Behind exactly one proxy that sets them, that's correct. If clients can reach the application directly, they can claim any scheme and host, and the logged client address becomes whatever they put in `X-Forwarded-For`. Keep the port reachable only through the proxy (see [Behind a reverse proxy](/recipes/oidc-browser-login#behind-a-reverse-proxy)).
- **The htmx UI loads htmx and Mustache from unpkg.** Both are pinned to one version with an `integrity` hash, so a changed file is refused by the browser instead of running on your origin. The UI then stops working until you update the hash. Swagger UI comes from the webjar. See the [htmx UI security notes](/recipes/htmx-ui#security-notes).
- See also the security notes in [Authorization](/security/authz#security-notes), [OIDC Browser Login](/recipes/oidc-browser-login#security-notes) and [Metrics](/observability/metrics#security-notes).

## See also

- [Get Started](/introduction/get-started): a new application from scratch
- [OIDC Browser Login](/recipes/oidc-browser-login): the example's login flow
- [Authorization](/security/authz): groups, permissions and `PermissionChecker`
- [htmx UI](/recipes/htmx-ui) and [Swagger UI](/recipes/swagger-ui): the example's browser pages
- [Redis Streams](/redis/redis-streams): publishers, listeners and consumer groups
