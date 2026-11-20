---
name: x0s-design-system
description: Nikhil's personal design language (x0s / CitrusOS): AMOLED black, Space Grotesk and Space Mono, glass surfaces, restrained accents. Use when building or restyling any UI, page, app screen, or component for his projects, or to give a friend the same look.
---

# x0s Design System

Minimal, AMOLED-first, premium and calm. Edit the tokens below to make it yours; every other skill that touches visuals defers to this one for colors and type.

## Principles

- Pure black canvas. Depth comes from thin borders and blur, not from color.
- One accent at a time, used sparingly. Content is white or muted gray.
- Calm motion: springs that settle, nothing bouncy or flashy unless the project is explicitly animation-heavy.
- Fewer elements, more space. If two things say the same thing, remove one.

## Typography

- Primary: Space Grotesk (UI text, headings, buttons).
- Secondary: Space Mono (numbers, codes, handles, metadata, terminal-style text).
- Android/Compose projects use the same families (`SpaceGrotesk`, `CitrusMono`).
- Headings bold and tight; body regular; muted text at `#666`.
- Brand wordmark in the top bar: centered, about 1.38rem, bold.

## Web tokens (XOS)

| Token | Value |
| --- | --- |
| Background | `#000` |
| Card | `#0a0a0a` |
| Border | `#1a1a1a` |
| Muted text | `#666` |
| Accent | `#007aff` |

- Top bar: `rgba(0,0,0,.55)` with `backdrop-filter: blur(20px)`.
- Nav: `rgba(0,0,0,.75)` with `blur(24px)`.
- Glass card: `rgba(255,255,255,.045)`, `blur(36px)`, `border-radius: 28px`, spring-in with `cubic-bezier(.32,.72,0,1)`.
- Primary button: white pill, `border-radius: 30px`, black text.
- Accent button: `#007aff`, `border-radius: 14px`.
- Avatars: square with `border-radius: 10px`. Media: 3:4 ratio.
- Gold verified badge: certificate + check icon with shimmer and a slow pulse.

## Android (CitrusOS) tokens

- Palette names: `CitrusBlack`, `CitrusWhite`, `CitrusGray300/500/700`, `CitrusSurfaceRaised`, `CitrusMono`.
- Screens use the split-pane `DeviceFrame` pattern: upper and lower panes.
- Maps and utility screens: black, `CitrusGray700`, `CitrusSurfaceRaised` only.
- Glass (browser) uses a custom `AppColors` token set with spring tab-switcher animations.

## Per-project variants

- Proton X welcome page: pure AMOLED black, X (Twitter) plus Nothing style, white accent, Apple-standard green only as a tiny accent, no blue, no colorful glass.
- Anush Decodes and The Yarn Basket: bold, blobby, animation-heavy, scroll-driven. These intentionally break the calm rule.

## Patterns he reuses

- Static hosting on GitHub Pages, `localStorage` for persistence, a Telegram bot as a lightweight backend.
- Single-file `index.html` (HTML, CSS, JS together) when he asks for one.

## How to apply

1. Start from the tokens, not from a library default. Do not introduce new colors without asking.
2. Verify rendered output before handing over (see the `ui-review` and `responsive-ui` skills).
3. If a project has its own variant above, that wins over the base tokens.
