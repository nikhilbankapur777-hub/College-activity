---
name: prose-standard
description: Write, trim, or review code comments, doc comments, READMEs, docs, diagnostics, and UI strings so they keep the contract and drop transcript, repetition, and decoration. Use when adding, auditing, or shortening prose in a repo.
---

# Prose Standard

Write enough to preserve the contract, then remove reasoning transcripts, repetition, and decoration. A contract is an obligation, invariant, precondition, postcondition, or compatibility promise that a caller, implementer, producer, or consumer relies on. This is judgment guidance, not a script. For prose that narrates the authoring session or change history, use `trim-comment-noise`.

Comments describe non-obvious contracts or rationale that code cannot express. They do not restate what the code already says.

## Preserve the complete proposition

Before editing a passage, list every proposition in it. Keep each of these that is present:

- actor and action;
- condition, timing, and ordering;
- modality: must, may, never;
- negative guarantee and exception;
- ownership, side effect, failure mode, consequence.

Remove adjectives, repetition, and narration only when every factual clause survives and the result reads better. A lower word count alone is not an improvement. Never weaken or strengthen a modal word to make a sentence shorter.

## Keep versus cut

Keep when a caller or maintainer needs it at that spot and cannot get it from names, types, or the code:

- return distinctions, thrown or rejected errors, side effects, ownership, timing, cancellation, durability;
- invariants, race ordering, security limits, surprising failure behavior;
- non-obvious rationale whose omission could cause misuse or a wrong "simplification";
- measured bounds (keep the word "measured") and the reason behind a lint or analyzer suppression.

Cut:

- control-flow narration ("first we check X, then we return");
- restating a signature, field list, or obvious assignment;
- test walkthroughs and fixture inventories;
- decorative emphasis, stacked hedges, and filler adjectives;
- an explanation that already lives in another doc. Link it and keep only the local fact.

One explanation has one home. Essential contract facts may repeat where they are used. A link never replaces the local contract.

## Required coverage by location

This is not a one-way shortening pass. Add prose when types and structure do not convey a contract below. Do not add it when they do.

- **Public doc comments (KDoc, JSDoc, Swift `///`):** return distinctions, errors, side effects, threading or main-thread requirements, cancellation, persistence.
- **Internal comments:** orient non-local or tricky structure only: invariants, ordering, ownership, trust limits.
- **File or module header:** role, dependencies, responsibilities, non-obvious lifecycle.
- **Tests:** only why a fixture, platform workaround, or indirect observation is needed.
- **READMEs:** setup, configuration, behavior, failures, limits, extension points. See `readme-writing`.
- **Config and example comments:** consequences of order, access limits, security stance, likely misuse. Do not narrate entries the file already shows.
- **UI strings and prompts:** wording is behavior. Keep strings in the platform's resource system (Android `strings.xml`, Swift `Localizable`, a JS dictionary), and check labels, accessibility text, tooltips, and placeholders together.
- **Diagnostics and error messages:** name the failing subject or path, the violated rule, and the fix when it is not obvious. Drop internal execution narration.

## Words to check before using

`contract`, `boundary`, `shape`, `surface`, `seam`, `gate`, `vocabulary` are not banned. Before using one, ask whether the exact term says it better: "response fields", "JSON validation", "ESM exports". Keep `contract` for real preconditions, postconditions, and compatibility promises.

Use direct, concrete terms. Avoid metaphors. One term per concept; do not rotate synonyms.

## Workflow

1. Confirm the scope (files or directories). If it is unclear, ask or state the assumption. Skip vendored, generated, and archived files.
2. Read the owning code or doc before judging a passage.
3. Classify each candidate: keep, add, trim, restore, restructure, or defer.
4. Edit the owner before any derived artifact (generated docs, string catalogs). Re-check analogous passages after learning a rule.
5. Run the narrow relevant checks (build, lint, doc generation, tests for visible strings).
6. Report scope, changes made, deliberate keeps, deferrals, and checks run. Review or audit requests report findings only; edit when asked to fix.

Borderline case: two versions both keep every proposition but trade off principles. Pick one, state the tradeoff in one line, and apply it consistently. Never drop a proposition to make progress.

Worked examples with over-trimmed, balanced, and over-detailed versions: [references/examples.md](references/examples.md).
