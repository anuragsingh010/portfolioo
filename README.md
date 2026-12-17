# Anurag Singh — Software Engineer Portfolio

Complete portable source of the published portfolio, version 4 (17 December 2026).
The website files and assets are unchanged from source commit fccd7f4a539e5be748ca9e17b4a634ed2a53879a. This README was added for the export. The platform-specific hosting manifest and Git metadata are not required and are excluded.

## Run locally

1. Extract the ZIP.
2. Open index.html in a modern browser, or open the folder in VS Code and use Live Server.
3. Alternatively, run `python -m http.server 8000` in the extracted directory and open http://localhost:8000/.

A local HTTP server is recommended for full clipboard and browser API behavior.

## Files

- index.html — all page sections, navigation, SEO metadata and semantic HTML
- styles.css — responsive layout, dark/light theme and visual design
- app.js — menu, navigation state, theme persistence, animated canvas, simulated booking workflow, terminal and copy-email behavior
- assets/ — portrait, résumé PDF and locally hosted typefaces (font licenses included)

## Deploy

Upload the entire extracted folder to a static web host. For GitHub Pages, commit the contents to the repository root and enable Pages for that branch. For Vercel, import the repository, select the Other framework preset, leave the build command empty and use the root as the output directory. No npm install, API key, database, server framework or build step is required.

The hotel booking demo is illustrative browser-side JavaScript, not a live booking service. The terminal is an interactive portfolio navigation demo. Contact links use mailto and external profiles.

The included résumé contains personal contact information. Check it before publishing publicly.

## Final QA

- Published source commit recovered and matched to latest saved site version.
- HTML internal anchors and asset references validated; no duplicates or missing files found.
- JavaScript syntax validated with Node.
- PDF parsed successfully (2 pages).
- Desktop browser checked: portrait, both themes, navigation, project detail expansion, booking simulation (Deluxe, 2 nights, 10% discount: ₹5,645 rounded), terminal commands and copy email.
- Responsive CSS breakpoints reviewed; real mobile viewport/device testing was not completed.
- GitHub profile, hotel repository and quiz repository were retrieved; final live checks for LinkedIn and the quiz demo could not be completed through the search tool.
