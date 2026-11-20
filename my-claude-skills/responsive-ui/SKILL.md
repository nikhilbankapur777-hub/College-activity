---
name: responsive-ui
description: Rules for responsive layouts, narrow screens, text truncation, title wrapping, icon-only controls, touch vs hover, mobile tooltips, keyboard, and focus. Use when designing or reviewing layouts for phones, window resizing, or touch input in web, Compose, or SwiftUI.
---

# Responsive UI

Behavioral requirements for layouts that must survive narrow widths and touch input. Pair with the `ui-review` skill for alignment, spacing, and verifying the rendered result. Examples explain judgment; they do not define coverage. Fitting the viewport alone is not enough: check wrapping and layout relationships in the whole screen while preserving drafts, focus, and access to actions.

## 1. Minimum width

Pick a primary acceptance minimum (for example 360dp on Android, 320pt on iPhone SE class, 390px on web) and state it. At that width there must be no unintended overlap, clipping, page-wide horizontal scrolling, or unreachable primary actions. Below it, requirements may relax.

## 2. Decision order

1. Adjust space allocation or wrap content onto another line first.
2. Then consider truncation, icon-only controls, or moving actions into an overflow menu.
3. Primary actions and primary states are never omitted.
4. Do not hide conflicts with global clipping, shrinking all fonts, or shrinking touch targets.
5. Reduce font size only when the design explicitly calls for it.

## 3. Text truncation

- Truncated content must be fully available elsewhere: a detail screen, an expanded state, or a menu.
- Truncation must never lose errors or other key information.
- Prefer single-line truncation for tabs, visible selectors, buttons, and tags.
- Important information with no other home is shown in full.
- Implementation notes: CSS needs `min-width: 0` on flex children for ellipsis to work; Compose uses `maxLines` plus `overflow = TextOverflow.Ellipsis` and `Modifier.weight(1f)`; SwiftUI uses `lineLimit` with `layoutPriority`.

## 4. Titles

- Prefer showing page titles in full; move the action area to another line when needed.
- Prefer natural wrapping for card titles. If lines are capped, keep the full title viewable.

## 5. Icon-only controls

Reducing a control to an icon requires both:

- The icon clearly conveys its meaning, or the action is familiar.
- A label is available: a tooltip on hover devices, plus an accessible label everywhere.

Do not reduce an action that navigates to a separate screen to an icon if the label is what tells the user where it goes. Frequently used controls with a menu behind them (a model or mode picker) are good candidates.

## 6. Touch vs hover

1. Gate hover effects on capability, not width: CSS `@media (hover: hover)`. This queries the primary pointing device, so JavaScript hover handlers must also ignore touch events on mixed-input devices. In Compose use `collectIsHoveredAsState` only where pointers exist; SwiftUI `.onHover` is a no-op on touch.
2. A tap must not leave hover-only backgrounds, highlights, or revealed actions behind. Without hover, actions stay visible or reachable through an explicit control. Keyboard users can reach and reveal the same actions.
3. Keep selected, expanded, enabled, and pressed states, and focus indicators, independent of hover capability. Never clear focus to remove a hover effect.
4. Preserve focus across width changes when the control stays visible. Avoid remounting controls just to change layout. If the focused control is hidden or removed, move focus to a suitable remaining control without needlessly opening the soft keyboard.

## 7. Mobile tooltips

- Tooltips that only name an action or show a shortcut are omitted on touch; the tap performs the action.
- Tooltips that carry explanatory content need tap-to-show on touch, for example an info icon next to a description.

## 8. Mobile keyboard

Do not raise the soft keyboard automatically unless that is the explicit intent (no autofocus on page load, no `requestFocus()` on screen entry by default).

## 9. Input capability queries

- Use CSS media features for presentation: `(pointer: coarse)` for pointer accuracy, `(hover: none)` for no hover, width queries for layout breaks. They do not detect a physical keyboard. Never branch layout on a parsed user agent.
- Text fields take a 16px minimum font size under `(pointer: coarse)` so iOS Safari does not zoom on focus; fine pointers can keep compact sizes.
- Touch targets stay at least 48dp on Android and 44pt on iOS.

## Verify

Test at the minimum width and at least one wider width, in portrait and landscape where relevant, with long and wrapping content, large system font size, and a touch emulation or real device. Exercise tap, focus, and keyboard paths. Report what was and was not checked.
