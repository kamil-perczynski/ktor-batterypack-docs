# Stream Internals

This page describes how the streams toolkit runs: how listeners become Redis consumers, what happens on startup, what the three background loops do, how a batch is processed and acknowledged, and how each loop survives a lost connection. It assumes you know the usage from [Redis Streams](/redis/redis-streams).

You want to read this page when you want to:

- find out why a message was handled twice, or a minute late,
- know what the application does while Redis is down or a connection silently dies,
- tune the reclaim settings to how fast you need to recover from a crash.

Every step maps onto a Redis command, and the [source](https://github.com/kamil-perczynski/ktor-batterypack/tree/0.0.15-alpha/ktor-batterypack-redis/src/main/kotlin/io/github/ktor_batterypack/redis_stream) is short enough to read alongside.

## From listeners to consumers

`RedisStreamFetchers` is the only bean that starts and stops stream consumption. It's an `InitCallback` and an `AutoCloseable`, so it runs in the [lifecycle](/core/lifecycle) like any other resource.

When it's created, it groups the listeners by consumer group: the `consumerGroup` from the listener's `config()`, or `redis.streams.fetcher.consumerGroup` when the listener doesn't name one. For each group it creates one `RedisStreamFetcher`, which is one Redis consumer. The consumer's name is the group plus eight random hex characters, such as `billing-3f9c2a1e`, and it's new on every start.

An application with three listeners, two in the default group `billing` and one in `wallet-audit`, therefore runs two consumers per instance:

```
RedisStreamFetchers
 ├─ RedisStreamFetcher billing-3f9c2a1e      ──► 3 loops, 3 connections
 └─ RedisStreamFetcher wallet-audit-b81d07c4 ──► 3 loops, 3 connections
```

## Startup

When the `InitCallback`s run, each fetcher opens a short-lived setup connection and does three things, in order.

**1. Remove dead consumers.** For every stream, it reads [XINFO CONSUMERS](https://redis.io/docs/latest/commands/xinfo-consumers/) and deletes every other consumer that has no pending messages and has been idle for longer than `autoclaimMinIdleMs` (60 seconds by default), with [XGROUP DELCONSUMER](https://redis.io/docs/latest/commands/xgroup-delconsumer/). Consumers from earlier runs don't pile up. A consumer that died while holding pending messages isn't deleted, because its messages would be lost with it. The [autoclaim loop](#autoclaim) reclaims them first, and a later start removes the empty consumer. A failure in this step is logged as a warning and doesn't stop the startup.

**2. Create the group.** Each stream gets [XGROUP CREATE](https://redis.io/docs/latest/commands/xgroup-create/) at offset `0`, with `MKSTREAM`, so the stream is created if nobody has published to it yet. If the group exists, Redis answers with `BUSYGROUP`, which the fetcher ignores. Repeating this on every start is safe. The fetcher logs one line per group:

```
INFO  RedisStreamFetcher - Registering 2 redis stream listener(s) in group: billing, streams: [plant_events, wallet_events]
```

**3. Start the loops.** The fetcher starts every `RedisStreamsBackgroundLoop` bean, described below.

When Redis is unreachable at this point, opening the setup connection throws, the `InitCallback` fails and the boot aborts. The application doesn't start in a state where its consumers silently do nothing.

## The background loops

Each consumer runs three loops. Each loop is a coroutine on `Dispatchers.IO` with its own Redis connection, separate from the shared connection your code uses. A blocking `XREADGROUP` on the shared connection would make every other caller wait for up to five seconds (see [Direct Lettuce access](/redis/#direct-lettuce-access)).

| Loop | Name in logs and metrics | Command | Cadence |
|------|--------------------------|---------|---------|
| Fetching | `stream-fetching` | `XREADGROUP` | blocks up to 5 seconds, up to 100 messages per batch |
| Autoclaim | `autoclaim` | `XAUTOCLAIM` | every 30 seconds, all idle pending messages, 10 per call |
| Lag monitor | `lag-monitor` | `XINFO CONSUMERS` | every 30 seconds |

The loop beans are singletons shared by all consumers. Each call to `start()` opens a new connection and a new coroutine scope, and returns a `LoopHandle` that cancels the loop and closes its connection. That's how one set of loop beans serves any number of consumer groups.

### Fetching

The fetching loop reads with the `>` id, which means "messages never delivered to this group". A message is fetched once. The only way it's delivered again is through the autoclaim loop.

The read blocks for up to `fetchingTimeout` (5 seconds) waiting for new messages and returns up to `fetchingCount` (100). A message published while the read is blocking returns it immediately, so the 5 seconds are a ceiling on idle waiting, not a delay. The loop reads the next batch only after every message of the current one is handled, which is why a slow listener holds back its whole group (see [Ordering](/redis/redis-streams#ordering)).

If the consumer group disappears while the application runs, for example after a `FLUSHALL` or a restart of a Redis without persistence, the read fails with `NOGROUP`. The loop logs an error, waits `fetchingTimeout`, recreates the group at offset `0`, and continues:

```
ERROR RedisStreamFetchingLoop - Redis xreadgroup failed, retrying after 5000ms: NOGROUP No such key 'wallet_events' or consumer group 'billing' in XREADGROUP with GROUP option
WARN  RedisStreamFetchingLoop - Consumer group billing is missing, recreating it for streams: [plant_events, wallet_events]
```

### Autoclaim

Every `autoclaimIntervalMs` (30 seconds), the autoclaim loop runs a pass over each stream, one stream after another. A pass starts [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/) at cursor `0-0`. Redis takes over up to `autoclaimCount` (10) messages that have been pending for longer than `autoclaimMinIdleMs` (60 seconds), no matter which consumer holds them, and returns them with the cursor to continue from. The loop handles the messages through the same processing as fresh messages, then calls `XAUTOCLAIM` again from that cursor. The pass ends when Redis returns `0-0`, which means it scanned the whole pending list:

```
INFO  RedisStreamAutoclaimLoop - Reclaiming 10 pending message(s) from stream wallet_events
INFO  RedisStreamAutoclaimLoop - Reclaiming 10 pending message(s) from stream wallet_events
INFO  RedisStreamAutoclaimLoop - Reclaiming 3 pending message(s) from stream wallet_events
```

Each call that reclaims something adds the number to the [`redis.stream.autoclaim.reclaimed`](/redis/redis-streams-monitoring#metrics-reference) counter. The 30 seconds count from the end of a pass, so a long pass delays the next one. Four consequences of how it works are easy to miss:

- **One pass recovers a whole crash, at handler speed.** A consumer that crashed while holding a full batch of 100 leaves 100 pending messages. The next pass reclaims all of them, in ten calls of 10, and handles each group of 10 before claiming the next. Recovery takes 60 to 90 seconds plus the time your handlers need for 100 messages. The messages of one step are handled one after another, so raising `autoclaimCount` saves round trips but doesn't make recovery noticeably faster.
- **A backlog isn't split between instances.** Reclaiming resets a message's idle time, so a message claimed by one instance is invisible to the passes of the others for the next 60 seconds. The passes don't coordinate. Usually the first instance to run one takes the whole backlog, and another instance only gets a share if its pass happens to run at the same time.
- **A handler slower than 60 seconds runs twice.** The idle time of a pending message counts from its delivery, not from when your handler started, and a live consumer's messages are reclaimed just like a dead one's. A handler still running after 60 seconds has its message reclaimed and handled a second time, possibly while the first run is still going. Keep handlers well under `autoclaimMinIdleMs`, or raise it.
- **Reclaimed messages run next to fresh ones.** The autoclaim loop processes its messages in its own coroutine, in parallel with the fetching loop. The same listener can be called from both loops at the same time, and a reclaimed message arrives after newer ones of the same stream. Listeners must be safe to call concurrently.

### Lag monitor

Every `lagCheckIntervalMs` (30 seconds), the lag monitor reads `XINFO CONSUMERS` for each stream and publishes `pending`, `idle` and `inactive` per consumer as gauges. Each sample replaces the previous values of its consumer group. Every group keeps its own set, so a second group's lag monitor doesn't touch the first group's gauges, and a group's gauges are removed when its consumer shuts down. It only observes. When Redis answers a read with an error, the error is logged at DEBUG and the stream is left out of that sample, so its gauges disappear until the next successful read. What to do with the numbers is on [Stream Monitoring](/redis/redis-streams-monitoring).

## Processing a batch

Both delivery paths, fetching and autoclaim, hand their messages to `StreamMessageProcessor`. It groups a batch by stream and handles each stream's messages in one coroutine:

```kotlin{6}
coroutineScope {
    for ((_, msgs) in messages.groupBy { it.stream }) {
        launch(CoroutineName("Listener")) {
            for (message in msgs) {
                processMessage(message, listeners, consumerGroup, connection)
            }
        }
    }
}
```

Streams are handled in parallel, and messages of one stream one after another. That's where the per-stream ordering guarantee comes from. `coroutineScope` returns only when every stream is done, which is why the next batch waits for the slowest listener.

For each message, the `_p` field becomes the payload and every other field a header. The listener is called and its duration recorded. Then comes the part that defines the delivery model:

```kotlin{4}
finally {
    withContext(Dispatchers.IO + NonCancellable) {
        connection.async().xack(message.stream, consumerGroup, message.id).await()
    }
}
```

The [XACK](https://redis.io/docs/latest/commands/xack/) runs in `finally`, with `NonCancellable`. It runs after a successful return, after an exception, and when the coroutine is cancelled during shutdown. A listener exception is logged and recorded with its class name, but never rethrown, and it never blocks the next message. One bad message can't stop a stream. The cost is that a failed message isn't retried (see [Delivery guarantees](/redis/redis-streams#delivery-guarantees)).

## Lost connections

Every loop sends its commands through a `ReconnectingRedisConnection`. When a command fails with a transport failure, it:

1. adds one to the [`redis.stream.connection.failures`](/redis/redis-streams-monitoring#metrics-reference) counter, tagged with the loop name,
2. closes the broken connection,
3. waits, and logs how long,
4. opens a new connection and repeats the operation.

Transport failures are refused or reset connections, command timeouts, and `LOADING` replies while a restarted Redis loads its data. The wait starts at 100 milliseconds and doubles on every failed attempt: 100 ms, 200 ms, 400 ms, 800 ms, 1.6 s, 3.2 s, 6.4 s, and from then on 10 seconds. The first success resets it:

```
WARN  ReconnectingRedisConnection - Redis connection for stream-fetching failed (attempt 1), reconnecting in 100ms: <cause>
WARN  ReconnectingRedisConnection - Redis connection for stream-fetching failed (attempt 2), reconnecting in 200ms: <cause>
INFO  ReconnectingRedisConnection - Redis connection for stream-fetching recovered after 2 failed attempt(s)
```

The loop retries forever. A Redis outage pauses consumption and floods the log with warnings, but it doesn't crash the application. Consumption resumes at most 10 seconds after Redis is back.

**Silently dead connections are caught by the command timeout.** A connection dropped by a firewall or a failover often produces no error at all: commands go out and nothing comes back. Each command is bounded by the [command timeout](/redis/#timeouts-and-reconnects), 10 seconds by default, plus the 5-second block for `XREADGROUP`. When it expires, the timeout counts as a transport failure, and the loop reconnects. A consumer on a dead connection stalls for at most about 15 seconds.

**Error replies aren't transport failures.** An error that Redis itself sends back, such as `NOGROUP`, `WRONGTYPE` or `NOPERM`, means the connection works, so reconnecting wouldn't help. The fetching loop logs it and tries again after `fetchingTimeout`. The autoclaim loop logs it and moves on to the next stream. The lag monitor logs it at DEBUG.

**An interrupted batch is partly redelivered.** The retry repeats the whole operation, but a new read with `>` returns only new messages. When a connection breaks in the middle of a batch, the messages that weren't acknowledged stay pending, and the autoclaim loop reclaims them 60 to 90 seconds later. That includes the message whose `XACK` failed, even though its handler already finished. It's handled twice.

## Shutdown

On shutdown, `RedisStreamFetchers` closes every consumer. Each `LoopHandle` cancels its coroutines, waits for them to stop, and closes its connection. The lag monitor's handle also removes its group's gauges, so a stopped consumer doesn't leave its last values behind.

A handler that's running is cancelled at its next suspension point. Its message is acknowledged all the same, because the `XACK` runs in `finally`. The handler's work is cut short, and the message isn't redelivered. A handler that never suspends, such as one making a blocking JDBC call, isn't interrupted, and shutdown waits until it returns.

## Failure modes

| Scenario | What happens |
|----------|--------------|
| Redis down at boot | the setup connection fails, the boot aborts |
| Redis down mid-run | every loop reconnects with backoff up to 10 seconds; `redis.stream.connection.failures` climbs; the [readiness check](/redis/#readiness-check) fails and the instance leaves rotation |
| Connection silently dead | the next command times out after 10 seconds (15 for a read), and the loop reconnects |
| Consumer group deleted | the fetching loop logs `NOGROUP`, waits 5 seconds, and recreates the group at offset `0` |
| Listener throws | logged, recorded with the exception class, acknowledged; not retried |
| Handler runs longer than 60 seconds | the message is reclaimed and handled again, possibly in parallel |
| Instance crashes mid-batch | its messages stay pending; after 60 to 90 seconds, one surviving instance reclaims all of them in a single pass, 10 at a time |
| Connection breaks mid-batch | unacknowledged messages are reclaimed after 60 to 90 seconds; the message whose acknowledgement failed is handled twice |
| Instance shut down mid-handler | the handler is cancelled and its message acknowledged; the work is lost |
| Redis restarts with persistence | groups and pending lists survive; consumers reconnect and continue where they left off |
| Redis restarts without persistence | streams and groups are gone; the fetching loop recreates the groups, and messages published before the restart are lost |

The consumer side doesn't buffer anything. During an outage, published messages wait in Lettuce's in-memory queue (see [Publishing doesn't wait for Redis](/redis/redis-streams#publishing-doesn-t-wait-for-redis)), and consumers wait for the connection.

## Security notes

- **Redelivered messages run your handler again.** Crashes, slow handlers and broken connections all lead to a second delivery of the same payload. The listener doesn't receive the stream message ID, so a handler with side effects, such as charging a card or sending an email, needs an idempotency key in the payload and a record of keys it has already handled.
- **The loops need the stream commands in their ACL.** The consumer uses `XREADGROUP`, `XACK`, `XAUTOCLAIM`, `XINFO` and `XGROUP`. Granting `+@stream` on the stream keys covers them. With `XAUTOCLAIM` missing, every pass fails with `NOPERM`, logged as an error, and messages of crashed consumers are never recovered. With `XGROUP` missing, every boot fails, because every start runs `XGROUP CREATE`, even for a group that already exists.
- **Shutdown can lose work.** A handler cancelled during a deployment has its message acknowledged without finishing. Handlers that must not lose work should record their progress in a database, so that a cancelled run can be detected and repeated.

## See also

- [Redis Streams](/redis/redis-streams): the usage manual this page complements
- [Stream Monitoring](/redis/redis-streams-monitoring): the metrics these loops record
- [Redis Streams in the Redis documentation](https://redis.io/docs/latest/develop/data-types/streams/)
