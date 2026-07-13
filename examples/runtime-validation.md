# Example: Runtime Validation

The central lesson that types are erased at run time, shown by contrasting trusting
an external payload with validating it. Vendor-neutral about the validator. Adapt
the pattern.

## Context

An endpoint accepts a JSON webhook from an external service and updates account
state based on it. The payload is declared with an interface and used directly.

## Problem

A declared type on external data is a claim the runtime does not enforce. The
handler trusts the shape, so malformed or hostile input flows into a state change
with a type that lies.

### Weak implementation (trusting the payload)

```ts
interface Webhook {
  accountId: string;
  status: "active" | "suspended";
}

export async function handle(req: Request): Promise<Response> {
  const payload = (await req.json()) as Webhook; // assertion, not a check
  await setAccountStatus(payload.accountId, payload.status);
  return new Response(null, { status: 204 });
}
```

`as Webhook` performs no runtime check. A payload missing `accountId`, sending a
`status` outside the union, or adding unexpected fields passes straight into
`setAccountStatus`. This is a correctness and security defect (see the worked
finding in `severity-model.md`).

### Improved implementation (validating the payload)

```ts
// Validator shown generically; the same shape applies to any schema library,
// or to a hand-written type guard. Derive the static type from the schema so the
// two cannot drift.
const WebhookSchema = object({
  accountId: nonEmptyString(),
  status: union(literal("active"), literal("suspended")),
});
type Webhook = Infer<typeof WebhookSchema>;

export async function handle(req: Request): Promise<Response> {
  const raw: unknown = await req.json(); // unknown, not asserted
  const result = WebhookSchema.safeParse(raw);
  if (!result.success) {
    return new Response("Invalid payload", { status: 400 });
  }
  const payload = result.data; // typed Webhook, now backed by a real check
  await setAccountStatus(payload.accountId, payload.status);
  return new Response(null, { status: 204 });
}
```

### Hand-written alternative (no library)

```ts
function isWebhook(v: unknown): v is Webhook {
  return (
    typeof v === "object" && v !== null &&
    "accountId" in v && typeof (v as Record<string, unknown>).accountId === "string" &&
    (v as Record<string, unknown>).accountId !== "" &&
    ((v as Record<string, unknown>).status === "active" ||
      (v as Record<string, unknown>).status === "suspended")
  );
}
```

Either way, the input is `unknown` until a real runtime check narrows it.

## Why the change helps

- The boundary now rejects malformed and hostile input before it reaches a state
  change, closing the gap that the erased type could not.
- Deriving the type from the schema keeps the static type and the runtime check in
  sync, so they cannot drift apart over time.
- Internal code downstream of the boundary can now trust the type honestly,
  because it was validated once at the edge.

## Tradeoffs

- One validation layer per boundary and a small per-request cost, in exchange for
  safety at the edge.
- Enforcing validation may reject traffic the system previously accepted silently;
  review logs before turning strict rejection on in production.

## Verification method

- Tests that send malformed payloads (missing field, bad `status`, wrong types)
  and assert a 400, plus a test that a valid payload still succeeds with a 204.
- Confirm the schema-derived type equals the intended `Webhook` type.
- Grep for other `as` assertions on `await req.json()`, `JSON.parse`, environment
  variables, and cross-service responses, and triage each as a boundary.
