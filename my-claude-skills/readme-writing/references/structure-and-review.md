# Structure and review details

## Section progression

Order by reader depth within a page:

1. Basic use: when to choose it, required inputs, the shortest safe example, how to see success, how to recover.
2. Advanced use: configuration choices, limits, operations, integrations.
3. Developer detail: ownership, lifecycle, data model, failures, performance, security, extension points.

Developer detail is concept-level: the overall design, the main components, and a rough dataflow, plus a source-map table (file or folder, what lives there). Do not include full API catalogs, every column or field, event payload lists, or restated doc comments. Those belong to code, generated docs, or type definitions. Keep large generated references behind a short entry paragraph and an index; split by domain if a lookup forces scanning unrelated parts.

## Where docs live

- Project contracts (setup, config, behavior) beside the code in the README.
- Cross-cutting guides in a `docs/` folder, grouped by audience: `docs/user/`, `docs/developer/`, and `docs/architecture.md` as needed. Do not leave unrelated pages flat.
- Disposable notes: a clearly dated, owned scratch file or an issue. Remove when resolved.
- One focused file per independently searchable rule or decision, when it has its own owner or update cadence. Keep tightly coupled rules together.
- Move one topic at a time and fix every inbound link in the same change.

An index page is three to five sentences plus a link per child by purpose; it does not restate child rules.

## Style

- Controlled plain English: explicit actor and action, one stable term per concept, direct verbs, one instruction per sentence, no stacked hedges. Treat about 20 words per instruction and 25 per description as review prompts, not limits. Never drop a "must", "never", number, or exception to shorten.
- Bold only the clause that changes behavior or the winning value in a comparison.
- Use horizontal rules sparingly between major parts, with blank lines around them (a rule directly under text becomes a heading in some renderers).
- When using `<details>`, put a blank line after `<summary>`, keep contents unindented, and close after a blank line.

## Review checklist

- **Newcomer test:** after three to five linked pages, can an engineer with no context say what it does, how to run it safely, where state lives, what owns what, how it fails, and where to change it?
- **Evidence:** names and entry points from the manifest (`build.gradle`, `package.json`, `Package.swift`), behavior from code, failure paths from tests, long inventories from generated output.
- **Retain** a statement only if it helps the reader act, reason, or avoid misuse. Move rationale, history, and test walkthroughs elsewhere.
- **Re-read the final diff twice:** once for factual completeness, once for brevity, navigation, and duplication.
- Report commands run and claims left unverified.
