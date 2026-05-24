# State Persistence

The emulator supports exporting and importing its entire state as JSON. This is useful for:
- Sharing test fixtures between test classes
- Snapshot-based testing
- Debugging (inspecting what's in the store)

## Export State

```csharp
var redis = await InMemoryRedis.CreateAsync();
var db = redis.Database;

// Set up some data
await db.StringSetAsync("key1", "value1");
await db.HashSetAsync("user:1", new HashEntry[] { new("name", "Alice") });

// Export to JSON string
var json = redis.Store.ExportState();
Console.WriteLine(json);
```

Output format:
```json
{
  "db0": {
    "key1": {
      "type": "string",
      "value": "dmFsdWUx"
    },
    "user:1": {
      "type": "hash",
      "fields": {
        "name": "QWxpY2U="
      }
    }
  }
}
```

Note: Binary values are Base64-encoded in the export.

## Import State

```csharp
var redis = await InMemoryRedis.CreateAsync();

// Import from a JSON string (overwrites all existing data)
redis.Store.ImportState(json);

// Verify data is available
var value = await redis.Database.StringGetAsync("key1");
// value == "value1"
```

## File-Based Workflow

```csharp
// Export to file
var json = redis.Store.ExportState();
File.WriteAllText("test-data.json", json);

// Import from file
var savedJson = File.ReadAllText("test-data.json");
redis.Store.ImportState(savedJson);
```

## Supported Data Types in Export/Import

| Type | Exported As |
|------|-------------|
| String | Base64 value |
| Hash | Field-value pairs (Base64 values) |
| List | Array of Base64 items |
| Set | Array of member strings |
| Sorted Set | Member-score pairs |

## Limitations

- Stream, HyperLogLog, and Geo data are not included in export/import
- Key expiry timestamps are preserved (as Unix millisecond timestamps)
- Import calls `FlushAll()` first — it replaces all existing data
