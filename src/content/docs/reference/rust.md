---
title: Rust
description: Work with ordered JPCL objects, typed values and fallible parsing in Rust.
---

[Install the jpcl crate](/start/installation/) with Cargo. Use a recent
stable toolchain supporting Rust 2024.

```rust
use jpcl::{get_path, parse, stringify, ParseOptions, StringifyOptions, Value};

fn main() -> Result<(), jpcl::DecodeError> {
    let mut root = parse("port: 8080\nowner:\n", &ParseOptions::default())?;
    assert_eq!(get_path(&root, "owner"), Some(&Value::Null));
    root.insert("port", Value::Integer(8443));
    print!("{}", stringify(&root, &StringifyOptions::default()));
    Ok(())
}
```

## Documents and values

`Object` preserves insertion order. Use `root.get(key)` for a literal key
and `get_path(&root, path)` for dotted lookup. Missing paths return
`None`. Match on `Value::Null`, `Bool`, `Integer`, `Float`, `String`,
`Array` or `Object`. Integers are `i128` and floats are `f64`.
The 2.5 parser rejects integer overflow.

## Reading and writing

| API | Purpose |
| --- | --- |
| `parse(text, &options)` | Parse a string into an `Object` |
| `parse_bytes(bytes, &options)` | Validate UTF-8 and parse |
| `load(path, &options)` | Read a file |
| `stringify(&root, &options)` | Return JPCL text |
| `dump(&root, path, &options)` | Save atomically |
| `from_json(text)`, `to_json(&value, indent)` | Convert JSON values |

Parsing returns a `Result` with `DecodeError` on invalid input. File
operations use `jpcl::Error`. Use `ParseOptions::default()` to reject
duplicate keys. For TOML, stay within the [signed 64-bit range](/guides/conversions/#toml).
