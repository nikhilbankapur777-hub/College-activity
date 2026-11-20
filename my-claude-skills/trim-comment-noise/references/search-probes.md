# Search probes

Probes for the taxonomy. Each hit needs a human read; they over-match by design and miss things, so pair them with an unpatterned read of the densest prose.

## Rules

- Search hidden directories too (`rg --hidden --glob '!.git/**'`) so notes and workflow folders are covered.
- Put exclusions last so a later include cannot re-admit them: `--glob '!vendor/**' --glob '!node_modules/**' --glob '!build/**' --glob '!Pods/**'`, plus generated or recorded-fixture folders.
- Use `-i` on natural-language probes so sentence-initial capitals match. Keep the code-label probe case-sensitive, or `T\d` becomes noise.
- Bound complete phrases: `\bthis PR\b` must not hit "this project".
- A probe that returns nothing proves nothing until it matches a known positive. A noisy probe proves nothing until it rejects a near-miss. Calibrate both.
- To find working-language slips, search for the other language's script (for example CJK ranges) inside files that are otherwise English.

## Probes

```sh
rg -n --hidden '\(decision \d|\(audit [A-Z]\d|design §|plan §|\bP-I\b|\bW\d\b|\bT\d\b' ...
rg -n --hidden -i '\bthis PR\b|\bthis branch\b|\blater PRs?\b|\bprevious commits?\b|\bthis commit\b' ...
rg -n --hidden -i '\bused to\b|\bno longer\b|\bpreviously\b|\bthe old\b|\bwas renamed\b|\bwas moved\b' ...
rg -n --hidden -i '\bv1\b|this cut|\btoday\b|\bfor now\b|roadmap' ...
rg -n --hidden -i 'rejected in review|review round|reviewer|as of v\d' ...
rg -n --hidden -i 'probably |should be enough|should suffice|it simply|is safe —|is safe --' ...
rg -n --hidden '§\d' ...
```

## Known false positives

- **Instrumental "used to":** "the key used to sign requests". The temporal form has a subject state before it ("colors used to come from...").
- **Runtime old/new:** two live objects during handover, not repo states.
- **"This PR" in process docs:** a contributing guide legitimately says "PR". The problem is a code comment adopting one PR's vantage.
- **`v1` as a path or protocol segment:** `/v1/chat` is an identifier.
- **Section numbers with a committed owner:** external standards or a committed doc that owns its numbering.
- **Contrastive "actually", runtime "today"** (asks about the clock), recorded timestamps and CLI output.
- **"Rejected" inside an alternatives-considered section:** the right home, not review choreography.
