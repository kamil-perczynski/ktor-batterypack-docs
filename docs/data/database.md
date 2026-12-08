# Database

`ktor-batterypack-database` gives your application a pooled JDBC `DataSource`: a HikariCP pool configured from typed props, closed on shutdown, watched by a readiness check, and reported in Micrometer.

It makes these things easy:

- **one pool, configured in YAML**: size, timeouts, isolation level and driver properties come from `DatabaseProps`, with defaults that work for a small service,
- **lifecycle for free**: the pool closes on shutdown, and a `ReadinessCheck` takes the instance out of rotation when the database stops answering,
- **pool metrics**: Hikari reports active, idle and pending connections to the container's `MeterRegistry`,
- **password-less AWS RDS**: IAM authentication replaces the static password with short-lived tokens,
- **schema migrations** with Flyway or Liquibase, covered on [their own page](/data/migrations).

The battery is a connection pool, not a data-access layer. It's built for [Exposed](https://www.jetbrains.com/exposed/) and the [example application](/example/) uses Exposed throughout, but the `DataSource` is a plain JDBC one, so jOOQ, Spring JDBC or raw JDBC work just as well.

What it deliberately doesn't do: multiple databases (one `DataSource` per container), reactive drivers (R2DBC isn't supported), or read/write splitting.

## Dependency

```kotlin
dependencies {
    implementation(batterypackLibs.ktor.batterypack.database)
    implementation(batterypackLibs.postgresql)       // or your database's JDBC driver
    implementation(batterypackLibs.exposed.jdbc)     // when you use Exposed
}
```

The battery depends on `ktor-batterypack-metrics`, because the pool reports to a `MeterRegistry`. List both modules in your `@KoinApplication`:

```kotlin
@KoinApplication(
    modules = [
        KtorBatterypackCoreModule::class,
        KtorBatterypackMetricsModule::class,
        KtorBatterypackDatabaseModule::class,
        MyAppModule::class
    ]
)
object MyApp
```

Without `KtorBatterypackMetricsModule`, Koin can't resolve the `MeterRegistry` the pool needs, and the boot aborts.

## The simplest working usage

Add `DatabaseProps` to your configuration root and publish it from your module:

```kotlin
data class ConfigMap(
    val database: DatabaseProps = DatabaseProps(),
    // ...
)

@Module
@ComponentScan("com.example")
@Configuration
class MyAppModule {

    @Singleton
    fun databaseProps(configMap: ConfigMap): DatabaseProps = configMap.database
}
```

Point it at your database:

```yaml
database:
  url: jdbc:postgresql://localhost:5432/ktordb
  user: ktor
  password: ktorpassword
```

That's enough to inject a `javax.sql.DataSource` anywhere:

```kotlin
@Singleton
class UserCounter(private val dataSource: DataSource) {

    fun count(): Long = dataSource.connection.use { conn ->
        conn.prepareStatement("SELECT count(*) FROM users").use { stmt ->
            stmt.executeQuery().use { rs -> rs.next(); rs.getLong(1) }
        }
    }
}
```

At startup, the battery logs the URL and the pool size:

```
INFO  KtorBatterypackDatabaseModule - Connected to database at jdbc:postgresql://localhost:5432/ktordb with pool size: 2
```

`driver` defaults to `org.postgresql.Driver`. For another database, set `driver` and add that driver's dependency.

## Using Exposed

Publish an Exposed `Database` bound to the pool, the way the example application does:

```kotlin
import org.jetbrains.exposed.v1.jdbc.Database

@Singleton
fun database(dataSource: DataSource): Database = Database.connect(dataSource)
```

Inject the `Database` into repositories and pass it to every transaction explicitly:

```kotlin
import org.jetbrains.exposed.v1.jdbc.Database
import org.jetbrains.exposed.v1.jdbc.transactions.suspendTransaction

@Singleton
class ExposedUserRepo(private val database: Database) : UserRepo {

    override suspend fun find(id: UInt): User {
        return suspendTransaction(database) {
            val entity = UserEntity.findById(id)
                ?: throw ResourceMissingException(User::class.java, id)  // answered with 404
            toUser(entity)
        }
    }
}
```

Passing `database` explicitly matters because the bean is lazy. `Database.connect` runs only when something injects the `Database`. A `transaction { }` without an argument relies on Exposed's global default instead, and fails with `Please call Database.connect() before using this code` if no bean has asked for the `Database` yet.

The example uses Exposed 1.5 with the DAO API (`UserEntity`) and `suspendTransaction`. Timing repository methods with `@Timed` is covered in [Metrics](/observability/metrics).

## Creating the schema

Create and change tables with [migrations](/data/migrations). Flyway or Liquibase runs during bootstrap, before any `InitCallback`, so the schema is in place before code reads from it.

Exposed's `SchemaUtils.create` in a callback works for a prototype, but it can only create missing tables. It never changes or drops a column, so it stops working as soon as the schema evolves on a database that already holds data.

## Configuration that matters

`DatabaseProps` maps to HikariCP's settings. The defaults suit a small service with a handful of concurrent requests:

| Property | Default | Meaning |
|----------|---------|---------|
| `poolSize` | `2` | maximum connections in the pool |
| `minimumIdle` | same as `poolSize` | idle connections kept open; the default keeps the pool fixed-size |
| `connectionTimeoutMs` | `30000` (30 seconds) | how long a caller waits for a free connection before failing |
| `maxLifetimeMs` | `1800000` (30 minutes) | a connection is retired after this, even if healthy |
| `idleTimeoutMs` | `600000` (10 minutes) | idle connections above `minimumIdle` are closed after this |
| `transactionIsolation` | `TRANSACTION_REPEATABLE_READ` | isolation level for every connection |
| `leakDetectionThresholdMs` | `0` (off) | logs a warning with a stack trace when a connection is held longer than this |

**The pool size is small on purpose, and it's the setting you'll change first.** With two connections, a third concurrent transaction waits. If no connection frees up within `connectionTimeoutMs`, it fails with `SQLTransientConnectionException: Connection is not available, request timed out after 30000ms`. Size the pool for the number of transactions you run in parallel, not for the number of requests, and keep the total across all replicas below the database's `max_connections`.

**`REPEATABLE_READ` is stricter than PostgreSQL's own default** (`READ COMMITTED`). Under it, PostgreSQL can abort a transaction with `could not serialize access due to concurrent update` when two transactions update the same row. Retry such transactions, or set `transactionIsolation: TRANSACTION_READ_COMMITTED` if your code doesn't rely on repeatable reads.

`dataSourceProperties` passes driver-specific settings through unchanged:

```yaml
database:
  dataSourceProperties:
    ApplicationName: invoice-service   # shows up in pg_stat_activity
    reWriteBatchedInserts: "true"
```

The remaining properties (`autoCommit`, `validationTimeoutMs`, `keepaliveTimeMs`, `poolName`) behave as described in the [HikariCP documentation](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby). Changing them is rarely necessary.

## AWS RDS IAM authentication

With RDS IAM authentication, the database accepts a short-lived token signed with AWS credentials instead of a password. Nothing secret sits in your configuration, and access is granted through IAM policies.

The battery picks up any `HikariCredentialsProvider` bean and hands it to the pool. `RdsHikariCredentialsProvider` generates a fresh token for every new connection. Add the AWS SDK's RDS module, which the battery declares as optional:

```kotlin
implementation(batterypackLibs.aws.rds)
```

Then publish the provider:

```kotlin
import com.zaxxer.hikari.HikariCredentialsProvider
import io.github.ktor_batterypack.database.RdsHikariCredentialsProvider
import software.amazon.awssdk.auth.credentials.DefaultCredentialsProvider
import software.amazon.awssdk.regions.Region

@Singleton(binds = [HikariCredentialsProvider::class])
fun rdsCredentials(props: DatabaseProps): RdsHikariCredentialsProvider {
    val (host, port) = RdsHikariCredentialsProvider.extractHostAndPort(props.url)
    return RdsHikariCredentialsProvider(
        hostname = host,
        port = port,
        username = props.user,
        region = Region.EU_CENTRAL_1,
        credentialsProvider = DefaultCredentialsProvider.builder().build()
    )
}
```

The token replaces `password`, which can stay empty. A token is valid for 15 minutes, and Hikari asks for a new one only when it opens a connection. So set `maxLifetimeMs` below the token lifetime:

```yaml
database:
  url: jdbc:postgresql://orders.abc123.eu-central-1.rds.amazonaws.com:5432/orders
  user: orders_app
  maxLifetimeMs: 840000   # 14 minutes, below the 15-minute token lifetime
```

With the default of 30 minutes, connections outlive their token. That doesn't break open connections, but it means the pool keeps connections authenticated by expired credentials. IAM authentication also requires TLS on the connection. Add `sslmode=require` (or stricter) to the JDBC URL.

## Readiness check

The battery registers `DatabaseReadinessCheck`, which runs `SELECT 1` on a pooled connection for every readiness probe. When the query fails, the check reports `DOWN`, logs `Database health check failed` with the cause, and `/actuator/health/readiness` answers `503`. See [Health](/core/health).

A probe waits for a free connection like any other caller. With a pool that is fully busy, the probe can take up to `connectionTimeoutMs`, which is 30 seconds by default. That's longer than most orchestrators' probe timeout, so an overloaded pool shows up as a failing readiness probe.

## Shutdown

The pool is closed on shutdown through an `AutoCloseable` bean, like every other resource (see [Lifecycle](/core/lifecycle)). Open connections are closed and returned to the database.

## Security notes

- **The JDBC URL is logged at startup.** Keep credentials out of the URL (`?password=...`) and in `password`, or use IAM authentication. Otherwise they end up in every log aggregator that receives your startup logs.
- **Use TLS outside a private network.** Without `sslmode=require` (or `verify-full`, which also checks the server's certificate), PostgreSQL connections carry queries and results in cleartext.
- **Don't commit the password.** Set `DATABASE_PASSWORD` as an environment variable instead (see [Configuration](/core/config#security-notes)).
- **Leak detection logs stack traces, not data.** `leakDetectionThresholdMs` is safe to enable in production. It logs where a connection was taken, which helps find a missing `use { }`.
