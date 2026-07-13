# Severity and Confidence Model

Definitions for the Severity and Confidence fields in the finding format, plus a
worked example. Assign severity by impact and likelihood, not by how easy the fix
is. Assign confidence by how directly you observed the evidence.

## Severity

- **Critical.** A correctness or security defect that can cause data corruption,
  data leakage, or production failure, and is reachable on a normal path. Examples:
  untrusted input flows inward with no runtime validation and drives a privileged
  operation; a module misconfiguration means the built artifact cannot run; an
  unsound assertion on a public boundary lets malformed data through. Fix before
  release.
- **High.** A significant risk that is likely to cause bugs or a serious
  maintenance or security problem, though not an immediate outage. Examples: `any`
  on a core data path that disables checking widely; `moduleResolution` mismatched
  with the runtime on a code path not yet exercised; a library's `types` condition
  misrouted so consumers get wrong types. Fix soon.
- **Medium.** A real problem with contained blast radius or lower likelihood.
  Examples: missing exhaustiveness checks on a union that changes rarely; non-null
  assertions clustered in one module; `skipLibCheck` on a library. Schedule it.
- **Low.** A minor issue or papercut with little risk. Examples: inconsistent type
  naming; a stray `any` in a test helper; an unused type export. Fix opportunistically.
- **Informational.** Not a defect. An observation, a note about a tradeoff, or a
  suggestion that depends on context. No action required.

## Confidence

- **High.** You directly observed the evidence (the file, the option value, the
  type) and the reasoning is sound. Most findings from code you actually read.
- **Medium.** The evidence is partial or inferred; you saw a strong signal but not
  the full picture (for example a suspicious pattern in one file but not the call
  sites that would confirm impact).
- **Low.** The finding rests on assumption because the relevant code, config, or
  runtime was not visible. Prefer to state the area could not be verified rather
  than assert a Low-confidence finding as fact.

Never inflate confidence. A High-severity, Low-confidence finding should be framed
as "if X is true, this is critical; I could not verify X", with the verification
step named.

## Worked example finding

- **ID.** TS-014.
- **Title.** Request body trusted without runtime validation.
- **Category.** Runtime validation.
- **Severity.** Critical.
- **Confidence.** High.
- **Affected files.** `src/routes/api/orders/create.ts:12` to `:31`.
- **Evidence.** The handler reads `const body = (await req.json()) as CreateOrder`
  and passes `body` directly to `createOrder(body)`, which writes to the database.
  No validation runs between `req.json()` and the write. `CreateOrder` is a
  declared interface only.
- **Why it matters.** The `as CreateOrder` assertion is a compile-time claim, not
  a runtime check. A client can send any JSON, including missing fields, wrong
  types, or extra fields, and it flows into the database write with a type that
  lies. This risks data corruption and, depending on downstream use, privilege or
  injection issues. The type system provides no protection here because types are
  erased at run time.
- **Recommended change.** Validate `body` at the boundary with a runtime schema
  that mirrors `CreateOrder`, derive the static type from the schema so they cannot
  drift, and pass the validated value inward. Reject invalid input with a 400
  before any write.
- **Alternatives.** Hand-written type guards if a schema library is undesirable;
  the principle is validate-then-type, and the library choice is left to the team.
- **Tradeoffs.** One validation layer per boundary and a small runtime cost per
  request, in exchange for rejecting malformed and hostile input at the edge.
- **Estimated effort.** About half a day for this route; one to two days to
  establish the pattern and apply it to the other write endpoints.
- **Migration risk.** Low for correctness (adds a check, does not change valid-path
  behavior), but validation may reject inputs the system previously accepted
  silently, so review logs for currently-malformed traffic before enforcing.
- **Validation method.** Add tests that send malformed bodies and assert a 400,
  and a test that a valid body still succeeds. Confirm the schema type and
  `CreateOrder` are the same type (derive one from the other).
- **Official reference.** TypeScript handbook on narrowing and `unknown`, and the
  project's chosen validator docs (version-sensitive: confirm current APIs).
