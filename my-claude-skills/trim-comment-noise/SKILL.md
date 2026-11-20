---
name: trim-comment-noise
description: Find and fix comments and docs that narrate the authoring session or change history (ticket codes, "used to", "no longer", "this PR", reviewer arguments, hedges) instead of the current state. Use when auditing or cleaning comments, KDoc, JSDoc, READMEs, or notes after heavy AI-assisted work.
---

# Trimming Comment Noise

Noise is prose written from the authoring session's vantage instead of the repository's: it cites things only that session saw, narrates the change instead of the state, or argues with a reviewer who has left. Do not just delete when a passage carries facts. Restate each fact so it stands at HEAD, then drop the transcript around it. A passage with no facts (a stray ticket code, control-flow narration) is deleted outright. For general keep-or-cut judgment, see `prose-standard`. Guidance, not a script.

## The one test

Could a reader at HEAD, with no access to the chat, PR thread, or uncommitted drafts, resolve every reference and verify every claim? If not, restate the surviving facts and delete the rest. If yes, it is not noise, with one exception: on current-state surfaces (README, doc comments) a resolvable change story is still change narration. Rewrite it in the present tense.

## Taxonomy

1. **Dead citations:** "(decision 7)", "(audit C2)", "per plan section 4", phase labels like "T4" or "P-I", "as agreed". If a committed file owns the decision, name it by path. Otherwise delete the citation and restate its factual clause so it stands alone.
2. **PR and stack vantage:** "this PR adds", "a later PR", "the previous commit". State the shipped mechanism. Deferred work becomes a `TODO` or an issue link.
3. **Change narration and version stamps:** "used to", "no longer", "the old X", "this cut", "v1", "now" contrasted with a past state. State present behavior. A fixed regression becomes a present-tense counterfactual: "without the length guard, multibyte labels double-encode".
4. **Review choreography:** "rejected in review", "the reviewer confirmed", "v5 of this note". Keep the decision and its rationale as plain fact; drop who said it and when.
5. **Reviewer-addressed justification:** "the cast is safe, it simply...", "this is correct because...". State the invariant that makes the code safe, or delete the comment if the code shows it.
6. **Restatement transcripts:** "first we X, then we Y", test walkthroughs, proofs of obvious branches. Delete; keep only a non-obvious invariant.
7. **Hedges and planning residue:** "probably fine for now", "should be enough". Replace with the actual bound or a `TODO(owner)`, then delete the hedge.
8. **Working-language slips:** fragments in another language, stray separators, or draft markers in otherwise uniform prose. Translate or delete.

## Fix patterns

- **Citation with an owner:** replace the code with the file path or title. Name the path once per file; later mentions may use the searchable name.
- **Citation without an owner:** delete it, keep the clause it supported.
- **Change story:** state the current mechanism in the present tense. The history lives in version control or the PR.
- **Deferral:** write `TODO(owner): action` at the call site, or link an issue. Never leave an unowned hedge.
- **Argued correctness:** replace with the invariant a maintainer must not break, or delete if the code shows it.
- **Regression pin:** "without X, Y happens", naming X.

## What is not noise

Applying the taxonomy blindly deletes durable references. Keep:

- **Issue references and `TODO(name):`** markers. They resolve at HEAD on any surface.
- **Suppression reasons** such as `@Suppress("UNCHECKED_CAST") // reason` or `// eslint-disable-next-line ... -- reason`. Fix a false reason; never delete it.
- **Present-tense counterfactual pins:** "without X, Y happens".
- **Measured bounds:** "(measured: 512 nested nodes take about 0.15 s)". "Measured" marks evidence; keep that word.
- **Runtime old/new:** "the old connection drains before the new one accepts" is lifecycle, not history.
- **Instrumental "used to":** "the key used to sign requests".
- **External references by design:** standards sections (RFC 9110 section 10.1.5), design-tool frame names.
- **Project voice** ("we") and an explicit "alternatives considered" section in a decision record.
- **Prose that reaches users or a model** (UI strings, prompts): change only together with the owning screen or test.

## Workflow

1. Fix the scope. Skip vendored, generated, and frozen archive files; change the source and regenerate derivatives only when needed.
2. Audit read-only first with the [search probes](references/search-probes.md). Calibrate each probe on a known hit and a near-miss before trusting its output, then judge every hit in context. Probes over-match and under-match, so also read the densest prose (file headers, READMEs, decision records) with no pattern in hand.
3. Before deleting, list the passage's propositions and check the [overcorrection traps](references/examples.md#overcorrection-traps).
4. Fix: restate surviving facts at HEAD, delete the transcript, keep real markers.
5. Verify: re-run the probes and expect only sanctioned keeps. Confirm every remaining citation resolves. Run the build, lint, and doc tooling for touched files.
6. Report what was changed, what was deliberately kept, and anything deferred.

Before/after pairs for each class, plus the traps: [references/examples.md](references/examples.md).
