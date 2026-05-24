# Troubleshooting

## Common Errors

### Connection timeout on `CreateAsync()`

**Cause:** The handshake commands (INFO, CONFIG GET, CLIENT) are returning unexpected formats.

**Fix:** Ensure you're using the latest version. If customizing `ConfigureConnection`, don't disable admin mode (`AllowAdmin = true` is required for `FlushAll`).

### `WRONGTYPE Operation against a key holding the wrong kind of value`

**Cause:** Attempting an operation on a key that holds a different data type (e.g., LPUSH on a string key).

**Behavior:** This is correct — the emulator matches real Redis behavior exactly.

### `ERR unknown command 'XADD'`

**Cause:** Command not yet implemented in the emulator.

**Fix:** Check the [Features](Features) page for supported commands. Some advanced features (Streams, HyperLogLog, Geo, Lua) are planned for future phases.

### Tests pass in-memory but fail on Docker

**Cause:** This indicates a bug in the emulator — the emulator's behavior should match real Redis exactly.

**Fix:** Please file an issue on GitHub with the test case and the error message from both targets.

### `ObjectDisposedException` during test cleanup

**Cause:** Test fixture being disposed while a connection is still in use.

**Fix:** Ensure your test classes properly implement `IAsyncLifetime` and dispose fixtures in `DisposeAsync`. Avoid sharing fixtures between parallel test classes.

## FAQ

### Do I need Docker installed?

No — unless you want to run parity tests with `REDIS_TEST_TARGET=Docker`. The in-memory emulator has zero external dependencies.

### Can I use this in production?

No. This is designed for testing only. It's single-process, in-memory, and lacks persistence, replication, and eviction policies.

### Does it support Redis Cluster?

No. The emulator runs in standalone mode. `CLUSTER INFO` returns `cluster_enabled:0`.

### How do I test Pub/Sub?

Use `ISubscriber` from the multiplexer. Messages flow through the fake server's Pub/Sub broker:

```csharp
var mux = redis.Multiplexer;
var sub = mux.GetSubscriber();
string? received = null;

await sub.SubscribeAsync(RedisChannel.Literal("mychannel"), (ch, msg) =>
{
    received = msg;
});

await sub.PublishAsync(RedisChannel.Literal("mychannel"), "hello");
await Task.Delay(50); // Allow async delivery
Assert.Equal("hello", received);
```

### How do I test transactions?

Use the `ITransaction` API:

```csharp
var tran = db.CreateTransaction();
tran.AddCondition(Condition.KeyExists("mykey"));
_ = tran.StringSetAsync("mykey", "newvalue");
bool committed = await tran.ExecuteAsync();
```

### How many databases are supported?

16 (db 0-15), matching Redis defaults.
