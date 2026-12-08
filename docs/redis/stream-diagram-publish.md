# Publish Message

How an event travels from a `publish` call to a stream entry.

![Publish sequence diagram](/redis/seq-publish.svg)

[`RedisStreamPublisher`](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.14-alpha/ktor-batterypack-redis/src/main/kotlin/io/github/ktor_batterypack/redis_stream/RedisStreamPublisher.kt) serializes the payload to JSON and writes one flat field map with `XADD`. The payload goes under the reserved `_p` key, and every header becomes another field. Redis generates the entry ID.

**`publish` doesn't wait for Redis.** It hands the `XADD` to the shared Lettuce connection and returns. It returns nothing: the entry ID Redis sends back is discarded, and a failed write isn't reported to the caller. Only a payload that can't be serialized throws from `publish` itself. While Redis is unreachable, Lettuce keeps the command in memory and sends it after reconnecting. If the process dies first, the message is lost.

**Every publish trims the stream.** The `XADD` carries `MINID ~`, which removes entries older than the retention window. Retention is two hours by default (`redis.streams.publisher.retentionMs`), and a `retentionDuration` argument overrides it for one publish. The `~` makes the trimming approximate: Redis removes old entries in whole blocks, so a few entries can outlive the window.

A stream here is a transport, not a log. Once an entry is trimmed, it's gone. If you need an audit trail, write it to your database when you handle the event. The wire format and retention are documented in [Redis Streams](/redis/redis-streams#the-wire-format).
