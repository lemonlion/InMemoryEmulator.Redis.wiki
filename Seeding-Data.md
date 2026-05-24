# Seeding Data

## Via Builder Callback

Pre-populate data directly in the store during creation:

```csharp
var redis = await InMemoryRedis.CreateAsync(b => b.WithSeedData(store =>
{
    // Direct store access for fast seeding
    // Use this when you need many keys set up quickly
}));
```

## Via SDK After Creation

Use the standard Redis SDK to set up test data:

```csharp
var redis = await InMemoryRedis.CreateAsync();
var db = redis.Database;

// String values
await db.StringSetAsync("config:timeout", "30");
await db.StringSetAsync("config:retries", "3");

// Hashes
await db.HashSetAsync("user:1", new HashEntry[]
{
    new("name", "Alice"),
    new("age", "30"),
    new("email", "alice@example.com")
});

// Lists
await db.ListRightPushAsync("queue:tasks", new RedisValue[] { "task1", "task2", "task3" });

// Sets
await db.SetAddAsync("tags:popular", new RedisValue[] { "redis", "caching", "nosql" });

// Sorted Sets
await db.SortedSetAddAsync("leaderboard", new SortedSetEntry[]
{
    new("player1", 100),
    new("player2", 85),
    new("player3", 92)
});
```

## Via State Import

Load a previously exported state:

```csharp
var redis = await InMemoryRedis.CreateAsync();
var json = File.ReadAllText("test-fixtures/scenario-a.json");
redis.Store.ImportState(json);
```

## Via DI OnCreated Callback

Seed data when using dependency injection:

```csharp
services.UseInMemoryRedis(options =>
{
    options.OnCreated = result =>
    {
        var db = result.Database;
        db.StringSet("app:version", "1.0.0");
        db.HashSet("defaults", new HashEntry[]
        {
            new("timeout", "30"),
            new("max_retries", "5")
        });
    };
});
```

## Test Isolation

Flush between tests to ensure clean state:

```csharp
public class MyTests : IAsyncLifetime
{
    private IRedisTestFixture _fixture;

    public async ValueTask InitializeAsync()
    {
        _fixture = TestFixtureFactory.Create(_session);
        await _fixture.FlushAllAsync(); // Clean state for each test
        
        // Seed test-specific data
        var db = await _fixture.GetDatabaseAsync();
        await db.StringSetAsync("test_key", "test_value");
    }

    public async ValueTask DisposeAsync() => await _fixture.DisposeAsync();
}
```
