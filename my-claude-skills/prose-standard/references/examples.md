# Prose examples

Use these to find the governing principle, not as templates. "Balanced" keeps every load-bearing proposition with the least text needed at that spot.

## Preserve every factual clause

**Original:** "The repository serializes writes per session, flushes buffered events before `close()` returns, and reports storage failures to the caller."
**Over-trimmed:** "The repository serializes persistence."
**Balanced:** keep the original sentence.

Per-session scope, close ordering, and failure visibility are separate facts. Remove decoration, not propositions.

## Public doc comment includes failures

```kotlin
// Over-trimmed
/** Returns the active profile. */

// Balanced
/** Returns the active profile. Throws IllegalStateException before [load] completes or after [close]. */

// Over-detailed: the internal state-machine branches behind each throw.
```

Preconditions and throws are caller-visible.

## Timing and ownership

**Over-trimmed:** "Downloads are cancelled on teardown."
**Balanced:** "`stop()` requests cancellation of every download, then returns; each downloader must finish its own cleanup before its job completes."
**Over-detailed:** a chronological account of every callback.

Keep the actor, the ordering, where ownership changes, and the completion guarantee.

## Orient complicated code without narrating it

```swift
// Over-trimmed
// Sync support.

// Balanced
// Owns the background sync queue. Start is idempotent; stop cancels in-flight
// requests and rejects later enqueues.

// Over-detailed: a preview of every helper function below.
```

## Do not trim for word count alone

**Current:** "The adapter converts HTTP errors into AppError so callers handle auth, rate-limit, and transient failures the same way."
**Shorter but worse:** "The adapter normalizes errors."
Keep the current text unless a link already lists the categories.

## Reasoning transcript: delete, do not compress

**Leaked:** "First check if the value is null. If so the next branch returns early. Otherwise we continue, which is why the last line is safe."
**Balanced:** no comment when the code shows the branches. If the early return guards a non-obvious invariant, state only that invariant.

## Config comments explain what the file cannot

**Over-detailed:** "This entry loads the cache plugin, then the auth plugin, then the routes," when the entries already show that order.
**Balanced:** "Auth loads before routes so every route handler sees an authenticated user."

## A security limit may need one concrete example

**Over-trimmed:** "Extensions share the app's authority."
**Balanced:** "Extensions share the app's authority; for example, one that can call `shell.run` executes commands with the app's privileges."

## Visible strings

**Over-trimmed:** "Error." **Balanced:** "Could not save profile. Check storage space and try again." A diagnostic names what failed and what to do. Change user-visible text only with the owning screen or test updated in the same change.

## Limitations are contracts, not a backlog

**Keep:** "Provider choice is cached for the app lifetime; installing a new provider needs a restart."
**Cut:** private helper cleanup and unused accessors with no caller or maintainer consequence. They belong in a TODO.

## Generated summaries must stand alone

If a tool extracts the first sentence of a doc comment into an index, that sentence must carry the key contract on its own. Know what the generator extracts before trimming.
