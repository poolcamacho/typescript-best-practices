# Version Verification Snapshot

This file records the last manual verification. It is a snapshot to re-confirm at
run time, not a substitute for run-time verification. If documentation access is
unavailable when the skill runs, the agent must state that current-year
verification could not be completed, must not claim to have verified the current
version, and must lower confidence accordingly.

## Snapshot

- **Current calendar year:** 2026.
- **Verification date:** 2026-07-13.
- **Latest stable TypeScript version:** 7.0 (general availability 2026-07-08).
- **Sources checked:** the TypeScript blog and release notes, the TSConfig
  reference, and the TypeScript repository releases (see
  `official-sources.md`).
- **Confidence:** High for the facts recorded here as of the verification date;
  re-verify before relying on them, because a newer version may have shipped.

## What changed in the current stable line

- The current stable TypeScript ships a compiler and language service implemented
  natively in Go (the effort previously referred to as the native port). This
  delivers substantially faster builds (reported in the range of roughly 8x to
  12x) and a more responsive language server on large codebases.
- Importantly, this release is a file-by-file port of the prior major line, not a
  redesign of the type system. Type-checking behavior, compiler options, and type
  semantics are intentionally the same as the previous major line. The change is
  the engine and its performance, not new type rules. Existing best practices and
  tsconfig option meanings carry over.

## Version-sensitive caveat to flag

- As of the current stable general availability, full editor and language-service
  support for some frameworks (for example Svelte, Vue, Astro, MDX) depends on a
  programmatic API expected in the following minor release. Before upgrading a
  project in one of those stacks, verify that the framework's TypeScript tooling
  (its language-service plugin or editor extension) supports the native compiler.
  Confirm the current status at run time; this caveat has a short shelf life.
- Do not recommend a prerelease (any release-candidate or nightly build) as the
  default production approach. Prereleases are for evaluation only.

## Module model guidance

Verify module semantics against both the TypeScript docs and the project's actual
runtime.

- For Node.js, the module system is determined by the runtime (the package
  `type` field, file extension, and Node version), not only by TypeScript.
  `module` and `moduleResolution` in tsconfig must describe that runtime. Use the
  Node-oriented resolution modes for code that runs on Node, and the bundler mode
  for code processed by a bundler.
- Cover `verbatimModuleSyntax` and `isolatedModules` for correct import elision
  and single-file transpilation, type-only imports and exports, and package
  `exports` and `imports` maps. See `module-system-checklist.md` and
  `compiler-options.md`.

## Deprecated and removed features to watch

Confirm each against the current TSConfig reference and release notes at run time
rather than assuming; deprecations move over time.

- Legacy module and moduleResolution modes tied to old Node behavior may be
  discouraged in favor of the current Node and bundler modes.
- Options superseded by newer safety options may carry deprecation banners in the
  TSConfig reference. Read the banner and prefer the current option.
- If the reference marks an option the project uses as deprecated or removed,
  report it as a finding with the official reference.

## Experimental and prerelease features excluded

- Any release-candidate or nightly build of the next minor is excluded from
  default production recommendations.
- Any option or feature the docs label experimental is recommended only when the
  user opts in knowingly, with the experimental status stated.

## Verification limitations

- This snapshot reflects the verification date only. Between then and run time, a
  newer stable version or new deprecations may have appeared.
- The agent should re-run the verification process in SKILL.md, record the sources
  reached and the date, and prefer freshly verified facts over this snapshot when
  they differ.
