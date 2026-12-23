---
title: Conversions and portability
description: Choose an interchange format and keep integer values and string types intact across JPCL implementations.
---

## Choose a converter

The **2.5.0 CLI** uses `to-FORMAT` and `from-FORMAT`. Use lowercase
format names. Every row supports JSON and portable INI. In 2.4.0,
native Java and Zig support JSON only.

| Implementation | YAML and TOML | JPCL integers in 2.5 |
| --- | --- | --- |
| [C#](/reference/csharp/) | Yes | `long`, then `BigInteger` |
| [Go](/reference/go/) | Yes | `int64`, then `*big.Int` |
| [Java](/reference/java/) | No | `BigInteger` |
| [Lua](/reference/lua/) | Python adapter | Native or exact decimal wrapper |
| [Python](/reference/python/) | Yes | `int` |
| [Rust](/reference/rust/) | Yes | Signed 128-bit |
| [TypeScript](/reference/typescript/) | Yes | Safe `number`, then `bigint` by default |
| [Zig](/reference/zig/) | No | Signed 128-bit |

Zig's bundled Go commands provide additional converters and enforce the
same integer range as native Zig. Standalone Go has no fixed integer
width in 2.5. Lua also needs Python for JSON import and INI conversion.

## Keep IDs exact

Use integers from −2¹²⁷ through 2¹²⁷ − 1 for interchange across all eight
2.5 parsers. Wider integers require a compatible reader and writer at
every step. Runtime resource limits still apply. In particular, Python
limits decimal integer conversion length by default.

```jp
id: 9223372036854775809
label: "00042"
```

```bash
jpcl to-json ids.jp
```

```json
{"id":9223372036854775809,"label":"00042"}
```

The ID is an integer. The label is a string with leading zeroes.
Use an exact JSON number reader. JavaScript's ordinary `JSON.parse`
can round the ID before JPCL sees it. If your application uses identifiers
as text, quote them at the source and keep them strings throughout.

## YAML

```bash
jpcl to-yaml -o settings.yaml settings.jp
jpcl from-yaml -o imported.jp settings.yaml
```

YAML 1.1 and 1.2 readers can resolve plain scalars differently. JPCL 2.5
writers protect ambiguous strings. Quote them in external YAML as well.

```yaml
"yes": ["yes", "no", "on", "off", "true", "false", "null", "~", "42", "", "2026-01-01"]
```

Use one document, string keys and decimal integers. Tag, alias and merge
support depends on the loader. Python and Rust reject aliases. Avoid
relying on YAML-specific features for a portable round trip.

## INI

Use literal section names, one assignment per line and JSON literals
for typed values. Keep root entries above the first section.

```ini
revision=2
[server]
enabled=true
label="true"
ports=[80,443]
```

Names are case-sensitive. Avoid surrounding whitespace, brackets,
colons, equals signs, semicolons, hashes and line breaks in names.
`[DEFAULT]` is an ordinary section. Each section may have its own
`label`. Repeated keys in one section, repeated headers and collisions
between root keys and section names are errors, even for identical values.
JPCL parser duplicate options do not change INI import rules.

## TOML

Use signed 64-bit integers for portable TOML. C#, Go, Rust and Zig's
Go tools enforce that range. Python, Lua through Python and TypeScript
may handle wider values. TOML cannot represent null. Decide how your
application represents an empty value before exporting. TypeScript
rejects negative floating zero on TOML export because its writer would
lose the sign.

## Verify a conversion

Write to a separate file and check both the [type and value](/cli/#jpcl-type)
of important fields. Successful syntax validation alone cannot detect
a changed type. Keep the original when comments or layout matter.
