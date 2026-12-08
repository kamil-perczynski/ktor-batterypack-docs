# Modules at a Glance

This page is the map of the pack: every battery, what it gives you, and when to reach for it. It stays a map. Each module has a manual of its own, linked from every entry.

[Core](/core/) is the only required battery. Everything else is optional and grouped by concern below. Every battery is a separate artifact, so adding one is a Gradle dependency plus a Koin module in your `@KoinApplication` ([How it Works](/introduction/how-it-works) shows the mechanics).

## The required base

### `ktor-batterypack-core`

Bootstraps the server. One call, `configureKtorServer`, resolves the configuration profiles and starts the Koin container. Core's own beans then install Jackson content negotiation, global exception handling and routing, mount the liveness and readiness endpoints, and register your route controllers. The installs are done by three built-in [`KtorPlugin`](/core/ktor-plugins) beans, not by inline code, so other batteries and your own code add server behaviour the same way.

Core also defines the extension points every other battery plugs into: `KtorPlugin`, `KtorController`, `KtorExceptionHandler`, `ReadinessCheck`, the [lifecycle callbacks](/core/lifecycle), and `KtorHttpClientFactory` for outgoing calls.

[Core manual →](/core/)

## Build tooling

### `ktor-batterypack-gradle-plugin`

Three Gradle tasks: `dockerDist` produces a Docker distribution with separate `app` and `lib` layers, while `bootstrapDockerfile` and `bootstrapDockerignore` write production-ready Docker files. The plugin also applies KSP and, when you name your root configuration class, generates a schema of it for completion in `application.yaml`. It never talks to a Docker daemon. It prepares what `docker build` needs, and running the build stays your job.

[Gradle Plugin manual →](/gradle-plugin/)

## Data

### `ktor-batterypack-database`

A HikariCP-backed `DataSource` bean with typed `DatabaseProps` configuration, pool cleanup on shutdown, a database readiness check, and Hikari metrics through Micrometer. Designed for Exposed and PostgreSQL.

The same jar has two opt-in additions. Each needs a library you add yourself, because the battery doesn't bring it:

- **schema migrations at startup** with Flyway or Liquibase, run before the server takes its first request. See [Migrations](/data/migrations).
- **IAM authentication on Amazon RDS** through `RdsHikariCredentialsProvider`, which replaces the database password with short-lived tokens. See [RDS IAM Authentication](/data/rds-iam).

[Database manual →](/data/database)

### `ktor-batterypack-database-testing`

`PostgresTestContainer`, a Testcontainers PostgreSQL (`postgres:17-alpine` by default) for integration tests, with the JDBC URL and credentials ready to wire into your configuration.

[Database Testing manual →](/data/database-testing)

## Security

### `ktor-batterypack-authz`

Permission checks for routes. It reads the caller's id and groups from a verified JWT, maps groups to permissions in YAML, and answers a denied permission with a `403 Forbidden` problem detail. It doesn't authenticate anyone: verifying the token is the job of Ktor's authentication plugin, and the module works on the principal that plugin produced.

The module isn't in the version catalog in 0.0.14-alpha. The manual shows how to add it by coordinates.

[Authorization manual →](/security/authz)

## Redis

### `ktor-batterypack-redis`

One jar with two Koin modules. `KtorBatterypackRedisModule` gives you a Lettuce `RedisClient` with Micrometer command latency metrics, a shared connection bean, and a readiness check. `KtorBatterypackRedisStreamsModule`, in the `io.github.ktor_batterypack.redis_stream` package, adds the streams toolkit on top: publishing, declarative listeners, consumer groups, crash recovery, and consumer metrics. List one of the two, not both.

It wraps neither pub/sub nor caching. For plain `GET`/`SET`, locks, or `SUBSCRIBE`/`PUBLISH`, inject the connection and use Lettuce directly.

[Redis manual →](/redis/)

### `ktor-batterypack-redis-testing`

A Testcontainers Redis and `MsgCapturingRedisListener`, a listener that records every message on a stream. Put a test listener in its own consumer group, `TEST_CONSUMER_GROUP`, and it receives a copy of every message while your production listeners keep handling them. Nothing is mocked. For unit tests without Redis, call your listeners' `onMessage` directly.

[Redis Testing manual →](/redis/redis-testing)

## Observability

### `ktor-batterypack-metrics`

A `PrometheusMeterRegistry` bound as `MeterRegistry`, a `MetricsController` serving `/actuator/prometheus`, and Ktor server timings per route. It also times your outgoing calls: its `HttpClientMetricsPlugin` is installed into every client built by core's [`KtorHttpClientFactory`](/core/http-client#client-metrics). And it [times the methods](/observability/metrics#timing-repository-methods) of beans annotated with Micrometer's `@Timed`, once you call `enableTimedMethodsSampling` in the composition root.

Other batteries feed the same registry, so Hikari pool metrics and Redis command latencies land in the same scrape output. The database and Redis batteries need this module in the container.

[Metrics manual →](/observability/metrics)

## Validation

### `ktor-batterypack-validation`

Runtime validation utilities: `ValidationResult<T>`, `ValidationException`, a `Constraints` helper object (`NotBlank`, `Size`, `Min`, `Max`, `Email`, `Past`, `Future`, …), and structured error models that map onto RFC 7807 responses. Usable on its own.

[Validation manual →](/validation/validation)

### `ktor-batterypack-validation-ksp` + `ktor-batterypack-annotations`

The KSP code generator. Annotate a DTO with `@Validator` or `@JsonValidator`, from the small `annotations` module, and the compiler writes the validator for you. This is the recommended pipeline for request and response DTOs.

[Validation Codegen manual →](/validation/validation-codegen)

## The reference application

### `ktor-batterypack-example`

Not a library but the monorepo's example backend: all batteries combined in a ports & adapters structure, Exposed persistence, Redis-backed domain events, permission-checked routes with an OIDC browser login, and integration tests that start PostgreSQL and Redis once per JVM. Read it when you want to see everything wired together. Three recipes walk through parts of it: [OIDC Browser Login](/recipes/oidc-browser-login), [Swagger UI](/recipes/swagger-ui) and [htmx UI](/recipes/htmx-ui).

[Example Application →](/example/)

## Which battery do I need?

| When you need… | Reach for |
|----------------|-----------|
| HTTP, JSON, uniform errors, health probes | [core](/core/), always |
| PostgreSQL persistence with pooling and readiness | [database](/data/database) |
| Schema migrations at startup | [database](/data/migrations) + Flyway or Liquibase |
| A database login without a password on RDS | [database](/data/rds-iam) + the AWS SDK's RDS module |
| Permission checks on routes | [authz](/security/authz) + Ktor's authentication |
| Events between domains or services | [redis streams](/redis/redis-streams) |
| Caching, locks, pub/sub | [redis](/redis/) client, Lettuce directly |
| Prometheus metrics, including outgoing HTTP calls | [metrics](/observability/metrics) |
| Declarative request validation | [validation](/validation/validation) + [validation-ksp](/validation/validation-codegen) |
| Docker packaging with cheap rebuilds | [gradle-plugin](/gradle-plugin/) |
| Integration tests against real PostgreSQL / Redis | [database-testing](/data/database-testing) / [redis-testing](/redis/redis-testing) |
