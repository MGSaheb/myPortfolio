# Gouse Saheb Mohammad — Portfolio

A zero-dependency static site (HTML, CSS, JS). No build step, so Vercel serves it as-is.

## Deploy to Vercel

**Option A — GitHub (recommended)**
1. Create a new GitHub repository and push this folder to it.
2. Go to https://vercel.com/new and import the repository.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.

**Option B — Vercel CLI**
```bash
npm i -g vercel
cd gouse-portfolio
vercel --prod
```

## Editing
- Content: `index.html`
- Styling and colours: `styles.css` (the `:root` variables at the top)
- Photo: `assets/gouse.jpg`; resume: `assets/Gouse-Saheb-Mohammad-Resume.pdf` (replace the file, keep the name)
- Preview locally: `npx serve .` or just open `index.html`
