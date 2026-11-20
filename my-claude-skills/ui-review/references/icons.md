# Icons

Review icons in the affected screen, at the size and state where they are used. Style (outline vs filled, color, weight) comes from the project's design system; this file covers consistency, balance, and clarity.

## Reuse before drawing

Search the project's icon set and comparable screens for the meaning you need and its supported variants. Reuse the shared component or resource instead of copying its path data or creating a near-duplicate. Size, color, and placement mismatches belong to the variant or the consumer's layout, not to a new drawing.

Draw a new icon only when nothing existing expresses the meaning or a distinct design is requested. Say which alternatives you considered and what they fail to express. Do not redraw a shared glyph to fix one consumer.

## Consistency with peers

- Match peers in contour, line endings, joins, weight, internal whitespace, and complexity. Avoid decorative or illustration-like detail inside a functional icon set.
- Default to icons that take their color from the surrounding foreground (`currentColor`, Compose `LocalContentColor`/`tint`, SwiftUI `foregroundStyle`) rather than baked-in colors. Intentional fills, status dots, and brand artwork keep their own colors.
- Balance structure and whitespace without requiring symmetry. Avoid accidental tilt or a top-heavy silhouette. Preserve meaningful direction.
- Avoid accidental tangencies, dark knots, and gaps that disappear at actual size.

## Optical size and clarity

- Compare at the owning control's actual size, weight, and label. Do not normalize by ink area or by filling every view box: open silhouettes may need more extent than dense fills, and chevrons, handles, and dots keep their supporting role.
- Changing a shared glyph or view box affects every consumer at its own size. Inspect both compact menus and larger icon-only buttons; a clearer small chevron can be oversized in a floating button.
- If an icon looks soft, check in order: layout size and ancestor transforms, view box vs drawing bounds, stroke vs filled contour, device-pixel placement, then color and opacity. Straight strokes should land on whole device pixels where layout allows; keep antialiasing on curves and diagonals.
- Check at the real density: 1x and 2x/3x on web, mdpi through xxxhdpi on Android, @1x to @3x on iOS, when scaling or placement changes.

## Placement and use

- Distinguish the touch target, the visible button base, the icon slot, and the painted glyph. Equal targets or equal icon dimensions do not give equal optical size; compare silhouette, stroke, whitespace, and center next to the label.
- Fix containers and unintended overrides first. Correct shared artwork only when the imbalance follows it across uses.
- An icon and the text for one action, value, or input prompt share foreground color, effective opacity, and state changes. This includes value chevrons and search placeholders. Check computed color and ancestor alpha in every theme. Status, warning, and brand roles keep semantic colors.
- Do not normalize logos, status dots, or decorative illustrations to toolbar icons.
- Navigation tabs need a meaningful icon each.

## Icon-only controls

- Provide an accessible label (`contentDescription` on Android, `accessibilityLabel` on iOS, `aria-label` in HTML). Keep a visible focus state.
- Add a tooltip for unclear icon-only actions on pointer devices; use a longer-press hint or label on touch where meaning is not obvious. Prefer the platform's tooltip over ad-hoc `title` attributes.
- Keep hit targets at least 48dp / 44pt even if the glyph is smaller.

## Verification

For reuse or placement changes, inspect the affected control at actual size and in relevant states; no fixed matrix is needed. For new or changed artwork, compare affected sizes and weights with peers, and check both themes if color or optical weight is affected. Judge recognition, clipping, center, gaps, and neighboring text at actual size; enlarged views only diagnose pixels.

After a set-wide change, trace the affected families and consumers, including unchanged artwork whose rendering can change. Record unrelated duplicate icons separately instead of expanding the task.
