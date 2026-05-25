# Known Limitations

## Permanent Limitations

These will never be supported — they are outside the scope of an in-process test emulator:

| Feature | Reason |
|---------|--------|
| Redis Cluster | Single-instance emulator only |
| Replication (SLAVEOF, REPLICAOF) | No distributed state |
| ACL system | Only simple password AUTH supported |
| Persistence (RDB/AOF) | In-memory only by design |
| Memory limits / eviction | No MAXMEMORY, LRU/LFU |
| Redis Modules (RedisSearch, RedisJSON, etc.) | Out of scope |
| CLIENT TRACKING / server-assisted caching | Not implemented |
| Keyspace notifications | Not implemented |

## Simplified Behaviors

These features are present but behave slightly differently from real Redis:

| Feature | Emulator Behavior | Real Redis Behavior |
|---------|-------------------|---------------------|
| SLOWLOG | Accepts GET/LEN/RESET but doesn't actually track slow queries | Tracks queries exceeding `slowlog-log-slower-than` |
| INFO | Returns static/minimal values sufficient for SDK handshake | Returns live metrics (memory, CPU, clients, etc.) |
| OBJECT ENCODING | Returns simplified encoding names (e.g., always `embstr` for strings) | Returns actual internal encoding (`int`, `embstr`, `raw`, `ziplist`, `listpack`, etc.) |
| MEMORY USAGE | Returns approximate per-key size estimate | Returns actual memory usage including overhead |
| Active expiry timing | May differ slightly in timing | Samples exactly 20 keys per 100ms cycle |
| WAIT | Always returns 0 (no replicas) | Returns number of replicas that acknowledged write |
| DUMP/RESTORE | Custom binary format (roundtrips within emulator, not wire-compatible with real Redis RDB format) | Uses RDB serialization format |
| Blocking commands (BLPOP, BRPOP, BLMPOP, BZPOPMIN, etc.) | Blocking with timeout capped at 5s for zero-timeout to prevent test hangs | Blocks indefinitely with timeout 0 |
| Lua scripting | Full Lua via MoonSharp (requires separate `InMemoryEmulator.Redis.LuaScripting` package). Without the package, only simple patterns like `return 1` are handled. | Built-in Lua interpreter |
| HyperLogLog precision | Uses SHA-256 based hashing; cardinality estimates may differ slightly from real Redis | Uses specific HyperLogLog++ algorithm with dense/sparse encoding |
| SPUBLISH (sharded pub/sub) | Routes through regular pub/sub channels in standalone mode | Requires cluster mode; SSUBSCRIBE clients only |
| HGETDEL, HGETEX, HSETEX | Fully supported in emulator (Redis 8.0+ commands) | Only available in Redis 8.0+; not present in Redis 7.x |

## Not Implemented

| Feature | Reason |
|---------|--------|
| Redis Functions (FUNCTION, FCALL, FCALL_RO) | Redis 7.0+ — 9 commands, could be added |
| CLIENT KILL / PAUSE / UNPAUSE / UNBLOCK | Connection management — could be added |
| OBJECT HELP / OBJECT FREQ | Minimal OBJECT support |
| SUBSCRIBE multi-channel confirmation | Redis sends one confirmation per channel; emulator sends one for the last channel |
| CONFIG SET side effects | CONFIG SET accepts commands but doesn't change emulator behavior |

## Reporting Issues

If you find a behavioral difference between the emulator and real Redis that isn't listed here, please report it. The goal is **complete parity** — any divergence is considered a bug.

All 468 integration tests are verified against real Redis 7 in Docker to ensure parity.
