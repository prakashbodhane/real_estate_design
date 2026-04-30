# PB Realty — Luxury Real Estate & Premium Properties

A single-page luxury real estate marketing website for **PB Realty**, featuring curated property listings, an interactive saved properties panel, lifestyle tabs, and a full dark/light theme toggle. Built entirely with pure HTML, CSS, and vanilla JavaScript — no frameworks or build tools.

---

## Author

**Prakash Bodhane**  

---

## Typography

| Role | Font | Weights |
|------|------|---------|
| Editorial headings, prices | Cormorant Garamond | 300, 400, 500, 600, 700 · italic variants |
| Body, UI, navigation | Inter | 300, 400, 500, 600, 700 |

Both fonts are loaded via Google Fonts.

---

## Color Palette

### Dark Theme (default)

| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#0A0A0B` | Page background |
| `--surface` | `#111113` | Cards, nav, footer |
| `--surface-2` | `#17171A` | Subtle inset panels |
| `--surface-3` | `#1E1E22` | Hover states |
| `--gold` | `#C6A96A` | Brand accent |
| `--gold-light` | `#DFC28A` | Prices, highlights |
| `--gold-dark` | `#A08650` | Pressed states |
| `--text` | `#F0EDE8` | Primary text |
| `--text-2` | `#A09C96` | Secondary text |
| `--text-3` | `#6B6762` | Muted / labels |

### Light Theme

| Token | Value |
|-------|-------|
| `--bg` | `#F7F5F1` |
| `--surface` | `#FFFFFF` |
| `--gold` | `#9E7B3A` |
| `--text` | `#1A1714` |

---

## Sections

1. **Announcement Bar** — dismissible top banner with SVG icon
2. **Navigation** — sticky, blur-on-scroll, hamburger for mobile, theme toggle, saved badge
3. **Hero** — full-viewport parallax zoom background, editorial heading, stat cards, trust badges
4. **Property Search Bar** — tabbed (Buy / Rent / New Developments / Commercial), pill-style inputs
5. **Property Types Grid** — mosaic 3-column category grid with hover overlays
6. **Marquee Strip** — infinite scrolling location names
7. **Featured Listings** — draggable card carousel with prev/next buttons + dot navigation, save-to-panel feature
8. **Why PB Realty** — editorial split image/text with numbered feature list
9. **Stats Bar** — gold full-width band with animated counters
10. **Lifestyle Tabs** — Residential / Investment / Commercial tabbed content with image
11. **Property Guides** — 3-column editorial resource cards
12. **Video Section** — parallax background with inline MP4 player (play/pause SVG toggle)
13. **Testimonials** — 3-column client review cards with SVG star ratings
14. **Newsletter CTA** — two-column sign-up section
15. **Footer** — 4-column layout with social SVG icons, legal links
16. **Saved Properties Panel** — slide-in overlay, persisted via localStorage, batch schedule viewings

---

## Key Features

- **Dark / Light theme** — toggled via SVG moon/sun button, persisted in `localStorage` (`pb-theme`)
- **Saved properties** — heart button on each card saves/removes listings; panel shows saved items; badge count animates in/out
- **Draggable carousel** — mouse drag + touch scroll on listings track, active dot synced on scroll
- **Scroll reveal** — `IntersectionObserver` fade-up/left/right animations
- **Responsive** — fully adaptive at 1100px, 900px, 768px, 500px breakpoints
- **All SVG icons** — no emoji or icon font dependencies; all icons are inline SVGs

---

## Tech Stack

- **Markup:** HTML5 (semantic sections, ARIA labels)
- **Styling:** CSS3 — custom properties, grid, flexbox, `clamp()`, `backdrop-filter`
- **Scripting:** Vanilla JavaScript (ES6+) — no dependencies
- **Fonts:** Google Fonts (Cormorant Garamond, Inter)
- **Images:** Unsplash CDN
- **Video:** Local MP4

---

## Video Asset

Place the property showcase video at:

```
Sample_2/Assets/video/sample_video.mp4
```

---

## Theme Persistence

The selected theme is saved to `localStorage` under the key `pb-theme` and applied before first paint to avoid flash of unstyled content.

---

© 2026 PB Realty. All rights reserved.
