---
name: error-handling
description: Design or review how code fails: typed errors and stable codes, foreign-error conversion, retries, recovery, empty catch blocks, background work, and user-visible error reports. Use when adding error types, touching catch/retry paths, or auditing what happens after something breaks.
---

# Error Handling

Decide, for each failure, who owns it, what state is still safe afterward, and who tells the user. Catching an exception is the least interesting part.

## Typed, structured failures

- Expected failures get a declared type and a stable machine identifier (error class plus code, sealed class case, enum case). Handling logic routes on those, never on message text.
- Separate machine identity from display text. The message is for humans and logs; the code is for callers, retry logic, and analytics.
- Unexpected defects (an impossible `when` branch, a broken invariant) may stay plain exceptions. Containment must never turn them into success.
- Prefer one error type per domain with a closed set of codes over one class per failure. Add a separate subtype only when callers catch it by type or it carries its own fields (for example a list of invalid fields).
- A code names what the consumer does next (retry, re-read, ask the user, stop), not where it was thrown. If two consumers must react differently, split the code; if all handle two codes alike, merge them.
- See [error types and codes](references/error-types.md) for naming, the standard conditions, and compatibility.

```kotlin
sealed class SyncError(message: String, cause: Throwable? = null) : Exception(message, cause) {
    class Offline(cause: Throwable) : SyncError("No network; changes are queued", cause)
    class Conflict(val remoteVersion: Long) : SyncError("Remote changed since last read")
    class Unauthorized : SyncError("Session expired; sign in again")
}
```

## Convert foreign errors where you own the dependency

- HTTP, SDK, file system, database, IPC, and native errors become your domain's error at the module that wraps the dependency. Keep the original as the cause. A vendor or numeric status goes in the message, not in your code.
- Preserve structure through layers. Never re-wrap a typed error in a plain one, stash only its message for a later rethrow, or drop its code while redacting text. Wrap only to add context, and keep the code.
- Across a process, worker, bridge, or JSON boundary, send the type and code and rebuild the same error on the other side.

## Failures that must not look like success

- A result the caller must not treat as success is an error or a failure variant, not a success value with an empty field.
- A legitimate outcome in an unhappy state (no search matches, a command that exited non-zero as its normal answer) stays a success value, documented as such.
- Tests assert the type and code of each expected failure path, not just that something threw.

## Catch, recover, or stop

For each failure, name the handler, the reporter, what is contained, and the guarantee afterward: invariants valid, effects absent, partial, committed, or unknown, and who cleans up.

- Catching stops propagation, not mutation. Only the owner of the affected state can say whether it is safe to continue. Otherwise stop dependent work, discard the invalid object or instance, or escalate.
- Logging is not recovery.
- Retry only when repeating is safe (idempotent or deduplicated), cancellable, owned by someone, and budgeted. A finite operation gets an attempt or time budget with backoff; a long-running supervisor needs a lifecycle owner and visible degradation.
- Cancellation is not a failure. In Kotlin never swallow `CancellationException`; in Swift rethrow `CancellationError`; in JS honor `AbortSignal` and do not report an abort as an error.
- Background jobs, coroutines, and promises keep every one of these obligations. A fire-and-forget task with no failure owner is a bug. Unhandled promise rejections and uncaught coroutine exceptions are the usual symptom.

### Empty catch blocks

An empty catch discards every failure its `try` can raise. Use one only when every such failure leaves state valid and no caller could act on it (failing to delete a temp file nothing reads).

- Keep the `try` to one statement. With several, the comment covers one expected failure while the rest, including real bugs, vanish, and an early failure skips later work.
- Name the binding and the cause: `catch (cleanupFailed)` or `catch (_: IOException)`, not `catch {}`.
- Write a comment saying why discarding is safe. "ignore" restates the code.
- If only some failures are safe (missing file yes, permission error no), test the type or code and rethrow the rest.

```js
try {
  await fs.unlink(tempFile)
} catch (error) {
  if (error.code !== 'ENOENT') throw error // already gone is fine; anything else is real
}
```

## Reports the user can act on

- Every final report states what operation failed, what it means for the user, and a safe next step. Keep stack traces, paths, tokens, and internal IDs out of user-facing text; log them separately.
- Use the app's own localization mechanism (string resources, `Localizable.strings`, existing i18n table) for user text.
- Unknown outcomes and untrusted state must be visible: a banner, a persistent status, or a default-on log. Say the impact, the uncertainty, what the app did, and what to do next. Persistent invalid state needs persistent visibility, not a transient toast.
- Never claim success, rollback, or "safe to retry" without a guarantee that backs it.
- The error reporter needs its own fallback; a crash handler that throws hides everything.

## Verify

Check resulting state and what the user sees, not just that the exception was caught: data not half-written, spinner cleared, retry button works once, offline queue intact.

## Foundations

Meyer on contracts and invariants, Sutter's exception-safety guarantees (basic, strong, no-throw), Armstrong's isolation and supervision.
