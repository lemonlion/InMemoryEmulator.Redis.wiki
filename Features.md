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

## Hash Commands

| Command | Status |
|---------|--------|
| HSET | ✅ |
| HGET | ✅ |
| HDEL | ✅ |
| HEXISTS | ✅ |
| HGETALL | ✅ |
| HKEYS | ✅ |
| HVALS | ✅ |
| HLEN | ✅ |
| HMSET | ✅ |
| HMGET | ✅ |
| HINCRBY | ✅ |
| HINCRBYFLOAT | ✅ |
| HSETNX | ✅ |
| HRANDFIELD | ✅ |
| HSCAN | ✅ |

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

| Command | Status |
|---------|--------|
| ZADD | ✅ | NX, XX, GT, LT, CH |
| ZREM | ✅ |
| ZSCORE | ✅ |
| ZMSCORE | ✅ |
| ZRANK | ✅ |
| ZREVRANK | ✅ |
| ZCARD | ✅ |
| ZCOUNT | ✅ |
| ZINCRBY | ✅ |
| ZRANGE | ✅ |
| ZREVRANGE | ✅ |
| ZRANGEBYSCORE | ✅ |
| ZREVRANGEBYSCORE | ✅ |
| ZRANGEBYLEX | ✅ |
| ZREVRANGEBYLEX | ✅ |
| ZLEXCOUNT | ✅ |
| ZPOPMIN | ✅ |
| ZPOPMAX | ✅ |
| ZRANDMEMBER | ✅ |
| ZUNIONSTORE | ✅ |
| ZINTERSTORE | ✅ |
| ZDIFFSTORE | ✅ |
| ZSCAN | ✅ |
| ZRANGESTORE | ✅ |
| BZPOPMIN | ✅ |
| BZPOPMAX | ✅ |

## Key Commands

| Command | Status |
|---------|--------|
| DEL | ✅ |
| UNLINK | ✅ |
| EXISTS | ✅ |
| EXPIRE | ✅ | NX, XX, GT, LT options |
| PEXPIRE | ✅ |
| EXPIREAT | ✅ |
| PEXPIREAT | ✅ |
| PERSIST | ✅ |
| TTL | ✅ |
| PTTL | ✅ |
| EXPIRETIME | ✅ |
| PEXPIRETIME | ✅ |
| TYPE | ✅ |
| RENAME | ✅ |
| RENAMENX | ✅ |
| KEYS | ✅ |
| SCAN | ✅ | MATCH, COUNT, TYPE |
| RANDOMKEY | ✅ |
| COPY | ✅ |
| TOUCH | ✅ |
| OBJECT | ✅ | ENCODING, REFCOUNT, IDLETIME |

## Pub/Sub

| Command | Status |
|---------|--------|
| SUBSCRIBE | ✅ |
| UNSUBSCRIBE | ✅ |
| PUBLISH | ✅ |
| PSUBSCRIBE | ✅ |
| PUNSUBSCRIBE | ✅ |
| PUBSUB | ✅ | CHANNELS, NUMSUB, NUMPAT |

## Transactions

| Command | Status |
|---------|--------|
| MULTI | ✅ |
| EXEC | ✅ |
| DISCARD | ✅ |
| WATCH | ✅ |
| UNWATCH | ✅ |

## Server Commands

| Command | Status |
|---------|--------|
| PING | ✅ |
| ECHO | ✅ |
| INFO | ✅ |
| SELECT | ✅ |
| DBSIZE | ✅ |
| FLUSHDB | ✅ |
| FLUSHALL | ✅ |
| TIME | ✅ |
| CONFIG GET/SET | ✅ |
| CLIENT | ✅ |
| COMMAND | ✅ |

## Planned (Future Phases)

| Feature | Status |
|---------|--------|
| HyperLogLog (PFADD, PFCOUNT, PFMERGE) | 🔲 |
| Geo (GEOADD, GEODIST, GEOSEARCH) | 🔲 |
| Streams (XADD, XREAD, XGROUP) | 🔲 |
| Lua Scripting (EVAL, EVALSHA) | 🔲 |
