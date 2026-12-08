# Redis Testing

`ktor-batterypack-redis-testing` gives integration tests a real Redis. It provides `RedisTestContainer`, a Testcontainers Redis, and `MsgCapturingRedisListener`, a listener that records every message arriving on a stream. Tests publish and consume through the same [Redis Streams](/redis/redis-streams) machinery production uses, against a container that's thrown away after the run.

It makes three things easy:

- **a real Redis without setup**: one constructor call starts Redis in Docker, with no local installation and no shared test server,
- **asserting on published events**: a test listener in its own consumer group receives a copy of every message, while your production listeners keep handling them as usual,
- **pointing the application at the container**: the container's URL goes into the configuration through a system property, with no test-only YAML.

It follows the same pattern as [Database Testing](/data/database-testing), and the two are used side by side in the example application.

What it deliberately doesn't do: mock anything, clear streams between tests, or start the application for you. For unit tests without Redis, call your listener directly: `onMessage(payload, headers)` is a plain `suspend` function.

Running the tests requires a Docker daemon that Testcontainers can reach.

## Dependency

```kotlin
dependencies {
    testImplementation(batterypackLibs.ktor.batterypack.redis.testing)
}
```

The module brings Testcontainers and `ktor-batterypack-redis` with it.

## `RedisTestContainer`

Create and start the container:

```kotlin
import io.github.ktor_batterypack.redis.testing.RedisTestContainer

val redis = RedisTestContainer().apply { start() }

redis.redisUri  // redis://localhost:54012, with a random mapped port
```

`start()` blocks until the mapped port accepts connections, for at most 60 seconds. The first run is slower because Docker pulls the image.

| Property | Default |
|----------|---------|
| Image | `redis:8-alpine` |
| Port | `6379`, mapped to a random host port |
| Password | none |

Match the image to the Redis version you run in production, for example `RedisTestContainer("redis:7.2-alpine")`. Otherwise the tests can pass on commands or `XINFO` fields production doesn't have.

## Pointing the application at the container

The mapped port is only known once the container runs, so the URL can't live in a YAML file. Set it as a system property before the application boots. `loadConfig` ranks `config.override.` properties above every YAML file (see [Configuration](/core/config#overriding-config-in-tests)):

```kotlin
System.setProperty("config.override.redis.url", redis.redisUri)
```

If you skip it, the application under test connects to the committed default, `redis://localhost:6379`. That's either nothing, and the boot fails, or a developer's local Redis, which then collects test consumer groups and test events.

## Test listeners in their own group

Redis delivers every message of a stream once per [consumer group](/redis/redis-streams#consumer-groups). A test listener in its own group therefore gets a copy of every message, and the production listeners in the application's group get theirs. Nothing is stubbed out: your real handlers run, and the test listener records what they published.

The testing module defines the group name for this, `TEST_CONSUMER_GROUP`, which is `"test"`. A listener joins it through its config:

```kotlin{9}
import io.github.ktor_batterypack.redis.testing.TEST_CONSUMER_GROUP
import io.github.ktor_batterypack.redis.testing.MsgCapturingRedisListener
import io.github.ktor_batterypack.redis_stream.RedisStreamListenerConfig

@Singleton
class WalletEventsCollector : MsgCapturingRedisListener(WALLET_EVENTS_TOPIC) {
    override fun config() = RedisStreamListenerConfig(
        streamId = WALLET_EVENTS_TOPIC,
        consumerGroup = TEST_CONSUMER_GROUP,
    )
}
```

`MsgCapturingRedisListener` appends every message to `payloads`, a thread-safe list of `CapturedMsg(payload, headers)` in arrival order. Its own `config()` doesn't name a group, so it puts the listener in the application's default group.

**Don't register a test listener in the application's group.** Within one group, each stream has exactly one listener. A collector registered there for a stream your application already listens to replaces the production listener, and only a warning is logged:

```
WARN  RedisStreamFetcher - 2 redis stream listener(s) map to 1 stream(s); a later listener silently replaces an earlier one registered for the same stream
```

Which one wins isn't defined. The test then passes or fails depending on bean order, and your real handler may never run. Always override `config()` with `TEST_CONSUMER_GROUP`, as above.

The test group gets its own consumer, with three background loops and three Redis connections, like any other group (see [Stream Internals](/redis/redis-streams-internals#from-listeners-to-consumers)). Its group is created at offset `0` when the application boots, so it also receives messages published before its first read.

Upgrading from 0.0.13-alpha: `TestRedisModule` no longer runs a second fetcher, the `group()` method and `TEST_GROUP` are gone, and the group is set in `config()` with `TEST_CONSUMER_GROUP`. A listener that still overrides `group()` doesn't compile.

## Awaiting an event

Polling `payloads` in a loop works, but a test usually waits for one specific event. The example application uses a `CompletableDeferred` that's reset before each action, with a timeout:

```kotlin
@Singleton
class UserEventsCollector : RedisStreamListener {

    private var result = CompletableDeferred<CapturedMsg>()

    fun expectResult() {
        result = CompletableDeferred()
    }

    override fun config() = RedisStreamListenerConfig(
        streamId = USER_EVENTS_TOPIC,
        consumerGroup = TEST_CONSUMER_GROUP,
    )

    override suspend fun onMessage(payload: String, headers: Map<String, String>) {
        if (!result.isCompleted) result.complete(CapturedMsg(payload, headers))
    }

    suspend fun lastMessage(): CapturedMsg? = withTimeoutOrNull(3.seconds) {
        result.await()
    }
}
```

`lastMessage()` returns `null` after three seconds instead of hanging. A missing event fails an assertion, not the build's timeout. Three seconds is plenty: a blocking read returns as soon as a message arrives, so delivery takes milliseconds. For tests that expect several events, the example's `WalletEventsMessageCollector` uses a `Channel` in the same way.

## `TestRedisModule`

`TestRedisModule` includes `KtorBatterypackRedisModule` and publishes a `RedisStreamMetrics` backed by its own `SimpleMeterRegistry`. Listing it is optional. The example application lists it after the streams module:

```kotlin
@Module(
    includes = [
        KtorBatterypackCoreModule::class,
        KtorBatterypackMetricsModule::class,
        KtorBatterypackRedisStreamsModule::class,
        TestRedisModule::class,
        MyAppModule::class
    ]
)
@Configuration
@ComponentScan("com.example")
class TestMyAppModule
```

In that position, its `RedisStreamMetrics` replaces the one from the streams module, and stream metrics recorded during tests go to the private registry instead of `/actuator/prometheus`. Leave the module out if a test checks [stream metrics](/redis/redis-streams-monitoring) through the endpoint. `TEST_CONSUMER_GROUP` comes from the same package, and using it doesn't require the module.

## A full test

The example application's pattern, condensed: publish through the real code path with an HTTP call, wait for the collector, and assert on the payload. The example also sends an access token, left out here.

```kotlin
class UserControllerIT : KtorBatteriesIT() {

    private val collector: UserEventsCollector = application.koin().get()
    private val jsonMapper: JsonMapper = application.koin().get()

    @Test
    fun `creating a user publishes USER_CREATED`() = runTest {
        collector.expectResult()  // (1)

        val response = httpClient.post("/users") {
            contentType(ContentType.Application.Json)
            setBody("""{"name":"Alice","age":30}""")
        }

        assertThat(response.status).isEqualTo(HttpStatusCode.Created)

        val captured = collector.lastMessage()
        assertThat(captured).isNotNull  // (2)

        val event = jsonMapper.readValue(captured!!.payload, UserEvent::class.java)
        assertThat(event.type).isEqualTo(UserEventType.USER_CREATED)
    }
}
```

1. Reset before the action that publishes. Otherwise an event from an earlier test can complete the deferred and pass this test for the wrong reason.
2. `null` here means no event arrived within three seconds.

`KtorBatteriesIT` starts the containers once per JVM in a companion object, sets the system properties and boots the application with the `test` profile. It's shown in full on [Database Testing](/data/database-testing#typical-test-setup), and Redis adds one container and one property to it.

## Security notes

- **The container has no password.** Docker publishes the mapped port on all of the host's interfaces, so on a shared CI machine, other jobs can connect to it. Never put real data in a test Redis.
- **System properties leak into the whole JVM.** `config.override.redis.url` stays set for every test in the same JVM. Use it only for values that are the same for the whole run, like the container's URL.
- **A test pointed at a shared Redis writes into it.** If the override is missing and the application connects to a shared Redis, the tests publish their events into real streams, the test listeners read real events, and the `test` group stays there until someone deletes it with `XGROUP DESTROY`.

## See also

- [Redis Streams](/redis/redis-streams): the mechanics under test
- [Database Testing](/data/database-testing): the same pattern for PostgreSQL
