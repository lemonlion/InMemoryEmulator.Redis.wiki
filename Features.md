# Features

## String Commands

| Command | Status | Notes |
|---------|--------|-------|
| GET | ✅ | |
| SET | ✅ | NX, XX, EX, PX, EXAT, PXAT, KEEPTTL, GET |
| GETSET | ✅ | |
| GETDEL | ✅ | |
| GETEX | ✅ | EX, PX, EXAT, PXAT, PERSIST |
| MGET | ✅ | |
| MSET | ✅ | |
| MSETNX | ✅ | |
| SETNX | ✅ | |
| SETEX | ✅ | |
| PSETEX | ✅ | |
| INCR | ✅ | |
| INCRBY | ✅ | |
| INCRBYFLOAT | ✅ | |
| DECR | ✅ | |
| DECRBY | ✅ | |
| APPEND | ✅ | |
| STRLEN | ✅ | |
| GETRANGE | ✅ | Negative indices supported |
| SETRANGE | ✅ | |
| SUBSTR | ✅ | Alias for GETRANGE |
| LCS | ✅ | LEN, IDX, MINMATCHLEN, WITHMATCHLEN |

## Bitmap Commands

| Command | Status | Notes |
|---------|--------|-------|
| SETBIT | ✅ | |
| GETBIT | ✅ | |
| BITCOUNT | ✅ | BYTE/BIT range |
| BITOP | ✅ | AND, OR, XOR, NOT |
| BITFIELD | ✅ | GET, SET, INCRBY, OVERFLOW (WRAP/SAT/FAIL) |
| BITFIELD_RO | ✅ | Read-only variant |
| BITPOS | ✅ | BYTE/BIT range |

## Hash Commands

| Command | Status | Notes |
|---------|--------|-------|
| HSET | ✅ | Multiple field-value pairs |
| HGET | ✅ | |
| HDEL | ✅ | |
| HEXISTS | ✅ | |
| HGETALL | ✅ | |
| HKEYS | ✅ | |
| HVALS | ✅ | |
| HLEN | ✅ | |
| HMSET | ✅ | |
| HMGET | ✅ | |
| HINCRBY | ✅ | |
| HINCRBYFLOAT | ✅ | |
| HSETNX | ✅ | |
| HRANDFIELD | ✅ | |
| HSCAN | ✅ | |
| HSTRLEN | ✅ | |
| HEXPIRE | ✅ | Per-field expiry, NX/XX/GT/LT |
| HPEXPIRE | ✅ | Per-field expiry (ms) |
| HEXPIREAT | ✅ | Per-field expiry at timestamp |
| HPEXPIREAT | ✅ | Per-field expiry at timestamp (ms) |
| HTTL | ✅ | Per-field TTL (seconds) |
| HPTTL | ✅ | Per-field TTL (ms) |
| HEXPIRETIME | ✅ | Per-field expiry timestamp |
| HPEXPIRETIME | ✅ | Per-field expiry timestamp (ms) |
| HPERSIST | ✅ | Remove per-field expiry |
| HGETDEL | ✅ | Redis 8.0+ — Get and delete fields |
| HGETEX | ✅ | Redis 8.0+ — Get with expiry modification |
| HSETEX | ✅ | Redis 8.0+ — Set with per-field expiry, FNX/FXX |

## List Commands

| Command | Status |
|---------|--------|
| LPUSH | ✅ |
| RPUSH | ✅ |
| LPUSHX | ✅ |
| RPUSHX | ✅ |
| LPOP | ✅ |
| RPOP | ✅ |
| LLEN | ✅ |
| LRANGE | ✅ |
| LINDEX | ✅ |
| LSET | ✅ |
| LINSERT | ✅ |
| LREM | ✅ |
| LTRIM | ✅ |
| RPOPLPUSH | ✅ |
| LMOVE | ✅ |
| LPOS | ✅ |
| BLPOP | ✅ |
| BRPOP | ✅ |
| BLMOVE | ✅ |
| BLMPOP | ✅ |
| LMPOP | ✅ |
| BRPOPLPUSH | ✅ |

## Set Commands

| Command | Status |
|---------|--------|
| SADD | ✅ |
| SREM | ✅ |
| SMEMBERS | ✅ |
| SISMEMBER | ✅ |
| SMISMEMBER | ✅ |
| SCARD | ✅ |
| SPOP | ✅ |
| SRANDMEMBER | ✅ |
| SINTER | ✅ |
| SINTERCARD | ✅ |
| SINTERSTORE | ✅ |
| SUNION | ✅ |
| SUNIONSTORE | ✅ |
| SDIFF | ✅ |
| SDIFFSTORE | ✅ |
| SMOVE | ✅ |
| SSCAN | ✅ |

## Sorted Set Commands

| Command | Status | Notes |
|---------|--------|-------|
| ZADD | ✅ | NX, XX, GT, LT, CH |
| ZREM | ✅ | |
| ZSCORE | ✅ | |
| ZMSCORE | ✅ | |
| ZRANK | ✅ | WITHSCORE |
| ZREVRANK | ✅ | WITHSCORE |
| ZCARD | ✅ | |
| ZCOUNT | ✅ | |
| ZINCRBY | ✅ | |
| ZRANGE | ✅ | BYSCORE, BYLEX, REV, LIMIT, WITHSCORES |
| ZREVRANGE | ✅ | |
| ZRANGEBYSCORE | ✅ | |
| ZREVRANGEBYSCORE | ✅ | |
| ZRANGEBYLEX | ✅ | |
| ZREVRANGEBYLEX | ✅ | |
| ZLEXCOUNT | ✅ | |
| ZPOPMIN | ✅ | |
| ZPOPMAX | ✅ | |
| ZRANDMEMBER | ✅ | |
| ZUNIONSTORE | ✅ | WEIGHTS, AGGREGATE (SUM/MIN/MAX) |
| ZINTERSTORE | ✅ | WEIGHTS, AGGREGATE (SUM/MIN/MAX) |
| ZDIFFSTORE | ✅ | |
| ZSCAN | ✅ | |
| ZRANGESTORE | ✅ | |
| BZPOPMIN | ✅ | |
| BZPOPMAX | ✅ | |
| ZREMRANGEBYLEX | ✅ | |
| ZREMRANGEBYRANK | ✅ | |
| ZREMRANGEBYSCORE | ✅ | |
| ZDIFF | ✅ | WITHSCORES |
| ZUNION | ✅ | WEIGHTS, AGGREGATE, WITHSCORES |
| ZINTER | ✅ | WEIGHTS, AGGREGATE, WITHSCORES |
| ZINTERCARD | ✅ | LIMIT |
| ZMPOP | ✅ | MIN/MAX, COUNT |
| BZMPOP | ✅ | Blocking |

## Key Commands

| Command | Status | Notes |
|---------|--------|-------|
| DEL | ✅ | |
| UNLINK | ✅ | |
| EXISTS | ✅ | |
| EXPIRE | ✅ | NX, XX, GT, LT options |
| PEXPIRE | ✅ | |
| EXPIREAT | ✅ | |
| PEXPIREAT | ✅ | |
| PERSIST | ✅ | |
| TTL | ✅ | |
| PTTL | ✅ | |
| EXPIRETIME | ✅ | |
| PEXPIRETIME | ✅ | |
| TYPE | ✅ | |
| RENAME | ✅ | |
| RENAMENX | ✅ | |
| KEYS | ✅ | |
| SCAN | ✅ | MATCH, COUNT, TYPE |
| RANDOMKEY | ✅ | |
| COPY | ✅ | |
| TOUCH | ✅ | |
| OBJECT | ✅ | ENCODING, REFCOUNT, IDLETIME |
| DUMP | ✅ | Emulator-internal format |
| RESTORE | ✅ | Emulator-internal format |
| SORT | ✅ | ALPHA, ASC/DESC, LIMIT, STORE, BY, GET |
| SORT_RO | ✅ | Read-only variant |
| WAIT | ✅ | |
| MOVE | ✅ | |

## Pub/Sub

| Command | Status | Notes |
|---------|--------|-------|
| SUBSCRIBE | ✅ | |
| UNSUBSCRIBE | ✅ | |
| PUBLISH | ✅ | |
| PSUBSCRIBE | ✅ | |
| PUNSUBSCRIBE | ✅ | |
| PUBSUB | ✅ | CHANNELS, NUMSUB, NUMPAT |
| SSUBSCRIBE | ✅ | Sharded pub/sub |
| SUNSUBSCRIBE | ✅ | Sharded pub/sub |
| SPUBLISH | ✅ | Sharded pub/sub |

## Transactions

| Command | Status |
|---------|--------|
| MULTI | ✅ |
| EXEC | ✅ |
| DISCARD | ✅ |
| WATCH | ✅ |
| UNWATCH | ✅ |

## HyperLogLog Commands

| Command | Status |
|---------|--------|
| PFADD | ✅ |
| PFCOUNT | ✅ |
| PFMERGE | ✅ |

## Geo Commands

| Command | Status | Notes |
|---------|--------|-------|
| GEOADD | ✅ | NX, XX, CH |
| GEODIST | ✅ | m, km, mi, ft |
| GEOHASH | ✅ | |
| GEOPOS | ✅ | |
| GEOSEARCH | ✅ | FROMMEMBER, FROMLONLAT, BYRADIUS, BYBOX |
| GEOSEARCHSTORE | ✅ | STOREDIST |
| GEORADIUS | ✅ | Deprecated — use GEOSEARCH |
| GEORADIUS_RO | ✅ | Deprecated — use GEOSEARCH |
| GEORADIUSBYMEMBER | ✅ | Deprecated — use GEOSEARCH |
| GEORADIUSBYMEMBER_RO | ✅ | Deprecated — use GEOSEARCH |

## Stream Commands

| Command | Status | Notes |
|---------|--------|-------|
| XADD | ✅ | Auto-ID, MAXLEN, MINID, NOMKSTREAM |
| XLEN | ✅ | |
| XRANGE | ✅ | COUNT |
| XREVRANGE | ✅ | COUNT |
| XREAD | ✅ | COUNT, BLOCK |
| XTRIM | ✅ | MAXLEN, MINID |
| XDEL | ✅ | |
| XINFO | ✅ | STREAM, GROUPS, CONSUMERS |
| XGROUP | ✅ | CREATE, DESTROY, SETID, CREATECONSUMER, DELCONSUMER |
| XREADGROUP | ✅ | GROUP, COUNT, BLOCK, NOACK |
| XACK | ✅ | |
| XPENDING | ✅ | Summary and extended form |
| XCLAIM | ✅ | |
| XAUTOCLAIM | ✅ | COUNT, JUSTID |
| XSETID | ✅ | |

## Scripting Commands

| Command | Status | Notes |
|---------|--------|-------|
| EVAL | ✅ | Full Lua via LuaScripting package |
| EVALSHA | ✅ | |
| EVAL_RO | ✅ | |
| EVALSHA_RO | ✅ | |
| SCRIPT LOAD | ✅ | |
| SCRIPT EXISTS | ✅ | |
| SCRIPT FLUSH | ✅ | |
| SCRIPT KILL | ✅ | No-op (synchronous execution) |

## Server Commands

| Command | Status | Notes |
|---------|--------|-------|
| PING | ✅ | |
| ECHO | ✅ | |
| INFO | ✅ | |
| SELECT | ✅ | |
| DBSIZE | ✅ | |
| FLUSHDB | ✅ | |
| FLUSHALL | ✅ | |
| SWAPDB | ✅ | Atomic database swap |
| TIME | ✅ | |
| CONFIG GET/SET | ✅ | |
| CLIENT | ✅ | ID, GETNAME, SETNAME, INFO, LIST, SETINFO |
| COMMAND | ✅ | |
| CLUSTER | ✅ | Returns cluster_enabled:0 |
| SLOWLOG | ✅ | GET, LEN, RESET |
| MEMORY | ✅ | USAGE |
| DEBUG | ✅ | SLEEP |
| AUTH | ✅ | |
| QUIT | ✅ | |
| RESET | ✅ | |
