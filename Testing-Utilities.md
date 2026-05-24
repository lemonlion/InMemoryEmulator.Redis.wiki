# Testing Utilities

## Fault Injection

Simulate Redis errors to test your application's resilience:

```csharp
await using var redis = await InMemoryRedis.CreateAsync(b =>
    b.WithFaultInjector((command, args) =>
    {
        // Return an error string to inject a failure, or null to pass through
        if (command == "GET" && args?[0] == "critical_key")
            return "READONLY You can't write against a read only replica.";
        return null;
    }));
```

The fault injector receives the command name and arguments as strings. Return a non-null string to inject an error (the string becomes the error message). Return null to let the command execute normally.

## Command Logging

Assert exactly which commands your code sends:

```csharp
var redis = await InMemoryRedis.CreateAsync();
var db = redis.Database;

// Clear log after handshake
await db.PingAsync();
redis.CommandLog.Clear();

// Execute operations
await db.StringSetAsync("key", "value");
await db.StringGetAsync("key");

// Assert
var setCmds = redis.CommandLog.GetByCommand("SET");
var getCmds = redis.CommandLog.GetByCommand("GET");
Assert.Single(setCmds);
Assert.Equal("key", setCmds[0].Arguments[0]);
Assert.Equal("value", setCmds[0].Arguments[1]);
```

### CommandLog API

| Method | Description |
|--------|-------------|
| `Count` | Total recorded commands |
| `GetAll()` | All command records |
| `GetByCommand(string)` | Filter by command name (case-insensitive) |
| `Clear()` | Clear all records |

### CommandRecord Properties

| Property | Type | Description |
|----------|------|-------------|
| `CommandName` | `string` | e.g., "SET", "GET", "HSET" |
| `Arguments` | `string[]` | Command arguments as strings |
| `Timestamp` | `DateTimeOffset` | When the command was received |
| `DatabaseIndex` | `int` | Which database (0-15) |

## Parity Testing

Run the same tests against both the emulator and real Redis:

```bash
# Default: run against in-memory emulator
dotnet test

# Run against real Redis in Docker
REDIS_TEST_TARGET=Docker dotnet test  # Linux/Mac
$env:REDIS_TEST_TARGET="Docker"; dotnet test  # PowerShell
```

### Test Infrastructure Pattern

```csharp
[Collection(IntegrationCollection.Name)]
[Trait(TestTraits.Target, TestTraits.All)]
public class MyTests : IAsyncLifetime
{
    private readonly RedisSession _session;
    private IRedisTestFixture _fixture;
    private IDatabase _db;

    public MyTests(RedisSession session) => _session = session;

    public async ValueTask InitializeAsync()
    {
        _fixture = TestFixtureFactory.Create(_session);
        _db = await _fixture.GetDatabaseAsync();
        await _fixture.FlushAllAsync();
    }

    public async ValueTask DisposeAsync() => await _fixture.DisposeAsync();

    [Fact]
    public async Task My_test()
    {
        // This test runs against BOTH in-memory and Docker Redis
        await _db.StringSetAsync("key", "value");
        var result = await _db.StringGetAsync("key");
        Assert.Equal("value", result.ToString());
    }
}
```

### Test Traits

| Trait | Meaning |
|-------|---------|
| `TestTraits.All` | Test runs against both targets |
| `TestTraits.InMemoryOnly` | Test only runs against the emulator (uses internal APIs) |
| `TestTraits.DockerOnly` | Test only runs against real Redis |

## Parallel Test Execution

Each test class that creates its own `InMemoryTestFixture` gets its own isolated server on a unique ephemeral port. Tests can run in parallel without interference:

```csharp
// Each fixture creates an independent server
var fixture1 = new InMemoryTestFixture(); // port 54321
var fixture2 = new InMemoryTestFixture(); // port 54322
// No shared state between them
```

## Test Isolation via FlushAll

Call `FlushAllAsync()` in `InitializeAsync()` to ensure clean state:

```csharp
public async ValueTask InitializeAsync()
{
    _fixture = TestFixtureFactory.Create(_session);
    await _fixture.FlushAllAsync(); // Wipes all 16 databases
    _db = await _fixture.GetDatabaseAsync();
}
```
