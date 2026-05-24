# Known Limitations

## Permanent Limitations

These will never be supported — they are outside the scope of an in-process test emulator:

| Feature | Reason |
|---------|--------|
| Cluster mode | Single-instance emulator only |
| Replication (SLAVEOF, REPLICAOF) | No distributed state |
| ACL system | Only simple password AUTH supported |
| Persistence (RDB/AOF) | In-memory only by design |
| Memory limits / eviction | No MAXMEMORY, LRU/LFU |
| Redis Modules (RedisSearch, RedisJSON) | Not applicable |

## Simplified Behaviors

These features are present but behave slightly differently:

| Feature | Emulator Behavior | Real Redis Behavior |
|---------|-------------------|---------------------|
| Blocking commands (BLPOP, BRPOP) | Not yet implemented | Block until element available or timeout |
| SLOWLOG | Accepts command, no real tracking | Tracks slow queries |
| INFO | Returns static/minimal values | Returns live metrics |
| OBJECT ENCODING | Returns simplified encoding names | Returns actual internal encoding |
| Active expiry timing | May differ slightly | Samples 20 keys per 100ms cycle |
| WAIT | Always returns 0 | Returns replica acknowledgment count |

## Not Yet Implemented

| Feature | Phase |
|---------|-------|
| HyperLogLog (PFADD, PFCOUNT, PFMERGE) | Phase 7 |
| Geo (GEOADD, GEODIST, GEOSEARCH) | Phase 7 |
| Streams (XADD, XREAD, XGROUP) | Phase 8 |
| Lua Scripting (EVAL, EVALSHA) | Phase 9 |
| Blocking list commands (BLPOP, BRPOP) | Future |
| SORT with BY/GET patterns | Future |

## Reporting Issues

If you find a behavioral difference between the emulator and real Redis that isn't listed here, please report it. The goal is **complete parity** — any divergence is considered a bug.
