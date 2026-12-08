# Redis Streams

The streams toolkit turns Redis into a lightweight event backbone. You publish JSON events from anywhere in your code and consume them with listener beans. Consumer groups, crash recovery and lag metrics come built in, without operating a broker.

It makes these things easy:

- **publishing in one call**: `RedisStreamPublisher` serializes the payload with the shared `JsonMapper` and trims old messages as it goes,
- **consuming with a bean**: implement `RedisStreamListener`, name a stream, and messages arrive in `onMessage`,
- **scaling out**: instances of the same application share a consumer group, so Redis splits the messages between them,
- **surviving crashes**: messages a dead instance didn't finish are reclaimed and handled by a live one.

It makes sense inside one application, for decoupling domains or triggering side effects, and between a handful of services. It isn't Kafka: messages are retained for two hours by default, there's exactly one Redis instance in the data path, and handler failures are never retried. When you need a durable, replayable, high-volume event log, use a real broker. For everything short of that, this needs far less machinery.

The toolkit is built on [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) and consumes them through consumer groups. You don't need to know the Redis commands to use it, but the [internals page](/redis/redis-streams-internals) maps every feature onto its command, which helps when debugging.

What it deliberately doesn't do: retry a failing handler (messages are acknowledged even when the handler throws, see [Delivery guarantees](#delivery-guarantees)), typed payloads (you get a JSON `String` and deserialize it yourself), or message versioning.

## Setup

The toolkit ships in `ktor-batterypack-redis` (see [Redis](/redis/#dependency)). List the streams module instead of the plain Redis module:

```kotlin{5}
@KoinApplication(
    modules = [
        KtorBatterypackCoreModule::class,
        KtorBatterypackMetricsModule::class,
        KtorBatterypackRedisStreamsModule::class,
        MyAppModule::class
    ]
)
object MyApp
```

`KtorBatterypackRedisStreamsModule` lives in `io.github.ktor_batterypack.redis_stream` and includes `KtorBatterypackRedisModule`, so one entry wires the client and the streams. Your own module still provides `RedisProps`.

Every class on this page is in the `io.github.ktor_batterypack.redis_stream` package. Before 0.0.14-alpha, they were in `io.github.ktor_batterypack.redis`, so imports from that package no longer compile after an upgrade.

Then give your application its own consumer group:

```yaml
redis:
  streams:
    fetcher:
      consumerGroup: billing
```

The default group is called `default`. Every application that doesn't set one shares it, and applications sharing a group split the messages between them instead of each receiving all of them. See [Consumer groups](#consumer-groups) for why that matters.

## The simplest working usage

An event, a listener and a publish call. That's the whole API.

```kotlin
import io.github.ktor_batterypack.redis_stream.RedisStreamListener
import io.github.ktor_batterypack.redis_stream.RedisStreamListenerConfig
import io.github.ktor_batterypack.redis_stream.RedisStreamPublisher

data class JobFinished(val jobId: String)

@Singleton
class JobEventsListener : RedisStreamListener {

    override fun config() = RedisStreamListenerConfig(streamId = "job_events")

    override suspend fun onMessage(payload: String, headers: Map<String, String>) {
        log.info("received: {}", payload)
    }
}

@Singleton
class JobEventPublisher(private val publisher: RedisStreamPublisher) {

    fun publish(event: JobFinished) {
        publisher.publish(stream = "job_events", payload = event)
    }
}
```

Call `publish` from wherever the event occurs: a controller, a service, a scheduled job. With Redis running locally (`docker run -p 6379:6379 redis:8-alpine`) and the app started, a publish produces this log line within milliseconds:

```
INFO  JobEventsListener - received: {"jobId":"42"}
```

Here's the path a message takes. `publish` serializes the payload to JSON and `XADD`s it to the stream. The consumer's `XREADGROUP` picks it up and hands it to the listener registered for that stream. The message is acknowledged when the listener returns.

At startup, the toolkit creates the consumer group for every stream your listeners declare and logs what it registered:

```
INFO  RedisStreamFetcher - Registering 1 redis stream listener(s) in group: billing, streams: [job_events]
```

## The recommended usage

The example application wraps the raw publisher in a typed publisher per domain, keeps the stream name in a constant, and deserializes in the listener:

```kotlin
const val WALLET_EVENTS_TOPIC = "wallet_events"

@Singleton
class WalletEventPublisher(private val redisStreamPublisher: RedisStreamPublisher) {

    fun publish(event: WalletEvent) {
        redisStreamPublisher.publish(
            stream = WALLET_EVENTS_TOPIC,
            payload = event,
            headers = mapOf("X-Correlation-Id" to event.walletId),
        )
    }
}

@Singleton
class WalletEventsListener(
    private val jsonMapper: JsonMapper,
    private val walletService: WalletService,
) : RedisStreamListener {

    override fun config() = RedisStreamListenerConfig(streamId = WALLET_EVENTS_TOPIC)

    override suspend fun onMessage(payload: String, headers: Map<String, String>) {
        val event = jsonMapper.readValue(payload, WalletEvent::class.java)

        if (event.type == WalletEventType.WALLET_TOPUP_REQUESTED) {
            walletService.processTopup(
                event.walletId.toUInt(),
                BigDecimal(event.amount),
                event.userId.toUInt(),
            )
        }
    }
}
```

Three habits worth copying:

- **The stream name is a constant** shared by publisher and listener. A typo in a raw string is a silent no-op: the publisher writes to one stream, a listener waits on another, and nothing connects.
- **Publishers are typed façades.** The rest of the code publishes domain events, never strings.
- **Headers carry correlation, not data.** Everything the handler needs to act on lives in the payload. Headers are metadata, like `X-Correlation-Id`.

The full example, with user, plant and wallet events, is in the [example application](https://github.com/kamil-perczynski/ktor-batterypack/tree/main/ktor-batterypack-example/src/main/kotlin/domain).

## Publishing

### The wire format

Each message is a flat field map written with [XADD](https://redis.io/docs/latest/commands/xadd/). The serialized payload lands under the reserved `_p` key, and every header becomes an additional string field:

```
127.0.0.1:6379> XRANGE wallet_events - +
1) 1) "1789900000000-0"
   2) 1) "_p"
      2) "{\"walletId\":\"42\",\"amount\":\"50.00\",\"userId\":\"7\",\"type\":\"WALLET_TOPUP_REQUESTED\"}"
      3) "X-Correlation-Id"
      4) "42"
```

Reading the stream back with `redis-cli` shows exactly what your listeners receive. There's no envelope, no timestamp field and no sender identity. The message ID, a Redis millisecond timestamp, is the only metadata Redis adds.

### Retention

Every publish also trims the stream: messages older than the retention window are removed with approximate `MINID` trimming. Retention is 7,200,000 ms by default, which is two hours. Change it with `redis.streams.publisher.retentionMs`, or override it per publish:

```kotlin
publisher.publish(
    stream = "wallet_events",
    payload = event,
    retentionDuration = 24.hours,  // audit-grade events survive a day
)
```

Trimming happens only when someone publishes. A stream nobody writes to keeps its last messages indefinitely.

A stream is a transport here, not a log. Once a message is trimmed, it's gone. If you need an audit trail, write it to your database when you handle the event.

### Publishing doesn't wait for Redis

`publish` is a plain function, not a `suspend` one, and it returns as soon as the command is handed to Lettuce. It doesn't wait for Redis to confirm the `XADD`, and a failed write isn't reported to the caller.

While Redis is unreachable, Lettuce keeps queued commands in memory and sends them after reconnecting. Messages published during a short outage are therefore delayed, not lost. If the process dies before Redis is back, the queued messages are lost with it. When an event must not be lost, write it to your database in the same transaction as the change that caused it, and publish from there.

## Consumer groups

Every listener belongs to a [consumer group](https://redis.io/docs/latest/develop/data-types/streams/#consumer-groups). Redis delivers each message of a stream once per group, to one consumer in that group. Two rules follow:

- **Instances of the same application share a group**, so three instances split the messages three ways. That's load balancing, with no configuration.
- **Different applications need different groups.** Two applications in the same group also split the messages, so each one sees only part of the stream. That's why every application should set `redis.streams.fetcher.consumerGroup`, instead of relying on `default`.

Each instance joins the group as its own consumer, named after the group plus a random suffix, such as `billing-3f9c2a1e`. The name is new on every start. On startup, the instance removes consumers from earlier runs that have no pending messages and have been idle for longer than `autoclaimMinIdleMs`. Consumers that still hold pending messages stay until their messages are [reclaimed](#delivery-guarantees).

New groups start at offset `0`, not at the end of the stream. The first boot of a new group processes the entire retained backlog, up to two hours of events. Events published while nobody was consuming are waiting when the consumer first starts. Later boots find the group already there and continue where it left off. If the group disappears while the application runs, for example after a `FLUSHALL`, the consumer recreates it at offset `0` and logs `Consumer group ... is missing, recreating it`.

### A listener in its own group

A listener can choose its group in its config, overriding the application default:

```kotlin
override fun config() = RedisStreamListenerConfig(
    streamId = WALLET_EVENTS_TOPIC,
    consumerGroup = "wallet-audit",
)
```

That solves two problems. Two listeners in the same application can each receive *every* message of the same stream, as long as they're in different groups. And a slow listener in its own group no longer holds up the others (see [Ordering](#ordering)).

Each group costs resources. The toolkit runs one consumer per group and instance, and each consumer has three background loops (fetching, reclaiming, lag monitoring), each with its own Redis connection. An application with two groups holds six stream connections per instance, plus the shared one.

**Within one group, there's one listener per stream.** A second listener for the same stream in the same group replaces the first one, and only a warning is logged:

```
WARN  RedisStreamFetcher - 2 redis stream listener(s) map to 1 stream(s); a later listener silently replaces an earlier one registered for the same stream
```

Which listener wins isn't defined. If you see this warning, either move one listener to its own group or merge both into one listener.

## Delivery guarantees

The guarantees are simple to state and important to internalize:

**Successful handling: acknowledged.** The message is [XACK](https://redis.io/docs/latest/commands/xack/)ed after your listener returns.

**Failing handling: acknowledged too.** When your listener throws, the exception is logged and recorded in metrics with the exception class as a tag. The message is acknowledged all the same. A failing handler doesn't block the stream, and the event is *not* retried. If you need retries, build them into the handler: catch, schedule, or re-publish to a retry stream. The toolkit refuses to guess here, because a poison message looping forever is worse than one lost event.

**Crash mid-handling: redelivered.** If the process dies before the acknowledgement, the message stays pending under the dead consumer's name. After sixty seconds of idle time, it becomes eligible for [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/). The next reclaim pass, every thirty seconds, reassigns it to a live consumer, together with every other message the crash left behind. Expect crashed messages to be picked up again within 60 to 90 seconds, plus the time your handlers need to work through them.

So: at-least-once across crashes, effectively at-most-once across handler exceptions. Handlers should be idempotent anyway, because a reclaim race can still deliver a message twice. But don't rely on the redelivery path for retries.

**Redis outages: the consumer reconnects.** When the connection drops, each background loop reconnects on its own, waiting 100 ms after the first failure and doubling the wait up to 10 seconds. Messages published in the meantime wait in the stream and are handled after the reconnect.

### Ordering

Within one instance, messages of one stream are handled one after another, in publication order. Messages of different streams in the same batch are handled in parallel.

Two limits follow from how batches work:

- **Ordering holds per instance, not per application.** With three instances, Redis splits a stream's messages between them, and they're handled concurrently. If order matters across instances, put an ordering key in the payload and handle out-of-order messages in the listener.
- **A slow listener delays the next batch for its whole group.** A consumer fetches the next batch only after every message of the current batch is handled. A listener that takes 10 seconds on `wallet_events` holds back `user_events` in the same group for those 10 seconds too. Put a slow listener in [its own group](#a-listener-in-its-own-group).

## Configuration

All stream settings live under `redis.streams`:

```yaml
redis:
  url: redis://localhost:6379
  streams:
    fetcher:
      consumerGroup: billing
      fetchingTimeout: 5000
      fetchingCount: 100
      autoclaimIntervalMs: 30000
      autoclaimMinIdleMs: 60000
      autoclaimCount: 10
      lagCheckIntervalMs: 30000
    publisher:
      retentionMs: 7200000
```

| Property (`redis.streams.`) | Default | Meaning |
|-----------------------------|---------|---------|
| `fetcher.consumerGroup` | `default` | the group for listeners that don't name one; set it per application |
| `fetcher.fetchingTimeout` | `5000` (5 seconds) | how long a read blocks waiting for new messages; also the pause before retrying after a failed read |
| `fetcher.fetchingCount` | `100` | maximum messages fetched per batch |
| `fetcher.autoclaimIntervalMs` | `30000` (30 seconds) | pause between reclaim passes |
| `fetcher.autoclaimMinIdleMs` | `60000` (60 seconds) | idle time before a pending message can be reclaimed |
| `fetcher.autoclaimCount` | `10` | maximum messages per `XAUTOCLAIM` call; a pass repeats the call until it has reclaimed every eligible message |
| `fetcher.lagCheckIntervalMs` | `30000` (30 seconds) | how often consumer info is sampled for [lag gauges](/redis/redis-streams-monitoring) |
| `publisher.retentionMs` | `7200000` (2 hours) | how long published messages survive in the stream |

Before 0.0.14-alpha, these settings lived directly under `redis` (`redis.fetcher`, `redis.publisher`), and `consumerPrefix` existed. Old keys are ignored without an error, so a `redis.fetcher.consumerGroup` left over from an upgrade quietly puts the application in the `default` group. Move them under `redis.streams`.

The two settings most likely to need changing are `consumerGroup`, which every application should set, and `retentionMs`, if consumers may be down for longer than two hours.

## Security notes

- **Streams carry no authentication.** Anyone with write access to your Redis can inject events into your streams. In production, Redis should listen only on an internal network, with an [ACL user](/redis/#security-notes) per application. Treat payloads and headers as untrusted input and validate them before acting on them ([Validation](/validation/validation)).
- **Payloads sit in Redis unencrypted for the whole retention window.** Keep secrets and personal data you don't need out of payloads and headers.
- **Use TLS outside a sealed network**, with `rediss://` or `ssl: true`. See the [Redis security notes](/redis/#security-notes).

## See also

- [Stream Internals](/redis/redis-streams-internals) — the consumer lifecycle, the three background loops, failure modes
- [Stream Monitoring](/redis/redis-streams-monitoring) — metrics, lag, alerting
- [Redis Testing](/redis/redis-testing) — Testcontainers and test listener groups
- [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) — the Redis data type this builds on
