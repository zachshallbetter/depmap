# depmap

A planned dependency map and import-policy checker for JavaScript and TypeScript projects (Next.js and React layouts in particular). It would scan a repository, write a graph of imports to `public/graph.json`, flag imports that break rules you define per kind of file, and show the result in a browser viewer.

**Status: design only.** This branch contains no CLI or viewer source, so there is nothing to install or run from it. The package is not published to npm, and `package.json` is a placeholder (version 1.0.0, no `bin`, no tests).

An earlier implementation (a `bin/depmap.mjs` CLI, build and check scripts, and a sample app) exists in the history at the `v0.3.0` git tag. It is not maintained here and is not documented as working.

## What is in the repository

| Path | What it is |
|---|---|
| [docs/design.md](docs/design.md) | The intended configuration, policy model, graph format, CLI options and viewer behaviour |
| `package.json` | Placeholder manifest |
| [CONTRIBUTING.md](CONTRIBUTING.md), [SUPPORT.md](SUPPORT.md), [SECURITY.md](SECURITY.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [CHANGELOG.md](CHANGELOG.md) | Project policies |

## Intended behaviour

- Scan `ts`, `tsx`, `js` and `jsx` files under the folders named in `depmap.config.ts`.
- Build edges from static imports, re-exports and `import()` calls with a string-literal argument.
- Label each file with a kind (page, component, ui, server-lib and so on) from path rules, then flag edges whose source kind may not import the destination kind.
- Flag client code that imports server-only files.
- Serve a viewer with search, kind and flag filters, a node inspector and shareable URL state.

Details and the open questions are in [docs/design.md](docs/design.md).

## License

MIT. See [LICENSE](LICENSE).
