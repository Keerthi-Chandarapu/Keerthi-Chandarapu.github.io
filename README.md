# Keerthi Chandarapu — portfolio

A static, dependency-free portfolio site (`index.html` + `styles.css`) ready for GitHub Pages. No build step.

## Deploy to GitHub Pages

1. Create a public repository named **`<your-github-username>.github.io`**
   (for example, if your username is `keerthi`, name it `keerthi.github.io`).
2. Upload or push these files to the root of the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-github-username>/<your-github-username>.github.io.git
   git push -u origin main
   ```
3. In the repository, open **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site is live at `https://<your-github-username>.github.io`.

Using a different repository name (e.g. `portfolio`) also works; the site will then be at `https://<your-github-username>.github.io/portfolio/`.

## Editing

- All text lives in `index.html`.
- Colours and fonts are CSS variables at the top of `styles.css` (change `--accent` to restyle the whole site).
- `.nojekyll` tells GitHub Pages to serve the files as-is.
