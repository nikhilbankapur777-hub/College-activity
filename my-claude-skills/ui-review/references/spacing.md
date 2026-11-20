# Spacing and grouping

Distance should show which text, input, and action belong together. This reference defines no numeric scale; use the project's existing spacing rhythm (for tokens see the `x0s-design-system` skill).

## Identify the group before choosing the gap

Group by one object, action, or repeated unit, not by view-tree siblings, background, or component boundary. State the relationship before positioning. Check each nesting level independently; a larger outer gap does not require a larger inner gap.

Examples:

- A title and its description introduce one section.
- Three actions on a conversation form one operation group.
- In a settings form, a checkbox and label form an option, options form a field, fields form a model, models form a list. Check each level on its own.

## Separation rules

- With no explicit divider, neighboring groups need visibly more space between them than within them. Equal gaps are only a lower bound against reversal.
- Repeated compositions share gaps, padding, and alignment. Label length does not justify unrelated spacing.
- When wrapping, metadata, subgroups, or independent actions add complexity, increase the enclosing separation enough to keep grouping legible. A compact icon-and-label pair and a section of multi-line cards need different spacing levels. Do not derive gaps from card area or scale every margin.
- Dividers and distinct surfaces may reinforce separation, but a heading must stay closer to its own content than to the group before it.

## Judge actual whitespace

Look at the rendered gap at normal size, including padding, line height, glyph whitespace, and borders. Declared margins alone do not establish grouping: a 16/8 margin pair can still leave a heading nearer the preceding content once line height and container padding are added. Compare rendered gaps, not the pair of numbers.

When matching two visible gaps, name both pairs of endpoints and include each container's padding, border, and text line box. Equal visible gaps may need unequal margins. A control's painted edge and a glyph's edge are different endpoints; keep that choice stable through the review.

Platform notes: in Compose, `Text` line height and font padding add invisible space above and below glyphs; in SwiftUI, `Text` has similar leading; in CSS, `line-height` creates half-leading around each line.

Preserve [alignment](alignment.md) axes while adjusting gaps.
