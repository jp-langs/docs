---
title: The jpcl command
description: Validate documents, inspect paths, edit values and convert files with the JPCL 2.5 CLI.
---

This page covers the shared **2.5.0** commands and npm **3.0.0** schema support. On 2.4, use `check` for validation. The
`validate` alias, JSON validation reports, `has`, `keys`, `type` and
`--pointer` require the newer CLI. See [installation](/start/installation/)
for the right launcher. Examples use `jpcl`. You can also use `jpcli`
where installed.

Save this example as `app.jp` to try the commands below.

```jp
[server]
port: 8080
enabled: false
owner:
"host.name": "localhost"
limits: {workers: 4}
```

Use `jpcl --help`, `jpcl --version` or `jpcl COMMAND --help` to check
your build. Put flags before operands. A file named `-` means stdin.
Use `./-` for a literal filename and supply stdin only once per invocation.
Quote shell arguments containing spaces. Use `--` before operands that
could be mistaken for flags.

## jpcl check

`jpcl validate` and `jpcl check` parse one or more UTF-8 files in order.
The default prints an acknowledgement for each valid file. The batch
fails if any file fails. This checks syntax and parser rules, including
duplicate keys and nesting. Starting with npm 3.0.0, documents containing
`~schema` also run [schema validation](/format/schemas/). Other ports
only check syntax and parser rules.

```bash
jpcl check app.jp
jpcl validate --quiet app.jp
printf 'port: 8080\n' | jpcl validate --json -
```

| Flag | Output |
| --- | --- |
| `-q`, `--quiet` | Only diagnostics on stderr |
| `--json` | One JSON object per file on stdout, including failures |

Choose one mode. The last command prints a record like this.

```json
{"file":"-","valid":true}
```

Failed records include `"valid": false` and a nonempty `error` string.
Diagnostics may contain input text. Treat logs accordingly.

## jpcl get

`jpcl get [-r] FILE PATH` prints a JSON value. Use `-r` or `--raw` for
unquoted strings. Dotted paths traverse case-sensitive object keys.
Empty segments are invalid. Arrays are values, with no indexing syntax.

```bash
jpcl get app.jp server.limits.workers  # 4
jpcl get app.jp server.owner           # null
```

## jpcl has

`jpcl has FILE PATH` prints nothing for either presence or absence.
Null, false, zero, empty strings and empty containers all count as present.
A missing key or a scalar blocking a deeper path returns 1 silently.
Unreadable or malformed files also return 1, with a diagnostic on stderr.
Validate first when a script needs to distinguish those cases.

```bash
jpcl validate -q app.jp || exit 1
if jpcl has app.jp server.enabled; then
    jpcl get app.jp server.enabled
fi
```

This prints `false` because the key exists.

## jpcl keys

`jpcl keys [--json] [-r|--recursive] FILE [PATH]` lists the root keys or
the keys of a selected object. Siblings sort by UTF-8 byte order.

```bash
jpcl keys app.jp
jpcl keys --recursive --json app.jp server
```

The first command prints `server`. The second prints a JSON array.

```json
["enabled","host\\.name","limits","limits.workers","owner","port"]
```

Recursive output is relative to the selected object. It visits a parent
before its children and stops at arrays. In recursive listings a literal
dot becomes `\.` and a backslash becomes `\\`. These escapes are for
display. Use [object pointers](#object-pointers) to address such keys.

Text output prints one name per line, displaying line breaks as `\n` or
`\r`. Use JSON for machine processing. An empty object produces no text
or `[]`. A missing path or non-object causes a diagnostic and exit 1.

## jpcl type

`jpcl type FILE PATH` prints one of `integer`, `float`, `string`,
`boolean`, `null`, `object` or `array`. For example, `jpcl type app.jp
server.port` prints `integer`. A missing path is an error.

## Object pointers

Use `--pointer` with `get`, `has`, `keys`, `type` or `set` to select
literal dots. Each nonempty segment starts with a slash. Encode a slash
inside a key as `~1` and a tilde as `~0`. Escapes are decoded once.

```bash
jpcl get --pointer --raw app.jp '/server/host.name'
jpcl set --pointer app.jp '/server/host.name' '"example.org"'
```

The first command prints `localhost`. Without pointer mode,
`server.host.name` would look for a nested object called `host`.
This subset of JSON Pointer has no array indexing, URI decoding or
empty segments. Omit the path to list root keys.

## jpcl set

`jpcl set [-w] [-r] FILE PATH VALUE` takes a JSON value by default.
Use `-r` or `--raw` to store literal text. Missing or null intermediate
keys can become objects. Other non-object parents block the edit.

```bash
jpcl set app.jp server.offset -25
jpcl set --raw -- app.jp server.label '-night shift'
jpcl set --write app.jp server.port 8443
```

Only the last command saves. In 2.4, native Java and Zig lack `set`.

## jpcl fmt

`jpcl fmt FILE...` prints formatted JPCL. `format` is an alias.
Where offered, `--indent N`, `--width N` and `--sort-keys` control
layout. Check command help for your implementation.

:::caution
Both `fmt` and `set` regenerate the entire document and **remove comments**.
Preview before using `-w` or `--write`. These flags reject stdin.
See [file safety](/guides/round-trips/#atomic-writes).
:::

## jpcl to-json

`jpcl to-json [-o OUTPUT] FILE` exports a document. The default output
is stdout. A reader that parses all numbers as floats can round large IDs.

```bash
jpcl to-json -o app.json app.jp
```

## jpcl from-json

`jpcl from-json [-o OUTPUT] FILE` expects a JSON object at the root.

```bash
jpcl from-json --output restored.jp app.json
```

Use `to-ini` and `from-ini` for portable INI. YAML and TOML support varies.
See the [conversion matrix](/guides/conversions/). The same output rules
apply to every format. An explicit `-o` authorises replacement of an
existing output. Supply a distinct destination. Shell redirection can
truncate an input before JPCL starts.

## Exit status

| Code | Meaning |
| --- | --- |
| 0 | Success, including a present path |
| 1 | Invalid data, I/O or conversion failure, missing path or wrong value type |
| 2 | Invalid arguments, unsupported command or option, or input used as conversion output |

Help, version and normal results go to stdout. Human diagnostics go to
stderr. JSON validation records are the exception described above.

## Terminal editor and completions

Where provided, run `jptui` to open the terminal editor. Lua needs
`whiptail`. Zig distributions include a separate Go editor.

Source the matching script from the [completions directory](https://github.com/jp-langs/jpcl/tree/main/completions)
in your shell startup file. Replace the checkout path below. For Zsh,
initialise `compinit` first.

```bash
# Bash
source /path/to/jpcl/completions/jpcl.bash
# Zsh
source /path/to/jpcl/completions/jpcl.zsh
# Fish
source /path/to/jpcl/completions/jpcl.fish
```

The scripts offer extended converters for `jpcli`. Set `JPCL_EXTENDED=1`
before sourcing to include them for `jpcl` too. In Fish use
`set -g JPCL_EXTENDED 1`.
