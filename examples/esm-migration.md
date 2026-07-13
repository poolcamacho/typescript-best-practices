# Example: ESM Migration

Moving a CommonJS TypeScript package to ESM on Node, with the module config and
import correctness that make the built artifact actually run. Adapt to the runtime.

## Context

A Node library currently CommonJS (`"type": "commonjs"` implied, tsconfig emitting
CommonJS). The team wants ESM to align with the ecosystem and to enable
tree-shaking for consumers. Node version supports ESM.

## Problem

ESM on Node has runtime requirements that a type-only migration misses. The two
most common breakages are wrong `module`/`moduleResolution` and relative imports
without file extensions in the emitted output.

### Weak change (type-checks, fails at runtime)

```ts
// src/index.ts
import { parse } from "./parser"; // no extension
export { parse };
```

Flipping `"type": "module"` without adjusting resolution can leave the emitted
import as `./parser`, which Node ESM cannot resolve (it requires an explicit
extension for relative specifiers). The package builds and type-checks, then fails
on first import in a consumer.

### Improved change

1. Set the package to ESM (`"type": "module"`) and set tsconfig `module` and
   `moduleResolution` to the current Node-oriented mode (confirm the exact mode
   names against the TSConfig reference and Node docs for the project's Node
   version).
2. Write relative imports so the emitted specifiers are resolvable. Under the Node
   ESM tooling this typically means using explicit extensions in source that map
   to the emitted files:

```ts
// src/index.ts
import { parse } from "./parser.js"; // resolves after emit under Node ESM
export { parse };
```

3. Update the package `exports` map and the `types` condition to point at the ESM
   output and its declarations.
4. Enable `verbatimModuleSyntax` and `isolatedModules` so import elision is
   correct and single-file transpile tools agree with tsc.

## Why the change helps

- Matching `module`/`moduleResolution` to the runtime is what makes the emitted
  code resolvable; type-checking alone never guarantees this.
- Correct extensions in emitted specifiers are a hard Node ESM requirement;
  getting them right is the difference between "builds" and "runs".
- `verbatimModuleSyntax` removes ambiguity about which imports survive to runtime,
  avoiding accidental elision or retention during the switch.

## Tradeoffs

- ESM-only excludes consumers that can only use CommonJS. If you must serve both,
  ship a dual package and guard shared state against the dual-package hazard (see
  `library-authoring-checklist.md`); this is more complex, so prefer ESM-only when
  the consumer base allows.
- The extension-in-import style feels unusual at first but is required for
  correctness under Node ESM.

## Verification method

- Build, then actually run the emitted artifact under the target Node version (a
  CI step that imports the built package), not only type-check it.
- From a consumer project, import the package under ESM and confirm resolution and
  types.
- If shipping dual, run the consumer smoke test under both `import` and `require`
  conditions.
