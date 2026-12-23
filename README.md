<!-- README.md -->

# JPCL v2.5.0 documentation

Source for **<https://jpcl.is-a.wiki>**, built with
[Astro Starlight](https://starlight.astro.build).

The libraries live in [`jp-langs/jpcl`](https://github.com/jp-langs/jpcl).
The landing page lives in [`jp-langs/web`](https://github.com/jp-langs/web).

## Develop

Use Node 22.23.4 or newer for the locked Astro dependencies.

```bash
npm ci
npm run dev
```

Then open <http://localhost:4321>.

## Build

```bash
npm run build
```

The output is plain static files in `dist/`. There is no server code.

## Cloudflare Pages

| Setting | Value |
| --- | --- |
| Framework preset | Astro |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Node version | from `.node-version` (22) |

## Layout

```
src/
├─ content/docs/          every page, as Markdown or MDX
│  ├─ start/              installation, quick start
│  ├─ format/             syntax, values, comments
│  ├─ guides/             editing, folders, errors, conversions, round trips, upgrading
│  ├─ reference/          one page per implementation
│  └─ cli.md
├─ pages/404.astro        missing-page shortcuts
├─ grammars/              .jp syntax highlighting (TextMate)
├─ styles/custom.css      palette and fonts from the website
└─ assets/                the JPCL icons
```

The sidebar order is set in `astro.config.mjs`.

## Writing `.jp` examples

Use a fenced block with the language identifier `jp` for valid documents.
Mark intentional errors as `text`. Run `npm run build` and check examples
against the [shared fixtures](https://github.com/jp-langs/jpcl/tree/main/conformance).
Keep version numbers consistent on the installation, CLI and upgrade pages. The Go module path and npm package name are independent
of the GitHub organisation.
