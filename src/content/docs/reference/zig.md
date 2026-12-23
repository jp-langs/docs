---
title: Zig
description: Import JPCL in Zig 0.16, manage parsed memory and distinguish native commands from companion tools.
---

After [fetching the dependency](/start/installation/), add its module
to your executable in `build.zig`. Here `b`, `target`, `optimize`
and `exe` are the existing build variables.

```zig
const dep = b.dependency("jpcl", .{ .target = target, .optimize = optimize });
exe.root_module.addImport("jpcl", dep.module("jpcl"));
```

## Parse and release memory

```zig
const std = @import("std");
const jpcl = @import("jpcl");

test "read a port" {
    const allocator = std.testing.allocator;
    const parsed = try jpcl.parse(allocator, "[server]\nport: 8080\n", .{});
    defer parsed.deinit();
    const port = jpcl.getPath(parsed.value, "server.port") orelse return error.MissingPort;
    try std.testing.expectEqual(@as(i128, 8080), port.integer);

    const text = try jpcl.stringify(allocator, parsed.value, .{});
    defer allocator.free(text);
}
```

`Parsed.value` is the root `Object`. Keep the source and parsed arena alive
while using borrowed data. `getPath` returns `?Value`. A missing path
returns Zig `null`, while an empty entry has the JPCL union tag `.null`.
Integers are signed `i128`. The 2.5 parser rejects overflow.

## Files and ownership

| API | Purpose |
| --- | --- |
| `parseLeaky(arena, text, options)` | Allocate in an arena you release yourself |
| `load(allocator, io, path, options)` | Read up to 64 MiB and return a `Parsed` |
| `stringify(allocator, root, options)` | Return caller-owned text |
| `dump(allocator, io, root, path, options)` | Serialise and save atomically |

## Which executable?

`zig build` builds native `jpcl`. It supports JSON and gains editing and
INI in 2.5. YAML and TOML require a separate converter. In a full checkout,
`zig build tools` also builds Go's `jpcli` and `jptui`. Those bundled
tools enforce the Zig integer range in 2.5. Standalone Go has a wider range.
