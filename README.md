# Special Plate — Mobile Web Prototype

A virtual dinner planner for emlyon UX Research. PLAN → SHOP → COOK, with a configurable virtual plate, estimated budget, editable grocery items, receipt preview/text matching, and step-by-step cooking guidance.

## Publish on GitHub Pages

1. Create a new GitHub repository named `special-plate` (Public for GitHub Free).
2. Upload the contents of this folder, not the ZIP or an enclosing folder. `index.html`, `style.css`, `script.js` and `healthy-basket.html` must be at the repository root. `.nojekyll` is optional if your upload interface omits hidden files.
3. Commit to `main`. Open **Settings → Pages → Build and deployment → Source: Deploy from a branch → main → /(root) → Save**.
4. Open the published URL shown in Settings → Pages on an iPhone or Android browser.

Example URL format (not an already deployed URL): `https://YOUR-USERNAME.github.io/special-plate/`.

## Local testing

No build step, backend, dependencies or API keys. Run `python -m http.server 8000` in the project directory and open `http://localhost:8000`.

## Prototype limitations

- Prices, brands, store recommendations and portions are illustrative, not live retail data.
- Receipt photos can be taken or uploaded and previewed. No image OCR is implemented. Receipt text can be reviewed and matched locally.
- Data is not shared with a community database or sent to a server. Reloading resets the current meal and shopping state.
- Household measures are approximate. Verify ingredient labels, allergens and safe cooking instructions.
- The site is a responsive web prototype, not an installed PWA.
