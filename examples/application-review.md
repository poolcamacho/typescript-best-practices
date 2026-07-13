# Example: Application Review

A short worked review of a backend application, showing the reasoning, not only
the final code. Adapt the approach; do not copy the specifics.

## Context

A Node.js service (CommonJS, on an older Node) with a REST API, built with tsc.
`tsconfig.json` has `strict: false`, `skipLibCheck: true`, and no
`noUncheckedIndexedAccess`. The team reports intermittent "cannot read property of
undefined" errors in production.

## Problem

Two issues surface quickly in phase 3 and phase 4. First, `strict` is off, so
null and undefined are not tracked. Second, a core handler indexes a lookup table
by a request-provided key and assumes a hit.

### Weak implementation

```ts
// src/handlers/lookup.ts
const RATES: Record<string, number> = { standard: 1, express: 2 };

export function priceFor(tier: string, base: number): number {
  const multiplier = RATES[tier]; // typed number, but may be undefined at runtime
  return base * multiplier;        // NaN when tier is unknown
}
```

With `strict: false` and no `noUncheckedIndexedAccess`, the compiler types
`multiplier` as `number` even though an unknown `tier` yields `undefined`. The
result is a silent `NaN` propagating into a price.

### Improved implementation

```ts
// src/handlers/lookup.ts
const RATES = { standard: 1, express: 2 } as const;
type Tier = keyof typeof RATES;

function isTier(value: string): value is Tier {
  return value in RATES;
}

export function priceFor(tier: string, base: number): number {
  if (!isTier(tier)) {
    throw new InvalidTierError(tier); // handled at the boundary as a 400
  }
  return base * RATES[tier]; // tier is Tier, access is safe
}
```

Paired with a config change: enable `strict` (staged, see
`strictness-migration.md`) and consider `noUncheckedIndexedAccess` for the
data-access modules.

## Why the change helps

- The union `Tier` and the guard turn an unknown tier into a handled error at the
  boundary instead of a `NaN` deep in the pricing path.
- `strictNullChecks` (via `strict`) would have flagged the original as possibly
  `undefined`, catching the whole class at compile time.
- Modeling valid tiers as a type documents the domain and makes new tiers a typed,
  reviewable change.

## Tradeoffs

- Enabling `strict` on an existing non-strict codebase surfaces many errors at
  once; stage it rather than flipping it in one commit.
- The guard adds a check on every call; negligible here, and it replaces a silent
  failure with an explicit one.

## Verification method

- Add a test calling `priceFor("overnight", 10)` and assert it throws (or returns
  a handled error), not `NaN`.
- Type-check with `strict` on the touched files and confirm the compiler now
  rejects the old unchecked pattern.
- Grep for other `Record<string, ...>` index accesses on request-derived keys and
  triage them the same way.
