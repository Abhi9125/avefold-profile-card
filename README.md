# Abhishek Singh’s Profile Card

A responsive profile with a short bio, technical skills, and contact links for Abhishek Singh, Software Development Engineer.

## Features

- The card uses the system theme on first visit and remembers light or dark mode when browser storage is available.
- Select the email address to open your email app or use the adjacent copy icon to copy the address. GitHub and LinkedIn links open in new tabs.
- Copying shows a brief confirmation. If clipboard access fails, the card displays a selectable email address.
- The card supports keyboard navigation, visible focus indicators, screen reader feedback, and reduced motion.

## Technologies

[index.html](index.html) contains all the HTML, CSS, JavaScript, and inline SVG. The card uses `localStorage` and the Clipboard API and has no external dependencies.

## Run locally

Download or clone the repository, then open `index.html` in a browser. No build step or local server is required.

## Testing results

Playwright layout checks passed in Chrome, Brave, Firefox, and WebKit at 23 viewport sizes from 320 to 1920 pixels wide in both themes.

- Verified theme persistence, blocked storage, clipboard success and failure, repeated clicks, keyboard navigation, and touch controls.
- All 32 automated axe-core scans passed across the default, copying, copied, and manual-copy states.

Tests used simulated viewports and intercepted external links. Physical devices, native Safari, and spoken screen reader output remain unverified.
