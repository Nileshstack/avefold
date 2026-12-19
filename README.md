# Nilesh Srivastava — Developer Profile

A responsive, single-page developer profile built in one self-contained HTML file. It introduces Nilesh, highlights technical skills and featured projects, and provides contact links.

## Website deployed using GitHub Pages.

## Features

- Responsive two-column desktop layout and stacked mobile layout
- Light and dark themes with saved preferences
- Animated role text, availability indicator and highlight counters
- Featured projects with live demo and GitHub links
- Copy Email button with feedback and a fallback
- Keyboard shortcut **T** to switch themes
- Visible keyboard focus, accessible labels and reduced-motion support

## Technologies

- HTML5
- CSS with custom properties, responsive media queries and animations
- Vanilla JavaScript
- Inline SVG icons

No libraries, build tools or installation are required.

## Run locally

Open `index.html` in a browser by double-clicking it. You can also serve the folder with a local HTTP server, for example by running `python -m http.server 8000` from the project folder and opening [http://localhost:8000](http://localhost:8000).

## Light and dark mode

CSS custom properties hold the page colors, such as the background, text and accents. Switching themes changes the `data-theme` attribute on the document, which selects the matching colors.

The page reads the saved theme from `localStorage` before rendering. If there is no saved choice, it uses the system color preference. Clicking the toggle or pressing **T** saves the new choice when storage is available.

## Copy Email

The button first tries the browser's Clipboard API. If it is unavailable or fails, the page selects a temporary text field and tries the browser's copy command. A success toast appears for two seconds. If copying fails, a message directs the visitor to the Email link.

## Testing and fixes

Checks during development included headless Microsoft Edge layout checks at desktop, tablet and mobile widths, including 1366×768, 1920×1080 and 375px. Desktop layouts fit within the tested viewport heights and mobile layouts stack without horizontal overflow.

The work also included checking color contrast, testing the theme shortcut and its input-field exclusion, checking the toggle's ARIA state, and checking reduced-motion styles in Edge. Fixes included early theme initialization to prevent a flash, clipboard fallback and error feedback, responsive wrapping, and keyboard-only focus outlines. Clipboard success and storage persistence were reviewed in code, with browser behavior depending on the environment.


