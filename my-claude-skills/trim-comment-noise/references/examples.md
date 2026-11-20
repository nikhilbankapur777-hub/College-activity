# Before and after

Governing principles, not templates. Leaked wording is quoted here deliberately as calibration.

## Dead citations

**Leaked:** "Slash input resolves against the visible catalog (decision 21)."
**Fixed, owner exists:** "Slash input resolves against the visible catalog; see docs/input-pipeline.md." Name the committed file; the ordinal resolves nowhere.

**Leaked:** "The registry rejects duplicate names (decision 7: names are flat)."
**Fixed:** "The registry rejects duplicate names; names are flat, with no namespacing." No file owns "decision 7", so drop the citation but restate its clause.

**Leaked:** "Rendering is pure: same state, same output (audit R3)." **Fixed:** drop "(audit R3)". It carried zero propositions.

**Leaked:** "Layering follows the design (v2 section 3.2): `core/` is pure." **Fixed:** "Layering: `core/` is pure." A section of a draft nobody committed cannot be resolved.

**Leaked:** "`ui/` is the shell (T4)." **Fixed:** "`ui/` is the shell; adapters live in `ui/adapters/`." Replace a phase label with what the phase produced.

## PR vantage

**Leaked:** "A remote backend will implement this (the sandbox backend is a later PR)."
**Fixed:** "A remote backend can implement this interface without changing the renderer." Pending work goes in a `TODO` or an issue.

**Leaked:** "This PR adds cursor pagination to the list." **Fixed:** "The list paginates by cursor."

## Change narration and stamps

**Leaked:** "Colors used to come from `--widget-*` tokens, which nothing defined, so fallbacks always showed; the alias tokens fixed that."
**Fixed:** "Colors come from the alias tokens; an undefined token renders the fallback."

**Leaked:** "The `probe` field is gone; badges use the generic projection now."
**Fixed:** "Badges use the generic projection." A reader who never saw `probe` learns nothing from its absence.

**Leaked:** "This used to double-encode multibyte labels." **Fixed:** "Without the byte-length guard, multibyte labels double-encode."

**Leaked:** "Batch rendering is synchronous this cut; async is roadmap." **Fixed:** "Batch rendering is synchronous." plus `// TODO(batch-render): coalesce per frame` at the call site.

## Review choreography

**Leaked:** "Rejected in review: caching the resolved config."
**Fixed (decision record, alternatives section):** "Caching the resolved config. Rejected: it depends on the per-call working directory, so a cached value would go stale."

**Leaked:** "As of v5 of this note, the loader validates manifests." **Fixed:** "The loader validates manifests."

## Reviewer-addressed justification

**Leaked:** "The cast is safe, the SDK built the object, it simply doesn't declare the optionals strictly."
**Fixed:** "The SDK always populates every optional here; its declared type is looser than the runtime guarantee."
If the code shows the invariant, delete the comment.

**Leaked:** "This is correct because the reviewer confirmed the order." **Fixed:** delete; state the order in the doc comment. Correctness cites invariants or tests, never people.

## Restatement

**Leaked:** "First we trim the label, then truncate it, then wrap it." **Fixed:** delete.

**Leaked:** "This test creates a session, sends two messages, waits, then asserts four log entries."
**Fixed:** "Two round-trips must yield exactly four entries: the projection dedupes the shared prefix."

## Hedges

**Leaked:** "Probably fine to render eagerly for now." **Fixed:** delete if a `TODO(owner)` exists; otherwise write the TODO.

**Leaked:** "A 64 KiB buffer should be enough." **Fixed:** "64 KiB holds the largest observed frame (48 KiB); a larger frame fails in `decode`."

## Keeps

- "The cap applies to the complete rendered value, wrappers included (issue #1470 owns the follow-up)." Issue links resolve; keep them.
- **Dead name-drop, delete:** "Badge renderer over the widget seam (see the widget RFC)." If no committed file answers to "the widget RFC", the pointer is dead. Retarget it or delete it.
- `// eslint-disable-next-line no-non-null-assertion -- the one-element literal guarantees index 0.` Fix a false reason; never delete it.
- "Depth cap (measured: 512 nests, about 0.15 s; 4096 blocks the loop)."
- "The old connection drains before the new one accepts."

## Overcorrection traps

Each of these happens when shortening too eagerly. List the propositions first.

**Obligation flipped to endorsement.** Original: "These direct registrations are exceptions pending migration." Wrong: "...are sanctioned exceptions." "Pending migration" is an obligation; "sanctioned" blesses the status quo.

**Hypothetical promoted to shipped.** Original: "A future IPC shell would subclass the executor." Wrong: "An IPC shell subclasses the executor." Right: "A hypothetical IPC shell (none exists) would subclass the executor."

**True fact deleted with the transcript.** Original: "The notice narrates the check order; its text is also what the doc tests compile against." Wrong: delete the sentence. Right: "The notice text is what the doc tests compile against." Delete clauses, not sentences, when facts share a line.

**Evidence source dropped.** Original: "The 4 MiB ceiling is measured: the largest generated module is 3.1 MiB." Wrong: drop "measured". Without it, 3.1 MiB reads as a definition and nobody re-measures before raising the ceiling.
