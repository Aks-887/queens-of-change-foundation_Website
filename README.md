# Queens Of Change Foundation — 3D Landing Page

A lightweight, single-page website for **Queens Of Change Foundation** with subtle 3D hover/scroll motion, scroll reveal animations, a theme toggle, and a small “volunteer click” demo interaction.

> Built with plain **HTML + CSS** (including two style sheets) and a bit of inline JavaScript.

---

## Features

- **Single-page layout** with clear sections:
  - Hero (tagline, primary CTA, supporting actions)
  - About
  - Impact
  - Get involved
- **Theme toggle** (dark/light) saved to `localStorage`.
- **Scroll progress bar** at the top of the page.
- **Scroll reveal** using `IntersectionObserver` (`data-reveal` attributes).
- **3D enhancements**:
  - Mouse-driven “camera” transform
  - Hover tilt effect on elements marked with `data-tilt`
- **Reduced motion support** via `prefers-reduced-motion`.
- **Accessibility basics**:
  - Skip link
  - Semantic landmarks (`header`, `main`, `footer`)

---

## File Structure

- `index.html`
  - Markup for the full landing page
  - Inline JavaScript for interactions (theme toggle, reveal, progress, 3D)
  - Inline `<style>` for some 3D/reveal foundations
- `styles.css`
  - Main design system + layout + components
- `style-3d.css`
  - Additional 3D-specific CSS enhancements
---

## How to Run

1. Open `index.html` in any modern browser.
2. No build step or dependencies are required.

---

## Interaction Details

### Theme Toggle
- Button id: `themeToggle`
- Persists under key: `qocf-theme`

### Volunteer Click (Demo)
- Button id: `volunteerBtn`
- Counter id: `counter`
- Toast/message id: `toastMsg`

### 3D Effects
- Hover tilt:
  - Elements use `data-tilt` and optionally `data-tilt-z`
- Scroll/mouse camera:
  - Uses `#scene` and `#cameraLayer` transforms

### Reduced Motion
When the user prefers reduced motion:
- Scroll progress is hidden
- Reveal animations are applied immediately
- 3D transitions/tilts are disabled

---

## Customization

- **Change brand text**: edit `.brand-name` and `.brand-sub` in `index.html`.
- **Update hero CTA**: update links/buttons with ids like `primaryAction`.
- **Edit section content**: modify each `section` by its `id` (`about`, `impact`, `get-involved`).
- **Replace the hero image**:
  - Update the `img src` and `alt` in the hero media card.

---

## Notes

- Inline scripts are currently included in `index.html`.
- Some 3D-related foundation styles are duplicated between `index.html` and `style-3d.css`.


