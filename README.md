# TypeScript Best Practices Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Install with skills](https://img.shields.io/badge/install-npx%20skills%20add-black)](https://skills.sh)
[![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-6f42c1)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
[![GitHub stars](https://img.shields.io/github/stars/poolcamacho/typescript-best-practices?style=social)](https://github.com/poolcamacho/typescript-best-practices/stargazers)

A reusable [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
that turns Claude into a Principal TypeScript engineer and software architect. It
helps design new TypeScript projects and libraries, review existing code and
configuration, model domains with types, validate untrusted input at runtime, and
plan migrations, and it produces a concrete, evidence-based, tradeoff-aware report.

It is deliberately not a beginner tutorial or a list of tips. It favors
correctness, readability, maintainability, and explicit domain modeling over
clever type-level programming, and it never confuses a compile-time type with a
runtime guarantee. Every recommendation comes with why it exists, when it applies,
when it does not, alternatives, tradeoffs, migration risk, and a confidence level.

## Purpose

Give an AI agent the judgment of a senior TypeScript reviewer: read the actual
configuration and code, verify facts against current official documentation,
assess safety and design with weighted scoring, and hand back a prioritized plan
that a team can act on without re-litigating every decision.

## Supported use cases

- Writing new TypeScript for applications, libraries, CLIs, backend services,
  frontends, and shared packages.
- Reviewing or auditing existing TypeScript: configuration, type safety, domain
  modeling, modules, runtime validation, error handling, async correctness, build
  and editor performance, testing, and maintainability.
- Designing or tightening a `tsconfig` for a specific project type and runtime.
- Authoring and publishing typed libraries: public API, declarations, exports
  maps, ESM and CJS strategy, and semver of type changes.
- Migrations: JavaScript to TypeScript, non-strict to strict, CommonJS to ESM, a
  single project to project references, global types to modules, and older
  TypeScript versions to the current one.

## What it produces

For a review, a report with fixed sections: an executive summary, repository
context, the verified and latest stable versions with documentation-verification
status, runtime and module model, assessments across configuration and safety and
design, findings grouped by severity, quick wins, a target architecture, an
incremental migration plan, a validation plan, official references, the
verification date, and honest limitations. Reviews are scored across twelve
dimensions with a risk-weighted overall score, not a plain average.

## Invocation examples

Once installed, ask naturally:

- "Review the TypeScript setup and types in this repo."
- "Is this code type safe? It parses a webhook and writes to the database."
- "Design a tsconfig for a Node ESM library that publishes types."
- "Help me move this codebase from non-strict to strict without a big-bang commit."
- "Audit our monorepo's TypeScript config and package boundaries."

It triggers even when the word "TypeScript" is not used, as long as the work
clearly involves `.ts`/`.tsx`, types, generics, `any`, type errors, `tsconfig`, or
declaration files.

## Expected inputs and outputs

- **Inputs.** Access to the code and configuration you want reviewed (or a clear
  description when designing from scratch): `package.json`, every `tsconfig`, the
  source, the runtime and build tooling, and, for libraries, the `exports` map.
  The more the agent can read, the higher its confidence.
- **Outputs.** For reviews, the structured report above. For design, a recommended
  configuration and type strategy fitted to the project's size, runtime, and
  horizon. When code or config is not visible, the agent states that the area
  could not be verified rather than inventing findings.

## Repository structure

```
typescript-best-practices/
├── SKILL.md                              # entry point: role, workflow, output format
├── README.md                             # this file
├── LICENSE                               # MIT
├── references/
│   ├── official-sources.md               # sources to cite, with status
│   ├── version-verification.md           # pinned version snapshot and re-verify policy
│   ├── compiler-options.md               # tsconfig options: when to enable, app vs library
│   ├── type-safety-checklist.md          # any/unknown, assertions, narrowing, validation
│   ├── module-system-checklist.md        # ESM/CJS, resolution, exports, aliases
│   ├── library-authoring-checklist.md    # public API, declarations, exports, semver
│   ├── severity-model.md                 # severity and confidence, with a worked finding
│   └── review-scorecard.md               # twelve-dimension weighted scoring
└── examples/
    ├── application-review.md
    ├── library-review.md
    ├── strictness-migration.md
    ├── esm-migration.md
    ├── runtime-validation.md
    └── monorepo-review.md
```

Claude loads `SKILL.md` when the skill triggers, then pulls in the specific
reference or example it needs, so the deep material stays out of context until it
is relevant.

## Version-verification policy

TypeScript evolves, and compiler options and defaults change between versions. The
skill instructs the agent to determine the current year and latest stable version
at run time, read the project's actual installed version, verify each tsconfig
option against the current official TSConfig reference, flag deprecated or removed
options, and record sources and the date. If documentation access is unavailable,
the agent states that current-year verification could not be completed and lowers
confidence rather than claiming a verified version. The last manual snapshot lives
in `references/version-verification.md` as a value to re-confirm, not a source of
truth to trust indefinitely.

## Official documentation

- TypeScript docs: https://www.typescriptlang.org/docs/
- TSConfig reference: https://www.typescriptlang.org/tsconfig/
- TypeScript handbook: https://www.typescriptlang.org/docs/handbook/
- TypeScript blog and release notes: https://devblogs.microsoft.com/typescript/
- TypeScript repository: https://github.com/microsoft/TypeScript

## Installation

Install with the [skills](https://skills.sh) CLI, which works across Claude Code
and other agents:

```bash
npx skills add poolcamacho/typescript-best-practices
```

The command clones this repo, detects the skill from `SKILL.md`, and lets you
choose which agents to install it into (Claude Code and the universal target are
selected by default).

You can also install it manually by copying the `typescript-best-practices` folder
into your agent's skills directory (for Claude Code, `.claude/skills/`).

## Maintenance guidance

Because the skill instructs the agent to verify version-sensitive facts against
official docs at run time and avoids hardcoding version numbers in prose, it stays
useful as TypeScript advances with little manual upkeep. When a new stable version
ships, update `references/version-verification.md` (the pinned snapshot and any new
deprecations or removals) and confirm the option guidance in
`references/compiler-options.md` still matches the current TSConfig reference.

## Contribution guidance

Contributions that improve accuracy, add worked examples, or sharpen the tradeoff
discussion are welcome. Keep the tone professional, concise, and evidence-driven;
avoid dogmatic claims; explain the reasoning behind every recommendation; and
prefer linking to official documentation over restating it. Keep framework
specifics brief and clearly marked, since the skill is TypeScript-first and
framework-neutral.

## Limitations

- The skill provides judgment and process; it is only as good as the code and
  configuration the agent can actually read. With limited access, it reports lower
  confidence.
- It does not replace running the type checker, the tests, and the built artifact.
  Its validation plans tell you what to run; run them.
- It is vendor-neutral about runtime-validation libraries and does not endorse a
  specific tool.
- Version-sensitive details must be re-verified at run time; the pinned snapshot
  can go stale between releases.

## License

Released under the [MIT License](LICENSE). Free to use, adapt, and redistribute
with attribution.
