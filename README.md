# Khushi Singh — Portfolio

A static portfolio website built from Khushi Singh's resume with zero build dependencies.

## Files

- `index.html` — Page structure and content
- `styles.css` — Layout, typography, light/dark themes, responsive & print styles
- `script.js` — Theme toggle, mobile navigation, copy-email button, scroll highlights
- `Khushi_Singh_Resume.pdf` — Downloadable copy of the resume PDF
- `.nojekyll` — Tells GitHub Pages to serve files directly as-is

## Local Preview

Open `index.html` directly in any web browser, or run a simple local server:

```bash
python -m http.server 8000
```

## Making It Shareable (Free Public Link)

### Option 1: GitHub Pages (Recommended)
1. Sign in to GitHub as **Khushi-203** (`https://github.com/Khushi-203`).
2. Create a new **public** repository named **`Khushi-203.github.io`** (or `portfolio`).
3. Upload these files to the repository root: `index.html`, `styles.css`, `script.js`, `Khushi_Singh_Resume.pdf`, and `.nojekyll`.
4. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
5. After 1–2 minutes, the site will be live at:
   - `https://khushi-203.github.io/` (if named `Khushi-203.github.io`)
   - `https://khushi-203.github.io/portfolio/` (if named `portfolio`)

### Option 2: Netlify Drop (Fastest, no Git required)
1. Open `https://app.netlify.com/drop` and sign in.
2. Drag and drop this folder (containing `index.html`, `styles.css`, `script.js`, and `Khushi_Singh_Resume.pdf`).
3. Netlify immediately gives you a public shareable `https://...netlify.app` link.
