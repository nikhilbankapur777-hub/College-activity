---
name: agent-tool-design
description: Design model-facing tool definitions (name, description, parameter schema), skill descriptions, and context loading so an LLM can discover and use them with few tokens and few mistakes. Use when writing or changing an LLM tool, MCP tool, skill, or prompt section, or planning what to load into context.
---

# Designing for Model Use

A model sees only the text you give it: names, descriptions, schemas, and results. Design each of those for a reader who has no other context and pays for every token. This skill covers tool definitions, skill descriptions, and what gets loaded when.

## Context principles

- **Start minimal.** Show purpose, available actions, and constraints first. Load detail when it is needed.
- **Make discovery explicit.** Anything loaded later needs a clear description now and a reliable way to fetch it: a tool name, a path, an id.
- **Keep critical constraints visible.** Permissions, destructive effects, and required validation appear before the action they govern, never only in a lazily loaded doc.
- **Bound outputs.** Return concise results plus identifiers or paths for details. Do not dump whole logs or files.
- **Use locality.** Return a little likely-needed neighbor context with a result: a reply plus the few messages before it, a match plus surrounding lines. Mark every omission or truncation, and say how to get more.
- **Count total work.** Saving tokens only counts if it does not cause extra searches, repeated reads, or mistakes. A tight result that forces three follow-up calls is worse than a slightly larger one.

## Tool definitions

- **Delete obvious constraints.** Omit what the model learns from a result: a missing file fails to read, a failed send is not delivered.
- **Describe behavior, not implementation.** Say what the tool does and returns. Omit internal mechanisms, markers visible in results, and enforcement details.
- **Put parameter rules on the parameter.** Defaults, ranges, pairing ("set both or neither"), and when-to-set belong in that parameter's description or schema. If the top-level description changes with configuration, the varying part is probably a parameter.
- **Say each fact once.** Do not repeat a tool definition in a system-prompt section, a parameter rule in the tool description, or one tool's rules inside another.
- **Write from the model's perspective.** Use task concepts only. Leave UI, transport, and internal vocabulary out of descriptions, results, and errors.
- **Enforce in the operation, not the prompt.** A schema omission or prompt instruction is not enforcement if another caller can bypass it. Check inside the tool and return a clear denial.
- **Make errors actionable.** Name what failed, why, and the next step. The error text is part of the tool's interface.
- **Measure.** Compare first-turn prompt tokens and tool-call counts before and after any definition change.

Before and after examples for a tool, a skill description, and a result: [references/examples.md](references/examples.md).

## Skill descriptions

The description is the only text always in context, so it decides whether the skill triggers.

- State what the skill does and when to use it, in one or two sentences, under about 400 characters.
- Lead with concrete triggers (file types, task phrases) rather than adjectives.
- Keep the body lean; move long detail to a `references/` file one level deep and link it with a one-line reason to open it.
- Do not duplicate the description inside the body.

## Loading order

1. Always in context: skill names and descriptions, tool names with one-line purposes, safety constraints.
2. Loaded when triggered: the skill body, a tool's full schema if the host defers it.
3. Loaded on demand: reference files, long tables, per-platform detail.

Each deferred item must say what it contains and how to fetch it, for example "open references/errors.md when an upload fails". A pointer without a trigger gets ignored or over-read.

## Checklist for a new tool or skill

1. Can the model pick it from the name and first sentence alone?
2. Is every rule at the one place the model will read it (parameter, not prose)?
3. Is the output bounded, with a way to get more, and are truncations marked?
4. Are destructive effects and required checks stated before the action?
5. Would a failure message let the model recover without asking?
6. Did the total tokens and number of calls for a typical task go down, not just the definition size?
