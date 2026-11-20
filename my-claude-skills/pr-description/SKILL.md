---
name: pr-description
description: Write or update a pull request description with motivation, changes, and testing evidence. Use when opening a PR, drafting merge notes, or when the description is stale after more commits or a review round.
---

# Writing PR Descriptions

A description lets a reviewer (or you in six months) understand why, what changed, and how it was verified, without reading the diff first. Three sections, in this order: Motivation, Changes, Testing. State only what the diff guarantees and the tests or checks cover.

## Motivation

- One sentence stating the problem or goal.
- Link the issue or ticket if one exists: `Fixes #N` or `Closes #N` when the PR resolves it, `Refs #N` for context only. A solo project without issues can skip this; do not invent one.

## Changes

Two labeled lists. Write "None" when empty.

- **Interface changes:** anything others depend on: commands, flags, config keys, environment variables, public APIs/exports, routes, deep links, intents, message or storage formats, schema or file formats.
- **Behavior changes:** what users, developers, or the system observe differently: defaults, output, timing, performance, UI, error handling. Changes to docs and instructions count as behavior changes for their readers.

Disclose in Changes, after a bold label, anything a reviewer would otherwise miss:

- **Existing test behavior:** if you changed what an existing test asserts, say why the behavior changed rather than the test being wrong.
- **Visible UI:** embed a screenshot or short recording, or state that none is included and why.
- **Dependencies, permissions, migrations:** new or upgraded dependencies, new Android/iOS permissions, data migrations, and whether they are reversible.

## Testing

Start with **Test design**: how the tests cover each item in Changes and why that coverage is complete. Pick the form by change type; give one form per type if the PR mixes them.

| Change type | Show |
|---|---|
| Behavior change | A matrix: scenario, behavior before, behavior after, covering test. Mark which scenarios failed or differed before the change |
| Performance | Before and after values per scenario, with conditions: device or machine, run count, how the number is taken |
| Refactor or migration (no behavior change) | How sameness is shown: unchanged snapshots, byte-for-byte output comparison, old-vs-new comparison test |
| Docs only | How content was checked: links, example compilation, rendering |

Then **Test entries**: one per test or manual check, with the exact command or steps and what it covers.

- List only things that actually ran, with results. State whether each came from a local run or CI. Add later runs when you update the description.
- Put long evidence (logs, output) in a collapsed block: `<details><summary>Proof</summary> ... </details>`; the command, counts, and a result summary are enough.
- Never write "tests pass" without a command behind it. Report skipped, flaky, or unrun checks as such.

## Style

- Plain, specific, present tense. No filler ("this PR aims to"), no restating the diff line by line, no narrating how you got there.
- Leave out review history and session chatter; the description describes the PR's current state.
- For stacked or dependent PRs, each description covers only its own layer against its base.

## Creating and updating

1. Draft the body in a file kept out of version control, then: `gh pr create --title "<title>" --body-file <file>`.
2. Before updating, save the current body: `gh pr view <number> --json body --jq .body`. Change only sections that no longer match; keep media and prose the author wrote; remove statements the code no longer supports.
3. Update: `gh pr edit <number> --body-file <file>`.
4. After later commits or a review round, revise the affected sections to cover all work so far; do not append a changelog of edits. Re-read the final description and confirm all three sections are present and match the current code.
