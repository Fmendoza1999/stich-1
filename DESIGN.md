# Design System Strategy: The Smithfield Editorial

## 1. Overview & Creative North Star
**Creative North Star: "The Urban Alchemist"**

This design system rejects the clichéd "rustic cafe" aesthetic in favor of a high-end, editorial experience tailored for the modern Dublin professional. Inspired by the industrial heritage and contemporary revival of Smithfield, the system balances the raw precision of slate and espresso with the indulgent warmth of pastry gold. 

To move beyond a "template" look, we utilize **Intentional Asymmetry**. Layouts should feel like a premium lifestyle magazine: large, offset typography, overlapping image containers that break the grid, and a sophisticated use of negative space. We are not just selling coffee; we are curate a moment of urban pause.

---

## 2. Colors: Tonal Depth & The "No-Line" Rule
The palette is a transition from the deep, grounded tones of a perfect pour to the airy lightness of a modern workspace.

*   **Primary (Espresso):** `#25160e` (Primary) and `#3c2a21` (Container). Use these for high-impact moments and core brand identity.
*   **Secondary (Pastry Gold):** `#7d562d` and `#ffca98`. These are your "glow" moments—use them for CTAs and highlights to evoke warmth.
*   **Tertiary (Slate):** `#0e1a2a` and `#232e40`. Provides the "urban" anchor, ideal for navigation and footer elements.

### The "No-Line" Rule
**Explicit Instruction:** 1px solid borders are prohibited for sectioning. Boundaries must be defined solely through background color shifts.
*   Instead of a line, place a `surface_container_low` section directly against a `surface` background.
*   Use `surface_container_highest` for floating navigation bars to create a tactile distinction without a stroke.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper.
*   **Base:** `surface` (#f9f9f9).
*   **Elevated Card:** `surface_container_lowest` (#ffffff).
*   **Nested Detail:** If a card contains a "Special Offer," use a `surface_container` (#eeeeee) background within that card to create internal hierarchy.

### The "Glass & Gradient" Rule
To add visual "soul," use subtle linear gradients for Hero sections: `primary` (#25160e) transitioning to `primary_container` (#3c2a21) at a 135-degree angle. For floating overlays, apply a `backdrop-blur` of 12px to a semi-transparent `surface_container_low` to achieve a high-end "frosted glass" effect.

---

## 3. Typography: Editorial Authority
The type system pairs the intellectual weight of a serif with the functional clarity of a modern sans-serif.

*   **Display & Headlines (Noto Serif):** These are the "Voice." Use `display-lg` (3.5rem) with tight letter-spacing for hero statements. Don't be afraid to let a headline bleed off the edge of a container or overlap an image.
*   **Body & Titles (Manrope):** These are the "Function." Use `body-lg` (1rem) for descriptions. Manrope’s geometric nature provides the "urban professional" feel—clean, efficient, and legible.
*   **Labeling:** `label-md` (0.75rem) in `on_surface_variant` (#4f4540) should be used for metadata like "Brew Time" or "Origin."

---

## 4. Elevation & Depth: Tonal Layering
We do not use shadows to create "pop"; we use them to create "atmosphere."

*   **The Layering Principle:** Depth is achieved by stacking. A `surface_container_lowest` card sitting on a `surface_container_low` background creates a natural, soft lift.
*   **Ambient Shadows:** If an element must float (like a "Cart" FAB), use a shadow with a 32px blur, 0% spread, and 6% opacity, tinted with the `primary` color (#25160e). This mimics natural light filtered through a window.
*   **The "Ghost Border" Fallback:** If accessibility requires a container definition, use `outline_variant` (#d3c3bd) at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** Background: `primary` (#25160e) | Text: `on_primary` (#ffffff). Radius: `md` (0.375rem). No border.
*   **Secondary:** Background: `secondary_container` (#ffca98) | Text: `on_secondary_container` (#7a532a). Use for "Add to Order."
*   **Tertiary:** Text only in `primary`. Use for "View Details."

### Cards & Lists
*   **The "No-Divider" Rule:** Forbid horizontal lines. Separate list items using `8` (2rem) of vertical whitespace. 
*   **Product Cards:** Use `surface_container_low` (#f3f3f3) as the card base. Images should have a `xl` (0.75rem) corner radius to feel soft and premium.

### Input Fields
*   **Styling:** Use a "filled" style with `surface_container_high` (#e8e8e8) and a bottom-only "Ghost Border" (20% opacity `outline`). This feels more bespoke than a fully boxed input.

### Signature Component: The "Bean Origin" Chip
*   A selection chip using `tertiary_fixed` (#d8e3fa) background with `on_tertiary_fixed` (#111c2c) text. Use these to tag coffee regions (Ethiopia, Brazil) to give the UI a specialized, curated feel.

---

## 6. Do's and Don'ts

### Do
*   **DO** use whitespace as a functional element. Allow headlines to breathe with `16` (4rem) or `20` (5rem) spacing.
*   **DO** use high-quality, high-contrast photography of Smithfield’s architecture mixed with close-up macro shots of espresso texture.
*   **DO** employ asymmetrical image placements (e.g., an image 10% offset from its background container).

### Don'ts
*   **DON'T** use pure black (#000000). Always use `primary` (#25160e) or `tertiary` (#0e1a2a) for dark tones.
*   **DON'T** use 1px solid borders to separate content. Use color shifts.
*   **DON'T** use "Standard" Material Design shadows. They are too aggressive for this sophisticated, editorial aesthetic.
*   **DON'T** center-align everything. Modern editorial design relies on strong left-aligned anchors and intentional "white space" on the right.