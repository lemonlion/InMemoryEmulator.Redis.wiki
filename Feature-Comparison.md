# Feature Comparison

## InMemoryEmulator.Redis vs Alternatives

| Feature | InMemoryEmulator.Redis | Docker Redis | Redis Cloud |
|---------|----------------------|--------------|-------------|
| **Startup time** | <10ms | 2-5s | N/A (remote) |
| **Dependencies** | None (NuGet only) | Docker | Network access |
| **Cost** | Free | Free | Paid |
| **CI suitability** | Excellent | Good | Poor |
| **Fault injection** | Built-in | Not available | Not available |
| **Command logging** | Built-in | Requires MONITOR | Limited |
| **Thread safety** | Full | N/A | N/A |
| **SDK fidelity** | Full RESP protocol | N/A (is Redis) | N/A (is Redis) |
| **Cluster support** | No | Yes | Yes |
| **Persistence** | No | Yes | Yes |
| **Modules** | No | Yes | Yes |
| **All commands** | Core set | All | All |

## When to Use Each

### Use InMemoryEmulator.Redis when:
- Running unit/integration tests that need Redis
- CI/CD pipelines where Docker isn't available or adds latency
- Testing error handling with fault injection
- Asserting command patterns with command logging
- Parallel test execution (each test gets its own server)

### Use Docker Redis when:
- Verifying behavior against real Redis (parity testing)
- Testing Redis-specific features (modules, cluster, persistence)
- Testing performance characteristics
- Commands not yet supported by the emulator

### Use Both (Recommended):
Run tests against the emulator by default for speed, and against Docker Redis in CI for parity verification. Set `REDIS_TEST_TARGET=Docker` to switch.
