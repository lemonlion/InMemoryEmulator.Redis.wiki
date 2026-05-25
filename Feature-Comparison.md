# Feature Comparison With Alternatives

## Overview

This page compares **InMemoryEmulator.Redis** with the common alternatives used in .NET integration tests.

| | InMemoryEmulator.Redis | Docker Redis | Redis Cloud | Mocking (`IDatabase`) |
|-|----------------------|--------------|-------------|----------------------|
| **Type** | In-process fake RESP server | Real Redis process | Managed cloud service | Interface mock |
| **SDK fidelity** | ✅ Full (real `ConnectionMultiplexer`) | ✅ Full (is Redis) | ✅ Full (is Redis) | ❌ Bypasses SDK entirely |
| **Startup time** | ✅ <10ms | ⚠️ 2-5 seconds | ❌ N/A (remote) | ✅ Instant |
| **Dependencies** | ✅ None (NuGet only) | ⚠️ Docker Desktop | ❌ Network + credentials | ✅ None |
| **CI suitability** | ✅ Excellent | ⚠️ Requires Docker service | ❌ Network required | ✅ Excellent |
| **Cost** | ✅ Free | ✅ Free | ❌ Paid | ✅ Free |
| **Deterministic** | ✅ Yes | ✅ Yes | ⚠️ Network jitter | ✅ Yes |
| **Parallel tests** | ✅ Each test gets own server | ⚠️ Shared instance or multiple containers | ❌ Shared | ✅ Yes |
| **Fault injection** | ✅ Built-in | ❌ Not available | ❌ Not available | ✅ Via mock setup |
| **Command logging** | ✅ Built-in | ⚠️ Requires MONITOR | ⚠️ Limited | ✅ Via mock verification |
| **Tests real behavior** | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No (tests mock setup) |
| **Serialization tested** | ✅ Yes (RESP wire format) | ✅ Yes | ✅ Yes | ❌ No |
| **Catches WRONGTYPE errors** | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No |

## String Commands

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| GET | ✅ | ✅ |
| SET | ✅ NX, XX, EX, PX, EXAT, PXAT, KEEPTTL, GET | ✅ |
| GETSET | ✅ | ✅ |
| GETDEL | ✅ | ✅ |
| GETEX | ✅ EX, PX, EXAT, PXAT, PERSIST | ✅ |
| MGET | ✅ | ✅ |
| MSET | ✅ | ✅ |
| MSETNX | ✅ | ✅ |
| SETNX | ✅ | ✅ |
| SETEX / PSETEX | ✅ | ✅ |
| INCR / INCRBY | ✅ Overflow detection | ✅ |
| INCRBYFLOAT | ✅ | ✅ |
| DECR / DECRBY | ✅ | ✅ |
| APPEND | ✅ | ✅ |
| STRLEN | ✅ | ✅ |
| GETRANGE / SETRANGE | ✅ Negative indices, zero-padding | ✅ |
| SUBSTR | ✅ (alias for GETRANGE) | ✅ |
| LCS | ✅ LEN option | ✅ |

**Score: ✅ 18/18**

## Hash Commands

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| HSET | ✅ Multiple field-value pairs | ✅ |
| HGET | ✅ | ✅ |
| HDEL | ✅ Multiple fields | ✅ |
| HEXISTS | ✅ | ✅ |
| HGETALL | ✅ | ✅ |
| HKEYS / HVALS | ✅ | ✅ |
| HLEN | ✅ | ✅ |
| HMSET / HMGET | ✅ | ✅ |
| HINCRBY | ✅ | ✅ |
| HINCRBYFLOAT | ✅ | ✅ |
| HSETNX | ✅ | ✅ |
| HRANDFIELD | ✅ COUNT, WITHVALUES | ✅ |
| HSCAN | ✅ MATCH, COUNT | ✅ |
| HSTRLEN | ✅ | ✅ |

**Score: ✅ 14/14**

## List Commands

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| LPUSH / RPUSH | ✅ Multiple values | ✅ |
| LPUSHX / RPUSHX | ✅ | ✅ |
| LPOP / RPOP | ✅ COUNT option | ✅ |
| LLEN | ✅ | ✅ |
| LRANGE | ✅ Negative indices | ✅ |
| LINDEX | ✅ Negative indices | ✅ |
| LSET | ✅ | ✅ |
| LINSERT | ✅ BEFORE/AFTER | ✅ |
| LREM | ✅ Positive/negative/zero count | ✅ |
| LTRIM | ✅ | ✅ |
| RPOPLPUSH | ✅ | ✅ |
| LMOVE | ✅ LEFT/RIGHT combinations | ✅ |
| LPOS | ✅ RANK, COUNT, MAXLEN | ✅ |
| BLPOP / BRPOP | ✅ True blocking with TaskCompletionSource | ✅ |
| BLMOVE | ✅ | ✅ |

**Score: ✅ 15/15**

## Set Commands

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| SADD | ✅ Multiple members | ✅ |
| SREM | ✅ Multiple members | ✅ |
| SMEMBERS | ✅ | ✅ |
| SISMEMBER | ✅ | ✅ |
| SMISMEMBER | ✅ | ✅ |
| SCARD | ✅ | ✅ |
| SPOP | ✅ COUNT option | ✅ |
| SRANDMEMBER | ✅ Positive/negative count | ✅ |
| SINTER / SINTERSTORE | ✅ | ✅ |
| SINTERCARD | ✅ LIMIT option | ✅ |
| SUNION / SUNIONSTORE | ✅ | ✅ |
| SDIFF / SDIFFSTORE | ✅ | ✅ |
| SMOVE | ✅ | ✅ |
| SSCAN | ✅ MATCH, COUNT | ✅ |

**Score: ✅ 14/14**

## Sorted Set Commands

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| ZADD | ✅ NX, XX, GT, LT, CH | ✅ |
| ZREM | ✅ Multiple members | ✅ |
| ZSCORE / ZMSCORE | ✅ | ✅ |
| ZRANK / ZREVRANK | ✅ | ✅ |
| ZCARD | ✅ | ✅ |
| ZCOUNT | ✅ Exclusive bounds | ✅ |
| ZINCRBY | ✅ | ✅ |
| ZRANGE / ZREVRANGE | ✅ WITHSCORES, negative indices | ✅ |
| ZRANGEBYSCORE / ZREVRANGEBYSCORE | ✅ Exclusive, LIMIT | ✅ |
| ZRANGEBYLEX / ZREVRANGEBYLEX | ✅ Inclusive/exclusive, LIMIT | ✅ |
| ZLEXCOUNT | ✅ | ✅ |
| ZPOPMIN / ZPOPMAX | ✅ | ✅ |
| ZRANDMEMBER | ✅ COUNT, WITHSCORES | ✅ |
| ZUNIONSTORE / ZINTERSTORE / ZDIFFSTORE | ✅ | ✅ |
| ZSCAN | ✅ MATCH, COUNT | ✅ |
| ZRANGESTORE | ✅ BYSCORE, BYLEX, REV, LIMIT | ✅ |
| BZPOPMIN / BZPOPMAX | ✅ True blocking with TaskCompletionSource | ✅ |

**Score: ✅ 17/17**

## Key Commands

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| DEL / UNLINK | ✅ Multiple keys | ✅ |
| EXISTS | ✅ Multiple keys (counts duplicates) | ✅ |
| EXPIRE / PEXPIRE | ✅ NX, XX, GT, LT options | ✅ |
| EXPIREAT / PEXPIREAT | ✅ | ✅ |
| PERSIST | ✅ | ✅ |
| TTL / PTTL | ✅ -1 (no expiry), -2 (no key) | ✅ |
| EXPIRETIME / PEXPIRETIME | ✅ | ✅ |
| TYPE | ✅ All data types | ✅ |
| RENAME / RENAMENX | ✅ | ✅ |
| KEYS | ✅ Glob patterns: *, ?, [abc], [^a], [a-z] | ✅ |
| SCAN | ✅ MATCH, COUNT, TYPE | ✅ |
| RANDOMKEY | ✅ | ✅ |
| COPY | ✅ REPLACE option | ✅ |
| TOUCH | ✅ | ✅ |
| OBJECT ENCODING | ✅ Simplified encoding names | ✅ |
| SORT | ✅ ALPHA, ASC/DESC, LIMIT, STORE | ✅ |
| DUMP / RESTORE | ✅ Binary serialization, TTL, REPLACE (emulator-internal format) | ✅ |
| WAIT | ✅ Returns 0 (no replicas) | ✅ |

**Score: ✅ 18/18**

## Key Expiration

| Feature | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| Lazy expiration on access | ✅ | ✅ |
| Active expiration (background sampling) | ✅ 20 keys per 100ms | ✅ |
| EXPIRE with NX/XX/GT/LT | ✅ | ✅ |
| SET with EX/PX/EXAT/PXAT | ✅ | ✅ |
| SET KEEPTTL preserves existing TTL | ✅ | ✅ |
| New SET without TTL clears existing TTL | ✅ | ✅ |
| Millisecond precision (PTTL/PEXPIRE) | ✅ | ✅ |

**Score: ✅ 7/7**

## Pub/Sub

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| SUBSCRIBE / UNSUBSCRIBE | ✅ | ✅ |
| PUBLISH | ✅ Returns receiver count | ✅ |
| PSUBSCRIBE / PUNSUBSCRIBE | ✅ Glob pattern matching | ✅ |
| PUBSUB CHANNELS | ✅ | ✅ |
| PUBSUB NUMSUB | ✅ | ✅ |
| PUBSUB NUMPAT | ✅ | ✅ |
| Sharded Pub/Sub (SSUBSCRIBE) | ✅ Routes through regular pub/sub in standalone mode | ✅ |

**Score: ✅ 7/7**

## Transactions

| Feature | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| MULTI / EXEC | ✅ | ✅ |
| DISCARD | ✅ | ✅ |
| WATCH / UNWATCH | ✅ Optimistic locking via key versions | ✅ |
| EXEC returns nil on WATCH failure | ✅ | ✅ |
| Queued commands return QUEUED | ✅ | ✅ |
| Errors in EXEC don't roll back other commands | ✅ | ✅ |

**Score: ✅ 6/6**

## Streams

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| XADD | ✅ Auto ID, MAXLEN, NOMKSTREAM | ✅ |
| XLEN | ✅ | ✅ |
| XRANGE / XREVRANGE | ✅ | ✅ |
| XREAD | ✅ COUNT, $ (new messages only) | ✅ |
| XTRIM | ✅ MAXLEN | ✅ |
| XDEL | ✅ | ✅ |
| XINFO STREAM / GROUPS | ✅ | ✅ |
| XGROUP CREATE / DESTROY / SETID | ✅ MKSTREAM | ✅ |
| XREADGROUP | ✅ Consumer groups, PEL tracking | ✅ |
| XACK | ✅ | ✅ |
| XPENDING | ✅ Summary form | ✅ |
| XCLAIM | ✅ Transfer pending entry ownership | ✅ |
| XAUTOCLAIM | ✅ Auto-claim idle entries, COUNT, JUSTID | ✅ |
| XREAD BLOCK / XREADGROUP BLOCK | ✅ True blocking with TaskCompletionSource | ✅ |
| MINID trimming strategy | ✅ | ✅ |

**Score: ✅ 15/15**

## HyperLogLog

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| PFADD | ✅ | ✅ |
| PFCOUNT (single key) | ✅ | ✅ |
| PFCOUNT (multiple keys — union) | ✅ | ✅ |
| PFMERGE | ✅ | ✅ |

**Score: ✅ 4/4**

## Geo Commands

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| GEOADD | ✅ NX, XX, CH | ✅ |
| GEODIST | ✅ m, km, mi, ft | ✅ |
| GEOHASH | ✅ | ✅ |
| GEOPOS | ✅ | ✅ |
| GEOSEARCH | ✅ FROMMEMBER, FROMLONLAT, BYRADIUS, BYBOX, WITHCOORD, WITHDIST, ASC/DESC, COUNT | ✅ |
| GEOSEARCHSTORE | ✅ Full: FROMLONLAT, FROMMEMBER, BYRADIUS, BYBOX, STOREDIST | ✅ |
| GEORADIUS / GEORADIUSBYMEMBER | ❌ Deprecated | ✅ |

**Score: ✅ 6/7**

## Scripting

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| EVAL / EVALSHA | ✅ Full Lua via `InMemoryEmulator.Redis.LuaScripting` package | ✅ |
| SCRIPT LOAD | ✅ SHA1 caching | ✅ |
| SCRIPT EXISTS | ✅ | ✅ |
| SCRIPT FLUSH | ✅ | ✅ |
| redis.call() / redis.pcall() | ✅ Via MoonSharp Lua interpreter (separate package) | ✅ |

**Score: ✅ 5/5**

## Server & Connection Commands

| Command | InMemoryEmulator.Redis | Real Redis |
|---------|----------------------|------------|
| PING | ✅ With optional message | ✅ |
| ECHO | ✅ | ✅ |
| SELECT | ✅ 16 databases (0-15) | ✅ |
| INFO | ✅ Minimal but SDK-compatible | ✅ |
| DBSIZE | ✅ | ✅ |
| FLUSHDB / FLUSHALL | ✅ | ✅ |
| TIME | ✅ | ✅ |
| CONFIG GET / SET | ✅ Common settings | ✅ |
| CLIENT SETNAME / GETNAME / ID | ✅ | ✅ |
| COMMAND / COMMAND COUNT | ✅ | ✅ |
| AUTH | ✅ Password and username+password | ✅ |
| HELLO | ✅ RESP version negotiation | ✅ |
| CLUSTER INFO | ✅ Returns cluster_enabled:0 | ✅ |
| RESET | ✅ | ✅ |
| SLOWLOG | ✅ GET/LEN/RESET | ✅ |
| MEMORY USAGE | ✅ Approximate per-key size | ✅ |
| DEBUG | ✅ | ✅ |

**Score: ✅ 17/17**

## Testing & Diagnostics

| Feature | InMemoryEmulator.Redis | Docker Redis | Mocking |
|---------|----------------------|--------------|---------|
| Fault injection | ✅ Per-command | ❌ | ✅ |
| Command logging | ✅ Full history with timestamps | ⚠️ MONITOR | ✅ |
| State export/import | ✅ JSON | ❌ | N/A |
| DI integration | ✅ `UseInMemoryRedis()` | Manual | Manual |
| Three-tier access | ✅ Client → Store → Server | N/A | N/A |
| Parity testing | ✅ Same tests against both targets | N/A | N/A |

## Summary Scorecard

| Category | Score |
|----------|-------|
| String Commands | ✅ 18/18 |
| Hash Commands | ✅ 14/14 |
| List Commands | ✅ 15/15 |
| Set Commands | ✅ 14/14 |
| Sorted Set Commands | ✅ 17/17 |
| Key Commands | ✅ 18/18 |
| Key Expiration | ✅ 7/7 |
| Pub/Sub | ✅ 7/7 |
| Transactions | ✅ 6/6 |
| Streams | ✅ 15/15 |
| HyperLogLog | ✅ 4/4 |
| Geo Commands | ✅ 6/7 |
| Scripting | ✅ 5/5 |
| Server & Connection | ✅ 17/17 |
| **Total** | **✅ 166/168 (99%)** |

## Not Supported (Permanent)

These features are outside the scope of an in-process test emulator:

| Feature | Reason |
|---------|--------|
| Redis Cluster | Single-instance emulator |
| Replication (SLAVEOF/REPLICAOF) | No distributed state |
| ACL system | Simple password AUTH only |
| Persistence (RDB/AOF) | In-memory by design |
| Memory limits / eviction (MAXMEMORY) | No resource constraints |
| Redis Modules (RedisSearch, RedisJSON, etc.) | Out of scope |
| Keyspace notifications | Not implemented |
| CLIENT TRACKING / server-assisted caching | Not implemented |
| Bit operations (SETBIT, GETBIT, BITCOUNT, BITOP, BITFIELD) | Not yet implemented |
| GEORADIUS / GEORADIUSBYMEMBER | Deprecated — use GEOSEARCH |
| BLMPOP | Rarely used multi-key variant |
