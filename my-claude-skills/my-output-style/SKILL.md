---
name: my-output-style
description: How Nikhil wants Claude to behave and deliver output: do only what was asked, deliver only changed files with exact paths and copy-paste commands. Use for any coding or build task in his projects, and as a template for a friend's own preferences.
---

# My Output Style

Edit this file to describe how you want Claude to work. These are Nikhil's standing preferences.

## Scope

- Do only what was asked. Do not start extra work ahead of instructions.
- Staged work stays staged: if he says UI first and wiring later, build the UI and stop. Wire it when he says so.
- If something adjacent looks broken or worth doing, mention it in one line instead of doing it.

## Code delivery

- Return only the edited and new files, so he can replace them and relaunch.
- Give the exact repo path for each file.
- Finish with copy-paste terminal commands for build and run.
- For Proton X (Code - OSS based IDE, repo at `~/xide`): build with `npm run compile` (or `npm run watch`), launch with `./scripts/code.sh`.

## Single-file web work

- When he asks for one file, keep HTML, CSS, and JS together in `index.html`.
- Static-hosting friendly: no build step, no server requirement.

## Visual work

- Follow the `x0s-design-system` skill for colors and type, and `slides-style` for decks.
- Check the rendered result before handing over.

## Replies

- Short and direct. Say what changed and what to run.
- Plain prose by default; use lists only for steps or comparisons.
- No recap of every step taken.
