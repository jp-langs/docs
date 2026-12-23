---
title: C#
description: Parse JPCL into .NET dictionaries, inspect null values and save changes.
---

Install `Jpcl` for .NET 8. The library and [CLI tool](/start/installation/)
are separate NuGet packages. An alias distinguishes the class from its namespace.

```csharp
using Jp = Jpcl.Jpcl;

var document = Jp.Parse("port: 8080\nowner:\n");
Console.WriteLine(document.ContainsKey("owner")); // True
document["port"] = 8443L;
Console.Write(Jp.Stringify(document));
```

## Documents and values

`Parse(text)` and `Load(path)` return a `Dictionary<string, object?>`.
Use `TryGetValue` to distinguish a missing key from an explicit null.
An integer can be a `long` or a `System.Numerics.BigInteger`.
Avoid converting large IDs through `double`. The 2.5 YAML converter
emits the integer value directly.

## Reading and writing

| API | Purpose |
| --- | --- |
| `Jp.Parse(text, options)` | Parse a string |
| `Jp.Load(path, options)` | Read a file |
| `Jp.Stringify(document, options)` | Return JPCL text |
| `Jp.Save(path, document, options)` | Replace a file |

Options are optional. `Jpcl.ParseOptions` accepts a filename and
`DuplicateKeys.Error`, `First` or `Last`. The default rejects duplicates.
`Jpcl.StringifyOptions` controls `Indent`, `Width`, `SortKeys` and
`EnsureAscii`.

Catch `Jpcl.JpDecodeException` for syntax errors. Inspect `Filename`,
`Line`, `Column`, `Offset` and `RawMessage`. Unsupported output values
can raise `Jpcl.JpEncodeException`. Saving removes comments.
