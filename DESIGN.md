# Design System Strategy: The Neon Monolith

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Intelligent Void."** 

Unlike traditional productivity apps that feel like digital filing cabinets, this system is designed to feel like an expansive, high-tech command center. We are moving away from the "boxy" constraints of the early web. Instead, we use intentional asymmetry, expansive negative space, and "light-source" UI to simulate a futuristic OS. 

By utilizing deep `surface` tones punctuated by high-energy `primary` (Cyan) and `secondary` (Electric Purple) accents, the interface doesn't just display data—it radiates intelligence. We break the template look by treating the chat interface as a cinematic stream of consciousness rather than a series of rigid boxes.

## 2. Colors & Surface Philosophy

### The "No-Line" Rule
Standard 1px borders are strictly prohibited for sectioning. Structural definition must be achieved through **Tonal Shifting**. 
*   A sidebar using `surface-container-low` sits directly against a `surface` background. 
*   The transition is the boundary. This creates a seamless, "milled-from-one-block" aesthetic that feels premium and custom.

### Surface Hierarchy & Nesting
Depth is built through a "Subtractive Layering" model.
*   **Base Layer:** `surface` (#0b0e14) — The infinite void.
*   **Secondary Content:** `surface-container-low` (#10131a) — Used for inactive sidebars or background groupings.
*   **Active Elements:** `surface-container-high` (#1c2028) — Used for the main chat input area or active cards.
*   **Floating Interstitials:** `surface-container-highest` (#22262f) — For modals and popovers.

### The "Glass & Gradient" Rule
To evoke a high-tech "HUD" (Heads-Up Display) feel, use **Glassmorphism** for floating toolbars and image overlays.
*   **Recipe:** `surface-variant` at 60% opacity + 20px Backdrop Blur.
*   **Signature Textures:** Use a subtle linear gradient for primary actions: `primary` (#8ff5ff) to `primary-dim` (#00deec) at a 135-degree angle. This gives buttons a "lit" appearance rather than a flat fill.

## 3. Typography: Editorial Tech
We pair the utilitarian precision of **Inter** with the architectural character of **Space Grotesk**.

*   **Display & Headlines (Space Grotesk):** Use `display-lg` and `headline-md` for high-impact moments, like initial AI greetings or "New Chat" headers. The geometric quirks of Space Grotesk signal a "designed" experience.
*   **Body & Labels (Inter):** All chat bubbles and system logs use `body-md`. Inter’s high x-height ensures readability during long-form AI explanations.
*   **The Power Scale:** Use `label-sm` in all-caps with 0.05em tracking for technical metadata (e.g., "TOKENS: 450" or "MODEL: GPT-4") to mimic high-end hardware interfaces.

## 4. Elevation & Depth

### The Layering Principle
Avoid drop shadows on nested components. If a card lives inside a section, simply move from `surface-container-low` to `surface-container-lowest`. This "recessed" look feels more integrated than a "popped" look.

### Ambient Shadows
For floating elements like "Scroll to Bottom" buttons, use an **Ambient Glow** instead of a shadow.
*   **Shadow Spec:** 0px 8px 32px 0px.
*   **Color:** `primary` (#8ff5ff) at 8% opacity. This makes the element appear to be emitting light onto the surface below.

### The "Ghost Border" Fallback
Where separation is critical for accessibility, use the **Ghost Border**:
*   `outline-variant` (#45484f) at 15% opacity. It should be felt, not seen.

## 5. Components

### The Intelligence Stream (Chat Interface)
*   **User Bubbles:** `surface-container-highest` with `xl` (1.5rem) roundedness. Align to the right with a slightly asymmetrical bottom-right corner (`sm` radius) to point toward the user.
*   **AI Responses:** No bubble. Text sits directly on the `surface`. This distinguishes the "System" as the environment itself, while the "User" is a guest within it.
*   **Code Blocks:** Use `surface-container-lowest` (#000000) with a `md` radius. Syntax highlighting should prioritize `tertiary` (Cyan) and `secondary` (Purple) to maintain brand harmony.

### Intuitive Toolbars (File Uploads)
*   **The Glass Rail:** A floating bottom bar using the Glassmorphism recipe. 
*   **File Chips:** Use `secondary-container` with `on-secondary-container` text. When a PDF is uploaded, the chip should have a subtle pulse animation using `secondary` to indicate "processing."

### Image Generation Gallery
*   **Asymmetric Grid:** Avoid a standard square grid. Use a masonry layout where featured AI images span 2 columns.
*   **Hover State:** On hover, a `surface-bright` overlay appears with 40% opacity, revealing "Edit" and "Download" icons in `primary`.

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary-dim`). `full` roundedness. No border.
*   **Secondary:** Ghost style. `outline` at 20% opacity with `on-surface` text.
*   **Tertiary:** Text only using `primary` color, `label-md` uppercase.

## 6. Do’s and Don’ts

### Do
*   **DO** use `spacing-8` (2rem) as your standard "breathing room" between major UI sections.
*   **DO** use `secondary` (Electric Purple) exclusively for "Magical" moments—like when the AI is generating an image or finishing a complex task.
*   **DO** use `surface-container-highest` for hover states on list items.

### Don't
*   **DON'T** use pure white (#FFFFFF). Always use `on-surface` (#ecedf6) to reduce eye strain in dark mode.
*   **DON'T** use dividers. If two items need separation, use a `spacing-4` gap or a subtle shift in surface tone.
*   **DON'T** use standard "Blue" for links. Use `tertiary` (#79dbff) to maintain the "High-Tech Cyan" palette.

---
*Document Version: 1.0.0 | High-End Editorial AI Framework*