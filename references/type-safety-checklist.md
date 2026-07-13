# Type Safety Checklist

A working checklist for phase 4. Each item has what to detect, why it matters, and
what to recommend. Weight by impact: an unsound assertion on a public boundary
outranks an unused local. Types are erased at runtime, so treat anything crossing
a trust boundary as unverified until validated at run time.

## any

- **Detect.** Explicit `any` annotations, implicit `any` (if `noImplicitAny` is
  off), and `any` leaking from untyped dependencies. Grep for `: any`, `as any`,
  and `<any>`.
- **Why.** `any` disables checking transitively; a single `any` can silently
  poison a whole call chain. It is the most common way type safety erodes.
- **Recommend.** Replace with a precise type, or with `unknown` at boundaries so
  callers must narrow before use. Where `any` is genuinely required (some dynamic
  interop), confine it to a small, commented seam and re-narrow immediately.

## unknown

- **Detect.** Whether boundary inputs (parsed JSON, request bodies, `catch`
  variables, dynamic imports) are typed `unknown` and narrowed, or asserted
  straight to a concrete type.
- **Why.** `unknown` is the safe counterpart to `any`: it accepts anything but
  forces narrowing before use, which is exactly the discipline untrusted data
  needs.
- **Recommend.** Prefer `unknown` at every boundary, then narrow with runtime
  checks or a validator. Do not skip the narrowing by asserting.

## never and exhaustiveness

- **Detect.** Switches and if-else chains over discriminated unions that lack an
  exhaustiveness check; a default branch that swallows unhandled cases silently.
- **Why.** When a new variant is added to a union, exhaustiveness checking turns a
  silent runtime gap into a compile error, so no case is forgotten.
- **Recommend.** End union handling with an exhaustiveness guard: assign the
  unhandled value to a `never`-typed variable (a small `assertNever(x: never)`
  helper) so an unhandled variant fails to compile.

## Type assertions (as)

- **Detect.** `as SomeType`, double assertions (`as unknown as T`), and assertions
  on data from outside the program.
- **Why.** An assertion tells the compiler to stop checking; if the runtime value
  does not match, the lie surfaces later as a confusing failure far from the
  assertion.
- **Recommend.** Replace assertions on untrusted data with runtime validation.
  Keep assertions only for cases the compiler cannot see but you can prove locally
  (for example after a manual check), and comment why. Treat `as unknown as T` as
  a red flag to justify explicitly.

## satisfies

- **Detect.** Places where a value is annotated with a wide type (losing literal
  precision) or asserted, when `satisfies` would check conformance while keeping
  the narrow inferred type.
- **Why.** `satisfies` verifies that a value matches a type without widening it,
  so you get both the check and the precise type (useful for config objects, route
  tables, and constant maps).
- **Recommend.** Prefer `satisfies T` over `: T` when you want to keep literal
  types, and over `as T` when you want a real check rather than an assertion.

## Non-null assertions (!)

- **Detect.** The postfix `!` operator, and definite-assignment `!` on class
  fields.
- **Why.** `x!` asserts non-null without any runtime check; if `x` is null, the
  next access throws. It is an assertion in disguise and a frequent source of
  runtime errors.
- **Recommend.** Replace with a real check (narrowing, a guard, a default) that
  handles the null case. Reserve `!` for cases the compiler cannot prove but you
  can, and comment the invariant.

## Narrowing

- **Detect.** Whether control-flow narrowing (typeof, instanceof, `in`,
  discriminant checks, custom type guards) is used, or values are asserted to the
  desired type instead.
- **Why.** Narrowing is checked by the compiler and reflects real runtime checks;
  assertions are not. Good narrowing is how you move from `unknown` to a concrete
  type safely.
- **Recommend.** Use user-defined type guards (`x is T`) for reusable checks, and
  keep guards honest: a guard that returns true without actually checking is worse
  than an assertion because it looks safe.

## Nullability semantics

- **Detect.** Whether the code distinguishes the meaningfully different states:
  missing (property absent), `undefined` (present, no value), `null` (explicit
  no value), empty (empty string or array), `unknown` (not yet validated), and
  invalid (validated and rejected). Look for booleans and wide types collapsing
  these into one.
- **Why.** Collapsing these states loses information the domain cares about (a
  patch that omits a field vs sets it to null; a search with no results vs a search
  not yet run). It leads to wrong defaults and lost updates.
- **Recommend.** Choose a deliberate convention (for example prefer `undefined`
  for absence, reserve `null` for explicit clears), model validated-vs-unvalidated
  with distinct types, and consider `exactOptionalPropertyTypes` when the
  absent-vs-undefined distinction is load-bearing.

## Indexed access with noUncheckedIndexedAccess

- **Detect.** Array and record index access assumed to be defined; whether
  `noUncheckedIndexedAccess` is enabled (see `compiler-options.md`).
- **Why.** Without the option, `arr[i]` is typed as present even when it is not, so
  out-of-range access is a silent `undefined` at runtime.
- **Recommend.** Enable the option for data-heavy code and handle the added
  `undefined`, rather than papering over it with non-null assertions.

## catch variables

- **Detect.** `catch (e)` where `e` is treated as an `Error` (or any concrete
  type) without checking. Confirm `useUnknownInCatchVariables` (part of `strict`)
  is in effect.
- **Why.** Anything can be thrown, not just `Error`. Assuming `e.message` exists
  crashes when a non-Error is thrown.
- **Recommend.** Type caught values as `unknown` and narrow (instanceof Error, or
  a guard) before reading properties. Normalize unknown throwables into a known
  error shape at the boundary.

## Boundary validation

- **Detect.** Every point where external data enters: HTTP request bodies and
  query params, responses from other services, environment variables, file
  contents, message-queue payloads, and `JSON.parse` results. Check whether the
  data is validated at run time or merely asserted or typed by declaration.
- **Why.** A declared type on external data is a claim the runtime does not
  enforce. Trusting it means malformed or hostile input flows inward with a type
  that lies, producing corruption or security issues far from the entry point.
- **Recommend.** Validate untrusted input at the boundary with a runtime check,
  then let the validated type flow inward so internal code can trust it. Stay
  vendor-neutral about the validation library; the principle is validate-then-type,
  not a specific tool. Keep the validated schema and the static type in sync
  (derive one from the other where the library supports it) so they cannot drift.

## Reviewer guidance

- Rank findings by trust boundary: unvalidated untrusted input and unsound
  assertions on public paths are the highest severity; a stray `any` in a test
  helper is low.
- When you cannot see the code that handles a boundary, say the boundary could not
  be verified rather than assuming it is safe or unsafe.
