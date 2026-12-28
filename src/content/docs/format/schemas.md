---
title: Schemas
description: Validate JPCL files with the JavaScript and TypeScript package and npm CLI starting in version 3.
---

Use a schema when multiple services should share the same configuration
rules. This feature requires **jpcl-lang 3**. The other seven implementations
do not enforce these rules.

## Validate a file

Save these two files together. The first entry in `services.jp` points to
the schema. Blank lines and comments may come before it.

```jp title="services.jp"
~schema: ./schema.jp
version: 1

[web]
port: 3032
settings: {
  build-command: "bun run build"
  restart-command: "systemctl restart web"
}

[cdn]
port: 3033
```

```jp title="schema.jp"
version: integer

[string]
port: {type: integer, min: 1, max: 65535}
settings?: {
  build-command: string
  restart-command: string
}
```

```sh
npm install jpcl-lang@3
npx jpcl validate services.jp
```

Change the CDN port to `70000`. Validation reports the limit at
`/cdn/port`. Restore the port and try removing `restart-command`.
A service can omit `settings` entirely, but both commands are required
when the object is present.

## Write rules

- Put root keys before `[string]`. This header applies one set of rules
  to every top-level section. Quote numeric or keyword names such as
  `["123"]` and `["true"]` to make them strings.
- Fields are required by default. Use `label?: string` or
  `label: {type: string, optional: true}` to permit omission. Quote
  `"label?"` for a literal question mark. To allow an explicit null too,
  use `label?: {type: string, nullable: true}`.
- Choose `string`, `boolean`, `integer`, `float`, `number`, `"null"`,
  `object`, `array` or `any`. Quote the null type name. An integer token
  such as `1` and a float token such as `1.0` both satisfy `number`.
  Numeric `min` and `max` include their endpoints.
- Use `hosts: {type: array, items: string}` to check every element.
  An array without `items` accepts mixed values.
- Root and nested field lists reject unknown keys. Plain `object` accepts
  any keys. To describe a field called `type`, use an explicit field list
  such as `service: {type: object, fields: {type: string}}`.

## Load from JavaScript

For trusted files, `await load("services.jp")` and `loadSync("services.jp")`
from `jpcl-lang` resolve the relative `.jp` path from the document directory.
The npm CLI uses the working directory for stdin. File resolution can follow
symlinks and traverse parent folders. For untrusted input, restrict which
schemas are available with a resolver.

The filesystem-free parser requires a synchronous resolver for documents
with a directive. This example works in a browser or Worker.

```ts
import { loads } from "jpcl-lang/core";

const config = loads("~schema: ./rules.jp\nport: 3032", {
  resolveSchema(path) {
    if (path !== "./rules.jp") throw new Error("Unknown schema");
    return "port: integer";
  },
});
```

The directive is metadata. Serialising the original object with `dumps`
preserves it, while copying the object with spread drops it. Validation
runs on read. Revalidate after library edits because saving alone does
not check the new values. The npm CLI checks `set` before writing.

See [editor setup](/start/editors/) for live diagnostics and
[the TypeScript reference](/reference/typescript/) for error types.
