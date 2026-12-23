---
title: Round trips
description: What the deterministic writer produces, and what a rewrite cannot keep.
---

A round trip parses text into values and writes those values back.
Compare the resulting types and values. Quoting, whitespace, numeric
spellings and key order may change even when the data stays the same.

## What the writer produces

Typical defaults are shown below. Layout controls vary by port.

- Every top-level object becomes a `[SECTION]`, separated by a blank line.
- Section entries sit one per line, with no separating commas.
- Inside a nested object, entries sit one per line and are separated by
  commas, JSON-style, with none after the last.
- Nested objects always expand across lines. `{}` is the only inline form.
- Arrays stay inline while they fit inside the width (88 columns by default),
  then break one element per line.
- Null is written as an empty value (`key:`, or `key:,` when a comma
  follows) and as `null` inside arrays, since an array element cannot be
  empty.
- Keys keep their insertion order, unless you sort them.
- Strings are always double-quoted. Keys are quoted unless they are made only of
  letters, digits, `_` and `-`.
- Indentation is 2 spaces by default.

```jp
version: 2

[SERVER_ID]
prefix: "!"
config: {
  disabled_channels:,
  disabled_users: [9892, 82082, 8209]
}
```

## What a rewrite cannot keep

Keep these changes in mind before saving.

1. **Comments are dropped.** They are not part of the parsed data.
2. **Root-level scalars move above the first section**, because anything after a
   header would be read back as part of that section.

Both `jpcl fmt -w` and `jpcl set -w` remove comments throughout the file.
Preview without `-w` first. Keep the original if comments matter.

### TypeScript only

When using ordinary JavaScript values in the library, remember these rules.

- **Integer-like keys move to the front.** JavaScript objects list keys such as
  `"1234567890"` first, in ascending order. A `[1234567890]` section comes out
  ahead of `[SERVER_ID]` even if the file had it last. Pass a `Map` to `dumps`
  if that order matters.
- **Whole floats become integers.** `1.0` reads back as `1` and is written as
  `1`. The 2.5 CLI distinguishes integer tokens internally to keep
  whole floats, including negative zero, during formatting and editing.
- **`undefined` follows `JSON.stringify`.** Object properties set to `undefined`
  are skipped, and `undefined` array elements are written as `null`.

## Writing between languages

Use the [conversion matrix](/guides/conversions/) to choose a common
integer range and interchange format. Quote ambiguous YAML strings and use
an exact JSON reader for large integers. Inspect a rewritten value with
`jpcl type` and `jpcl get` in 2.5.

## Atomic writes

The 2.5 CLIs serialise before replacing the destination with a temporary
file in the same directory. On filesystems supporting atomic replacement,
readers see either the old or new file. Ordinary errors trigger cleanup.
A crash may leave temporary files or lose unsynced changes.

| Situation | Behaviour on Linux |
| --- | --- |
| Existing regular file | Preserve its read, write and execute bits |
| Final symlink, including a dangling link | Refuse replacement |
| Conversion output aliases the input | Reject with exit 2, including hard links |
| In-place edit of one hard-linked name | Other names keep the previous contents |
| Concurrent edits | The last successful replacement wins |

Use trusted directories. Path checks cannot prevent a concurrent change
to the directory itself. Serialise edits externally when several processes
can update one file. Each file is independent. Ownership, ACLs, extended
attributes and special mode bits have no portable guarantee. Windows,
network filesystems and non-Unix alias detection can differ.

Library defaults vary. Lua's `jpcl.dump` writes directly. TypeScript,
Python and Go offer atomic saving through `JPConfig`.

To write in place instead:

- **TypeScript:** pass `{ atomic: false }` to `dump` or `save`.
- **Python:** pass `atomic=False` to `dump` or `save`.
- **Go:** pass `false` as `Dump`'s third argument. `JPConfig.Save` is always
  atomic.
