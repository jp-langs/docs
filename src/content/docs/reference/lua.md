---
title: Lua
description: Load JPCL from source, preserve null and large integers, and configure Lua CLI dependencies.
---

Use Lua 5.4. From the repository root, add the Lua source directory
to the module search path before loading JPCL.

```lua
package.path = "lua/?.lua;lua/?/init.lua;" .. package.path
local jpcl = require("jpcl")
local root = jpcl.loads("owner:\nid: 9223372036854775809\n")
assert(root.owner == jpcl.null)
assert(root.missing == nil)
assert(jpcl.is_bigint(root.id))
print(tostring(root.id))
```

## Tables and numbers

Use `jpcl.object({})` and `jpcl.array({})` to distinguish empty containers.
Use `jpcl.null` for an explicit null. Assigning Lua `nil` removes a key.
In 2.5, integers outside the native range use an exact decimal wrapper.
It supports serialisation and `tostring` without implementing arithmetic.
Converting through a floating-point number can round the value.

## Reading and writing

| API | Purpose |
| --- | --- |
| `jpcl.loads(source, options)` or `jpcl.parse` | Parse text |
| `jpcl.dumps(value, options)` or `jpcl.stringify` | Produce JPCL text |
| `jpcl.load(path, options)` | Read a file |
| `jpcl.dump(value, path, options)` | Write a file directly |

Options may be omitted. Use `pcall(jpcl.loads, text)` to handle malformed
input. The library's `dump` opens its destination directly. For atomic
replacement use the CLI's write mode on a supported POSIX filesystem.

## CLI dependencies

Run `lua lua/jpcli --help`. Parsing, inspection, formatting, raw edits
and JSON export run in Lua. JSON import, JSON-valued edits, YAML, INI
and TOML use a Python adapter. Put a matching Python JPCL installation
on the `python3` search path. With uv, from a 2.5 source checkout, try

```bash
uv run --project py lua lua/jpcli set app.jp server.port 8443
```

CLI saves use POSIX tools including `mktemp`, `stat` and `chmod`.
The editor at `lua lua/jptui` also needs `whiptail`.
