# Stream Monitoring

The streams toolkit records four metrics in the shared Micrometer registry: how long listeners take and how often they fail, how many messages were reclaimed after a crash, how often the background loops lost their connection, and the state of every consumer. They're served with everything else at [/actuator/prometheus](/observability/metrics#the-prometheus-endpoint), with no extra setup.

They make these questions easy to answer:

- **are handlers fast and healthy**: duration and failure rate per stream and group,
- **did something crash**: reclaimed messages appear only when a consumer died or stalled with messages in flight,
- **is the connection to Redis stable**: reconnects per background loop,
- **is a consumer stuck**: pending messages and idle time per consumer.

The metrics come from the [background loops](/redis/redis-streams-internals#the-background-loops) and the message processor. Command-level latency, for streams and everything else, is recorded by Lettuce and described on the [Redis](/redis/#metrics) page.

What they deliberately don't measure: the backlog of messages not yet delivered to a group, stream length, and Redis memory. See [What these metrics can't tell you](#what-these-metrics-can-t-tell-you).

## Metrics reference

| Metric (Micrometer name) | Type | Tags |
|--------------------------|------|------|
| `redis.stream.listener.duration` | timer, with 0.5, 0.95 and 0.99 quantiles | `stream`, `consumerGroup`, `throwable` |
| `redis.stream.autoclaim.reclaimed` | counter | `stream` |
| `redis.stream.connection.failures` | counter | `loop`, `throwable` |
| `redis.stream.info` | gauge | `stream`, `consumerGroup`, `consumer`, `type` |

This is what they look like in the scrape:

```text
redis_stream_listener_duration_seconds{consumerGroup="billing",stream="wallet_events",throwable="n/a",quantile="0.99"} 0.041
redis_stream_listener_duration_seconds_count{consumerGroup="billing",stream="wallet_events",throwable="n/a"} 128
redis_stream_autoclaim_reclaimed_total{stream="wallet_events"} 3
redis_stream_connection_failures_total{loop="stream-fetching",throwable="RedisCommandTimeoutException"} 1
redis_stream_info{consumer="billing-3f9c2a1e",consumerGroup="billing",stream="wallet_events",type="pending"} 2
```

### `redis.stream.listener.duration`

Times one call of `onMessage`, whether it returns or throws. `throwable` is `n/a` when the listener returned, and the exception's simple class name when it threw. The failure rate per stream is one label filter away:

```promql
sum by (stream) (rate(redis_stream_listener_duration_seconds_count{throwable!="n/a"}[5m]))
  /
sum by (stream) (rate(redis_stream_listener_duration_seconds_count[5m]))
```

The quantiles are computed per instance and can't be averaged across instances (see [Metrics](/observability/metrics#what-gets-measured-out-of-the-box)).

### `redis.stream.autoclaim.reclaimed`

Grows by the number of messages each [autoclaim pass](/redis/redis-streams-internals#autoclaim) took over. In a healthy deployment it doesn't move. When it does, a consumer died with messages in flight, or a handler took longer than `autoclaimMinIdleMs` (60 seconds) and its message is being handled a second time.

The counter is created on the first reclaim. Until then, the series doesn't exist, so a dashboard shows "no data" rather than zero.

### `redis.stream.connection.failures`

Grows by one every time a background loop loses its connection and reconnects (see [Lost connections](/redis/redis-streams-internals#lost-connections)). `loop` is `stream-fetching`, `autoclaim` or `lag-monitor`. `throwable` tells the causes apart: `RedisConnectionException` while Redis refuses connections, `RedisCommandTimeoutException` when a connection stopped answering. Like the autoclaim counter, it appears with the first failure.

### `redis.stream.info`

Sampled from [XINFO CONSUMERS](https://redis.io/docs/latest/commands/xinfo-consumers/) every `lagCheckIntervalMs` (30 seconds), one gauge per consumer and `type`:

| `type` | Value |
|--------|-------|
| `pending` | messages delivered to this consumer and not yet acknowledged |
| `idle` | milliseconds since the consumer last tried to read or claim |
| `inactive` | milliseconds since the consumer last actually received or claimed messages; `-1` when it never did, or when Redis is older than 7.2 |

Each sample replaces the previous values of its consumer group. The `consumer` tag is the consumer's name, the group plus a random suffix, new on every start. Each deployment therefore creates new series, and the old ones disappear once the old consumer is removed from Redis.

Two things about the series are easy to get wrong in a query:

- **Every instance reports the whole group.** The lag monitor reads `XINFO CONSUMERS`, which lists every consumer of the group, not only the instance's own. With three instances, each consumer appears three times, once per scraped instance. Aggregate with `max by (stream, consumerGroup, consumer)` instead of `sum`, or the numbers triple.
- **Groups are independent.** Each consumer group keeps its own set of gauges. A sample from one group doesn't touch the gauges of another, and a group's gauges are removed when its consumer shuts down.

Up to 0.0.14-alpha, these gauges kept their first sampled value for as long as the consumer existed, and with more than one group, each group's sample removed the other groups' gauges. If you still run 0.0.14-alpha, read the values from Redis directly, as shown in the next section, and don't alert on `redis_stream_info`.

## Reading consumer health

The gauges carry the values of [XINFO CONSUMERS](https://redis.io/docs/latest/commands/xinfo-consumers/), at most 30 seconds old. When you need them right now, read them with `redis-cli`, one stream and group at a time:

```bash
redis-cli XINFO CONSUMERS wallet_events billing
```

```text
1) 1) "name"
   2) "billing-3f9c2a1e"
   3) "pending"
   4) (integer) 0
   5) "idle"
   6) (integer) 1843
   7) "inactive"
   8) (integer) 1843
```

The values tell you which of three states a consumer is in.

**Flowing.** `idle` stays below `fetchingTimeout` (5 seconds), because the fetching loop starts a new read at least that often. `pending` is zero, or briefly up to one batch (100 by default) while the batch is handled. `inactive` grows on a quiet stream. That's normal, it only means no messages arrived.

**Stuck.** `idle` goes well beyond 5 seconds while `pending` stays above zero. The fetching loop isn't reading, because it waits for the current batch, and a handler in it hasn't returned. `idle` doesn't grow without limit, though: the instance's own autoclaim pass also counts as an attempt to read, so it falls back to zero every 30 seconds while `inactive` keeps growing. A single `idle` sample therefore can't tell stuck from flowing. Confirm with `XINFO CONSUMERS` over a few seconds, and with [XPENDING](https://redis.io/docs/latest/commands/xpending/), which shows how long each pending message has been held. A throwing handler doesn't cause this, because failed messages [are acknowledged too](/redis/redis-streams#delivery-guarantees). Look for a handler that hangs on a lock or a remote call without a timeout. After 60 seconds, the autoclaim loop starts reclaiming the stuck messages and handles them a second time.

**Dead.** `idle` grows into minutes. If `pending` is above zero, the consumer crashed with messages in flight: within 60 to 90 seconds, another consumer reclaims all of them in one pass, its `pending` drops to zero, and `redis.stream.autoclaim.reclaimed` grows. If `pending` is zero, it's a leftover from an earlier run. It stays listed until an instance of the same group starts again and removes it. Seeing one leftover per instance after each deployment is normal.

## Alerting

The following rules cover the failure modes the metrics can see. The thresholds are a starting point. Tune them to your traffic.

- **Failing handlers.** The failure ratio from the query above, `> 0.01` for 10 minutes. More than 1 % of messages fail and, since failed messages aren't retried, are effectively dropped.
- **Crashes.** `increase(redis_stream_autoclaim_reclaimed_total[10m]) > 0` outside deployment windows. Instances are dying, or handlers are slower than 60 seconds, with messages in flight.
- **Unstable connection.** `increase(redis_stream_connection_failures_total[5m]) > 3`. A single reconnect after a Redis failover is expected. Repeated ones mean Redis is down, or a network device keeps dropping idle connections.
- **Slow handlers.** `redis_stream_listener_duration_seconds{quantile="0.99"} > 1` for 10 minutes. The slowest handlers take more than one second. The `stream` tag names the culprit. Every slow message also holds back the rest of its group (see [Ordering](/redis/redis-streams#ordering)).

A handler stuck for longer than `autoclaimMinIdleMs` (60 seconds) is caught by the crash rule above. Its messages are reclaimed, possibly by the same instance, and `redis.stream.autoclaim.reclaimed` grows. There's no reliable rule on `redis_stream_info` for this case. Its `idle` is reset by the autoclaim pass about every 30 seconds, and the lag monitor samples about every 30 seconds too, so the two loops can stay in step for hours with every sample landing right after a reset.

The `redis` readiness check doesn't cover any of this. It pings Redis and nothing more, so a stream can be completely stuck while readiness reports `UP`.

## What these metrics can't tell you

**Backlog.** `pending` counts messages delivered and not yet acknowledged. Messages that were published but not delivered to anyone yet don't appear in it. A live consumer never holds more than one batch, so a `pending` that stays low doesn't mean the group keeps up. The backlog is the group's `lag`, reported by [XINFO GROUPS](https://redis.io/docs/latest/commands/xinfo-groups/) since Redis 7.0:

```bash
redis-cli XINFO GROUPS wallet_events
```

To alert on it, collect it with a Redis exporter that reads stream groups, such as [redis_exporter](https://github.com/oliver006/redis_exporter) with its `check-streams` option.

**Stream size and memory.** Stream length and Redis memory use are server metrics. Collect them with the same exporter.

## Security notes

- **The scrape reveals your event topology.** Stream names, consumer groups, consumer names and exception class names appear on `/actuator/prometheus`, which has no authentication. Keep the endpoint on an internal network (see [Metrics security notes](/observability/metrics#security-notes)).
- **Exception messages aren't recorded.** `throwable` holds only the simple class name, so payload data that ends up in an exception message never reaches the scrape.
- **`XINFO` needs ACL access too.** The lag monitor runs `XINFO CONSUMERS` with the application's Redis user. If the ACL denies it, the gauges are missing, and the failure is only logged at DEBUG.

## See also

- [Redis Streams](/redis/redis-streams): usage and delivery guarantees
- [Stream Internals](/redis/redis-streams-internals): the loops that produce these numbers
- [Metrics](/observability/metrics): the Prometheus endpoint and registry underneath
