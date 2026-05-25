# Feature Comparison

> **Applies to**: InMemoryEmulator.Redis v1.0.0+

## In-Memory Emulator vs Alternatives

| Feature | InMemoryEmulator.Redis | Docker Redis | Redis Cloud | Mocking (`IDatabase`) |
|---------|:---:|:---:|:---:|:---:|
| **Type** | In-process fake RESP server | Real Redis process | Managed cloud service | Interface mock |
| **SDK fidelity** | ✅ Full (`ConnectionMultiplexer`) | ✅ Full (is Redis) | ✅ Full (is Redis) | ❌ Bypasses SDK entirely |
| **Startup time** | ✅ <10 ms | ⚠️ 2–5 s | ❌ N/A (remote) | ✅ Instant |
| **Dependencies** | ✅ None (NuGet only) | ⚠️ Docker Desktop | ❌ Network + credentials | ✅ None |
| **CI suitability** | ✅ Excellent | ⚠️ Requires Docker service | ❌ Network required | ✅ Excellent |
| **Cost** | ✅ Free | ✅ Free | ❌ Paid | ✅ Free |
| **Deterministic** | ✅ Yes | ✅ Yes | ⚠️ Network jitter | ✅ Yes |
| **Parallel tests** | ✅ Each test gets own server | ⚠️ Shared / multiple containers | ❌ Shared | ✅ Yes |
| **Fault injection** | ✅ Built-in | ❌ Not available | ❌ Not available | ✅ Via mock setup |
| **Command logging** | ✅ Built-in | ⚠️ Requires MONITOR | ⚠️ Limited | ✅ Via mock verification |
| **Tests real behavior** | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No (tests mock setup) |
| **Serialization tested** | ✅ Yes (RESP wire format) | ✅ Yes | ✅ Yes | ❌ No |
| **Catches WRONGTYPE errors** | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No |

---

## Detailed Feature Parity

Legend:
- ✅ = Full support
- ⚠️ = Partial support (details in Notes)
- ❌ = Not supported

### String Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **GET** | ✅ | ✅ | |
| **SET** | ✅ | ✅ | |
| ↳ NX (only if not exists) | ✅ | ✅ | |
| ↳ XX (only if exists) | ✅ | ✅ | |
| ↳ EX seconds | ✅ | ✅ | |
| ↳ PX milliseconds | ✅ | ✅ | |
| ↳ EXAT unix-time-seconds | ✅ | ✅ | |
| ↳ PXAT unix-time-milliseconds | ✅ | ✅ | |
| ↳ KEEPTTL | ✅ | ✅ | |
| ↳ GET (return old value) | ✅ | ✅ | |
| **GETSET** | ✅ | ✅ | Deprecated since 6.2.0 |
| **GETDEL** | ✅ | ✅ | |
| **GETEX** | ✅ | ✅ | |
| ↳ EX / PX / EXAT / PXAT | ✅ | ✅ | |
| ↳ PERSIST | ✅ | ✅ | |
| **MGET** | ✅ | ✅ | |
| **MSET** | ✅ | ✅ | |
| **MSETNX** | ✅ | ✅ | Atomic all-or-nothing |
| **SETNX** | ✅ | ✅ | Deprecated since 2.6.12 |
| **SETEX** | ✅ | ✅ | Deprecated since 2.6.12 |
| **PSETEX** | ✅ | ✅ | Deprecated since 2.6.12 |
| **INCR** | ✅ | ✅ | Overflow detection |
| **INCRBY** | ✅ | ✅ | Overflow detection |
| **INCRBYFLOAT** | ✅ | ✅ | |
| **DECR** | ✅ | ✅ | Overflow detection |
| **DECRBY** | ✅ | ✅ | Overflow detection |
| **APPEND** | ✅ | ✅ | |
| **STRLEN** | ✅ | ✅ | |
| **GETRANGE** | ✅ | ✅ | Negative indices, zero-padding |
| **SETRANGE** | ✅ | ✅ | Zero-padding |
| **SUBSTR** | ✅ | ✅ | Deprecated — alias for GETRANGE |
| **LCS** | ✅ | ✅ | |
| ↳ LEN | ✅ | ✅ | |
| ↳ IDX | ✅ | ✅ | |
| ↳ MINMATCHLEN | ✅ | ✅ | |
| ↳ WITHMATCHLEN | ✅ | ✅ | |

**String Commands: ✅ 22 of 22**

### Bitmap Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **SETBIT** | ❌ | ✅ | Set bit at offset |
| **GETBIT** | ❌ | ✅ | Get bit at offset |
| **BITCOUNT** | ❌ | ✅ | Count set bits in a range |
| **BITOP** | ❌ | ✅ | AND, OR, XOR, NOT between keys |
| **BITFIELD** | ❌ | ✅ | GET, SET, INCRBY, OVERFLOW |
| **BITFIELD_RO** | ❌ | ✅ | Read-only variant |
| **BITPOS** | ❌ | ✅ | Find first 0 or 1 bit |

**Bitmap Commands: ❌ 0 of 7**

### Hash Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **HSET** | ✅ | ✅ | Multiple field-value pairs |
| **HGET** | ✅ | ✅ | |
| **HDEL** | ✅ | ✅ | Multiple fields |
| **HEXISTS** | ✅ | ✅ | |
| **HGETALL** | ✅ | ✅ | |
| **HKEYS** | ✅ | ✅ | |
| **HVALS** | ✅ | ✅ | |
| **HLEN** | ✅ | ✅ | |
| **HMSET** | ✅ | ✅ | Deprecated since 4.0.0 |
| **HMGET** | ✅ | ✅ | |
| **HINCRBY** | ✅ | ✅ | |
| **HINCRBYFLOAT** | ✅ | ✅ | |
| **HSETNX** | ✅ | ✅ | |
| **HRANDFIELD** | ✅ | ✅ | |
| ↳ COUNT (positive/negative) | ✅ | ✅ | |
| ↳ WITHVALUES | ✅ | ✅ | |
| **HSCAN** | ✅ | ✅ | MATCH, COUNT |
| **HSTRLEN** | ✅ | ✅ | |
| **Per-field expiry (Redis 7.4+)** | | | |
| **HEXPIRE** | ❌ | ✅ | Per-field expiration in seconds |
| **HEXPIREAT** | ❌ | ✅ | Per-field expiration at Unix timestamp |
| **HEXPIRETIME** | ❌ | ✅ | Get per-field expiry as Unix timestamp |
| **HPEXPIRE** | ❌ | ✅ | Per-field expiration in milliseconds |
| **HPEXPIREAT** | ❌ | ✅ | Per-field expiration at Unix timestamp (ms) |
| **HPEXPIRETIME** | ❌ | ✅ | Get per-field expiry as Unix timestamp (ms) |
| **HPERSIST** | ❌ | ✅ | Remove per-field expiration |
| **HPTTL** | ❌ | ✅ | Per-field time-to-live in milliseconds |
| **HTTL** | ❌ | ✅ | Per-field time-to-live in seconds |
| **HGETDEL** | ❌ | ✅ | Get field value and delete it |
| **HGETEX** | ❌ | ✅ | Get field value with expiry modification |
| **HSETEX** | ❌ | ✅ | Set field with per-field expiration |

**Hash Commands: ✅ 16 of 28** (16 of 16 core; 0 of 12 per-field expiry)

### List Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **LPUSH** | ✅ | ✅ | Multiple values |
| **RPUSH** | ✅ | ✅ | Multiple values |
| **LPUSHX** | ✅ | ✅ | |
| **RPUSHX** | ✅ | ✅ | |
| **LPOP** | ✅ | ✅ | COUNT option |
| **RPOP** | ✅ | ✅ | COUNT option |
| **LLEN** | ✅ | ✅ | |
| **LRANGE** | ✅ | ✅ | Negative indices |
| **LINDEX** | ✅ | ✅ | Negative indices |
| **LSET** | ✅ | ✅ | |
| **LINSERT** | ✅ | ✅ | BEFORE / AFTER |
| **LREM** | ✅ | ✅ | Positive / negative / zero count |
| **LTRIM** | ✅ | ✅ | |
| **RPOPLPUSH** | ✅ | ✅ | Deprecated since 6.2.0 — use LMOVE |
| **LMOVE** | ✅ | ✅ | LEFT / RIGHT combinations |
| **LPOS** | ✅ | ✅ | |
| ↳ RANK | ✅ | ✅ | |
| ↳ COUNT | ✅ | ✅ | |
| ↳ MAXLEN | ✅ | ✅ | |
| **BLPOP** | ✅ | ✅ | True blocking with TaskCompletionSource |
| **BRPOP** | ✅ | ✅ | True blocking with TaskCompletionSource |
| **BLMOVE** | ✅ | ✅ | True blocking with TaskCompletionSource |
| **BRPOPLPUSH** | ❌ | ✅ | Deprecated since 6.2.0 — use BLMOVE |
| **LMPOP** | ❌ | ✅ | Redis 7.0 — pop from multiple lists |
| **BLMPOP** | ✅ | ✅ | Redis 7.0 — blocking LMPOP |

**List Commands: ✅ 20 of 22**

### Set Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **SADD** | ✅ | ✅ | Multiple members |
| **SREM** | ✅ | ✅ | Multiple members |
| **SMEMBERS** | ✅ | ✅ | |
| **SISMEMBER** | ✅ | ✅ | |
| **SMISMEMBER** | ✅ | ✅ | |
| **SCARD** | ✅ | ✅ | |
| **SPOP** | ✅ | ✅ | COUNT option |
| **SRANDMEMBER** | ✅ | ✅ | Positive / negative count |
| **SINTER** | ✅ | ✅ | |
| **SINTERCARD** | ✅ | ✅ | LIMIT option |
| **SINTERSTORE** | ✅ | ✅ | |
| **SUNION** | ✅ | ✅ | |
| **SUNIONSTORE** | ✅ | ✅ | |
| **SDIFF** | ✅ | ✅ | |
| **SDIFFSTORE** | ✅ | ✅ | |
| **SMOVE** | ✅ | ✅ | |
| **SSCAN** | ✅ | ✅ | MATCH, COUNT |

**Set Commands: ✅ 17 of 17**

### Sorted Set Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **ZADD** | ✅ | ✅ | |
| ↳ NX (add only) | ✅ | ✅ | |
| ↳ XX (update only) | ✅ | ✅ | |
| ↳ GT (update if greater) | ✅ | ✅ | |
| ↳ LT (update if less) | ✅ | ✅ | |
| ↳ CH (return changed count) | ✅ | ✅ | |
| **ZREM** | ✅ | ✅ | Multiple members |
| **ZSCORE** | ✅ | ✅ | |
| **ZMSCORE** | ✅ | ✅ | |
| **ZRANK** | ✅ | ✅ | |
| ↳ WITHSCORE (Redis 7.2) | ❌ | ✅ | |
| **ZREVRANK** | ✅ | ✅ | |
| ↳ WITHSCORE (Redis 7.2) | ❌ | ✅ | |
| **ZCARD** | ✅ | ✅ | |
| **ZCOUNT** | ✅ | ✅ | Exclusive bounds, +inf, -inf |
| **ZINCRBY** | ✅ | ✅ | |
| **ZRANGE** | ⚠️ | ✅ | Index-based with WITHSCORES only |
| ↳ BYSCORE | ❌ | ✅ | Use ZRANGEBYSCORE or ZRANGESTORE instead |
| ↳ BYLEX | ❌ | ✅ | Use ZRANGEBYLEX or ZRANGESTORE instead |
| ↳ REV | ❌ | ✅ | Use ZREVRANGE or ZRANGESTORE instead |
| ↳ LIMIT offset count | ❌ | ✅ | Available in ZRANGESTORE |
| ↳ WITHSCORES | ✅ | ✅ | |
| **ZREVRANGE** | ✅ | ✅ | Deprecated since 6.2.0; WITHSCORES |
| **ZRANGEBYSCORE** | ✅ | ✅ | Deprecated since 6.2.0; exclusive bounds, LIMIT, WITHSCORES |
| **ZREVRANGEBYSCORE** | ✅ | ✅ | Deprecated since 6.2.0; exclusive bounds, LIMIT, WITHSCORES |
| **ZRANGEBYLEX** | ✅ | ✅ | Deprecated since 6.2.0; inclusive / exclusive, LIMIT |
| **ZREVRANGEBYLEX** | ✅ | ✅ | Deprecated since 6.2.0; inclusive / exclusive, LIMIT |
| **ZLEXCOUNT** | ✅ | ✅ | |
| **ZPOPMIN** | ✅ | ✅ | COUNT option |
| **ZPOPMAX** | ✅ | ✅ | COUNT option |
| **BZPOPMIN** | ✅ | ✅ | True blocking with TaskCompletionSource |
| **BZPOPMAX** | ✅ | ✅ | True blocking with TaskCompletionSource |
| **ZRANDMEMBER** | ✅ | ✅ | COUNT (positive / negative), WITHSCORES |
| **ZUNIONSTORE** | ⚠️ | ✅ | Sums scores; WEIGHTS and AGGREGATE not implemented |
| **ZINTERSTORE** | ⚠️ | ✅ | Sums scores; WEIGHTS and AGGREGATE not implemented |
| **ZDIFFSTORE** | ✅ | ✅ | |
| **ZSCAN** | ✅ | ✅ | MATCH, COUNT |
| **ZRANGESTORE** | ✅ | ✅ | BYSCORE, BYLEX, REV, LIMIT |
| **ZREMRANGEBYLEX** | ❌ | ✅ | Remove members in lexicographic range |
| **ZREMRANGEBYRANK** | ❌ | ✅ | Remove members by rank range |
| **ZREMRANGEBYSCORE** | ❌ | ✅ | Remove members by score range |
| **ZDIFF** | ❌ | ✅ | Non-store variant |
| **ZUNION** | ❌ | ✅ | Non-store variant |
| **ZINTER** | ❌ | ✅ | Non-store variant |
| **ZINTERCARD** | ❌ | ✅ | Redis 7.0 — intersection cardinality with LIMIT |
| **ZMPOP** | ❌ | ✅ | Redis 7.0 — pop from multiple sorted sets |
| **BZMPOP** | ❌ | ✅ | Redis 7.0 — blocking ZMPOP |

**Sorted Set Commands: ✅ 24 of 36** (2 partial)

### Key Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **DEL** | ✅ | ✅ | Multiple keys |
| **UNLINK** | ✅ | ✅ | Multiple keys (synchronous in emulator) |
| **EXISTS** | ✅ | ✅ | Multiple keys, counts duplicates |
| **EXPIRE** | ✅ | ✅ | |
| ↳ NX / XX / GT / LT options | ✅ | ✅ | |
| **PEXPIRE** | ✅ | ✅ | NX / XX / GT / LT |
| **EXPIREAT** | ✅ | ✅ | NX / XX / GT / LT |
| **PEXPIREAT** | ✅ | ✅ | NX / XX / GT / LT |
| **PERSIST** | ✅ | ✅ | |
| **TTL** | ✅ | ✅ | -1 (no expiry), -2 (no key) |
| **PTTL** | ✅ | ✅ | -1 (no expiry), -2 (no key) |
| **EXPIRETIME** | ✅ | ✅ | |
| **PEXPIRETIME** | ✅ | ✅ | |
| **TYPE** | ✅ | ✅ | All data types |
| **RENAME** | ✅ | ✅ | |
| **RENAMENX** | ✅ | ✅ | |
| **KEYS** | ✅ | ✅ | Glob patterns: `*`, `?`, `[abc]`, `[^a]`, `[a-z]` |
| **SCAN** | ✅ | ✅ | |
| ↳ MATCH pattern | ✅ | ✅ | |
| ↳ COUNT hint | ✅ | ✅ | |
| ↳ TYPE filter | ✅ | ✅ | |
| **RANDOMKEY** | ✅ | ✅ | |
| **COPY** | ✅ | ✅ | |
| ↳ REPLACE | ✅ | ✅ | |
| ↳ DESTINATION DB | ✅ | ✅ | |
| **TOUCH** | ✅ | ✅ | |
| **OBJECT** | ⚠️ | ✅ | |
| ↳ ENCODING | ⚠️ | ✅ | Returns simplified encoding names |
| ↳ REFCOUNT | ✅ | ✅ | Always returns 1 |
| ↳ IDLETIME | ✅ | ✅ | Always returns 0 |
| ↳ FREQ | ✅ | ✅ | Always returns 0 |
| ↳ HELP | ✅ | ✅ | |
| **DUMP** | ⚠️ | ✅ | Emulator-internal format (not cross-compatible with real Redis) |
| **RESTORE** | ⚠️ | ✅ | Emulator-internal format, TTL, REPLACE |
| **SORT** | ⚠️ | ✅ | ALPHA, ASC/DESC, LIMIT, STORE — BY/GET patterns accepted but ignored |
| **SORT_RO** | ⚠️ | ✅ | Same limitations as SORT |
| **WAIT** | ✅ | ✅ | Always returns 0 (no replicas) |
| **MOVE** | ❌ | ✅ | Move key between databases |
| **MIGRATE** | ❌ | ✅ | Multi-instance operation |
| **WAITAOF** | ❌ | ✅ | Redis 7.2 — no AOF in emulator |

**Key Commands: ✅ 27 of 30** (4 partial)

### Key Expiration Behavior

| Feature | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| Lazy expiration on access | ✅ | ✅ | |
| Active expiration (background) | ✅ | ✅ | 20 keys sampled per 100 ms |
| EXPIRE with NX / XX / GT / LT | ✅ | ✅ | |
| SET with EX / PX / EXAT / PXAT | ✅ | ✅ | |
| SET KEEPTTL preserves existing TTL | ✅ | ✅ | |
| New SET without TTL clears existing TTL | ✅ | ✅ | |
| Millisecond precision (PTTL / PEXPIRE) | ✅ | ✅ | |

**Key Expiration: ✅ 7 of 7**

### HyperLogLog Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **PFADD** | ✅ | ✅ | |
| **PFCOUNT** (single key) | ✅ | ✅ | |
| **PFCOUNT** (multiple keys — union) | ✅ | ✅ | |
| **PFMERGE** | ✅ | ✅ | |

**HyperLogLog Commands: ✅ 3 of 3**

### Pub/Sub Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **SUBSCRIBE** | ✅ | ✅ | |
| **UNSUBSCRIBE** | ✅ | ✅ | |
| **PUBLISH** | ✅ | ✅ | Returns receiver count |
| **PSUBSCRIBE** | ✅ | ✅ | Glob pattern matching |
| **PUNSUBSCRIBE** | ✅ | ✅ | |
| **PUBSUB** | ✅ | ✅ | |
| ↳ CHANNELS | ✅ | ✅ | Pattern filtering |
| ↳ NUMSUB | ✅ | ✅ | |
| ↳ NUMPAT | ✅ | ✅ | |
| ↳ SHARDCHANNELS | ✅ | ✅ | Routes through regular channels (standalone) |
| ↳ SHARDNUMSUB | ✅ | ✅ | Routes through regular channels (standalone) |
| **SSUBSCRIBE** | ✅ | ✅ | Routes through regular pub/sub (standalone mode) |
| **SUNSUBSCRIBE** | ✅ | ✅ | Routes through regular pub/sub (standalone mode) |
| **SPUBLISH** | ❌ | ✅ | Sharded publish — not yet implemented |

**Pub/Sub Commands: ✅ 12 of 13**

### Transaction Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **MULTI** | ✅ | ✅ | Prevents nesting |
| **EXEC** | ✅ | ✅ | Returns nil on WATCH failure |
| **DISCARD** | ✅ | ✅ | |
| **WATCH** | ✅ | ✅ | Optimistic locking via key versions |
| **UNWATCH** | ✅ | ✅ | |
| Queued commands return QUEUED | ✅ | ✅ | |
| Errors in EXEC don't roll back others | ✅ | ✅ | |

**Transaction Commands: ✅ 5 of 5**

### Stream Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **XADD** | ✅ | ✅ | |
| ↳ Auto-generated IDs | ✅ | ✅ | |
| ↳ MAXLEN / ~ (approximate) | ✅ | ✅ | |
| ↳ MINID / ~ (approximate) | ✅ | ✅ | |
| ↳ NOMKSTREAM | ✅ | ✅ | |
| **XLEN** | ✅ | ✅ | |
| **XRANGE** | ✅ | ✅ | COUNT option |
| **XREVRANGE** | ✅ | ✅ | COUNT option |
| **XREAD** | ✅ | ✅ | |
| ↳ COUNT | ✅ | ✅ | |
| ↳ BLOCK | ✅ | ✅ | True blocking with TaskCompletionSource |
| ↳ $ (new messages only) | ✅ | ✅ | |
| **XTRIM** | ✅ | ✅ | MAXLEN, MINID, ~ |
| **XDEL** | ✅ | ✅ | |
| **XINFO** | ⚠️ | ✅ | |
| ↳ STREAM | ✅ | ✅ | |
| ↳ GROUPS | ✅ | ✅ | |
| ↳ CONSUMERS | ❌ | ✅ | List consumers in a group |
| **XGROUP** | ⚠️ | ✅ | |
| ↳ CREATE | ✅ | ✅ | MKSTREAM option |
| ↳ DESTROY | ✅ | ✅ | |
| ↳ SETID | ✅ | ✅ | |
| ↳ CREATECONSUMER | ❌ | ✅ | Explicitly create a consumer |
| ↳ DELCONSUMER | ❌ | ✅ | Delete a consumer from a group |
| **XREADGROUP** | ✅ | ✅ | |
| ↳ GROUP consumer | ✅ | ✅ | |
| ↳ COUNT | ✅ | ✅ | |
| ↳ BLOCK | ✅ | ✅ | True blocking |
| ↳ NOACK | ✅ | ✅ | |
| **XACK** | ✅ | ✅ | |
| **XPENDING** | ⚠️ | ✅ | |
| ↳ Summary form | ✅ | ✅ | |
| ↳ Extended/range form | ❌ | ✅ | Returns empty array |
| **XCLAIM** | ✅ | ✅ | Transfer pending entry ownership |
| **XAUTOCLAIM** | ✅ | ✅ | |
| ↳ COUNT | ✅ | ✅ | |
| ↳ JUSTID | ✅ | ✅ | |
| **XSETID** | ❌ | ✅ | Set last ID of a stream |

**Stream Commands: ✅ 14 of 18** (3 partial)

### Geo Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **GEOADD** | ✅ | ✅ | |
| ↳ NX (add only) | ✅ | ✅ | |
| ↳ XX (update only) | ✅ | ✅ | |
| ↳ CH (return changed count) | ✅ | ✅ | |
| **GEODIST** | ✅ | ✅ | m, km, mi, ft |
| **GEOHASH** | ✅ | ✅ | |
| **GEOPOS** | ✅ | ✅ | |
| **GEOSEARCH** | ✅ | ✅ | |
| ↳ FROMMEMBER | ✅ | ✅ | |
| ↳ FROMLONLAT | ✅ | ✅ | |
| ↳ BYRADIUS | ✅ | ✅ | |
| ↳ BYBOX | ✅ | ✅ | |
| ↳ ASC / DESC | ✅ | ✅ | |
| ↳ COUNT | ✅ | ✅ | |
| ↳ WITHCOORD | ✅ | ✅ | |
| ↳ WITHDIST | ✅ | ✅ | |
| **GEOSEARCHSTORE** | ✅ | ✅ | |
| ↳ STOREDIST | ✅ | ✅ | |
| **GEORADIUS** | ❌ | ✅ | Deprecated since 6.2.0 — use GEOSEARCH |
| **GEORADIUS_RO** | ❌ | ✅ | Deprecated since 6.2.0 — use GEOSEARCH |
| **GEORADIUSBYMEMBER** | ❌ | ✅ | Deprecated since 6.2.0 — use GEOSEARCH |
| **GEORADIUSBYMEMBER_RO** | ❌ | ✅ | Deprecated since 6.2.0 — use GEOSEARCH |

**Geo Commands: ✅ 6 of 10** (4 unsupported are deprecated)

### Scripting & Functions

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **EVAL** | ✅ | ✅ | Full Lua via `InMemoryEmulator.Redis.LuaScripting` package |
| **EVALSHA** | ✅ | ✅ | |
| **EVAL_RO** | ✅ | ✅ | |
| **EVALSHA_RO** | ✅ | ✅ | |
| **SCRIPT LOAD** | ✅ | ✅ | SHA1 caching |
| **SCRIPT EXISTS** | ✅ | ✅ | |
| **SCRIPT FLUSH** | ✅ | ✅ | |
| **SCRIPT KILL** | ❌ | ✅ | Kill running script |
| redis.call() / redis.pcall() | ✅ | ✅ | Via MoonSharp Lua interpreter |
| **FUNCTION LOAD** | ❌ | ✅ | Redis 7.0 — Functions subsystem |
| **FUNCTION LIST** | ❌ | ✅ | Redis 7.0 |
| **FUNCTION DUMP** | ❌ | ✅ | Redis 7.0 |
| **FUNCTION RESTORE** | ❌ | ✅ | Redis 7.0 |
| **FUNCTION DELETE** | ❌ | ✅ | Redis 7.0 |
| **FUNCTION FLUSH** | ❌ | ✅ | Redis 7.0 |
| **FUNCTION STATS** | ❌ | ✅ | Redis 7.0 |
| **FCALL** | ❌ | ✅ | Redis 7.0 |
| **FCALL_RO** | ❌ | ✅ | Redis 7.0 |

**Scripting: ✅ 7 of 8 (EVAL/SCRIPT)**
**Functions: ❌ 0 of 9**

### Connection Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **PING** | ✅ | ✅ | Optional message |
| **ECHO** | ✅ | ✅ | |
| **SELECT** | ✅ | ✅ | 16 databases (0–15) |
| **AUTH** | ✅ | ✅ | Password and username+password accepted (no validation) |
| **HELLO** | ✅ | ✅ | RESP version negotiation |
| **QUIT** | ✅ | ✅ | |
| **RESET** | ✅ | ✅ | Resets db, transaction state, subscriptions |
| **CLIENT** | ⚠️ | ✅ | |
| ↳ ID | ✅ | ✅ | |
| ↳ GETNAME | ✅ | ✅ | |
| ↳ SETNAME | ✅ | ✅ | |
| ↳ INFO | ✅ | ✅ | Simplified output |
| ↳ LIST | ✅ | ✅ | Simplified output |
| ↳ NO-EVICT | ✅ | ✅ | Accepted (no-op — no eviction in emulator) |
| ↳ NO-TOUCH | ✅ | ✅ | Accepted (no-op — no LRU/LFU in emulator) |
| ↳ SETINFO | ❌ | ✅ | Set client library info |
| ↳ KILL | ❌ | ✅ | Kill client connections |
| ↳ PAUSE / UNPAUSE | ❌ | ✅ | Pause/resume client processing |
| ↳ UNBLOCK | ❌ | ✅ | Unblock blocked client |
| ↳ REPLY | ❌ | ✅ | Control reply mode |
| ↳ TRACKING | ❌ | ✅ | Server-assisted client caching |
| ↳ CACHING | ❌ | ✅ | Server-assisted client caching |
| ↳ TRACKINGINFO | ❌ | ✅ | Server-assisted client caching |
| ↳ GETREDIR | ❌ | ✅ | Server-assisted client caching |

**Connection Commands: ✅ 14 of 24**

### Server Commands

| Command | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| **INFO** | ✅ | ✅ | Minimal but SDK-compatible (redis_version:7.0.0) |
| **DBSIZE** | ✅ | ✅ | |
| **TIME** | ✅ | ✅ | |
| **FLUSHDB** | ✅ | ✅ | |
| **FLUSHALL** | ✅ | ✅ | |
| **CONFIG** | ⚠️ | ✅ | |
| ↳ GET | ✅ | ✅ | Returns pattern-matched config values |
| ↳ SET | ⚠️ | ✅ | Accepted (no-op) |
| ↳ RESETSTAT | ⚠️ | ✅ | Accepted (no-op) |
| ↳ REWRITE | ⚠️ | ✅ | Accepted (no-op) |
| **COMMAND** | ⚠️ | ✅ | |
| ↳ COUNT | ✅ | ✅ | Returns 200 |
| ↳ DOCS | ⚠️ | ✅ | Returns empty array |
| ↳ INFO | ⚠️ | ✅ | Returns empty array |
| ↳ LIST | ⚠️ | ✅ | Returns empty array |
| ↳ GETKEYS | ❌ | ✅ | Return keys from a full command |
| **CLUSTER** | ⚠️ | ✅ | |
| ↳ INFO | ✅ | ✅ | Returns cluster_enabled:0 |
| ↳ MYID | ✅ | ✅ | Returns empty string |
| ↳ Other subcommands | ❌ | ✅ | Cluster management — not applicable |
| **SLOWLOG** | ⚠️ | ✅ | |
| ↳ GET | ⚠️ | ✅ | Returns empty array |
| ↳ LEN | ⚠️ | ✅ | Returns 0 |
| ↳ RESET | ✅ | ✅ | |
| **MEMORY** | ⚠️ | ✅ | |
| ↳ USAGE | ✅ | ✅ | Approximate per-key size |
| ↳ DOCTOR | ⚠️ | ✅ | Returns empty string |
| ↳ MALLOC-STATS | ⚠️ | ✅ | Returns empty string |
| ↳ STATS | ⚠️ | ✅ | Returns empty string |
| ↳ PURGE | ❌ | ✅ | |
| **DEBUG** | ⚠️ | ✅ | |
| ↳ SLEEP | ⚠️ | ✅ | Accepted (no-op) |
| ↳ Other subcommands | ❌ | ✅ | |
| **SWAPDB** | ❌ | ✅ | Returns error |
| **ACL** (all subcommands) | ❌ | ✅ | No ACL system — simple password AUTH only |
| **BGSAVE** | ❌ | ✅ | No persistence |
| **BGREWRITEAOF** | ❌ | ✅ | No persistence |
| **SAVE** | ❌ | ✅ | No persistence |
| **LASTSAVE** | ❌ | ✅ | No persistence |
| **SHUTDOWN** | ❌ | ✅ | Process lifecycle |
| **REPLICAOF / SLAVEOF** | ❌ | ✅ | No replication |
| **PSYNC / REPLCONF** | ❌ | ✅ | No replication |
| **FAILOVER** | ❌ | ✅ | No replication |
| **ROLE** | ❌ | ✅ | No replication |
| **LATENCY** (all subcommands) | ❌ | ✅ | Internal diagnostics |
| **MODULE** (all subcommands) | ❌ | ✅ | No module system |
| **MONITOR** | ❌ | ✅ | Use built-in command logging instead |
| **LOLWUT** | ❌ | ✅ | Easter egg |

### Keyspace Notifications

| Feature | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| CONFIG SET notify-keyspace-events | ❌ | ✅ | |
| \_\_keyevent@\<db\>\_\_ channels | ❌ | ✅ | |
| \_\_keyspace@\<db\>\_\_ channels | ❌ | ✅ | |

### Data Type Behavior

| Feature | In-Memory | Real Redis | Notes |
|---------|:---:|:---:|-------|
| WRONGTYPE error enforcement | ✅ | ✅ | |
| Empty key auto-deletion | ✅ | ✅ | Lists, sets, hashes, sorted sets removed when empty |
| Key version tracking | ✅ | ✅ | Used for WATCH / transaction support |
| 16 databases (SELECT 0–15) | ✅ | ✅ | |
| Binary-safe string values | ✅ | ✅ | |
| Sorted set score precision (IEEE 754 double) | ✅ | ✅ | |
| HyperLogLog 16384-register array | ✅ | ✅ | |
| Geospatial via sorted set encoding | ✅ | ✅ | |
| Stream ID ordering enforcement | ✅ | ✅ | |

---

## Summary Scorecard

| Category | Supported | Total | Coverage |
|----------|:---------:|:-----:|:--------:|
| String Commands | 22 | 22 | ✅ 100% |
| Bitmap Commands | 0 | 7 | ❌ 0% |
| Hash Commands (core) | 16 | 16 | ✅ 100% |
| Hash Commands (field expiry, Redis 7.4) | 0 | 12 | ❌ 0% |
| List Commands | 19 | 22 | ⚠️ 86% |
| Set Commands | 17 | 17 | ✅ 100% |
| Sorted Set Commands | 24 | 36 | ⚠️ 67% |
| Key Commands | 27 | 30 | ⚠️ 90% |
| Key Expiration | 7 | 7 | ✅ 100% |
| HyperLogLog Commands | 3 | 3 | ✅ 100% |
| Pub/Sub Commands | 12 | 13 | ✅ 92% |
| Transaction Commands | 5 | 5 | ✅ 100% |
| Stream Commands | 14 | 18 | ⚠️ 78% |
| Geo Commands | 6 | 10 | ⚠️ 60% |
| ↳ Excluding deprecated | 6 | 6 | ✅ 100% |
| Scripting (EVAL/SCRIPT) | 7 | 8 | ⚠️ 88% |
| Functions (Redis 7.0) | 0 | 9 | ❌ 0% |
| Connection Commands | 14 | 24 | ⚠️ 58% |
| Server Commands (core) | ~14 | ~46 | ⚠️ ~30% |

> **Note:** Server-side commands that aren't applicable to an in-process test emulator (persistence, replication, cluster management, ACL, modules) account for most of the gap. Among commands relevant to application-level integration testing, coverage is significantly higher.

---

## Not Supported (By Design)

These features are permanently out of scope for an in-process test emulator:

| Feature | Reason |
|---------|--------|
| Redis Cluster (multi-node) | Single-instance emulator |
| Replication (REPLICAOF / SLAVEOF) | No distributed state |
| Persistence (RDB / AOF / BGSAVE) | In-memory by design |
| ACL system | Simple password AUTH only |
| Memory limits / eviction (MAXMEMORY) | No resource constraints |
| Redis Modules (RedisSearch, RedisJSON, etc.) | Module ecosystem — out of scope |
| TLS / SSL | In-process; no network layer |
| CLIENT TRACKING / server-assisted caching | No invalidation table |
| MONITOR | No continuous command stream; use built-in command logging |
| FAILOVER / PSYNC / REPLCONF | No replication |
| SHUTDOWN | Process lifecycle; not applicable |
| LATENCY monitoring | No real latency to measure |
| LOLWUT | Easter egg; not applicable |

---

## Not Yet Implemented (Could Be Added)

These features are feasible and may be added in a future release:

| Feature | Notes |
|---------|-------|
| **Bitmap commands** (BITCOUNT, BITFIELD, BITOP, BITPOS, GETBIT, SETBIT) | 7 commands |
| **Sorted set removals** (ZREMRANGEBYLEX, ZREMRANGEBYRANK, ZREMRANGEBYSCORE) | Commonly used |
| **Sorted set standalone ops** (ZDIFF, ZINTER, ZUNION) | Non-store variants |
| **ZINTERCARD** | Intersection cardinality |
| **ZUNIONSTORE / ZINTERSTORE** WEIGHTS and AGGREGATE | Currently sums scores only |
| **ZRANGE** extended syntax (BYSCORE, BYLEX, REV, LIMIT) | Available in ZRANGESTORE but not ZRANGE |
| **ZRANK / ZREVRANK** WITHSCORE option | Redis 7.2+ |
| **ZMPOP / BZMPOP** | Multi-key sorted set pop |
| **LMPOP** | Non-blocking multi-key list pop |
| **BRPOPLPUSH** | Deprecated — use BLMOVE |
| **Hash per-field expiry** (HEXPIRE, HTTL, HPERSIST, etc.) | Redis 7.4+ — 12 commands |
| **HGETDEL, HGETEX, HSETEX** | Redis 7.4+ |
| **Redis Functions** (FUNCTION, FCALL, FCALL_RO) | Redis 7.0+ — 9 commands |
| **SPUBLISH** | Sharded publish |
| **XGROUP CREATECONSUMER / DELCONSUMER** | Stream consumer management |
| **XINFO CONSUMERS** | List consumers in a group |
| **XSETID** | Set stream last ID |
| **XPENDING** extended/range form | Currently returns empty array |
| **MOVE** | Move key between databases |
| **SORT / SORT_RO** BY and GET patterns | Currently accepted but silently ignored |
| **SWAPDB** | Currently returns error |
| **CLIENT SETINFO, KILL, PAUSE/UNPAUSE** | Connection management |
| **GEORADIUS / GEORADIUSBYMEMBER** | Deprecated — use GEOSEARCH |
| **SCRIPT KILL** | Kill running script |
| **Keyspace notifications** | Pub/sub on key events |

---

## Testing & Diagnostics (Emulator-Specific)

| Feature | InMemoryEmulator.Redis | Docker Redis | Mocking |
|---------|:---:|:---:|:---:|
| Fault injection | ✅ Per-command | ❌ | ✅ |
| Command logging | ✅ Full history with timestamps | ⚠️ MONITOR | ✅ |
| State export/import | ✅ JSON | ❌ | N/A |
| DI integration | ✅ `UseInMemoryRedis()` | Manual | Manual |
| Three-tier access | ✅ Client → Store → Server | N/A | N/A |
| Parity testing | ✅ Same tests against both targets | N/A | N/A |

---

## When to Use Each

### InMemoryEmulator.Redis
- Unit tests and integration tests in CI
- Local development without Docker
- Testing retry logic via fault injection
- Fast feedback loops (~1 ms startup)
- Deterministic, reproducible test runs
- No external dependencies
- Per-test isolation (each test gets its own server)

### Docker Redis
- Parity verification against real Redis
- Testing features not yet in the emulator (bitmaps, FUNCTION, etc.)
- End-to-end testing with multiple services
- Performance benchmarking

### Redis Cloud
- Final acceptance testing
- Testing with production-like data volumes
- Testing cluster / sentinel configurations
- Testing ACL and security features
- Testing persistence and replication behavior

---

## See Also

- [Getting Started](Getting-Started) — Quick setup guide
- [Known Limitations](Known-Limitations) — What the in-memory emulator doesn't support
- [Features](Features) — Full feature list
- [API Reference](API-Reference) — Programmatic API details
