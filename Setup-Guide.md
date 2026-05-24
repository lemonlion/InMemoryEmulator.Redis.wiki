# Setup Guide

## Direct Instantiation

```csharp
await using var redis = await InMemoryRedis.CreateAsync();
var db = redis.Database; // IDatabase for db 0
var mux = redis.Multiplexer; // IConnectionMultiplexer
```

## Builder Pattern

```csharp
await using var redis = await InMemoryRedis.Builder()
    .WithPassword("secret")
    .WithSeedData(store => { /* pre-populate */ })
    .WithFaultInjector((cmd, args) => /* return error string or null */)
    .ConfigureConnection(opts => { /* modify ConfigurationOptions */ })
    .BuildAsync();
```

## DI Integration

```csharp
services.UseInMemoryRedis(options =>
{
    options.Password = "secret";
    options.SeedData = store => { /* ... */ };
    options.OnCreated = result => { /* ... */ };
});
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Password` | `string?` | `null` | Require AUTH before commands |
| `SeedData` | `Action<InMemoryRedisStore>?` | `null` | Pre-populate data on creation |
| `OnCreated` | `Action<InMemoryRedisResult>?` | `null` | Callback after creation |

## Fault Injection

```csharp
// Via builder
.WithFaultInjector((command, args) =>
{
    if (command == "GET" && args?[0] == "critical-key")
        return "READONLY You can't write against a read only replica.";
    return null; // pass through normally
})
```

## Command Logging

```csharp
var redis = await InMemoryRedis.CreateAsync();
var db = redis.Database;

await db.StringSetAsync("key", "value");

var setCalls = redis.CommandLog.GetByCommand("SET");
Assert.Single(setCalls);
Assert.Equal("key", setCalls[0].Arguments[0]);
```
