# Database Testing

`ktor-batterypack-database-testing` provides `PostgresTestContainer`, a Testcontainers PostgreSQL container for integration tests. Your tests run against a real PostgreSQL, the same database as production, started and thrown away by the test run.

It makes three things easy:

- **a real database without setup**: one constructor call starts PostgreSQL in Docker, with no local installation and no shared test server,
- **the production schema**: the application under test runs its [migrations](/data/migrations) during bootstrap, so the container gets exactly the schema your code expects,
- **pointing the application at it**: the container's JDBC URL goes into the configuration through a system property, with no test-only YAML.

It's a thin wrapper around Testcontainers' `GenericContainer`, preconfigured for PostgreSQL and waiting until the database accepts connections. For other databases, use the matching Testcontainers module directly. The configuration technique below works the same way.

What it deliberately doesn't do: clean data between tests (every test sees what earlier tests wrote), or start the application for you. The example application's integration test base, shown below, does that.

Running the tests requires a Docker daemon that Testcontainers can reach.

## Dependency

```kotlin
dependencies {
    testImplementation(batterypackLibs.ktor.batterypack.database.testing)
}
```

The module brings Testcontainers and `ktor-batterypack-database` with it.

## `PostgresTestContainer`

Create and start the container:

```kotlin
import io.github.ktor_batterypack.database.testing.PostgresTestContainer

val postgres = PostgresTestContainer().apply { start() }

postgres.jdbcUrl  // jdbc:postgresql://localhost:54321/ktordb, with a random mapped port
```

`start()` blocks until PostgreSQL has logged `database system is ready to accept connections` twice: once for its initialization run and once for the real server. It waits at most 60 seconds, then fails the test. The first run is slower because Docker pulls the image.

### Default settings

| Property | Default |
|----------|---------|
| Image | `postgres:17-alpine` |
| Database | `ktordb` |
| Username | `ktor` |
| Password | `ktorpassword` |

The defaults match the database settings in the example application's `application.yaml`.

### Customizing

Match the image to the PostgreSQL version you run in production. Otherwise the tests can pass on features production doesn't support:

```kotlin
val postgres = PostgresTestContainer(
    image = "postgres:16-alpine",
    database = "testdb",
    username = "test",
    password = "test"
).apply { start() }
```

## Pointing the application at the container

The container picks a random host port when it starts, so its JDBC URL can't live in a YAML file. It doesn't exist before the container runs. Set it as a system property instead. `loadConfig` reads system properties with the `config.override.` prefix and ranks them above every YAML file (see [Configuration](/core/config#overriding-config-in-tests)):

```kotlin
System.setProperty("config.override.database.url", postgres.jdbcUrl)
System.setProperty("config.override.database.user", postgres.username)
System.setProperty("config.override.database.password", postgres.password)
```

The keys follow the `DatabaseProps` property names: `database.url`, `database.user` and `database.password`. A key that doesn't match a property, such as `database.username`, is ignored without an error, and the application connects with whatever the YAML says.

Set the properties before the application boots. `loadConfig` reads them once, at startup. If you skip them, the application under test connects to the committed default, `localhost:5432`. That's either nothing, or a leftover local database that makes tests pass for the wrong reason.

## Typical test setup

Start the container once per JVM and share it across test classes. A PostgreSQL container takes a few seconds to start, and per-class containers multiply that by the number of test classes.

The example application's base class, `KtorBatteriesIT`, does it in a companion object. The container starts, its URL goes into the configuration, and then the application boots with the `test` profile:

```kotlin
open class KtorBatteriesIT {

    companion object {
        private val postgres = PostgresTestContainer()

        internal var application: Application

        init {
            postgres.start()

            System.setProperty("config.override.database.url", postgres.jdbcUrl)
            System.setProperty("config.override.database.user", postgres.username)
            System.setProperty("config.override.database.password", postgres.password)

            val builder = ApplicationTestBuilder()
            builder.environment { config = MapApplicationConfig("app.profiles" to "test") }  // (1)
            builder.application {
                configureKtorServer { ktorApp, koinApp, profiles ->
                    koinApp.modules(
                        module {
                            single { ktorApp }
                            single { loadConfig<ConfigMap>(profiles) }
                        }
                    )
                    koinApp.withConfiguration<TestKtorFrameApp>()
                }
            }

            application = builder.application
            runBlocking { builder.startApplication() }  // (2)
        }
    }
}
```

1. An explicit profile, so a developer's uncommitted `application-local.yaml` can't leak into the test run.
2. Booting runs the bootstrap callbacks, including the migrations. When `startApplication()` returns, the schema is in place.

Test classes extend `KtorBatteriesIT` and share one container and one application. Data written by one test is visible to the next, so give each test its own rows, for example with a random email or a fresh UUID, instead of relying on an empty table.

## Security notes

- **The default credentials are public.** `ktor`/`ktorpassword` are fine for a throwaway container on a CI runner. Never reuse them for a database that outlives the test run.
- **System properties leak into the whole JVM.** The `config.override.*` properties stay set for every test in the same JVM, including tests that boot a different configuration. Use them only for values that are the same for the whole run, like the container's URL.
