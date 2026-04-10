# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a static HTML/CSS/JS implementation of the 2048 sliding tile puzzle game. There is no build system, no package manager, no backend, and no external dependencies to install (only CDN-linked fonts and icons).

### Running the application

Serve the project root with any static HTTP server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/index.htm` in a browser. The game entry point is `index.htm`.

### Project structure

- `index.htm` — Main game page (4x4 grid with directional controls)
- `app.js` — All game logic (tile movement, merging, scoring) and multi-step form logic
- `style.css` — All styles for the game, gallery pages, form, and navigation
- `about.htm` — About page
- `login.html` — Multi-step registration form
- `code-html.htm`, `code-css.htm`, `code-js.htm` — Gallery pages with code screenshots

### Notes

- There is no linting, testing framework, or build step configured in this project.
- The `app.js` file contains both game logic and form/fieldset logic (for `login.html`). Opening `index.htm` directly will produce console errors from the form code since `<fieldset>` elements don't exist on that page; these errors are benign and do not affect game functionality.
- Arrow key input uses `document.onkeypress` which may not fire for arrow keys in all browsers; the on-screen directional buttons always work.
