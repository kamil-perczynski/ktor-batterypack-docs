# Migrations

`ktor-batterypack-database` can migrate your database schema at startup, with either Flyway or Liquibase. Both integrations are `BootstrapCallback`s: they run once while the application is being set up, before any `InitCallback` and before the server takes its first request.

It makes three things easy:

- **schema and code in lockstep**: the schema a build expects is applied by that build, so you never deploy code against tables that don't exist yet,
- **a fresh database per test run**: a Testcontainers database gets the full schema when the application under test boots, with no setup script (see [Database Testing](/data/database-testing)),
- **a choice of tool**: Flyway for plain versioned SQL files, Liquibase for changelogs with contexts and labels.

The migrations use the pooled `DataSource` from the [Database](/data/database) battery. They don't replace Exposed's `SchemaUtils.create`, which creates tables from your table objects and is fine for a prototype. It can't change an existing schema, though, so it stops working the first time a column changes on a database that holds data.

What the integrations deliberately don't do: undo or rollback (both tools apply forward only here), migrate with a separate database user (they use the application's pool), or run without you opting in. Neither class is a bean until you publish it.

## Choosing a tool

Both integrations behave the same during startup. Pick by how you want to write migrations:

| | Flyway | Liquibase |
|-|--------|-----------|
| Migration format | versioned SQL files, `V1__create_users.sql` | changelog in XML, YAML, JSON or SQL, listing changesets |
| Selecting a subset | `target` version | `contexts` and `labels` |
| Default location | `classpath:db/migration` | `db/changelog/changelog.xml` |
| Tracking table | `flyway_schema_history` | `DATABASECHANGELOG` |

The [example application](/example/) uses Liquibase with an XML changelog that includes plain SQL files. That combines Liquibase's changelog with migrations you can read as SQL.

Use one tool per database. Two tools tracking the same schema each think they own it, and neither knows what the other has applied.

## Dependency

Both libraries are optional dependencies of `ktor-batterypack-database`, so you add the one you use. For Flyway with PostgreSQL:

```kotlin
dependencies {
    implementation(batterypackLibs.ktor.batterypack.database)
    implementation(batterypackLibs.flyway.core)
    implementation("org.flywaydb:flyway-database-postgresql:13.7.0")
}
```

Since Flyway 10, support for each database ships as a separate module. Without `flyway-database-postgresql`, the boot fails with `Unsupported Database: PostgreSQL`.

For Liquibase:

```kotlin
dependencies {
    implementation(batterypackLibs.ktor.batterypack.database)
    implementation(batterypackLibs.liquibase.core)
    runtimeOnly(batterypackLibs.liquibase.slf4j)  // routes Liquibase's own logging to SLF4J
}
```

Without the dependency on the classpath, the migration class can't be loaded, and the boot fails with a `NoClassDefFoundError` as soon as Koin creates the bean.

## Flyway

Put versioned SQL files in `src/main/resources/db/migration`:

```sql
-- src/main/resources/db/migration/V1__create_users.sql
CREATE TABLE users (
    id    BIGSERIAL PRIMARY KEY,
    name  VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

Add `FlywayProps` to your configuration root, next to `DatabaseProps`:

```kotlin
data class ConfigMap(
    val database: DatabaseProps = DatabaseProps(),
    val flyway: FlywayProps = FlywayProps(),
    // ...
)
```

Then publish the props and the migrations from your module:

```kotlin
import io.github.ktor_batterypack.core.di.BootstrapCallback
import io.github.ktor_batterypack.database.flyway.FlywayMigrations
import io.github.ktor_batterypack.database.flyway.FlywayProps
import org.koin.core.annotation.Singleton
import javax.sql.DataSource

@Singleton
fun flywayProps(configMap: ConfigMap): FlywayProps = configMap.flyway

@Singleton(binds = [BootstrapCallback::class])
fun flywayMigrations(props: FlywayProps, dataSource: DataSource): FlywayMigrations =
    FlywayMigrations(props, dataSource)
```

`binds = [BootstrapCallback::class]` is what makes the migrations run. Without it, the bean is registered only as `FlywayMigrations`, it never appears in the list of bootstrap callbacks, and the schema is silently never migrated. The first query then fails with `relation "users" does not exist`.

With the defaults, no YAML is needed. Flyway applies every pending file from `classpath:db/migration`, in version order, and records each one in `flyway_schema_history`. A file that was already applied is skipped on the next start. A file that was edited *after* it was applied fails validation, and the boot aborts. Add a new version instead of editing an old one.

## Liquibase

Liquibase reads a changelog, by default `db/changelog/changelog.xml` on the classpath. The example application's changelog includes one SQL file per change:

```xml
<!-- src/main/resources/db/changelog/changelog.xml -->
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
        http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd">

    <include file="./sql/001-create-plants.sql" relativeToChangelogFile="true"/>
    <include file="./sql/002-create-users.sql" relativeToChangelogFile="true"/>
    <include file="./sql/003-create-wallets.sql" relativeToChangelogFile="true"/>

</databaseChangeLog>
```

The wiring mirrors Flyway's, with `LiquibaseProps` in the configuration root:

```kotlin
import io.github.ktor_batterypack.core.di.BootstrapCallback
import io.github.ktor_batterypack.database.liquibase.LiquibaseMigrations
import io.github.ktor_batterypack.database.liquibase.LiquibaseProps
import org.koin.core.annotation.Singleton
import javax.sql.DataSource

@Singleton
fun liquibaseProps(configMap: ConfigMap): LiquibaseProps = configMap.liquibase

@Singleton(binds = [BootstrapCallback::class])
fun liquibaseMigrations(props: LiquibaseProps, dataSource: DataSource): LiquibaseMigrations =
    LiquibaseMigrations(props, dataSource)
```

The same consequence applies: without `binds = [BootstrapCallback::class]`, nothing runs.

At startup, the integration validates the changelog, applies every pending changeset and logs a summary:

```
INFO  LiquibaseMigrations - Running Liquibase migrations from changelog: db/changelog/changelog.xml
```

**Contexts and labels select changesets.** Both are empty by default, and with no context or label given, Liquibase runs *every* changeset, including those marked `context:test`. Set them per profile when some changesets must not reach production:

```yaml
# application-prod.yaml
liquibase:
  contexts: prod
```

With `contexts: prod`, a changeset marked `context:test` (seed data, for example) is skipped, and changesets without a context still run.

## When migrations run

Migrations are bootstrap callbacks, so they run at a fixed point in the startup sequence:

```
server boot
 ├─ your configureKtorServer lambda runs
 ├─ BootstrapCallbacks run ──► migrations apply, Ktor plugins install
 ├─ InitCallbacks run ───────► cache warmers, stream consumers
 └─ server accepts requests
```

Two guarantees follow. Every `InitCallback` sees the migrated schema, so a cache warmer that reads a table can rely on it. And no request reaches a half-migrated database, because the server binds its port only after bootstrap.

The order among bootstrap callbacks isn't a contract (see [Lifecycle](/core/lifecycle#ordering)). Code that reads migrated tables belongs in an `InitCallback`, not in another `BootstrapCallback`.

A failing migration aborts the boot. The tool's own exception propagates unchanged, the server never binds its port, and the orchestrator sees a crashing container. Both tools run each migration in a transaction where the database supports transactional DDL, as PostgreSQL does. A failed migration therefore leaves the schema at the last successful version, not halfway through the failed one.

### Several replicas starting at once

Every replica runs the migrations when it starts. Both tools take a database lock first, so concurrent starts take turns instead of applying the same change twice. The replicas that wait find nothing left to do.

The cost is on the Liquibase side. Its lock is a row in `DATABASECHANGELOGLOCK`. If a replica is killed while holding it, the row stays locked, and every following start waits five minutes for the lock and then fails. Release it with Liquibase's `releaseLocks` command, or with `UPDATE databasechangeloglock SET locked = false`, after checking that no migration is still running. Flyway on PostgreSQL uses a session-level advisory lock, which the database releases when the connection drops.

## Configuration that matters

Most applications run with the defaults. The options that change behaviour:

| Flyway (`flyway.*`) | Default | Effect |
|---------------------|---------|--------|
| `locations` | `classpath:db/migration` | comma-separated script locations; `filesystem:` prefixes work too |
| `target` | none (latest) | stops at this version; later files stay pending |
| `defaultSchema` / `schemas` | none (the connection's schema) | schema for the history table / comma-separated schemas Flyway manages |
| `placeholders` | empty | `${name}` replacements inside scripts |
| `cleanBeforeMigrate` | `false` | **drops every object in the managed schemas before migrating** |

| Liquibase (`liquibase.*`) | Default | Effect |
|---------------------------|---------|--------|
| `changeLogPath` | `db/changelog/changelog.xml` | classpath location of the root changelog |
| `contexts` / `labels` | empty (run everything) | changeset selection |
| `defaultSchemaName` / `liquibaseSchemaName` | none | schema for your objects / for the tracking tables |
| `parameters` | empty | `${name}` changelog parameters |
| `dropFirst` | `false` | **drops every database object before migrating** |

The remaining options rename the tracking tables. We won't cover them here; see `FlywayProps` and `LiquibaseProps`.

## Security notes

- **The application's database user needs DDL rights.** Migrations run through the application's own pool, so the user in `database.user` must be able to create and alter tables. A SQL injection anywhere in the application then has the same rights. If that's not acceptable, run the migrations from a separate job with a dedicated user, and don't publish the migrations bean in the application.
- **`cleanBeforeMigrate` and `dropFirst` delete all data.** Both default to `false`. Anyone who can set an environment variable or add a profile file for a production instance can turn them on, and the next restart wipes the database. Never set them in a committed profile that production could load, and prefer a fresh Testcontainers database over either option in tests.
- **Migration files are code that runs with DDL rights.** Review them like code. A `placeholders` or `parameters` value taken from configuration is substituted into SQL as-is, so it must never come from user input.
