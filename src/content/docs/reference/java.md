---
title: Java
description: Use JPObject and the sealed Value hierarchy with the JPCL Java library.
---

Use [Maven coordinates](/start/installation/) `gay.doughmination.jpcl:jpcl`
with JDK 22 or newer.

```java
import gay.doughmination.jpcl.Jpcl;
import gay.doughmination.jpcl.Value;

class Example {
    public static void main(String[] args) throws Exception {
        var root = Jpcl.parse("[server]\nport: 8080\nowner:\n");
        var port = Jpcl.getPath(root, "server.port").orElseThrow();
        if (port instanceof Value.Int integer) {
            System.out.println(integer.value());
        }
        System.out.print(Jpcl.stringify(root));
    }
}
```

## Documents and values

`JPObject` keeps insertion order. Read a literal key with `get(name)`,
test with `containsKey(name)` and insert or replace with `put(name, value)`.
Both `get` and `Jpcl.getPath` return `Optional<Value>`. A present empty
entry contains `Value.Null.INSTANCE`.

`Value.Int.value()` returns a `BigInteger`. In 2.4 the constructor restricts
values to signed 128-bit integers. In 2.5 use `Value.Int.fits(number)`
to check that range before sharing a wider integer with Rust or Zig.

## Reading and writing

| API | Purpose |
| --- | --- |
| `Jpcl.parse(text)`, `Jpcl.parseBytes(bytes, options)` | Read text or UTF-8 bytes |
| `Jpcl.load(path)` | Read a `java.nio.file.Path` |
| `Jpcl.stringify(root)` | Produce JPCL text |
| `Jpcl.dump(root, path)` | Save a document atomically |
| `Jpcl.fromJson(text)`, `Jpcl.toJson(value, indent)` | Convert individual values |

The text and file methods accept overloads with `ParseOptions` or
`StringifyOptions`. Handle `JPDecodeException` for malformed input and
`IOException` for file operations. A filesystem without atomic moves
can reject a save.

The native 2.5 CLI adds editing and INI alongside JSON. YAML and TOML
are unavailable. See [conversion support](/guides/conversions/).
