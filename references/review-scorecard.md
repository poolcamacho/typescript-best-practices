# Review Scorecard

The twelve-dimension scoring template for the report. Score each dimension from 1
to 10 with a written justification anchored to observed evidence. Do not use a
plain average for the overall score; weight critical safety and correctness
problems more heavily than style, and explain the weighting.

## The twelve dimensions

1. **Compiler configuration.** Strictness, module/target/resolution correctness
   for the runtime, and fit to project type. See `compiler-options.md`.
2. **Type safety.** Use of `any`/`unknown`, assertions, non-null assertions,
   narrowing, exhaustiveness, and index access. See `type-safety-checklist.md`.
3. **Domain modeling.** Whether meaningful distinctions are modeled (branded ids,
   discriminated unions, states that cannot be invalid) or collapsed into wide
   primitives.
4. **Runtime validation.** Whether untrusted input is validated at boundaries and
   the validated type flows inward. The highest-weighted safety dimension.
5. **Module architecture.** ESM/CJS correctness, type-only imports, exports maps,
   resolution alignment, barrels, and cycles. See `module-system-checklist.md`.
6. **Public API design.** For libraries and shared packages: curated surface,
   correct declarations, and semver discipline for type changes. See
   `library-authoring-checklist.md`.
7. **Error handling.** Typed and modeled errors, `catch` handled as `unknown`,
   errors normalized at boundaries, no swallowed failures.
8. **Async correctness.** Promises awaited, no floating promises, correct
   sequential-vs-parallel choices, cancellation and error propagation.
9. **Maintainability.** Readable types, no type-level overengineering, consistent
   naming, no dead types.
10. **Testability.** Runtime behavior tested, boundaries tested with malformed
    input, and (for libraries) declarations exercised by consumer compilation.
11. **Build performance.** Incremental/composite/project-reference use where it
    helps, and no needless whole-program rebuilds. Measure rather than assume.
12. **Migration readiness.** How safely the codebase can move (to strict, to ESM,
    to the current version): test coverage, boundary clarity, and incrementality.

## Band definitions (apply per dimension)

- **1 to 3.** Actively harmful or absent. The dimension is a source of bugs or
  risk now (for example untrusted input trusted everywhere; module config that
  breaks the build; `any` pervasive on core paths).
- **4 to 6.** Functional but fraying. Works today, will bite as the code grows
  (for example strictness partial, some boundaries validated and others not,
  inconsistent module hygiene).
- **7 to 8.** Solid and intentional. Clear discipline with minor gaps only.
- **9 to 10.** Exemplary. Deliberate, consistent, and well suited to the project's
  size and runtime, with the tradeoffs documented.

Anchor each score to evidence. A small, simple codebase that is correct for its
size can score high; do not dock it for lacking machinery it does not need.

## Overall weighted score

- Do not average. Compute an overall score that reflects risk, weighting the
  safety and correctness dimensions (runtime validation, type safety, compiler
  configuration where it affects the runtime, and module architecture where it
  affects execution) more heavily than style dimensions (maintainability naming,
  minor configuration preferences).
- A Critical finding on a heavily weighted dimension should cap the overall score
  in the lower bands regardless of strong scores elsewhere. A codebase that leaks
  untrusted data cannot be "8 out of 10 overall" because its tests are clean.
- State the weighting you applied and why, in one short paragraph, so the number
  is defensible and reproducible.

## Common scoring mistakes to avoid

- Averaging away a critical safety problem with high style scores.
- Rewarding elaborate type-level machinery that hurts readability (overengineering
  is not a high score on domain modeling; fit is).
- Penalizing a small app for missing large-app structure it does not need.
- Scoring configuration highly because it is strict, while ignoring that
  `module`/`moduleResolution` misdescribe the runtime.
- Giving a high runtime-validation score because types look precise; precise types
  on unvalidated input are the exact failure this dimension measures.
- Assigning any score to a dimension you could not observe. Mark it "not verified"
  and explain, rather than guessing a number.
