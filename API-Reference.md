# API Reference

## Entry Points

### `InMemoryRedis` (static class)

| Method | Returns | Description |
|--------|---------|-------------|
| `CreateAsync(Action<InMemoryRedisBuilder>?)` | `Task<InMemoryRedisResult>` | Create an in-memory Redis instance |
| `Builder()` | `InMemoryRedisBuilder` | Get a builder for advanced configuration |

### `InMemoryRedisBuilder`

| Method | Returns | Description |
|--------|---------|-------------|
| `WithPassword(string)` | `InMemoryRedisBuilder` | Require AUTH |
| `WithFaultInjector(Func<string, string[]?, string?>?)` | `InMemoryRedisBuilder` | Set fault injector |
| `WithSeedData(Action<InMemoryRedisStore>)` | `InMemoryRedisBuilder` | Pre-populate data |
| `ConfigureConnection(Action<ConfigurationOptions>)` | `InMemoryRedisBuilder` | Configure SDK options |
| `BuildAsync()` | `Task<InMemoryRedisResult>` | Build and start the server |

### `InMemoryRedisResult` (IAsyncDisposable)

| Property | Type | Tier | Description |
|----------|------|------|-------------|
| `Multiplexer` | `IConnectionMultiplexer` | 1 | Production-like SDK access |
| `Database` | `IDatabase` | 1 | Convenience — db 0 |
| `Store` | `InMemoryRedisStore` | 2 | Direct store access for test setup |
| `Server` | `FakeRedisServer` | 3 | Server-level diagnostics |
| `CommandLog` | `CommandLog` | 3 | Command log for assertions |

## DI Integration

### `ServiceCollectionExtensions`

| Method | Description |
|--------|-------------|
| `UseInMemoryRedis(Action<InMemoryRedisOptions>?)` | Replace `IConnectionMultiplexer` and `IDatabase` registrations |

### `InMemoryRedisOptions`

| Property | Type | Description |
|----------|------|-------------|
| `Password` | `string?` | Require AUTH |
| `SeedData` | `Action<InMemoryRedisStore>?` | Pre-populate on creation |
| `OnCreated` | `Action<InMemoryRedisResult>?` | Callback after creation |

## Diagnostics

### `CommandLog`

| Member | Description |
|--------|-------------|
| `Count` | Number of recorded commands |
| `GetAll()` | All recorded commands |
| `GetByCommand(string)` | Filter by command name |
| `Clear()` | Clear all records |

### `CommandRecord`

| Property | Type | Description |
|----------|------|-------------|
| `CommandName` | `string` | e.g., "SET", "GET" |
| `Arguments` | `string[]` | Command arguments |
| `Timestamp` | `DateTimeOffset` | When executed |
| `DatabaseIndex` | `int` | Which db (0-15) |

## Store (Tier 2)

### `InMemoryRedisStore`

| Member | Description |
|--------|-------------|
| `FlushAll()` | Clear all 16 databases |
| `GetDatabase(int)` | Get specific database (internal) |
