# My Claude Skills

A starter pack of Claude skills. Each folder is one skill: a `SKILL.md` (name,
description, instructions) plus optional `references/`, `templates/`, `scripts/`.
Edit them, delete what you do not need, and add your own.

## Personal (edit these first)

- `x0s-design-system`: colors, typography, components
- `slides-style`: deck style (starter, not yet tuned)
- `my-output-style`: how Claude should work and deliver

## Engineering

- `code-review`, `pre-push-checks`, `pr-description`
- `test-reliability`, `error-handling`, `speed-up-perf`, `find-simplifications`

## UI

- `ui-review`, `responsive-ui`, `record-demo-gif`

## Writing and agents

- `prose-standard`, `trim-comment-noise`, `readme-writing`, `agent-tool-design`

## Adding a skill

1. Make a folder named in kebab-case, e.g. `my-skill/`.
2. Add `SKILL.md` starting with:

   ```
   ---
   name: my-skill
   description: What it does and when to use it, in one or two sentences.
   ---
   ```
3. The name must match the folder. The description is what decides when the skill is used, so say when to trigger it.
4. Keep the body short; put long detail in `references/` and link it.

Licensing: see `NOTICE.md`.
