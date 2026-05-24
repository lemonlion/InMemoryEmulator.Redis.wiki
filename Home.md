# InMemoryEmulator.Redis

**InMemoryEmulator.Redis** is a high-fidelity, in-process emulator of Redis for .NET integration tests. It speaks the real Redis RESP protocol over TCP, allowing your existing StackExchange.Redis code to work unchanged — no Docker required, instant startup, full SDK pipeline exercised.

## Key Benefits

- **Zero Docker required** — NuGet package only, no infrastructure dependencies
- **Instant startup** — <10ms vs 2-5 seconds for Docker Redis
- **Full SDK pipeline** — Real `ConnectionMultiplexer` connects via TCP/RESP, exercising serialization, multiplexing, and pipelining
- **Fault injection** — Simulate Redis errors for resilience testing
- **Command logging** — Assert exactly which commands your code sends
- **Parity testing** — Run the same tests against both in-memory and real Redis

## Quick Example

```csharp
// Direct instantiation
await using var redis = await InMemoryRedis.CreateAsync();
var db = redis.Database;

await db.StringSetAsync("key", "value");
var result = await db.StringGetAsync("key"); // "value"
```

```csharp
// DI integration (e.g., in WebApplicationFactory)
services.UseInMemoryRedis(options =>
{
    options.SeedData = store => { /* pre-populate */ };
    options.OnCreated = result => { /* access diagnostics */ };
});
```

## Supported Commands

All core Redis data types and operations:
- **Strings** — GET, SET, INCR, APPEND, and 20+ more
- **Hashes** — HSET, HGET, HGETALL, HINCRBY, and more
- **Lists** — LPUSH, RPUSH, LPOP, RPOP, LRANGE, and more
- **Sets** — SADD, SREM, SMEMBERS, SINTER, SUNION, and more
- **Sorted Sets** — ZADD, ZRANGE, ZRANGEBYSCORE, ZINCRBY, and more
- **Pub/Sub** — SUBSCRIBE, PUBLISH, PSUBSCRIBE
- **Transactions** — MULTI, EXEC, DISCARD, WATCH
- **Keys** — DEL, EXPIRE, TTL, RENAME, KEYS, SCAN, and more
- **Server** — PING, INFO, CONFIG, FLUSHALL, SELECT

See the [Features](Features) page for the complete command reference.

## Navigation

- [Getting Started](Getting-Started) — Installation and first steps
- [How It Works](How-It-Works) — Architecture and design
- [Setup Guide](Setup-Guide) — Configuration patterns
- [API Reference](API-Reference) — Class and method documentation
- [Known Limitations](Known-Limitations) — What's not supported
