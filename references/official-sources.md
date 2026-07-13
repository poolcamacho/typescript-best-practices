# Official Sources

Prefer official TypeScript and Microsoft sources. Add runtime documentation where
module behavior depends on the runtime (Node.js, bundlers). Re-verify each source
at run time; URLs and content change. For each source below: title, organization,
URL, topic, date accessed, version relevance, and status.

Status vocabulary: stable (current and supported), experimental (opt-in, may
change), deprecated (still present but discouraged), removed (no longer present),
prerelease (RC or nightly, not for default production use).

## Primary TypeScript sources

- **TypeScript Documentation (home).** Microsoft.
  https://www.typescriptlang.org/docs/
  Topic: entry point to handbook, reference, and release notes.
  Date accessed: 2026-07-13. Version relevance: current stable line. Status:
  stable.
- **TSConfig Reference.** Microsoft. https://www.typescriptlang.org/tsconfig/
  Topic: every compiler option, its meaning, default, and related options. This
  is the authority for verifying option behavior and deprecation. Date accessed:
  2026-07-13. Version relevance: current stable line. Status: stable.
- **TypeScript Handbook.** Microsoft.
  https://www.typescriptlang.org/docs/handbook/
  Topic: language semantics, modules, narrowing, generics, declaration files. Date
  accessed: 2026-07-13. Version relevance: current stable line. Status: stable.
- **TypeScript Blog and release notes.** Microsoft.
  https://devblogs.microsoft.com/typescript/
  Topic: release announcements, version-by-version changes, deprecations and
  removals, and the native-compiler effort. Use this to confirm the latest stable
  version and what changed. Date accessed: 2026-07-13. Version relevance: all
  versions, including the latest. Status: stable (announcements); individual posts
  may describe experimental or prerelease features, read the labels.
- **TypeScript repository.** Microsoft.
  https://github.com/microsoft/TypeScript
  Topic: source, issues, roadmap, iteration plans, and release tags. Use releases
  and milestones to confirm what shipped and what is planned. Date accessed:
  2026-07-13. Version relevance: all. Status: stable (releases); `main` and
  nightly builds are prerelease.

## Runtime and module-resolution sources

Module semantics depend on the runtime, so verify these alongside the TypeScript
docs when reviewing `module` and `moduleResolution`.

- **Node.js ESM documentation.** OpenJS Foundation.
  https://nodejs.org/api/esm.html
  Topic: ESM in Node, file extensions, `type` field, interop with CommonJS. Date
  accessed: 2026-07-13. Version relevance: match the project's Node version.
  Status: stable.
- **Node.js modules (CommonJS) documentation.** OpenJS Foundation.
  https://nodejs.org/api/modules.html
  Topic: CommonJS resolution and interop. Date accessed: 2026-07-13. Version
  relevance: match the project's Node version. Status: stable.
- **Node.js package.json `exports` and `imports`.** OpenJS Foundation.
  https://nodejs.org/api/packages.html
  Topic: conditional exports, subpath exports, self-referencing imports, dual
  package concerns. Date accessed: 2026-07-13. Version relevance: match the
  project's Node version. Status: stable.

## How to use these

- To confirm the latest stable version: check the blog and release notes and the
  repository releases, and cross-check the version the project installs.
- To confirm an option: read the TSConfig Reference entry, note its default and
  any deprecation banner, and prefer it over memory.
- To confirm module behavior: read the TypeScript handbook module pages together
  with the relevant Node.js page for the project's runtime.
- Record, in the review, which sources you actually reached and the date. If a
  source is unreachable, say so and lower confidence rather than guessing.
