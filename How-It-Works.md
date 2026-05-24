# How It Works

## Architecture Overview

InMemoryEmulator.Redis runs an **in-process TCP server** that speaks the Redis RESP (REdis Serialization Protocol). StackExchange.Redis connects to it exactly as it would connect to a real Redis server — the SDK doesn't know the difference.

```
Your Application Code
    ↓
StackExchange.Redis SDK (ConnectionMultiplexer)
    ↓ (real RESP protocol over TCP)
FakeRedisServer (in-process TCP on 127.0.0.1:<ephemeral-port>)
    ↓ (parsed RESP commands)
CommandRouter → ICommandHandler implementations
    ↓
InMemoryRedisStore (ConcurrentDictionary per database)
    ↓ (RESP response)
Back through SDK pipeline → Your Application Code
```

## Why TCP-Level Interception?

StackExchange.Redis doesn't use HTTP — it uses a custom binary protocol (RESP) over raw TCP sockets. This means we can't use the HTTP handler interception pattern used by [InMemoryEmulator.CosmosDB](https://github.com/lemonlion/InMemoryEmulator.CosmosDB) or [InMemoryEmulator.BigQuery](https://github.com/lemonlion/InMemoryEmulator.BigQuery).

Instead, we use the same approach as [InMemoryEmulator.Spanner](https://github.com/lemonlion/Inmemoryemulator.Spanner) — a **fake protocol server**:
- Spanner uses a fake gRPC server on Kestrel
- Redis uses a fake RESP server on a raw TCP listener

This provides **maximum fidelity**: the real SDK pipeline is fully exercised including:
- Connection multiplexing and pipelining
- RESP serialization and deserialization
- Retry and reconnection logic
- Pub/Sub push message delivery
- Transaction batching

## The RESP Protocol

Redis uses RESP (REdis Serialization Protocol) — a binary-safe protocol with type prefixes:

| Prefix | Type | Example |
|--------|------|---------|
| `+` | Simple String | `+OK\r\n` |
| `-` | Error | `-ERR unknown command\r\n` |
| `:` | Integer | `:42\r\n` |
| `$` | Bulk String | `$5\r\nhello\r\n` |
| `*` | Array | `*2\r\n$3\r\nGET\r\n$3\r\nkey\r\n` |

Commands arrive as arrays of bulk strings. For example, `SET mykey hello` is transmitted as:
```
*3\r\n$3\r\nSET\r\n$5\r\nmykey\r\n$5\r\nhello\r\n
```

Reference: [Redis Protocol Specification](https://redis.io/docs/latest/develop/reference/protocol-spec/)

## Connection Lifecycle

1. **Server binds** to `127.0.0.1:0` — the OS assigns an ephemeral port, eliminating conflicts in parallel tests
2. **SDK connects** via `ConnectionMultiplexer.ConnectAsync()` using the assigned port
3. **Handshake** — the SDK sends `INFO`, `CONFIG GET`, `CLIENT SETNAME`, `CLUSTER INFO`; the server responds with valid Redis responses
4. **Ready** — application commands flow through the same TCP connection, multiplexed by the SDK
5. **Dispose** — `DisposeAsync()` cancels the server, closes all connections

## Thread Safety

Redis is single-threaded — commands execute atomically. The emulator approximates this with:
- `ConcurrentDictionary` for key-level storage
- Per-key version counters for WATCH/transaction support
- Sequential command processing per client connection

## Key Expiration

Following real Redis behavior:
- **Lazy expiration**: keys are checked on every access and removed if expired
- **Active expiration**: a background timer samples 20 random keys every 100ms and removes expired ones

Reference: [Redis EXPIRE documentation](https://redis.io/docs/latest/commands/expire/)

## Pub/Sub Push Model

Redis Pub/Sub uses server-initiated pushes — the server sends messages to subscribed clients without them asking. The emulator implements this with a per-client `Channel<T>` write queue. When `PUBLISH` is called, messages are written to all matching subscribers' queues, and a background consumer task drains each queue to the client's TCP stream.

## Production Code Unchanged

Your application uses the real `IConnectionMultiplexer` and `IDatabase` interfaces — no mocks, no adapters, no code changes. The only difference is the connection string points to `127.0.0.1:<ephemeral-port>` instead of your real Redis instance.
