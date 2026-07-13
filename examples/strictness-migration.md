# Example: Strictness Migration

Moving a non-strict codebase to `strict` incrementally, without a big-bang commit
that blocks everyone. Adapt the sequencing to the project.

## Context

A mid-size application with `strict: false`. Turning `strict: true` on produces
hundreds of errors, mostly `strictNullChecks`. The team cannot pause feature work
to fix them all at once.

## Problem

A single flip to `strict: true` creates an unmergeable diff and merge conflicts
against every in-flight branch. The migration needs to be incremental and always
green.

### Staging plan

1. **Turn on the cheap members first.** Enable `noImplicitAny` and fix the
   implicit-any sites; these are usually mechanical (add a parameter type). Commit.
2. **Enable strictNullChecks in a bounded scope.** If the toolchain supports
   per-directory configs or an include list, enable it for one module or one new
   area first, fix that scope, then widen. Otherwise, enable it repo-wide but
   track remaining errors with a temporary baseline and burn it down.
3. **Fix by pattern, not by file.** Most `strictNullChecks` errors fall into a few
   shapes: unchecked optional access, functions that can return undefined, and
   uninitialized fields. Fixing one pattern across the repo is faster and more
   consistent than file-by-file.
4. **Add the remaining strict members and the extra safety options** once
   `strictNullChecks` is clean, then consider `noUncheckedIndexedAccess` for
   data-heavy modules.

### Representative fix

```ts
// Before (compiles under strict:false, unsafe)
function displayName(user: { name?: string }): string {
  return user.name.toUpperCase(); // user.name may be undefined
}

// After
function displayName(user: { name?: string }): string {
  return (user.name ?? "unknown").toUpperCase();
}
```

The fix is a real decision (what to show when the name is missing), which is
exactly the value `strictNullChecks` provides: it forces the missing case to be
handled rather than crashing at runtime.

## Why the change helps

- Staging keeps the build green and the diffs reviewable, so feature work
  continues.
- Fixing by pattern produces consistent handling instead of ad hoc `!` scattered
  to silence the compiler.
- The end state removes an entire bug class (null and undefined access) at compile
  time.

## Tradeoffs

- The migration takes calendar time and touches many files.
- There is a temptation to silence errors with non-null assertions; resist it,
  since that reintroduces the risk the migration is meant to remove. Reserve `!`
  for invariants you can prove and comment.

## Verification method

- CI type-checks with the newly enabled option at each stage; the build stays
  green after each commit.
- Track the remaining-error count trending to zero if using a baseline.
- Spot-check that fixes handle the null case meaningfully rather than asserting it
  away (grep for new `!` introduced during the migration).
