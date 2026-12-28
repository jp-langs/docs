---
title: Upgrading JPCL
description: Migrate scripts and numeric values to JPCL 2.5, or convert legacy 1.x comments safely.
---

## From npm 2.x to 3.0

Run `npm install jpcl-lang@3`. Only the JavaScript and TypeScript port
has this major version. Other ports can continue using 2.5.

The bare key `~schema` is now reserved. Quote it as `"~schema"` to keep
it as ordinary data. To enable validation, put the directive first and
supply a relative schema file. Schema files cannot include a second
directive. For `loads` and `parse`, supply a synchronous
[resolver](/format/schemas/#load-from-javascript).

## From 2.4 to 2.5

No new document syntax is required. Check the [installation guide](/start/installation/)
for availability and use `jpcl --help` to confirm the commands in your build.

| If you use… | Check before upgrading |
| --- | --- |
| Shell scripts | Use exit 0 for success, 1 for data or I/O failures and 2 for usage errors. Keep flags before operands. |
| Optional keys | `has` stays silent on missing paths. `get` and `type` diagnose missing values. |
| Literal dots | Existing dotted paths still traverse objects. Use [object pointers](/cli/#object-pointers) for literal dots. |
| In-place writes | Use real files for `-w`. Final symlinks are refused. Use distinct conversion outputs. |
| Java or native Zig | `set` and INI are now available. YAML and TOML still require a different converter. |
| INI | Remove duplicate keys, repeated headers and collisions with root names. |
| YAML | Ambiguous strings may gain quotes. Test the actual type in your downstream loader. |

### Audit existing numbers

Go and Lua users should check original data sources for IDs previously
read through floating point. A newer parser cannot recover rounded digits.
Go applications must handle `*big.Int` as well as `int64`. Lua applications
can test `jpcl.is_bigint(value)`. Java accepts wider integers in 2.5.
Rust, native Zig and Zig's Go tools reject signed 128-bit overflow.
TypeScript's explicit number mode rejects lossy conversions.

Run the new CLI against copies before replacing live files.

```bash
jpcl validate --json data/*.jp
jpcl keys --recursive --json data/servers.jp
jpcl fmt data/servers.jp
```

Formatting and editing still remove comments. Review the
[file safety rules](/guides/round-trips/#atomic-writes) before saving.

## Upgrading from 1.x

JPCL 2.0 changes the comment markers. It is a major version because **old files
do not fail to parse — they parse differently.**

### What changed

| | 1.2 | 2.0 |
| --- | --- | --- |
| Line comment | `$$ note` | `~~ note` |
| Block comment | `$* note *$` | `~* note *~` |
| Go module path | `github.com/jpcl-lang/jpcl-go` | `github.com/jpcl-lang/jpcl/go/v2` |
| Source | three repositories | one monorepo, [`jp-langs/jpcl`](https://github.com/jp-langs/jpcl) |

In 2.0, `$$` and `$*` are ordinary text. A 1.2 line like this:

```jp
[s]
a: 1 $$ note
```

now reads as the **string** `"1 $$ note"`, not the number `1`. Nothing warns
you, so convert your files before you upgrade the library.

### 1. Convert your files

Make a backup. List possible comment markers before changing any files.

```bash
grep -rn -F -e '$$' -e '$*' -e '*$' --include='*.jp' .
```

Change only actual comments using the table above. Keep literal markers
inside strings. Review the diff before running the new parser.

### 2. Upgrade the library

| Language | Command |
| --- | --- |
| TypeScript | `npm install jpcl-lang@2` |
| Python | `pip install "jpcl>=2"` |
| Go | `go get github.com/jpcl-lang/jpcl/go/v2`, then change every import |

For Go, the import path changes as well as the version:

```go
// Before
import jpcl "github.com/jpcl-lang/jpcl-go"

// After
import jpcl "github.com/jpcl-lang/jpcl/go/v2"
```

### 3. Validate with the 2.0 command

```bash
jpcl check data/*.jp
```

Then inspect the JSON to confirm that old comments did not become data:

```bash
jpcl to-json data/servers.jp
```

### Values that now need quotes

A value that **starts a block comment** must be quoted in 2.0:

```jp
[s]
pattern: "~*.jp"      ~~ unquoted, this would open a block comment
```

A lone `~` is still plain text, so `home: ~/config` is fine.
