---
title: Editor setup
description: Install JPCL support for VS Code, Vim, Neovim and Sublime Text and connect an optional language server.
---

The [editor plugins](https://github.com/jp-langs/ides) recognise `.jp`
files. Syntax highlighting works without a language server. For the latest
development builds, open a successful [CI run](https://github.com/jp-langs/ides/actions/workflows/ci.yml)
and extract the downloaded artifact.

| Editor | Artifact | Installation |
| --- | --- | --- |
| VS Code | `vsix` | Run **Extensions: Install from VSIX** and select the extracted `.vsix`. |
| Vim 8+ | `jpcl-editors` | Unzip `jpcl-vim.zip` into `~/.vim/pack/jpcl/start/jpcl/`. |
| Neovim | `jpcl-editors` | Unzip `jpcl-vim.zip` into `~/.local/share/nvim/site/pack/jpcl/start/jpcl/`. |
| Sublime Text | `jpcl-editors` | Copy `JPCL.sublime-package` into **Installed Packages**. Keep the package compressed. |

Open [the sample configuration and schema](/format/schemas/) in the
same folder. VS Code includes validation, outline, folding, formatting
and JSON preview. Its built-in schema resolver needs a trusted local
workspace. Save schema edits to refresh the configuration diagnostics.

## Optional language server

The JPCL language server is currently private. If you have a build,
install the supplied tarball with Node.js 20 or newer. Run the command
in the folder containing the tarball.

```sh
npm install --global ./jpcl-language-server-0.1.0.tgz
```

Make sure your editor can find `jpcl-lsp` on its PATH.

- **VS Code** — set `jpcl.server.path` in user settings to the executable
  path and reload a trusted window. Clear the setting and reload to return
  to built-in validation and formatting.
- **Neovim 0.11+** — add `vim.lsp.enable('jpcl')` to `init.lua`.
- **Vim** — install vim-lsp and use the
  [server registration example](https://github.com/jp-langs/ides#jpcl-editor-plugins).
- **Sublime Text** — install LSP and merge the
  [client settings](https://github.com/jp-langs/ides/blob/main/jpcl/Sublime/LSP.example.json)
  into `LSP.sublime-settings`.

Other clients can launch `jpcl-lsp --stdio` with language ID `jpcl`.
Open a folder containing both files. Hover over `port` to see its type,
jump to the rule with **Go to Definition**, or request completion below
the CDN port to see `settings`. The server reads unsaved schema buffers
and skips formatting documents containing comments.

Keep disk schemas within the workspace and under 4 MiB. Without a workspace
root the server uses the document directory. Complex dotted sections and
array elements may validate without field-level navigation.
