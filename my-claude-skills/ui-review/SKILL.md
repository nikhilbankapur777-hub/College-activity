---
name: ui-review
description: Design and review user-visible UI for alignment, spacing, icon balance, geometry, and interaction states, then verify the rendered result. Use before or after UI changes in Compose, SwiftUI, HTML/CSS, or an Electron/Code-OSS page.
---

# UI Review

Judge UI by what renders, not by what the code says. Matching padding values or passing tests does not establish that the screen is balanced. This skill is style-agnostic: it covers relationships (axes, groups, geometry, states), not colors, fonts, or a visual theme. For tokens and visual style, use the `x0s-design-system` skill.

Load only the references the task needs:

| Decision | Reference |
|---|---|
| Shared axes, text starts, centering, indentation, icon boxes | [alignment](references/alignment.md) |
| Grouping, inner vs outer gaps, repeated rhythm | [spacing](references/spacing.md) |
| Icon choice, optical size, icon buttons, labels | [icons](references/icons.md) |

## Match effort to impact

| Change | Inspect |
|---|---|
| Local copy, icon reuse, a color or spacing tweak | The real screen, the changed element and its neighbors, relevant states. |
| Shared component, theme, or global style | Every consumer that can be affected, in assembled screens, not one isolated preview. |
| Explicit full review | The agreed regions and states. Say what was inspected, what is defective, and what was not covered. |

A full audit is not required for ordinary work. A small change still needs a real look at the result.

## Minimum checks for affected UI

- **Color or opacity:** check light and dark themes if the app has both, including pressed, disabled, and selected combinations.
- **Layout, spacing, type, sizing:** check a narrow container and long or wrapping content; check clipping and that every action stays reachable.
- **Interaction:** exercise the changed path plus focus, disabled, loading, error, and expanded states that the change can touch.
- **Shared components:** trace consumers and inspect distinct layouts. One example proves one example.

## Geometry

- Compare height, corner radius, inset, and fill together. Equal radii alone do not make nested shapes coherent.
- Nested corners: inner radius is roughly outer radius minus the gap, and inspect the diagonal whitespace, not only the side gaps.
- Flush or adjoining elements: the enclosure owns the exposed corners; internal joins stay square. Hover and pressed fills follow that contour.
- Circles and capsules stay circles in every state, including avatar container and image.
- Keep fills, strokes, and overlays stable across hover, pressed, selected, loading, and disabled.

## Interaction and feedback

- Transient success or failure uses a toast/snackbar owned by something that outlives the screen that reported it. Do not toast pending states.
- A failed action keeps the visible data (a failed delete keeps the row). Field and query errors appear in place, compact beside populated content; only empty screens center a full error state.
- Errors are short, plain-language, one sentence. Reserve space so neighbors do not shift.
- Lists load with skeletons; other loads use a centered spinner. One loading treatment per screen.
- Menus, popovers, and tooltips close on outside tap or click (and Escape/back where relevant), stay inside the viewport with an edge margin, and escape clipping ancestors.
- Touch devices have no hover: anything revealed only on hover needs a visible or explicit alternative. Keep focus visible for keyboard and D-pad users.
- Scrollbars and scrollable areas stay inside rounded containers without being clipped.
- Respect system insets: status bar, navigation bar, notch, window title bar, safe areas.

## Verify the rendered result

Run the app and look: Android emulator or device screenshot, Xcode preview or simulator, browser at real sizes, or the Electron window. Source inspection plus passing tests is not a visual check.

1. Open the actual screen with the changed element and its neighbors.
2. Compare at actual size; zoom only to diagnose pixels.
3. For before/after, capture the starting version first and use the same conditions. Never recreate a missing "before" and present it as original.
4. Report what you inspected and what you could not. Do not claim full coverage when scenes are missing.

## Check the rules together

Inspect the composition, then each group, distant peers, and expanded content. Match both endpoints of every axis and compare complete icon boxes before any optical nudge. Confirm popups, focus, field feedback, and narrow-layout actions still work.

For responsive and touch behavior see the `responsive-ui` skill.
