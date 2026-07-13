# Example: Library Review

A worked review of a published package, covering both an appropriate use of
generics and a case of type-level overengineering simplified. Adapt the reasoning.

## Context

A small utility library published to a registry, ESM-first, generating `.d.ts`
with tsc. Consumers report two things: go-to-definition lands on `.d.ts` instead
of source, and a helper's types are hard to use.

## Problem 1: exports and declarations

Phase 12 and 17 find the `exports` map ships JavaScript and declarations but has no
`declarationMap`, and one subpath lacks a `types` condition, so importing it gives
consumers no types.

### Weak configuration

```jsonc
// package.json (excerpt)
{
  "exports": {
    ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" },
    "./utils": { "import": "./dist/utils.js" } // no types condition
  }
}
```

### Improved configuration

```jsonc
{
  "exports": {
    ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" },
    "./utils": { "types": "./dist/utils.d.ts", "import": "./dist/utils.js" }
  }
}
```

Enable `declarationMap` (and ship source) so consumers navigate to `.ts`.

## Problem 2: generics used well vs overengineered

### Appropriate generic

A generic that preserves the caller's type is worth it:

```ts
export function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}
```

The generic carries real information: the element type flows to the result. This
is the right level of type machinery.

### Overengineered type simplified

A helper had grown a deeply conditional type to "infer" a config shape:

```ts
// Before: hard to read, slow in the editor, fragile
type DeepConfig<T> = T extends object
  ? { [K in keyof T]: T[K] extends object ? DeepConfig<T[K]> : T[K] }
  : T;

export function defineConfig<T>(c: DeepConfig<T>): DeepConfig<T> {
  return c;
}
```

The recursion added editor lag and confusing errors, and callers gained nothing a
plain type could not give. Simplified:

```ts
// After: explicit, readable, checked
export function defineConfig<const T>(config: T): T {
  return config;
}
```

Using a `const` type parameter keeps literal precision without hand-rolled
recursion. Where a fixed contract is wanted, an explicit interface plus
`satisfies` at the call site is clearer still.

## Why the changes help

- The `types` condition and `declarationMap` fix the consumer experience: correct
  types on every subpath and navigation into source.
- Keeping the genuinely useful generic and removing the recursive one improves
  editor performance and error clarity while losing no real safety. Type
  complexity should be justified by value, not sophistication.

## Tradeoffs

- Shipping source and maps slightly increases package size.
- `const` type parameters require a current TypeScript; confirm against the
  minimum supported version you advertise.

## Verification method

- From a throwaway consumer project, install the packed package and confirm each
  subpath imports with types (a compile smoke test under the supported module
  system).
- Confirm go-to-definition lands on source.
- Compare editor responsiveness before and after removing the recursive type on a
  representative file.
