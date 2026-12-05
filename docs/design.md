# depmap design

Everything below describes the intended tool. None of it is implemented on this branch; see the [README](../README.md).

## Configuration

`depmap.config.ts` at the project root would be required. Fields:

- `roots: string[]`: folders to scan.
- `tagRules: { test: RegExp; kind?: string; addTags?: string[] }[]`: maps a repo-relative path to a kind and optional tags. First match wins.
- `policy: { allow: Record<Kind, Kind[]> }`: which kind may depend on which other kinds.
- `soften: { whenSourceHasTag?: Record<string, string[]> }`: downgrade a flag when the source file carries a tag, for example a `barrel` file turns `policy` into `policy:info`.
- `ignorePolicyForTags: string[]`: skip policy flags when either side of an edge has one of these tags.
- `exclude: string[]`: regex strings, anchored at the repo root, for paths to skip.

Kinds are labels you define. The viewer was meant to expect: `page`, `layout-block`, `content-block`, `component`, `ui`, `animation`, `styleguide`, `types`, `tokens`, `server-lib`, `api`, `prisma`, `other`.

```ts
export default {
  roots: ["app", "components", "lib"],
  tagRules: [
    { test: /^app\/.*\/page\.tsx?$/, kind: "page" },
    { test: /^app\/api\/.*\/route\.(t|j)s$/, kind: "api", addTags: ["server-only"] },
    { test: /^components\/UI\/.+\.(t|j)sx?$/, kind: "ui" },
    { test: /^lib\/types\.ts$/, kind: "types" },
    { test: /index\.(t|j)s$/, addTags: ["barrel"] }
  ],
  policy: {
    allow: {
      page: ["component", "ui", "types"],
      component: ["component", "ui", "types"],
      ui: ["ui", "types"],
      api: ["types"],
      types: ["types"]
    }
  },
  soften: { whenSourceHasTag: { barrel: ["policy"] } },
  ignorePolicyForTags: ["stories", "fixtures", "dev-only"],
  exclude: ["^public/.*", "^node_modules/.*"]
} as const;
```

## Policy

An edge is created for static imports, re-exports and `import()` calls whose argument is a string literal. Non-literal dynamic imports are ignored. Only files inside the repository are graphed; external packages are excluded.

Each edge is checked against `policy.allow[source.kind]`. A destination kind that is not listed gets a `policy` flag. Other flags:

- `server-in-client`: a client surface imports a server-only file (`server-lib`, `prisma`, `api`, or a file tagged `server-only`).
- `policy:info`: a policy violation softened by `soften.whenSourceHasTag`.

## Graph format

Written to `public/graph.json`:

```ts
type Node = { id: string; path: string; kind: string; tags?: string[]; circular?: boolean };
type Edge = { source: string; target: string; flags?: string[] };
type Graph = {
  nodes: Node[];
  edges: Edge[];
  summary?: { counts: { nodes: number; edges: number }; flags: Record<string, number> };
  policy?: { allow: Record<string, string[]> };
};
```

`id` is the repo-relative path.

## CLI

| Option | Type | Default | Meaning |
|---|---|---|---|
| `--root`, `-r` | string | cwd | Project root that holds `depmap.config.ts` |
| `--port`, `-p` | number | 5656 | Viewer port |
| `--open`, `-o` | boolean | true | Open the browser after the server starts |
| `--graphOnly` | boolean | false | Write `public/graph.json` and exit |

## Viewer

A static page with a force layout computed in a Web Worker. State lives in the URL under `dg.*` so a view can be shared:

- `dg.selectedId`: focused node
- `dg.hops`: neighbour depth when focused (1 to 3)
- `dg.q`: search query
- `dg.dirPrefix`: directory prefix filter
- `dg.onlyFlagged`: show only flagged edges
- `dg.enabledFlags`, `dg.kindFilter`: which flags and kinds are active

The inspector for a selected node shows path, kind, tags, cycle mark, in and out degree, incident flags and neighbours.
