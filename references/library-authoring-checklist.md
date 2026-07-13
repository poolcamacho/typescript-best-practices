# Library Authoring Checklist

For phase 17 and any review of a published package or shared monorepo library. A
library's exported types are a public contract, so type-only changes can be
breaking even when runtime behavior is unchanged. Confirm option availability and
current recommendations against the TSConfig reference and Node docs at run time.

## Public API design

- **Detect.** What is actually exported (the entry file and `exports` map), whether
  internal types leak into the public surface, and whether exported types are
  precise contracts or wide, permissive shapes.
- **Why.** Everything exported is something consumers depend on and you must
  maintain under semver. Accidentally exported internals become de facto public
  API that you cannot change without a breaking release.
- **Recommend.** Curate the public surface explicitly. Mark internal-only helpers
  as not exported (or annotate with `@internal` and strip from published
  declarations where your toolchain supports it). Declare explicit types on public
  functions rather than relying on inference that may widen or narrow across
  versions.

## Declaration and declarationMap generation

- **Detect.** Whether `declaration` is on and `.d.ts` are shipped, whether the
  `exports` `types` condition points at them, and whether `declarationMap` is
  emitted for go-to-definition into source.
- **Why.** Without shipped declarations, consumers get no types (or wrong types
  from a fallback). A misrouted `types` condition silently gives consumers the
  wrong declarations.
- **Recommend.** Emit and ship `.d.ts`, wire the `exports` `types` condition
  correctly for each entry point, and consider `declarationMap` plus shipping
  source for a better consumer debugging experience.

## isolatedDeclarations

- **Detect.** Whether the library annotates its exported boundaries enough to
  support per-file declaration emit, and whether the option is enabled.
- **Why.** It gives fast, parallel, tool-agnostic declaration generation and forces
  explicit public contracts, which is exactly what a library wants; the cost is
  annotating public exports.
- **Recommend.** Consider enabling it for larger libraries and monorepos to speed
  declaration builds and to make the public contract explicit. Confirm availability
  for the version in use.

## Package exports and conditions

- **Detect.** The `exports` map: subpaths, the ordering and correctness of
  `types`, `import`, `require`, and any runtime-specific conditions. Check that
  every importable subpath has a matching `types` condition and that condition
  order is correct.
- **Why.** `exports` is the real public entry surface and the mechanism that
  delivers the right declarations and the right runtime file per condition. Errors
  here produce "no types" or "cannot resolve subpath" for consumers.
- **Recommend.** Define explicit `exports`, order conditions correctly, and test
  resolution from a real consumer project under each supported module system. See
  `module-system-checklist.md`.

## ESM and CJS strategy

- **Detect.** Whether the library ships ESM only, CJS only, or both (dual
  package), and how it avoids the dual-package hazard (two copies of the module
  with separate state).
- **Why.** Shipping both broadens compatibility but risks state duplication and
  interop bugs; shipping one is simpler but excludes some consumers.
- **Recommend.** Prefer the simplest strategy that serves the target consumers.
  ESM-only is increasingly viable and simplest; ship dual only when you must
  support CommonJS consumers, and then guard shared state carefully. Validate both
  conditions from consumer projects.

## Minimum TypeScript version

- **Detect.** Whether the library declares and tests a minimum supported
  TypeScript version, and whether its `.d.ts` use syntax that older consumers
  cannot parse.
- **Why.** Consumers on older TypeScript can break if declarations use newer type
  syntax. A stated and tested minimum prevents surprise breakage and sets
  expectations.
- **Recommend.** Declare a minimum supported version, test declarations against
  it, and treat raising the minimum as a change worth a semver note.

## Semver impact of type-only changes

- **Detect.** Changes to exported types between versions: narrowing a parameter,
  widening a return, renaming a type, making an optional field required, or
  changing a union.
- **Why.** These can break consumer compilation with no runtime change. Type
  breaks are real breaks. Treating them as non-breaking erodes trust in the
  package's versioning.
- **Recommend.** Apply semver to types: tightening inputs or loosening outputs in
  a way that breaks consumers is a major change; additive, backward-compatible
  types are minor. Consider a declaration-diff check in CI to catch unintended
  breaks.

## Internal vs exported types

- **Detect.** Types used only internally that are nonetheless exported, and public
  functions whose signatures reference internal types.
- **Why.** Leaked internal types expand the maintenance surface and couple
  consumers to implementation detail.
- **Recommend.** Keep internal types unexported; if a public signature needs a
  type, promote a deliberate, documented public type rather than exposing the
  internal one by accident.

## Testing declarations and consumer compilation

- **Detect.** Whether the build tests that generated declarations compile in a
  consumer context, and whether type-level expectations (assignability, inference)
  are checked.
- **Why.** Declarations can be wrong in ways runtime tests never catch. A consumer
  smoke test compiling against the published (or packed) artifact catches
  export-map and declaration errors before release.
- **Recommend.** Add a consumer compilation smoke test (compile a small project
  that imports the packed package under each supported module system) and, where
  the type contract is subtle, add type-level assertion tests. See
  `examples/library-review.md`.

## Reviewer guidance

- Rank a misrouted or missing `types` condition and accidental internal exports as
  high severity; they affect every consumer.
- When the package is not published yet or the `exports` map is not visible, say
  the publishing surface could not be verified and list what to check.
