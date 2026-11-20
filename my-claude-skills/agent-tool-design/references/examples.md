# Examples

## Tool description

**Before**
```json
{
  "name": "read_file",
  "description": "Reads a file. Uses an internal cache keyed by mtime and prefixes output with '[cached]' when served from it. If the file does not exist an error is returned. Do not read binary files. The limit parameter defaults to 200 and must be positive. Always use absolute paths.",
  "parameters": { "path": "string", "limit": "integer", "offset": "integer" }
}
```

**After**
```json
{
  "name": "read_file",
  "description": "Read a text file and return numbered lines.",
  "parameters": {
    "path": { "type": "string", "description": "Absolute path." },
    "limit": { "type": "integer", "minimum": 1, "default": 200, "description": "Max lines returned. Output ends with a truncation note when more lines remain." },
    "offset": { "type": "integer", "minimum": 0, "description": "First line to read. Set it with limit to page through large files." }
  }
}
```

What changed: the cache mechanism and `[cached]` marker (implementation) are gone; the missing-file error (learned from the result) is gone; default, range, and pairing rules moved onto the parameters.

## Result with locality and bounds

```text
Matched 3 of 41 hits (showing first 3; pass offset=3 for more).
src/net/Client.kt:88-96
  88  fun retry(...) {
  89    ...
src/net/Client.kt:140-148
...
```

The result is capped, marks the cut, says how to continue, and includes a few lines of context around each match so the model rarely needs a second read.

## Error text

**Weak:** "Invalid input."
**Actionable:** "Cannot edit `app/Main.kt`: `old_text` matches 3 places. Add surrounding lines so it matches exactly one."

## Constraint placement

**Weak:** a `delete_branch` tool whose description says only "Deletes a branch", with the rule "never delete the default branch" in a long doc loaded on demand.
**Better:** the description says "Permanently deletes a branch. Refuses the default branch." and the tool itself returns a denial for the default branch, so the rule holds even if a caller ignores the prompt.

## Skill description

**Weak:** "A helpful skill for working with documents and making them better."
**Better:** "Rewrite or trim READMEs and doc comments so they keep the contract and cut filler. Use when asked to tighten, clean up, or review project docs."

## Staged loading

Put in context up front: skill names and descriptions, tool names and one-line purposes, safety constraints. Load on demand: long procedures, large reference tables, per-language details. For each deferred item, the up-front text must say what it is and exactly how to fetch it ("open references/errors.md when handling a failed upload").
