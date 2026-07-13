# Example: Monorepo Review

A worked review of a multi-package TypeScript monorepo, focused on shared config,
project references, and cross-package boundaries. Adapt to the toolchain.

## Context

A monorepo with several packages (a couple of libraries and two applications)
managed by a workspace-aware package manager. Each package has its own
`tsconfig.json`, copied from one another and drifted. Type-checking the whole repo
is slow, and one app imports another package's internal file directly.

## Problem

Phase 1 and phase 3 reveal three issues: config duplication with drift, no project
references (so builds and editor type-checking redo work), and a boundary
violation (deep import into another package's internals).

### Weak setup

- Each `tsconfig.json` repeats `strict`, `target`, and module settings, and they
  have drifted (one package quietly has `strict: false`).
- No `composite`/`references`, so tsc re-checks shared code repeatedly and the
  editor is sluggish.
- `apps/web` imports `packages/core/src/internal/cache.ts` directly, coupling to
  an internal file with no `exports` contract.

### Improved setup

1. **A shared base config.** One `tsconfig.base.json` holds the common strict and
   safety options; each package `extends` it and only overrides what is genuinely
   package-specific (for example `lib` for a browser app vs a Node service).

```jsonc
// packages/core/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "composite": true, "outDir": "dist", "rootDir": "src" },
  "include": ["src"]
}
```

2. **Project references.** Each consuming package references its dependencies, so
   tsc builds them in order and reuses results:

```jsonc
// apps/web/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "references": [{ "path": "../../packages/core" }],
  "compilerOptions": { "composite": true }
}
```

3. **Respect package boundaries.** `apps/web` imports from `@scope/core`'s public
   entry, and `core` exposes what is intended via its `exports` map. The internal
   file is no longer reachable across the boundary.

Measure whether project references still materially speed builds under the current
native compiler; adopt them for the structure and boundary benefits, and treat the
speed benefit as something to confirm rather than assume.

## Why the change helps

- A shared base removes drift, so a package cannot silently opt out of strictness.
- References make the build graph explicit and cache per project, and they enforce
  that a package builds against its dependencies' declared outputs, not their
  source.
- Importing only public entry points keeps packages decoupled, so a package can
  refactor its internals without breaking consumers.

## Tradeoffs

- Project references add structural requirements (`composite`, `rootDir`, explicit
  `references`) and some initial setup.
- Curating `exports` and refactoring the deep import is real work, but it is the
  boundary that lets the monorepo scale.

## Verification method

- Build the whole repo from clean and confirm order and success; change one shared
  package and confirm only dependents rebuild.
- Confirm every package resolves to the same base options (no accidental
  `strict: false`).
- Confirm the previously deep import now fails to resolve (the boundary holds) and
  the public-entry import works.
