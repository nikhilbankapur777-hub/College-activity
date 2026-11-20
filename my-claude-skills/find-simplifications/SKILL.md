---
name: find-simplifications
description: Find evidence-backed simplifications in a codebase: dead, duplicated, speculative, or needlessly maintained code, config, dependencies, tests, and docs. Use when asked to clean up, prune, simplify, or audit a project, or before adding a layer that may not be needed.
---

# Finding Simplifications

Look for changes that remove a maintained obligation: an API, a data representation, a lifecycle state, a config path, a dependency, a test, a doc. A few well-supported candidates beat a long list of deletions. A survey is not permission to implement it: report first, change code only when asked.

## Scope first

- Read the README and any notes on intentional design (comments, docs, commit history) before judging. Something that looks odd may be a deliberate seam.
- Treat any abstraction the user names as protected (for example a deliberate platform split or plugin seam). Unused members inside a protected design are still fair game.
- For a large repo, go module by module and say which areas you did not cover. Do not call an unfinished search exhaustive.

## Questions that find removable obligations

- **Is there a complete effect path?** For each flag, setting, field, or enum case, trace producer -> transformation -> consumer -> visible result. A value copied everywhere may have no setter, no reader, or only implementations that reject it. Config passed through layers may be shadowed before use.
- **Does a distinction change what any consumer does?** If two states, types, or variants lead to the same action, merge them. Delete a distinction separately from moving where it is declared. Keep the ones that carry authorization, durability, or ownership facts.
- **Could a smaller explicit behavior replace a subsystem?** Fixed intervals instead of a recurrence parser, an explicit parameter instead of a persisted default, a reported failure instead of automatic rollback. Name the capability given up and the machinery deleted.
- **Can the consumer read the authoritative value when needed?** Copied histories, caches beside the source of truth, "changed" events followed by a read. Derive at use time and the subscriptions, stale-handling, and recovery code go too. First confirm when the consumer needs the value (capture time and read time can differ).
- **Is composition being mistaken for policy?** "Service X is present" or "sibling feature exists" used to decide behavior can usually become an explicit option.
- **What is the full maintenance cost?** Duplicate app variants, demo targets that ship, helper modules with their own upgrade cycle, wrapper layers that only forward. Compare the whole removed system with the replacement including leftover glue.

## Prove reachability

Start with a text search (`rg`), then read the matches. Search exact symbols, reads and writes of a property, string discriminants, config keys, resource names, and both `.method(` and `method(` call forms. Tests and declarations show a contract, not a live caller.

Look beyond the source folder: build scripts, manifests, generated code, reflection or string-keyed lookups, serialized data on disk or on users' devices, deep links, and anything loaded by name.

| Stack | Easy-to-miss consumers |
|---|---|
| Kotlin/Android | Manifest entries, ProGuard/R8 keep rules, reflection, Compose previews, navigation routes by string, persisted Room/DataStore keys |
| Web JS | Inline `onclick=` attributes, `data-*` hooks, CSS class selectors used by JS, `window.` globals, service-worker cache lists |
| Swift | Storyboard/Info.plist references, `@objc` selectors, Codable keys persisted to disk, `#Preview` blocks |
| Electron/Code-OSS | Contribution points in package.json, IPC channel names, command IDs in keybindings and menus |

## Record each candidate

For each: current owner, who produces and who consumes, what disappears, what remains, capability or compatibility lost, and the strongest reason to keep it. Classify as:

1. Unreachable or unread behavior (safe removal).
2. Narrower behavior with an explicit loss (a decision for the user).
3. Protected or insufficient evidence (leave it).

Reject when it breaks a retained obligation, only relocates complexity, or reduces nothing meaningful. A rejection applies to that exact proposal; refresh the evidence before reviving it.

## Copies, validation, and async state

- Before removing a copy, freeze, or validation, name the value's origin, next owner, and trust boundary. In-process typed calls can usually borrow; parsers, file loaders, network payloads, and anything crossing a process/thread boundary must validate.
- For async code, map each job, flag, cancellation path, and disposer to what owns it. Merge mechanisms only if they express the same fact. Do not drop start/end markers that record real work just because a UI ignores them.

## Replacing code with a dependency

Only for a net reduction. Name the exact code and tests the library deletes, its size and transitive cost, and what glue remains. Check the mismatches that usually sink it: truncation and size limits, cancellation and teardown, test clock control, platform packaging. A library that still forces you to rebuild the same framing yourself is not a simplification. See [calibration patterns](references/patterns.md).

## Report

List areas surveyed, supported candidates (with evidence), meaningful rejections, and checks actually run. Keep local small fixes as a short list or inline TODO, not a design document. When implementing later, give only the changed files with exact paths plus copy-paste build and test commands.
