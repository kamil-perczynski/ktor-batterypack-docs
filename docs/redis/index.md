# Redis

`ktor-batterypack-redis` wires a [Lettuce](https://lettuce.io/) Redis client into the container: configured from typed props, timed in Micrometer, checked by a readiness probe, and closed on shutdown. On top of the client, it provides a [Redis Streams](/redis/redis-streams) toolkit for publishing and consuming events.

It makes these things easy:

- **a production-ready client from one URL**: command timeouts, TCP keepalive and automatic reconnects are preset, and credentials, TLS and the database number can be set separately from the URL,
- **command metrics**: every Redis command is timed and visible in [metrics](/observability/metrics),
- **a readiness check**: an unreachable Redis takes the instance out of load-balancer rotation,
- **event streams**: publishing, listeners, consumer groups and crash recovery, covered in [Redis Streams](/redis/redis-streams).

The battery doesn't wrap Lettuce. For `GET`/`SET`, distributed locks, pub/sub or Lua scripts, inject the client or the shared connection and use the Lettuce API directly.

What it deliberately doesn't do: caching helpers, pub/sub abstractions, Redis Cluster or Sentinel (the client connects to one standalone node), or connection pooling (one shared, multiplexed connection, see [Direct Lettuce access](#direct-lettuce-access)).

## Dependency

```kotlin
dependencies {
    implementation(batterypackLibs.ktor.batterypack.redis)
}
```

The jar contains two Koin modules:

| Module | Package | Provides |
|--------|---------|----------|
| `KtorBatterypackRedisModule` | `io.github.ktor_batterypack.redis` | the client, the shared connection, the readiness check |
| `KtorBatterypackRedisStreamsModule` | `io.github.ktor_batterypack.redis_stream` | the streams toolkit; includes `KtorBatterypackRedisModule` |

List one of them, not both. For the client alone:

```kotlin
@KoinApplication(
    modules = [
        KtorBatterypackCoreModule::class,
        KtorBatterypackMetricsModule::class,
        KtorBatterypackRedisModule::class,
        MyAppModule::class
    ]
)
object MyApp
```

The client reports command latencies to the `MeterRegistry`, so [`KtorBatterypackMetricsModule`](/observability/metrics) is required. Without it, Koin can't create the client and the boot aborts.

The module also expects a `RedisProps` bean from your own configuration, the same convention as for [Database](/data/database):

```kotlin
@Module
@ComponentScan("com.example")
@Configuration
class MyAppModule {

    @Singleton
    fun redisProps(configMap: ConfigMap): RedisProps = configMap.redis
}
```

## Configuration

The simplest configuration is a URL:

```yaml
redis:
  url: redis://localhost:6379
```

`url` defaults to `redis://localhost:6379`, a plain local Redis such as `docker run -p 6379:6379 redis:8-alpine` or the `redis` service in the [repository's docker-compose](https://github.com/kamil-perczynski/ktor-batterypack/blob/main/docker-compose.yml).

Everything Lettuce understands in a URL works there: `rediss://` for TLS, credentials, the database number (`/2`) and query parameters. The remaining properties override the matching part of the URL. They exist so a secret or an environment-specific value can come from its own environment variable instead of being spliced into the URL:

| Property | Default | Overrides |
|----------|---------|-----------|
| `username` | none | the user in the URL; Redis 6+ ACL user |
| `password` | none | the password in the URL |
| `ssl` | none | the `rediss://` scheme |
| `database` | none | the database number in the URL |
| `clientName` | none | the `clientName` URL parameter; shown in `CLIENT LIST` |
| `timeoutMs` | `10000` (10 seconds) | the `timeout` URL parameter |
| `streams` | see [Redis Streams](/redis/redis-streams#configuration) | stream consumer and publisher settings |

A production setup typically keeps the host in YAML and the password in the environment:

```yaml
# application-prod.yaml
redis:
  url: rediss://redis.internal:6379
  username: orders-service
  clientName: orders-service
```

```bash
REDIS_PASSWORD=... java -jar app.jar
```

Setting `password` without `username` authenticates as the `default` user, which is how Redis before version 6 works.

### Timeouts and reconnects

**A command fails after 10 seconds by default.** That's shorter than Lettuce's own default of 60 seconds, so a hung Redis surfaces as a `RedisCommandTimeoutException` in your request instead of a minute-long wait. Change it with `timeoutMs`. Blocking stream reads (`XREADGROUP`, `XREAD`) get the stream fetching timeout added on top, so a read that's supposed to block for 5 seconds isn't cut off at the command timeout.

The connection reconnects automatically when it drops. TCP keepalive probes an idle connection after 30 seconds, then every 10 seconds, and gives up after 3 failed probes. A silently dead connection, such as one cut by a firewall, is noticed after about a minute instead of hanging until the operating system gives up. While the client is reconnecting, Lettuce queues new commands in memory and sends them once the connection is back. A command that waits longer than the command timeout fails.

## Metrics

Every command is timed by Lettuce's Micrometer integration and recorded in the shared registry:

```bash
curl -s http://localhost:8080/actuator/prometheus | grep lettuce_command_completion
```

```text
lettuce_command_completion_seconds_count{command="SET",remote="localhost/127.0.0.1:6379"} 312
lettuce_command_completion_seconds_count{command="XREADGROUP",remote="localhost/127.0.0.1:6379"} 1840
```

`lettuce_command_completion` measures the time until the full response arrived, and `lettuce_command_firstresponse` the time until the first byte. Commands from your code and from the streams toolkit are recorded alike. Stream-specific metrics are on [Stream Monitoring](/redis/redis-streams-monitoring).

## Readiness check

The module registers a `redis` readiness check. For every probe, it opens a new connection and sends `PING`. A `PONG` reports `UP`, anything else `DOWN`. See [Health](/core/health). The check answers exactly one question: can this instance reach Redis. It doesn't check streams, consumer groups or lag.

When Redis is unreachable, the check reports `DOWN` and the readiness endpoint answers `503`, with `redis` named in the list of checks:

```bash
curl -i http://localhost:8080/actuator/health/readiness
```

```text
HTTP/1.1 503 Service Unavailable

{"status":"DOWN","checks":{"diskSpace":"UP","redis":"DOWN"}}
```

The reason is logged at WARN on every failed probe, without a stack trace:

```
WARN  RedisReadinessCheck - Redis readiness check failed: Unable to connect to localhost/<unresolved>:6379
```

A refused connection fails at once. A host that doesn't answer at all, such as one behind a firewall that drops packets, holds the probe until the connection attempt times out, after about 10 seconds. That's longer than the default probe timeout of a Kubernetes probe (1 second), so the probe fails by timeout before the check reports anything. The result is the same: the instance leaves rotation.

Up to 0.0.14-alpha, the check threw instead of returning `DOWN`, so the probe received a `500` problem detail without the list of checks, and every probe logged the stack trace at ERROR.

## Direct Lettuce access

The battery publishes two beans you can inject:

- `RedisClient`, to open connections of your own,
- `StatefulRedisConnection<String, String>`, a single connection shared by the whole application.

The shared connection is thread-safe and multiplexes commands from all callers, so it's the right choice for ordinary commands:

```kotlin
@Singleton
class RateLimiter(
    private val connection: StatefulRedisConnection<String, String>
) {
    // at most one call per key per minute
    fun allow(key: String): Boolean =
        connection.sync().set(key, "1", SetArgs().nx().ex(60)) != null
}
```

Two kinds of commands must not use the shared connection:

- **blocking commands** such as `BLPOP` or `XREAD BLOCK` hold the connection until they return, so every other caller waits behind them,
- **transactions** (`MULTI`/`EXEC`) and `WATCH` are per-connection state, so commands from concurrent callers end up inside your transaction.

Open a dedicated connection for those with `redisClient.connect()`, and close it when you're done. The streams toolkit does the same for its background loops.

Command latency is recorded regardless of which connection issues the command, so your own Lettuce calls show up in the metrics too.

## Shutdown

The `RedisClient` is closed on shutdown as an `AutoCloseable` bean, like every other resource (see [Lifecycle](/core/lifecycle)). Connections opened from it are closed with it.

## Security notes

- **`redis://` sends everything in cleartext**, including the password and every value. Outside a sealed network, use `rediss://` or `ssl: true`.
- **Keep the password out of the URL.** The URL tends to end up in logs and config dumps. Set `password` from an environment variable (`REDIS_PASSWORD`) instead.
- **Use an ACL user per application.** With Redis 6+, a `username` restricted to the key patterns and commands the application needs limits what a compromised instance can read or delete. The `default` user can usually do everything.
- **Stream payloads are untrusted input** as soon as more than one service can write to your Redis. See the [stream security notes](/redis/redis-streams#security-notes).
