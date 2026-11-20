---
name: code-review
description: Review a diff, branch, or pull request for correctness, lifecycle, security, and missing evidence rather than style. Use when asked to review code, check my PR, or look over changes before merging, in any stack.
---

# Code Review

Prioritize correctness, lifecycle, security, and broken required behavior over style. One substantiated blocker beats a list of nits. Skip anything a linter, formatter, or compiler already enforces.

## Before reading the diff

1. Identify the real base (the branch the change merges into) and the exact head. Diff against the merge base, not a stale local branch: `git diff $(git merge-base <base> HEAD)...HEAD`. Re-establish it after a retarget or merge.
2. Read the stated intent (PR text, commit messages, issue). Judge the diff against that intent and the project's own rules (README, contributing notes, lint config), not against memory of general best practice.
3. Read enough surrounding code to understand the design. A diff hides callers, siblings, and the invariants the changed lines rely on.

## Review passes, in priority order

1. **Intent and contracts.** Trace both sides of every changed interface (function, route, intent, message, persisted format). Confirm behavior matches the stated intent, including errors, cancellation, ownership, and cleanup.
2. **Failure paths.** For each new failure: is it classified (expected vs bug), reported to someone who can act, and does state stay consistent afterward? Reject catch-and-continue unless the code establishes that later work's preconditions still hold. Flag swallowed errors and empty catch blocks.
3. **Lifecycle and concurrency.** For async setup, callbacks, listeners, processes, observers, and teardown check:
   - races before something is published or visible;
   - cancellation during an await (coroutine scope, abort signal, task cancellation);
   - callbacks firing after disposal (stale view, destroyed activity, detached window);
   - complete detach: every registered listener, timer, subscription, or child process is released;
   - re-entry while an operation is already running.
4. **Security and trust.** Untrusted input reaching a shell, SQL, path, URL, `innerHTML`, WebView, deep link, or IPC channel; secrets in code, logs, or bundles; permissions broader than needed; Electron renderer access to Node or unvalidated IPC.
5. **State and data.** Borrowed vs owned values (shared mutable collections, cached copies, stale derived state); migrations and persisted-format compatibility; bounds on the final emitted result (size limits, multibyte text, empty and huge inputs).
6. **Scope and necessity.** For each new field, option, adapter, abstraction, or compatibility path, name the requirement behind it. Something introduced by the same change is a design choice to question, not proof of need. Flag unrelated edits and speculative generality. Moving an unnecessary concept closer to its owner is not a simplification; deleting it is.
7. **Consumers.** Find every caller of a changed API. Flag consumer-specific behavior leaking into a generic interface, and a new public method whose only caller is one internal consumer.
8. **Enforcement.** Follow each guard (validation, permission check, feature flag) to the operation it protects; look for alternate entry points that bypass it.

## Evidence and tests

- Confirm the author ran checks relevant to the diff (see the `pre-push-checks` skill) and that the change has a test or manual check that would fail on the regression.
- Test strength: assertions should verify external state, events, or output, not restate the implementation. Coverage is not proof the scenario is right.
- Tests should reach the real entry path (shipped app entry, built artifact, real route), not only a hand-wired internal.
- For async, resource-owning, or flaky tests apply the `test-reliability` skill.
- When a rule or gate was added or changed, check that a deliberately invalid case actually fails.

## Stack-specific things easy to miss

- **Android / Compose:** state hoisting and `remember` keys, side effects outside `LaunchedEffect`/`DisposableEffect`, work on the main thread, collecting flows without lifecycle awareness, config-change and process-death state loss, manifest permissions.
- **Web (HTML/CSS/JS):** unescaped user content, listeners never removed, unawaited promises, layout depending on fixed sizes, missing focus and keyboard handling, localStorage assumed available.
- **SwiftUI:** retain cycles in closures, `@State` vs `@StateObject` ownership, main-actor violations, task cancellation on view disappearance.
- **Electron / Code-OSS-style:** disposables not registered, main/renderer boundary, extension or webview isolation, startup-path cost.
- **User-visible UI changes:** look at the result (screenshot or run it); tests alone do not establish visual acceptance. Check user-facing text is not hardcoded where the project localizes strings.

## Reporting

For each finding give the defect, location (file and line), impact, and evidence. Mark blockers separately from suggestions. Put a localized defect on the tightest line range; keep cross-cutting design concerns in a separate summary. Omit issues already enforced by a passing gate. If nothing blocks, say so plainly and name what you verified.

When receiving review on your own change, verify each claim and fix it or rebut it on technical grounds; do not agree performatively.
