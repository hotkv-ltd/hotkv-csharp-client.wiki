This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-csharp-client#readme). The README is the full guide and is always the most current.

## Install

```
dotnet add package HotKV.Client
```

## Quick start

```csharp
using HotKV;
using HotKV.Commands;

await using var client = await HotKVClient.ConnectAsync("hotkv://localhost:6379");

await client.StringSetAsync("greeting", "hello from .NET");
string? value = await client.StringGetAsync("greeting");
Console.WriteLine(value);
```

`HotKVClient` implements `ICommandExecutor`; the typed commands of the core
families (strings, keys, lists, sets, hashes, sorted sets, streams, geo, bitmaps,
HyperLogLog, server, scripting, SCAN) are extension methods on that interface, so
the same methods work identically on the client itself, on a pipeline (`IBatch`)
and inside a transaction (`ITransaction`).
