# Go Key-Value Store

A TCP server and interactive client written in Go. The server keeps values in memory and replays an append-only log on startup. The restart demo shows why a value can survive even after its expiry time has passed.

## Run locally

Use Go 1.25.1 or newer and a free TCP port `6379`. Run this demo on a trusted network. The server listens on all interfaces and accepts commands without authentication.

**Terminal 1 · Server**

```sh
git clone https://github.com/Khush-Ojha/Go-Key-Value.git
cd Go-Key-Value
go run main.go
```

**Terminal 2 · Client**

From the same repository directory, run the client after the server starts.

```sh
go run client.go
```

The [client](client.go) connects to `localhost:6379` and displays `>>`. Type the commands after the prompt. The server uses a custom line-based protocol that is incompatible with Redis clients.

## Try a restart

Set a permanent key and a key with a two-second lifetime.

```text
>> SET driver khush
Server: OK
>> GET driver
Server: khush
>> SETEX lap 2 fast
Server: OK
```

Wait at least three seconds, then read the temporary key.

```text
>> GET lap
Server: (nil)
```

Stop the client and server with Ctrl+C. Restart the server from the same directory, reconnect the client, and read both keys.

```text
>> GET driver
Server: khush
>> GET lap
Server: fast
```

**Why did `lap` come back?** The [replay loop](main.go#L63) restores `SETEX` values with an expiry of zero. Expiration removes the in-memory entry, but the original write stays in the log. A restart therefore restores even previously expired keys as permanent values.

## Commands

| Command | Behavior |
| --- | --- |
| `SET key value` | Creates or replaces a value and clears its expiry |
| `GET key` | Returns the value or `(nil)` for a missing or expired key |
| `SETEX key seconds value` | Sets a value with a lifetime for the current session |

Use uppercase commands and single-word keys and values. The live handler accepts lowercase commands, but replay recognizes only uppercase writes. The server splits input on whitespace.

## Storage and concurrency

- [Each client connection](main.go#L115) runs in its own goroutine. A read/write mutex protects the shared map.
- Reads check expiry immediately. A [background sweep](main.go#L96) also removes expired entries once per second.
- Writes append to [database.aof](database.aof) in the server’s working directory. The repository includes a sample log, so running the demo there modifies a tracked file.

The [replay test](https://github.com/Khush-Ojha/Khush-Ojha/blob/2a764b0c1640a0f2245a8a3c5f0cf9955e82a0f3/evidence/README.md#log-replay) checks 1,000 permanent keys, an overwrite, and a temporary key in a separate directory.
