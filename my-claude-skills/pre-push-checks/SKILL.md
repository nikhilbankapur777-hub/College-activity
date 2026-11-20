---
name: pre-push-checks
description: Pick the smallest set of tests and checks that cover the outgoing diff before pushing, force-pushing, or marking a PR ready. Use before git push, when about to claim checks pass, or after a rebase or history rewrite.
---

# Pre-Push Checks

Run relevant local evidence once before a push, sized to the diff. Do not reflexively run the whole suite, and do not repeat a check that already passed. Optional CI, if the project has it, covers the exhaustive matrix and other platforms.

## 1. Inspect the outgoing change

```sh
git status --short --branch
git fetch origin
git diff --stat $(git merge-base origin/<base> HEAD)...HEAD
```

Use the real base branch, not a stale local one. Note staged, unstaged, and untracked files separately; untracked files are easy to forget and break clean builds elsewhere. After merging in a changed base, reassess what the combined diff can affect and rerun only checks the merge invalidated.

## 2. Select evidence

Every behavior change needs the narrowest test or purpose-built check that would fail on its regression. Add broader checks only for surfaces the diff reaches.

| Diff touches | Run |
|---|---|
| Logic in one module | That module's tests or a focused test name; adjacent tests if a shared contract changed |
| Build config, dependencies, manifests, entry points, public exports | A real build, plus a smoke run of the built artifact |
| Types or generated declarations | The type check or compile step; rebuild stale generated output before diagnosing remaining errors |
| Docs, README, doc-linked comments | Link check or the project's doc/lint step; confirm examples still match the code |
| User-visible UI | Run it and look at the result (emulator, preview, browser); tests alone do not establish visual acceptance. Disclose what you could not inspect |
| Output a user, tool, or model reads (CLI text, prompts, exported files) | The focused snapshot or real scenario that owns that output |
| Real external service behavior | The live-service test target, if credentials exist; never print secrets |
| Async, resource-owning, or flaky tests | Apply the `test-reliability` skill first, then pick commands here |

Stack examples: Gradle `./gradlew :module:testDebugUnitTest` or `assembleDebug` for Kotlin; `xcodebuild test -scheme <Scheme> -destination '<dest>'` for SwiftUI; the project test script or a headless browser pass for plain web; the build script plus launching the built app for Electron/IDE work.

Pass test-name filters the way your runner expects. Check that a filtered run reported a nonzero selected-test count before treating it as focused evidence, and never use a "pass with no tests" flag to hide an empty selection. Do not lower coverage thresholds or narrow the coverage scope merely to hide an uncovered affected file.

## 3. Full rehearsal (only when warranted)

Run everything only if you asked for it, you are diagnosing a CI failure, or the change spans the project so broadly that no narrower set is credible.

## 4. Handle failures

A relevant check that fails before an ordinary push blocks the push: fix it or explain it. Do not push and hope CI differs. If a failure looks environment-specific, prove it: record the exact command, failing test, and platform mismatch; confirm the non-platform evidence; prefer fixing cross-platform nondeterminism. Bypass a hook (`--no-verify`) only deliberately, and say exactly what failed and why.

## 5. Push procedure

1. Run the selected checks once.
2. Commit normally; if a pre-commit hook or formatter modified files, inspect them before continuing.
3. Push normally. Do not duplicate with a manual run what a pre-push hook already runs.
4. Verify the remote matches local: `git rev-parse HEAD origin/$(git branch --show-current)`.
5. If CI exists, look at it after pushing (`gh pr checks`). Report pending as pending; inspect failures before blaming the branch or the environment.

If CI reports no checks at all, check mergeability before suspecting the push (`gh pr view <n> --json mergeable,mergeStateStatus`). Most providers create no PR workflow runs while the PR has merge conflicts. The fix is resolving the conflict; empty commits, draft toggles, and revert-and-restore all add junk history and do nothing.

## History rewrites

Rebase and amend are fine on your own unshared branches. Before force-pushing, fetch and record the remote branch's current commit, then publish with a lease: `git push --force-with-lease=<branch>:<observed-oid>`. Never raw `--force`. After a rewritten push, re-fetch and re-check CI and any open review threads; old commit hashes and comment anchors are no longer valid evidence.
