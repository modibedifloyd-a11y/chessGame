# Chess app

A single-file chess game (HTML, CSS and JavaScript). No install, build step or dependencies.

## Run it

**Option 1: double-click (simplest)**
1. Download `chess.html` and save it anywhere.
2. Double-click it, or drag it into Chrome, Firefox, Safari or Edge.

**Option 2: local web server (optional)**
Open a terminal in the folder that contains `chess.html`, then run one of:

- Python: `python3 -m http.server 8000`
- Node.js: `npx serve .`

Then open http://localhost:8000/chess.html (for `serve`, use the address it prints).

## Notes

- Works offline. The only online item is the Fraunces heading font; without internet it falls back to Georgia.
- Choose White, Black or two-player mode, and the computer strength, at the top right of the page.
- To change anything, open `chess.html` in a text editor. All the code is in that one file.
