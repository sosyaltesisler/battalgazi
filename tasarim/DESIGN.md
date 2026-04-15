# Design System Strategy: The Civic Architect

## 1. Overview & Creative North Star
The "Civic Architect" is the creative North Star for this design system. It moves away from the typical, cluttered "government portal" aesthetic and moves toward a high-end, editorial experience that feels both authoritative and approachable.

Instead of a rigid, boxed-in layout, we embrace **Structured Fluidity**. We use intentional asymmetry—such as offset headers and staggered grid placements—to break the "template" feel. By utilizing high-contrast typography scales and generous white space, we transform the Battalgazi Municipality’s digital presence into a series of curated, physical layers. The goal is to make the user feel as though they are navigating a premium architectural space rather than a database.

---

## 2. Colors & Tonal Depth
This system relies on the interplay of blues and neutral surfaces to convey reliability without the weight of traditional corporate design.

### The "No-Line" Rule
**Prohibit 1px solid borders for sectioning.** Boundaries must be defined solely through background color shifts. A `surface-container-low` section sitting on a `surface` background is sufficient to define a region. This creates a modern, "seamless" interface that feels sophisticated and expensive.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the surface tiers to create "nested" depth:
- **Level 0 (Base):** `surface` (#f9f9ff)
- **Level 1 (Sub-sections):** `surface-container-low` (#f3f3fa)
- **Level 2 (Active Cards):** `surface-container-lowest` (#ffffff)
- **Level 3 (Interactive Overlays):** `surface-container-high` (#e7e8ef)

### The "Glass & Gradient" Rule
To add "soul" to the municipal portal, avoid flat primary colors for large areas. 
- **CTAs & Hero Sections:** Use a subtle linear gradient transitioning from `primary` (#00346f) to `primary-container` (#004a99) at a 135-degree angle.
- **Glassmorphism:** For floating navigation or modal headers, use a semi-transparent `surface` color with a `backdrop-filter: blur(12px)`. This allows the corporate blue accents to bleed through softly, preventing the UI from feeling "pasted on."

---

## 3. Typography: Editorial Authority
We utilize a dual-font strategy to balance character with readability.

*   **Display & Headlines (Manrope):** Chosen for its geometric precision and modern "tech-humanist" feel. Use `display-lg` for hero statements to command attention.
*   **Body & Labels (Inter):** The gold standard for legibility. Its neutral tone ensures that complex municipal data remains accessible and clear.

**Hierarchy as Brand:** Use `headline-sm` in `primary` color for section titles to anchor the eye, while keeping `body-md` in `on-surface-variant` to reduce visual noise in long-form content.

---

## 4. Elevation & Depth
We reject the heavy, "muddy" shadows of the early web. Our depth is achieved through **Tonal Layering**.

*   **The Layering Principle:** Place a `surface-container-lowest` card on top of a `surface-container-low` background. This creates a soft, natural "lift" that mimics fine stationery.
*   **Ambient Shadows:** When a float is required (e.g., a dropdown), use an extra-diffused shadow: `box-shadow: 0 12px 32px -4px rgba(25, 28, 33, 0.06)`. The shadow color should be a tint of `on-surface`, never pure black.
*   **The Ghost Border:** If a border is required for accessibility, use `outline-variant` at **15% opacity**. It should be a suggestion of a boundary, not a hard stop.
*   **Corner Radii:** Follow the scale strictly. Use `xl` (0.75rem) for main cards to soften the corporate image, and `sm` (0.125rem) for interactive elements like checkboxes to maintain a sense of precision.

---

## 5. Components

### Buttons & Interaction
*   **Primary:** A gradient-filled container (`primary` to `primary-container`) with `on-primary` text. Radius: `md`.
*   **Secondary:** No fill. A "Ghost Border" using `outline`. On hover, transition to `surface-container-high`.
*   **Sleek Slider:** The track should use `surface-container-highest`. The active progress bar uses `primary`. The "thumb" should be a `surface-container-lowest` circle with a subtle `primary` glow.

### Responsive Cards & Lists
*   **The Forbidden Divider:** Never use horizontal lines to separate list items. Use vertical white space from the spacing scale or alternating backgrounds of `surface` and `surface-container-low`.
*   **The "Social Facility" Card:** Use a `surface-container-lowest` background with a `lg` radius. The image should have no border, but a slight inner-glow (inset shadow) to make it feel embedded.

### Modern Forms & Tables
*   **Inputs:** Use a "filled" style with `surface-container-high`. On focus, the bottom border animates to `primary` with a 2px thickness. No four-sided borders.
*   **Accessible Tables:** Use `surface-container-low` for header rows. Cell text should be `body-md`. Avoid vertical borders; use subtle `on-surface-variant` at 5% opacity for horizontal row separators only.

### Additional Signature Component: The "Facility Quick-Toggle"
A bespoke segmented control (using `chips` logic) that allows users to toggle between different social facilities (e.g., "Cafes," "Sports," "Parks"). The active state should use a `primary-container` background with a subtle "Glass" blur effect.

---

## 6. Do's and Don'ts

### Do
*   **Do** use asymmetrical margins (e.g., more padding on the left of a header than the right) to create an editorial, high-end feel.
*   **Do** prioritize the `surface` tokens over white (#ffffff) to reduce eye strain and feel more "premium."
*   **Do** use `primary-fixed-dim` for subtle accent backgrounds behind icons to provide a soft "pop."

### Don'ts
*   **Don't** use 100% opaque borders. They clutter the UI and feel dated.
*   **Don't** use high-contrast drop shadows. They break the "Glass & Paper" metaphor of the system.
*   **Don't** mix the typography roles. `Manrope` is for headers; `Inter` is for data. Mixing them creates a "template" look.
*   **Don't** use pure black (#000000) for text. Always use `on-surface` (#191c21) to maintain tonal harmony.