# Error types and codes

Use when adding or reviewing an error type, a code, or a failure path whose type and code reach a durable record (logs, crash reports, analytics, persisted job state, an IPC message).

## Fields and audiences

| Field | Audience | Content |
|---|---|---|
| type / class | Code, analytics | Groups every failure one domain owns |
| code | Code, analytics | The failure class a consumer acts on |
| message | Humans, logs | Actionable; names the operation and the safe next step |
| cause | Debugging | The original lower-level error |

Retry logic, UI, and analytics route on type and code, so both are compatibility promises from the first release that records them.

## Choose the type

1. Reuse the owning domain's existing error type if the failure belongs there.
2. Use one shared argument-validation type for constraints a schema cannot express (empty string, range, cross-field rule), carrying the list of violations.
3. Use one shared "required context missing" type for a call made without a needed service, session, or screen.
4. Declare a new type only for a new owning domain. Prefer one type with a code set over one type per failure. A subtype is justified when callers catch it by type or it has its own fields; it extends the domain type so the domain still matches.
5. Never make coded errors extend a bare base exception if the project has a shared coded base. Migrate an existing one by changing its base and keeping every name and code.

## Naming

- Type name: PascalCase ending in `Error` (or `Exception` if the platform convention is that). Set the name as a literal where bundlers or minifiers may rename classes (JS, Electron). Do not reuse another domain's name or encode the code in it.
- Code: ASCII `UPPER_SNAKE_CASE`, domain prefix then condition: `FS_NOT_FOUND`, `SYNC_STALE_REVISION`. Existing unprefixed codes stay as they are; new codes follow the surrounding style.
- A code is a literal. Never build one from a template string, HTTP status, path, id, or foreign code.

## Standard conditions

Pick from what the consumer does next. Reuse these before inventing one.

| Condition | Meaning | Consumer action |
|---|---|---|
| INVALID_<FIELD> / INVALID_ARGUMENT | Input violates a documented constraint | Caller corrects input |
| NOT_FOUND | Target does not exist | Pick another target |
| ALREADY_EXISTS | Creation conflicts with existing target | Reuse or rename |
| PERMISSION_DENIED | OS or platform refused access | Report; do not retry unchanged |
| REJECTED | A person or policy declined | Stop and explain; do not work around it |
| CANCELLED / ABORTED | User or caller cancelled | Stop; no retry |
| TIMEOUT | Deadline elapsed, outcome incomplete | Retry only if idempotent |
| UNAVAILABLE | Service or backend absent or unreachable | Report or retry later |
| UNSUPPORTED_<FEATURE> | Valid request this build cannot serve | Choose another option |
| LIMIT_REACHED / TOO_LARGE | Count, size, or rate bound hit | Reduce the request |
| STALE_<STATE> | Acted on an outdated version | Re-read and retry |
| CONFLICT | Concurrent work holds the target | Wait or pick another |
| CORRUPT | Persisted state failed validation | Report; do not trust the state |
| <OPERATION>_FAILED | Dependency failed in an unclassifiable way | Report with cause |

Use `<OPERATION>_FAILED` only after the specific conditions do not fit.

## Declare the codes

Keep a closed list beside the type and type the constructor with it.

```kotlin
enum class JobCode { JOB_NOT_FOUND, JOB_LIMIT_REACHED, JOB_STALE_REVISION }

class JobError(message: String, val code: JobCode, cause: Throwable? = null) :
    Exception(message, cause)
```

```swift
enum JobError: Error {
    case notFound, limitReached, staleRevision(current: Int)
}
```

If providers or plugins may add codes, keep the code an open string, document the shared ones as constants, and make consumers tolerate unknown codes. Document each code with its meaning and the consumer action.

## Convert foreign failures

Convert at the module that owns the dependency; keep the original as cause; put foreign numeric or vendor codes in the message.

| Foreign failure | Converted to |
|---|---|
| ENOENT / FileNotFoundException / NSFileNoSuchFileError | `FS_NOT_FOUND` |
| EACCES, EPERM / SecurityException | `FS_PERMISSION_DENIED` |
| Directory where a file is required | `FS_NOT_REGULAR_FILE` |
| Other file I/O errno or IOException | `FS_IO_ERROR` |
| Process or intent launch target missing | Domain `*_NOT_FOUND` |
| HTTP, RPC, or SDK status | Domain condition for that status, status in message |
| Native or platform API failure | Domain `<OPERATION>_FAILED`, API name and code in message |
| Worker, IPC, or process boundary | Send type and code; rebuild the same type |

The lowest layer that understands a failure classifies it; layers above preserve it.

## Changing existing codes

Adding a code or type is compatible. Renaming, splitting, merging, or reclassifying one changes persisted data and analytics: write down old and new values in the changelog or release notes, and never reuse a retired code for a different meaning.

## Checklist

- Every expected failure on the changed path throws or returns a coded domain error.
- Type extends the shared base or domain type and has a literal name where needed.
- Each code is a literal from the declared list and names a consumer action.
- Foreign errors converted at their owner with cause; no layer drops type or code.
- Message is actionable and carries no secrets or internal paths.
- Tests assert type and code for each expected failure.
- Any changed existing type or code is noted in release notes.
