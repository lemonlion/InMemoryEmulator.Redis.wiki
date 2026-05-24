# Getting Started

## Installation

```bash
dotnet add package InMemoryEmulator.Redis
```

**Requirements:** .NET 8.0 or later

## Quick Start — Direct Instantiation

The simplest way to use the emulator:

```csharp
await using var redis = await InMemoryRedis.CreateAsync();
var db = redis.Database;

// Use it exactly like a real Redis connection
await db.StringSetAsync("greeting", "hello world");
var value = await db.StringGetAsync("greeting");
Console.WriteLine(value); // "hello world"
```

## Quick Start — DI Integration

For ASP.NET Core / `WebApplicationFactory` tests:

```csharp
// In your test setup
services.UseInMemoryRedis(options =>
{
    options.SeedData = store =>
    {
        // Pre-populate test data if needed
    };
    options.OnCreated = result =>
    {
        // Access result.CommandLog for assertions
        // Access result.Server for fault injection
    };
});
```

Your application code uses `IConnectionMultiplexer` or `IDatabase` via DI — no changes required.

## Running Parity Tests

To verify your tests pass against both the emulator and real Redis:

```bash
# Run against in-memory (default)
dotnet test

# Run against real Redis in Docker
REDIS_TEST_TARGET=Docker dotnet test
```

The test infrastructure automatically spins up a Redis container via Testcontainers when `REDIS_TEST_TARGET=Docker` is set.

## Builder Pattern

For advanced configuration:

```csharp
await using var redis = await InMemoryRedis.Builder()
    .WithPassword("secret")
    .WithSeedData(store => { /* ... */ })
    .WithFaultInjector((cmd, args) =>
    {
        if (cmd == "GET") return "simulated failure";
        return null; // pass through
    })
    .ConfigureConnection(opts => opts.ConnectTimeout = 10000)
    .BuildAsync();
```
