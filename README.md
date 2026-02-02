# Cursor-inspired Dev Tool Landing Page (HTML + CSS)

Desktop-first landing page recreation inspired by the Cursor website.

## Goal
**Visual and structural accuracy** (not creativity or interactivity).

## Constraints followed
- **Only HTML + CSS**
- **No JavaScript**
- **No animations / fancy effects**
- **Desktop-only** (no responsiveness required)

## Sections created
1. Top Navigation Bar (logo, nav links, primary CTA)
2. Hero (headline, description, CTA, large product “screenshot”)
3. Trusted By / Logos (company logo row)
4. Feature Sections (3 blocks, alternating two-column layout)
5. Feature Cards (grid of cards)
6. Testimonials (quote cards with name + role)
7. Use Cases / Stories (cards with image + short text)
8. Changelog / Updates (list with dates)
9. Team / About (large image + description + CTA)
10. Final CTA (big heading + **single** button)
11. Footer (multi-column links + company info)

## Fonts
- **Inter** (UI text)
- **JetBrains Mono** (code-style blocks)

Loaded via Google Fonts in `index.html`.

## Colors (design tokens)
Defined in `style.css` under `:root`:
- **Background**: `--bg` `#0f111a`, `--bg-2` `#141622`
- **Surfaces**: `--surface` `#171824`, `--surface-2` `#1b1d2a`
- **Text**: `--text` (near-white), `--muted` / `--muted-2`
- **Borders**: `--border` / `--border-2` (low-opacity white)
- **Accent**: `--accent` `#fd971f` (orange), `--accent-2` `#ff3b30` (red)
- **Status**: `--ok` `#a6e22e`, `--info` `#66d9ef`

## Images / icons
- UI “screenshot” blocks are mostly **HTML/CSS-built** (keeps the project simple and self-contained).
- A few **public Cursor marketing assets** are used (logos/avatars/wallpaper) to get closer visual accuracy.

## Screenshots
- Hero:

![Hero](screenshots/hero.png)

## Run locally
- Open `index.html` in a browser, or serve the folder with any static server.


# Cursor-inspired-Dev-Tool-Landing-Page
