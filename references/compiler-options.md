# Compiler Options

The options a reviewer inspects most often, grouped, with what each controls, why
it matters, when to enable it, when it may be inappropriate, migration risk,
runtime or tooling implications, and whether it suits applications, libraries, or
both.

Two rules frame everything here:

1. Confirm each option against the current official TSConfig reference at run
   time (https://www.typescriptlang.org/tsconfig/). Defaults and deprecation
   status change between versions. If the reference marks an option deprecated or
   removed, report that rather than repeating older advice.
2. Do not copy one generic tsconfig everywhere. Applications and libraries have
   different needs, and a monorepo often needs a shared base plus per-package
   overrides. A config that type-checks but misdescribes the runtime produces
   code that fails in production.

## Strictness family

### strict

- **Controls.** A bundle that turns on a set of stricter checks together
  (including `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`,
  `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`,
  `useUnknownInCatchVariables`, and `alwaysStrict`). Confirm the exact members
  against the reference for the version in use.
- **Why.** `strictNullChecks` alone removes a large class of "cannot read
  property of undefined" bugs by forcing null and undefined to be handled. The
  rest close common unsoundness gaps.
- **When to enable.** Effectively all new code. It is the baseline for
  production TypeScript.
- **When it may be inappropriate.** A large untyped codebase mid-migration may not
  compile under `strict` immediately. That is a migration sequencing problem, not
  a reason to stay non-strict. Enable the members incrementally (see
  `examples/strictness-migration.md`).
- **Migration risk.** Turning it on for an existing non-strict codebase surfaces
  many errors at once. Risk is to the build, not to runtime; fixing the errors
  usually means adding checks that should have been there.
- **Application vs library.** Both. Non-negotiable for a published library, whose
  types are a contract.

### noImplicitAny, strictNullChecks, and the other members

- Prefer enabling the whole `strict` bundle. If you must stage it, enable
  `noImplicitAny` and `strictNullChecks` first; they catch the most.
- `strictPropertyInitialization` requires class fields to be assigned; it pairs
  with `strictNullChecks`. Definite-assignment (`!`) is an escape hatch to use
  sparingly and document.

### noUncheckedIndexedAccess

- **Controls.** Adds `undefined` to the type of values read by index (`arr[i]`,
  `record[key]`) so out-of-range or missing access must be handled.
- **Why.** Index access is a common source of runtime `undefined` that the type
  system otherwise hides. This option makes the risk visible.
- **When to enable.** Code that indexes arrays or records by dynamic keys,
  especially data-processing and parsing code.
- **When it may be inappropriate.** It adds friction to code that indexes heavily
  with known-safe keys; it can produce noise that tempts developers to add
  non-null assertions, which defeats the purpose. Weigh the friction against the
  bug class.
- **Migration risk.** Build-only; surfaces many new `possibly undefined` sites.
- **Application vs library.** Both, with a stronger case for data-heavy code.

### exactOptionalPropertyStrict (exactOptionalPropertyTypes)

- **Controls.** Distinguishes a property that is absent from one explicitly set to
  `undefined`. With it on, `{ a?: number }` does not accept `{ a: undefined }`
  unless the type says so.
- **Why.** The absent-vs-undefined distinction matters for serialization, object
  spreading, and APIs that treat "not provided" differently from "provided as
  undefined".
- **When to enable.** Code where that distinction is real (partial updates, patch
  semantics, wire formats).
- **When it may be inappropriate.** Codebases that deliberately use `undefined`
  interchangeably with absence will see friction. Confirm the exact option name
  against the reference.
- **Migration risk.** Build-only, moderate churn.
- **Application vs library.** Both; libraries modeling optional fields benefit
  most.

### The noImplicit / no* safety family

- `noImplicitReturns`, `noFallthroughCasesInSwitch`, `noImplicitOverride`,
  `noPropertyAccessFromIndexSignature`, `noUnusedLocals`, `noUnusedParameters`,
  and related checks each close a specific gap. Enable the correctness-oriented
  ones broadly. Treat `noUnusedLocals` and `noUnusedParameters` as useful but
  sometimes better handled by the linter, since they can block work in progress;
  decide per project.
- **Application vs library.** Both. Verify names and availability against the
  reference.

## Module and resolution family

### module and moduleResolution

- **Controls.** `module` sets the emitted module format; `moduleResolution` sets
  how imports are resolved. These must match the runtime.
- **Why.** If tsconfig describes a different module system than the runtime uses,
  the code type-checks but fails to run. This is one of the most common
  production-breaking misconfigurations.
- **When.** Choose based on how the code runs: a Node ESM package, a Node
  CommonJS package, or bundler-processed code each want a matching mode. Confirm
  the current recommended modes in the reference and the Node docs.
- **Migration risk.** Changing these changes emitted output and resolution;
  validate by running the built artifact, not only by type-checking.
- **Application vs library.** Both, and especially critical for libraries that
  must resolve correctly in many consumers.

### target and lib

- **Controls.** `target` sets the ECMAScript output level and the default library
  set; `lib` selects the ambient type libraries (for example DOM, or a specific ES
  version).
- **Why.** `target` too high emits syntax the runtime cannot execute; `lib` wrong
  exposes globals that are not present at runtime (for example DOM types in a Node
  service), producing types that lie about the environment.
- **When.** Set `target` to what the deploy runtime supports. Set `lib` to the
  actual environment; omit DOM for a pure Node service.
- **Migration risk.** Raising `target` can change downleveling behavior; lowering
  it can reintroduce polyfill needs.
- **Application vs library.** Both. A library should target the lowest runtime it
  supports.

### verbatimModuleSyntax

- **Controls.** Requires imports and exports to be written so the compiler does
  not have to guess what to elide; type-only imports must be marked `import type`.
- **Why.** It removes ambiguity about which imports survive to runtime, which
  matters for correct ESM and CommonJS interop and for avoiding accidental
  side-effect elision or retention.
- **When.** New codebases, and any code targeting ESM where import elision
  correctness matters.
- **When it may be inappropriate.** Older code with many mixed imports will need a
  mechanical pass to add `type` markers first.
- **Migration risk.** Build-only, mechanical; linters can autofix most of it.
- **Application vs library.** Both.

### isolatedModules

- **Controls.** Restricts the code to constructs that can be transpiled one file
  at a time without whole-program type information.
- **Why.** Single-file transpilers (bundlers, SWC, esbuild, Babel) do not do
  cross-file type analysis. This option makes tsc reject code those tools would
  miscompile, keeping type-checking and transpilation in agreement.
- **When.** Any project transpiled by a tool other than tsc. Effectively required
  there.
- **When it may be inappropriate.** Rarely; if tsc is the only build tool, it is
  still a cheap safeguard.
- **Migration risk.** Build-only; flags re-exported types and const enums used
  across files.
- **Application vs library.** Both.

### isolatedDeclarations

- **Controls.** Requires explicit types at exported boundaries so declaration
  files can be generated per file without whole-program inference.
- **Why.** It enables fast, parallel, tool-agnostic `.d.ts` generation and forces
  explicit public contracts, which is exactly what a library wants.
- **When.** Libraries that publish declarations, especially large ones or
  monorepos wanting fast declaration builds.
- **When it may be inappropriate.** Applications that do not publish types get
  little benefit and pay an annotation cost. Confirm availability in the reference
  for the version in use.
- **Migration risk.** Build-only, but can require many added annotations on public
  exports.
- **Application vs library.** Primarily libraries.

## Declaration and emit family

### declaration and declarationMap

- **Controls.** `declaration` emits `.d.ts` files; `declarationMap` emits maps so
  consumers can navigate from declarations to source.
- **Why.** A published library needs `.d.ts` for consumers to get types.
  `declarationMap` improves the go-to-definition experience in consuming
  codebases.
- **When.** Any library or shared package that ships types. Applications that do
  not publish usually do not need `declaration`.
- **Application vs library.** Libraries.

### sourceMap

- **Controls.** Emits source maps for debugging emitted JavaScript against the
  original TypeScript.
- **When.** Where you debug built output (applications, and library development).
  Decide whether to ship maps to production based on size and privacy.

### incremental and composite

- **Controls.** `incremental` caches build state for faster rebuilds; `composite`
  enables project references (implies `declaration` and stricter rootDir rules).
- **Why.** They speed up builds. `composite` structures a monorepo into
  independently buildable, referenceable projects. Note that the current native
  compiler already improves build speed broadly; measure whether these still add
  value for a given project rather than assuming.
- **When.** `incremental` for larger single projects; `composite` plus project
  references for monorepos and multi-package builds.
- **Migration risk.** `composite` imposes structural requirements (explicit
  references, rootDir) that need a coordinated change.
- **Application vs library.** Both; `composite` is most valuable in monorepos.

### skipLibCheck

- **Controls.** Skips type-checking of declaration files (including
  dependencies').
- **Why.** It speeds up builds and sidesteps errors in third-party `.d.ts` you do
  not control. The cost is that genuine conflicts between library types can go
  unnoticed.
- **When.** Commonly enabled in applications for build speed. For a library,
  consider checking your own declarations (or checking without skip in CI) so you
  do not ship type conflicts to consumers.
- **Migration risk.** Turning it off can surface errors from dependencies you must
  then work around.
- **Application vs library.** Common in applications; use with more care in
  libraries.

### noEmit and emitDeclarationOnly

- **noEmit.** tsc only type-checks; a separate tool emits JavaScript. Standard
  when a bundler or SWC handles output. Keep type-checking in the pipeline anyway.
- **emitDeclarationOnly.** tsc emits only `.d.ts` while another tool emits JS.
  Common in libraries that transpile with a fast bundler but want tsc-generated
  declarations.
- **Application vs library.** `noEmit` in bundler-built apps;
  `emitDeclarationOnly` in libraries.

## Path and root family

### paths and baseUrl

- **Controls.** `paths` defines import aliases; `baseUrl` sets the base for
  non-relative resolution.
- **Why.** Aliases remove long relative chains. The critical caveat: `paths` only
  affects type resolution, not the emitted runtime imports. If the runtime or
  bundler does not apply the same mapping, the built code cannot resolve the
  import. Keep aliases in sync across tsconfig, the bundler, and any runtime
  loader, or the app breaks after emit.
- **When.** A few deep, frequently imported roots. Verify the runtime honors them.
- **When it may be inappropriate.** As a substitute for package `exports` in a
  published library; consumers do not see your `paths`.
- **Application vs library.** Applications and internal monorepo wiring; not a
  public API mechanism for libraries.

### rootDir and outDir

- **Controls.** `rootDir` sets the input root that determines output structure;
  `outDir` sets where emitted files go.
- **When.** Any project that emits with tsc. In `composite` projects, `rootDir` is
  effectively required for predictable layout.

## Interop and input family

- **resolveJsonModule.** Allows importing `.json` as typed modules. Enable when
  the code imports JSON. Confirm the emitted import resolves at runtime.
- **allowJs and checkJs.** `allowJs` lets `.js` files into the program; `checkJs`
  type-checks them. Useful during a JavaScript-to-TypeScript migration to get
  errors on `.js` incrementally. Turn off once the migration is complete unless
  you intentionally keep checked JavaScript.
- **esModuleInterop.** Smooths default-import interop between ESM and CommonJS.
  Commonly enabled; its exact interaction with `verbatimModuleSyntax` and the
  module mode should be confirmed against the reference for the version in use.

## Reviewer guidance

- Read the whole `extends` chain. The effective config is the merge; a per-package
  override can silently loosen a strict base.
- Flag any option whose value contradicts the runtime (wrong `lib`, wrong
  `module`/`moduleResolution`, `target` above the deploy runtime) as high
  severity, because it can break production rather than just annoy the type
  checker.
- Flag `skipLibCheck` for a published library as worth reconsidering, not as an
  automatic error.
- When you cannot see a config file, say the configuration could not be verified
  rather than assuming defaults.
