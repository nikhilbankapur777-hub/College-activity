# Alignment

Align comparable peers, including the slots for optional icons and actions. Units here are neutral (dp, pt, px).

## Layout structure first, optical calibration second

Distinguish four things: the touch/click target, the painted button, the complete icon box, and the drawn contour. Intentional whitespace inside an icon belongs to its layout box; do not remove it just because painted pixels miss a guide. Enlarging a hit target must not move the visible box.

Check containers, slots, columns, gaps, and unintended overrides before making optical corrections. Matching boxes alone does not establish balance, and aligning every painted contour alone does not either.

- A glyph that is inconsistent across uses is a problem in the icon asset, not in each consumer.
- A composition-specific optical nudge needs a scoped reason and a comparison with peers.
- Nesting in the view tree does not decide indentation. A child icon may align with parent text if that is the intended hierarchy.
- Extra hit padding is not a visible edge when comparing a bare icon with a bordered control.

Baseline notes by stack:

- **HTML/CSS:** inline SVG `vertical-align: middle` follows the font's baseline and x-height, not the visible text center. Check font, size, line height, and icon box with Latin, CJK, monospace, and wrapping text. Do not make multi-line links unwrappable just to center an icon.
- **Compose:** `Alignment.CenterVertically` centers line boxes, which include font padding. Check `includeFontPadding`, `lineHeight`, and `LastBaseline`/`FirstBaseline` alignment for mixed text sizes.
- **SwiftUI:** `.firstTextBaseline` vs `.center` in `HStack` gives different results for multi-line text; pick deliberately.

## Choose both the object and the axis

Name the aligned object and its reference container. Equal padding does not guarantee equal text starts; equal icon dimensions do not guarantee equal visible centers. For a close button next to footer actions, choose the control edge or the full icon-box edge and keep that choice while measuring.

| Alignment | Use for | Judge | Common mistake |
|---|---|---|---|
| Left edge | Nav labels, list titles, field labels, reading content | Same-role text starts on one axis, including across groups | Each component has its own plausible inset |
| Horizontal center | A standalone primary button, a short empty-state stack | Center icon-plus-label, or the whole stack, in its container | Centering the label and hanging the icon outside |
| Vertical center | Single-line icon/label rows, peer toolbar controls | Visible centers balance; the whole unit keeps a stable height | Equal heights hide different icon whitespace or line boxes |
| Baseline / first line | Mixed text sizes, multi-line labels with leading icons | Baselines agree; the icon belongs to the intended first line | Centering an icon beside a whole paragraph |
| Two edges | Title/action rows, composer left and right groups | Left group follows the content edge, right group the trailing edge | Distributing every icon across the width |
| Repeated columns | Action clusters, timestamps, file rows | Corresponding slots share centers or edges across rows | Only the last icon aligns; the rest drift |

## Containers and centering

- Center a button within its own bounds, a welcome group within the main pane, an empty state within the space left below headings and filters. A fixed top margin is not centering.
- When a short window cannot fit the centered group, fall back to a compact top-aligned layout that stays scrollable instead of clipping.
- For a trigger and its menu, or a search field and its result rows, compare the full text inset: outer padding, border, leading slot, and gap. Different icon sizes can still share one text start.
- For adjacent statistics, check font family, size, weight, and line height together before moving an icon.

## Peers and hit targets

Normalize peer control sizes and slots before any small optical offsets, then verify comparable uses. Keep hit targets usable and non-overlapping (about 48dp on Android, 44pt on iOS). Do not hide an inconsistent parent layout with transforms or offsets. Transparent hit padding can exceed the painted slot; re-check neighboring target edges after tightening a cluster.

After aligning, re-check [spacing](spacing.md) without moving the chosen axes.
