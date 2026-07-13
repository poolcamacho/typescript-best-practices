# Module System Checklist

A working checklist for phase 6. Module behavior depends on the runtime, not only
on TypeScript, so verify against both the TypeScript docs and the runtime's docs
(Node.js ESM and CommonJS pages, or the bundler's resolution docs). The recurring
failure mode: code that type-checks but cannot resolve or execute after emit.

## ESM and CommonJS

- **Detect.** The package `type` field, file extensions used (`.ts`, `.mts`,
  `.cts` and their emitted counterparts), `require` vs `import` usage, and whether
  `module`/`moduleResolution` in tsconfig match the runtime. Look for mixed
  `require` and `import` in the same package.
- **Why.** Node decides a file's module system from `type` and extension. If
  tsconfig emits one format while the runtime expects another, the built code
  fails to load even though it type-checked.
- **Recommend.** Pick one module system per package deliberately, set tsconfig to
  match, and validate by running the built artifact under the target runtime, not
  only by type-checking. For libraries that must serve both, see the dual-package
  guidance in `library-authoring-checklist.md`.

## Type-only imports and exports

- **Detect.** Value imports used only as types, missing `import type` /
  `export type`, and whether `verbatimModuleSyntax` is on to enforce the
  distinction.
- **Why.** An import that is only a type must not survive to runtime; if it does,
  it can pull in a module for no reason or trigger a side effect. Marking type-only
  imports makes elision correct and unambiguous.
- **Recommend.** Use `import type` and `export type` for type-only references, or
  enable `verbatimModuleSyntax` to require it. Linters can autofix most sites.

## verbatimModuleSyntax

- **Detect.** Whether it is enabled, and whether the codebase relies on the
  compiler guessing which imports to elide.
- **Why.** It removes ambiguity about which imports survive emit, which is
  essential for correct ESM and CommonJS interop. See `compiler-options.md`.
- **Recommend.** Enable it for new code; stage it behind a mechanical pass that
  adds `type` markers for older code.

## moduleResolution alignment with the runtime

- **Detect.** The `moduleResolution` mode versus how the code runs (Node ESM, Node
  CommonJS, or bundler). Check that extensions in import specifiers match what the
  chosen mode and runtime require.
- **Why.** The resolution algorithm must match the runtime's, or imports resolve
  in the type checker but not at run time. This is among the most common
  production breakages.
- **Recommend.** Use the Node-oriented mode for Node code and the bundler mode for
  bundler-processed code. Confirm the current recommended modes in the TSConfig
  reference and the Node docs for the project's Node version.

## Package exports and imports

- **Detect.** For libraries, the `exports` map (subpaths, conditional exports for
  `import`/`require`/`types`, and whether the `types` condition points at correct
  `.d.ts`). For internal use, the `imports` map (self-referencing `#` specifiers).
  Check that every subpath a consumer can import has a matching `types` condition.
- **Why.** `exports` defines the real public entry points and, with the `types`
  condition, where consumers get declarations. A missing or misordered condition
  means consumers get wrong or no types, or cannot import a subpath at all.
- **Recommend.** Define explicit `exports` for a library, include a `types`
  condition ordered correctly, and test resolution from a consumer project. See
  `library-authoring-checklist.md`.

## Barrels and circular dependencies

- **Detect.** Barrel files (`index.ts` re-exporting a whole folder) and import
  cycles. Tools such as a circular-dependency checker help; also watch for
  import-time `undefined` from a value used before its module finished
  initializing.
- **Why.** Barrels enlarge the dependency graph and are a frequent source of
  cycles; cycles cause order-dependent `undefined` at module init and defeat
  tree-shaking.
- **Recommend.** Prefer direct imports over broad barrels on hot paths; break
  cycles by extracting the shared piece into a third module or inverting a
  dependency. Keep barrels small and side-effect-free where used.

## Path aliases that do not rewrite runtime imports

- **Detect.** `paths` in tsconfig, and whether the runtime or bundler applies the
  same mapping. Look for aliased imports in code emitted for a runtime that does
  not resolve them.
- **Why.** `paths` affects type resolution only. If the emitted import still
  contains the alias and the runtime does not map it, the module is not found at
  run time.
- **Recommend.** Keep aliases in sync across tsconfig, the bundler, and any runtime
  loader; or rely on package `imports` (`#` specifiers) which the runtime does
  understand. Verify by running the built output.

## Runtime import resolvability after emit

- **Detect.** For ESM Node output, whether relative import specifiers include the
  required file extension in the emitted code; for CommonJS, whether interop is
  handled. Inspect actual emitted files, not just source.
- **Why.** Node ESM requires explicit extensions in relative specifiers. Source
  that omits them may still emit without extensions, and the artifact fails to
  load.
- **Recommend.** Configure the module mode so emitted specifiers are resolvable by
  the runtime, and validate by executing the built artifact under the target
  runtime in CI, not only type-checking it.

## Reviewer guidance

- Treat any mismatch between the module configuration and the runtime as high
  severity, because it breaks execution rather than only typing.
- When the build pipeline or runtime is not visible, say the module model could
  not be fully verified and note what you would need to confirm it.
