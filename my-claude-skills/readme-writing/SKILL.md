---
name: readme-writing
description: Write, restructure, or review a README or project docs for a small project: audience-first structure, summary and contents, user-level detail before developer-level, with every command verified by running it. Use for new READMEs, doc rewrites, or doc audits.
---

# README Writing

A README should let a stranger decide in seconds whether the project is for them, get it running, and find deeper detail without wading through it. Facts must come from running things, not memory. Template: [templates/readme.md](templates/readme.md). Sentence-level editing is covered by `prose-standard`.

## 1. Decide the reader and job

Before writing, answer:

- Who opens this: a user, a contributor, or you in six months?
- What state do they start in (nothing installed, an existing project)?
- What outcome should they reach, and what will likely go wrong on the way?

One page has one primary job: quick start, task guide, architecture overview, or reference. If a page mixes jobs, split it or put the secondary job under a later heading.

## 2. Structure

Order content from the shortest useful path to the deepest detail:

1. **Title and one-line description:** what it does for the user.
2. **Summary:** three to five sentences. What the reader can do or see, why they would care, how it works at a glance, and the main limit. Describe outcomes ("save a note per message and keep it across restarts"), not internal identity ("the manager registers a store and appends records").
3. **Contents:** links to the H2 sections. Navigation only, no descriptions. Skip it for a README short enough to read in one screen.
4. **User-level sections:** when to use it, requirements, the smallest working example, how to tell it worked, common failures and fixes.
5. **Advanced use:** configuration, options, limits, integrations.
6. **Developer-level sections:** architecture, data and lifecycle, where to change things, how to build and test. Concept-level only; link the code for exact detail and do not restate APIs or field lists.
7. **Limitations and status:** real constraints and known gaps, not a cleanup backlog.
8. **Further reading:** a few adjacent links, closest first.

Open each substantial H2 with a short paragraph saying what it covers and the decision it supports, before any table, code, or subheadings. Fold long developer detail behind a collapsible `<details>` block with the heading kept visible, if the host renders it. Split a doc only when a section has its own audience or update cadence; keep an index page short and linked, not duplicated.

More on placement, depth, and review: [references/structure-and-review.md](references/structure-and-review.md).

## 3. Write the content

- Say what the thing does, not what it is. Lead each section with the outcome.
- Show the shortest example that works, then say what success looks like.
- State prerequisites before the steps that need them.
- Warn about risk (data loss, cost, permissions) before the action, not after.
- One term per concept. Name the actor in each instruction. One instruction per sentence; use a numbered list for three or more steps.
- One home per fact. Link instead of copying; copies drift.
- Describe the current state only. Keep history, scratch ideas, and "we plan to" out of the main text; put them in a clearly marked notes section or in an issue.

## 4. Fact-check by executing

Every claim about an operation, command, default, error, or platform difference needs to have been run.

1. Classify the project from its files, not its folder name: an app (run it), a library (consumed as a dependency), a plugin or extension (loaded by a host), or a CLI. Write only the install and use path that fits. A library gets no "install into a profile" steps.
2. Run each command, config snippet, and example exactly as the README shows it, in a clean checkout or fresh shell when possible. Record the real output, warnings, and failure modes.
3. If something needs a key, device, or network you lack, say what was not verified and who can verify it. Do not assert it.
4. Delete what you could not reproduce. Never copy a flag, default, or behavior from memory or a similar project.
5. When editing an existing README, compare each statement to the current code. A stale line is still wrong.

Typical checks by stack: Android `./gradlew assembleDebug` and the documented run target; web `open index.html` or the stated dev server and the real URL; Swift `xcodebuild` or `swift build` with the stated scheme; Electron or Code-OSS the exact install, build, and launch commands, with Node and platform versions.

## 5. Review before finishing

- Can a newcomer say what it does, run it, and find the next page in a few minutes?
- Does the Summary describe outcomes and fit in about 100 words?
- Is every command verified, and every link valid?
- Is anything duplicated, historical, or promotional that can go?

Report which commands you ran and which claims remain unverified.
