# Bootstrap & Shutdown

How stream consumption starts and stops: how listeners are grouped into consumers, what each consumer sends to Redis before the first message, and how the loops are shut down.

![Bootstrap and shutdown sequence diagram](/redis/seq-boot.svg)

**Bean creation.** [`RedisStreamFetchers`](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.14-alpha/ktor-batterypack-redis/src/main/kotlin/io/github/ktor_batterypack/redis_stream/RedisStreamFetchers.kt) receives every `RedisStreamListener` bean and groups them by consumer group: the `consumerGroup` from the listener's `config()`, or `redis.streams.fetcher.consumerGroup` when the listener doesn't name one. Each group gets one [`RedisStreamFetcher`](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.14-alpha/ktor-batterypack-redis/src/main/kotlin/io/github/ktor_batterypack/redis_stream/RedisStreamFetcher.kt), which is one Redis consumer named after the group plus eight random hex characters, such as `billing-3f9c2a1e`. The name is new on every start.

**Startup.** `RedisStreamFetchers` is an `InitCallback`, so it runs once, before the server accepts traffic. Each fetcher opens a short-lived setup connection and does three things, in this order:

1. **Remove dead consumers.** Every other consumer with no pending messages and idle for longer than `autoclaimMinIdleMs` (60 seconds) is deleted with `XGROUP DELCONSUMER`. A consumer that died while holding messages is left alone, because the autoclaim loop must reclaim its messages first.
2. **Create the group.** `XGROUP CREATE` at offset `0`, with `MKSTREAM`, for every stream. If the group exists, Redis answers `BUSYGROUP`, which the fetcher ignores, so repeating this on every start is safe.
3. **Start the loops.** The [fetching loop](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.14-alpha/ktor-batterypack-redis/src/main/kotlin/io/github/ktor_batterypack/redis_stream/bgloops/RedisStreamFetchingLoop.kt), the [autoclaim loop](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.15-alpha/ktor-batterypack-redis/src/main/kotlin/io/github/ktor_batterypack/redis_stream/bgloops/RedisStreamAutoclaimLoop.kt) and the [lag monitor](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.15-alpha/ktor-batterypack-redis/src/main/kotlin/io/github/ktor_batterypack/redis_stream/monitoring/RedisStreamConsumerLagMonitorLoop.kt). Each one opens its own connection through a [`ReconnectingRedisConnection`](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.14-alpha/ktor-batterypack-redis/src/main/kotlin/io/github/ktor_batterypack/redis_stream/bgloops/ReconnectingRedisConnection.kt) and returns a `LoopHandle`.

Every group costs three connections per instance. An application with listeners in two groups holds six stream connections, plus the shared one.

Groups are created at offset `0`, not at the end of the stream. The first start of a new group handles the entire retained backlog, up to two hours of events by default.

When Redis is unreachable during startup, opening the setup connection throws and the boot aborts. The application never runs with consumers that silently do nothing.

**Shutdown.** `RedisStreamFetchers` is also `AutoCloseable`. On close, every fetcher closes its loop handles. Each handle cancels the loop's coroutines, waits for them to stop and closes the loop's connection. The lag monitor's handle also removes its group's `redis.stream.info` gauges. A handler that's running is cancelled at its next suspension point, and its message is acknowledged anyway.

The full narrative, including failure modes, is in [Stream Internals](/redis/redis-streams-internals).
