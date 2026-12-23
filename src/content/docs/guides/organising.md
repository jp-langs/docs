---
title: Organising your configs
description: A folder layout and habits that keep .jp configs safe.
---

Nothing is enforced, but this is the layout the folder loaders are built for:

```
your-project/
├─ data/
│  ├─ servers.jp            one file per concern
│  ├─ roles.jp
│  ├─ servers.example.jp    committed template, safe to publish
│  └─ guilds/               optional: one file per entity
│     ├─ 1234567890.jp
│     └─ 9876543210.jp
└─ src/
```

## Habits that save pain later

1. **One file per concern.** A parse error then takes out one feature, not
   everything.
2. **Keep live data out of git**, and commit a template instead:

   ```text
   data/**/*.jp
   !data/**/*.example.jp
   ```

3. **Use IDs as section names.** `[1234567890]` parses to the string key
   `"1234567890"`. Keep keys as strings in application code for portability.
4. **Preview edits** and keep a backup. [Atomic saves](/guides/round-trips/#atomic-writes)
   protect against partial output but cannot resolve competing writes.
5. **Validate in CI:**

   ```bash
   jpcl check data/*.jp
   ```

## In CI

After checkout and Python 3.14 setup, validate the tracked examples.

```yaml
- name: Validate .jp files
  run: |
    python -m pip install jpcl==2.5.0
    jpcl check data/*.example.jp
```
