# Calibration patterns for simplification candidates

Use these to judge candidates that an unused-symbol search cannot settle. They are decision patterns, not a removal list. Verify against the current code.

## Require a complete effect path
A declaration, a serializer branch, and a test can look like support for a feature nothing produces or honors. Examples: enum cases no code ever emits; request options that every backend rejects (delete declaration, forwarding, rejection-only tests, docs together); cache hints nobody reads.
Counter-case: zero in-repo callers is weaker than unreachable. A deliberate extension or registration API for third parties or plugins is a working extension point, not dead code. A field no implementation can honor is a different verdict.

## Reduce distinctions where consumers decide
Map each variant to the action it enables. Several internal states (loading/retrying/stale) may need one user-facing status; several identifiers may collapse to one usable handle. Gain: fewer registration paths, disposal states, invalidation rules, and combination tests.
Counter-case: do not erase a durable fact because one renderer ignores it. Start/finish markers can be what lets you repair a crash or show an empty failed step. Simplify the projection, keep the fact.

## Trade general behavior for a smaller explicit promise
A used feature may still be an expensive way to deliver the needed outcome. Fixed-rate scheduling instead of calendar recurrence removes a parser, evaluator, and backlog states. Non-transactional loading with a clear failure report removes rollback machinery. State the loss as clearly as the deletion. A simpler recovery that throws away unfinished work is a capability loss, not cleanup. Fewer types or fewer tests alone do not justify losing behavior.

## Make assumptions explicit at the consuming operation
A local default that grew shared storage, sync, or confirmation logic is a candidate: time zone persisted as a setting, framing options threaded through unrelated layers. Pass the value on the operation that needs it.
Do not move a requirement past the place that must enforce it. Removing a duplicate client-side validation is fine when the server still validates before acting; note the later failure and any accidental redaction you lose.

## Derive at use or reuse the existing owner
For each cache or subscription ask when the consumer needs the value and whether a source of truth already retains it. Reading history at feedback time beats buffering a copy continuously. Sorting current records beats persisting a recency ledger.
Residual obligations: capture-time vs read-time semantics differ; manual ordering is independent user state; an initial read may still be needed when a stream has no baseline.

## Remove accidental composition owners
Check actual launch and resolution paths before trusting names like demo, example, or support. Duplicate app configurations, pass-through settings, and resolver-only modules can go by giving tests and assets to their real owners. A smaller module count is not enough: separate caller intents may have different ownership and completion timing.

## Use rejected experiments as falsifiers
- A parser replaced by a library: good when it deletes generic framing plus its tests and leaves a small shim.
- A builtin replacing a hand-rolled sleep: rejected when it defeated fake-clock tests for a tiny deletion.
- A past rejection is scoped to its premise. Revisit only with new evidence addressing that premise, and weigh implementation, glue, tests, dependencies, and behavior together.
