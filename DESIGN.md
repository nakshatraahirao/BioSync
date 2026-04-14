# BioSync Design System

## Typography
- **Headline Font:** Manrope
- **Body Font:** Inter
- **Label Font:** Inter

## Color Palette

### Base
- **Background:** `#10141a`
- **Surface:** `#10141a`
- **On Background:** `#dfe2eb`
- **On Surface:** `#dfe2eb`
- **Surface Variant:** `#31353c`
- **On Surface Variant:** `#bac9cc`

### Primary
- **Primary:** `#c3f5ff`
- **On Primary:** `#00363d`
- **Primary Container:** `#00e5ff`
- **On Primary Container:** `#00626e`

### Secondary
- **Secondary:** `#b0c6ff`
- **On Secondary:** `#002d6f`
- **Secondary Container:** `#06449e`
- **On Secondary Container:** `#9ab7ff`

### Tertiary
- **Tertiary:** `#ffeac0`
- **On Tertiary:** `#3e2e00`
- **Tertiary Container:** `#fec931`
- **On Tertiary Container:** `#6f5500`

### Error
- **Error:** `#ffb4ab`
- **On Error:** `#690005`
- **Error Container:** `#93000a`
- **On Error Container:** `#ffdad6`

### Borders / Outlines
- **Outline:** `#849396`
- **Outline Variant:** `#3b494c`

---

# Design System Strategy: The Celestial Architect

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Celestial Architect."** 

We are moving away from the "flat, boxed-in" web. This system treats the user interface not as a screen of pixels, but as a vast, digital cosmos where health data floats with weightless precision. The "Antigravity" aesthetic is achieved through intentional asymmetry—placing elements like the 'Habit Orb' off-center to create dynamic tension—and overlapping layers that suggest infinite depth. We aren't just tracking habits; we are architecting a high-end, futuristic sanctuary for the user’s biological potential.

## 2. Colors: The Midnight Spectrum
The palette is rooted in the depth of space, utilizing the `surface` tokens to create a void where neon accents can "breathe" and glow.

### The "No-Line" Rule
**Standard 1px borders are strictly prohibited.** To define boundaries, use tonal shifts between `surface_container` tiers. A card should never have a stroke to separate it from the background; it should exist because its `surface_container_low` fill is slightly lighter than the `surface` background.

### Surface Hierarchy & Nesting
Depth is built through "Stacking Tiers." 
*   **Level 0 (The Void):** `surface` (#10141a) — The base of the entire application.
*   **Level 1 (The Horizon):** `surface_container_low` — Used for large structural sections.
*   **Level 2 (The Floating Object):** `surface_container_high` — Used for primary interactive cards.
*   **Level 3 (The Focus):** `surface_bright` — Used for active states or highlighted content.

### The "Glass & Gradient" Rule
To achieve the premium glassmorphism requested, use `on_surface` at 5%–12% opacity combined with a `backdrop-filter: blur(20px)`. 
*   **Signature Textures:** Main CTAs should use a linear gradient from `primary` (#c3f5ff) to `primary_container` (#00e5ff) at a 135-degree angle. This creates a "liquid light" effect that flat colors cannot replicate.

## 3. Typography: Editorial Authority
The type system pairs the geometric precision of **Manrope** for high-impact displays with the functional clarity of **Inter** for data-heavy habit tracking.

*   **Display & Headline (Manrope):** Large, airy, and authoritative. Use `display-lg` for daily milestones. The wide character breath of Manrope communicates a "premium-tech" feel.
*   **Title & Body (Inter):** Tight, legible, and technical. Use `title-md` for habit names and `body-md` for descriptions. 
*   **Hierarchy Note:** Always lead with more whitespace than you think is necessary. The "Antigravity" look relies on content having enough room to "float" without colliding.

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are too "heavy" for a weightless aesthetic. We use **Ambient Glows** instead.

*   **The Layering Principle:** Place a `surface_container_lowest` card inside a `surface_container_high` section to create a "sunken" utility look, or reverse it for a "lifted" feel.
*   **Ambient Shadows:** If an element must float (like a modal), use a shadow with a 40px–60px blur, 0px offset, and 6% opacity of the `surface_tint` (#00daf3). This makes the shadow look like emitted light rather than a dark stain.
*   **The "Ghost Border" Fallback:** If a container lacks contrast on a specific background, use a 1px stroke of `outline_variant` at **15% opacity**. It should be felt, not seen.

## 5. Components

### The Habit Orb (Signature Element)
The centerpiece of the UI. It uses a radial gradient of `primary` and `secondary`, with an outer glow (`drop-shadow`) using the `primary_fixed_dim` color. It should pulse slightly using the 0.3s ease transition.

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary_container`), `on_primary` text, `xl` (1.5rem) roundedness.
*   **Secondary:** Glass-style. `surface_variant` at 10% opacity, backdrop blur 12px, `primary` text.
*   **Tertiary:** No background. `primary` text with an `on_surface_variant` icon.

### Cards & Lists
*   **The Rule of Zero Dividers:** Never use a horizontal line to separate list items. Use 16px of vertical padding (`spacing-2`) and a subtle background shift to `surface_container_low` on hover to indicate row selection.
*   **Glass Cards:** Use `xl` roundedness. Content inside should be inset by `spacing-3` (24px) to maintain the "high-end editorial" feel.

### Input Fields
*   **Style:** Minimalist under-lines or "sunken" containers (`surface_container_lowest`). 
*   **Focus State:** The label shifts to `primary` and the container gains a 1px "Ghost Border" at 40% opacity.

## 6. Do’s and Don’ts

### Do:
*   **DO** use asymmetric layouts. If a card is on the left, let the right side have open "breathing room."
*   **DO** use `backdrop-filter: blur` on all floating navigation elements.
*   **DO** use the `tertiary` (#ffeac0) color for "Warm" habit alerts (e.g., sunset reminders, hydration).

### Don’t:
*   **DON'T** use pure black (#000000). Always use `surface` (#10141a) to maintain the midnight navy depth.
*   **DON'T** use 90-degree sharp corners. Everything must have a minimum of `md` (0.75rem) roundedness to feel organic and futuristic.
*   **DON'T** clutter the UI. If an element isn't vital, remove it. The "Antigravity" look fails if the screen feels "heavy."
