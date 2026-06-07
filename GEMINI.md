# GEMINI.md

This project is a single-page Hebrew (RTL) landing page for a Non-Violent Communication (NVC) workshop taught by Sharon Carmel.

## Project Overview

*   **Goal:** Inform and register participants for an 8-session NVC foundations course in Pardes Hanna.
*   **Technologies:** HTML5, CSS3 (Modern features like custom properties and `clamp()`), Vanilla JavaScript.
*   **Architecture:** A single self-contained `index.html` file containing all structural markup, styling, and client-side logic. No build tools, frameworks, or package managers are used.

## Building and Running

*   **Development:** Open `index.html` directly in any modern web browser.
*   **Local Server:** For testing features that require a server (though not strictly necessary here), run `python -m http.server` or a similar static server in the root directory.
*   **No Build Step:** There is no compilation or bundling process. Changes made to `index.html` or assets are immediately reflected upon refresh.

## Key Files

*   **`index.html`:** The core of the project. Contains the layout, inline CSS (within `<style>` tags), and JS for animations.
*   **`CLAUDE.md`:** Contains specific guidance for AI agents, including design system details and section breakdowns.
*   **`changes.txt`:** Holds user feedback and pending/recent copy and design adjustments (Hebrew).
*   **`gveretlevinalefalefalef-regular.ttf`:** Local handwriting font file used for stylistic emphasis.
*   **`images/`:** Contains responsive background images (desktop and mobile versions).

## Development Conventions

*   **Hebrew First (RTL):** The project uses `lang="he" dir="rtl"`. Always ensure RTL compatibility for any new components. English/LTR terms should be wrapped in `<span dir="ltr">`.
*   **Typography:** Primary font is Rubik (Google Fonts). The local "Gveret Levin" font is used for personal/handwritten notes.
*   **Color Palette:**
    *   **Backgrounds:** Soft creams and beiges (`--color-cream`, `--color-beige`).
    *   **Accents:** Peach and Teal tones (`--color-peach`, `--color-teal`).
*   **Responsive Design:** Mobile-first approach using CSS variables and fluid typography (`clamp()`). Breakpoints are defined at 768px (mobile to tablet) and 1024px (tablet to desktop).
*   **Animations:** Managed by `IntersectionObserver` in JavaScript to trigger `.fade-up` and staggered entry animations for sections and list items.
*   **Accessibility:** Prioritize semantic HTML, focus states, and support for `prefers-reduced-motion`.

## External Assets & Links

*   **WhatsApp Integration:** A floating Action Button (FAB) and links throughout the site point to a WhatsApp contact (`wa.me/972546738619`).
*   **External Assets:** Some instructor photos and logos are stored in the root directory (e.g., `שרון כרמל.png`, `logo-transparent.png`).
