# Jordan Alands — Portfolio

Static portfolio site for Jordan Alands, AI filmmaker (Taiwan).
Plain HTML/CSS, no build step. Poster images in `assets/` are real frames
extracted from the finished films.

## Deploy to GitHub Pages

Account: `jordan-muse-9161` → site URL will be
`https://jordan-muse-9161.github.io/`

1. On GitHub, create a **public** repository named exactly
   `jordan-muse-9161.github.io` (no README/.gitignore template).
2. From this folder, push the files:

   ```bash
   cd portfolio
   git init -b main
   git add index.html assets README.md
   git commit -m "Portfolio site"
   git remote add origin https://github.com/jordan-muse-9161/jordan-muse-9161.github.io.git
   git push -u origin main
   ```

   (Pushing needs GitHub auth — a personal access token or `gh auth login`.
   Do not commit any token into the repo.)
3. GitHub repo → **Settings → Pages**: Source = "Deploy from a branch",
   Branch = `main`, Folder = `/ (root)`. For a `<username>.github.io` repo
   this is usually enabled automatically.
4. Wait 1–2 minutes, then open `https://jordan-muse-9161.github.io/` and
   check the hero image and all poster frames load.
5. Use that URL as the portfolio/website link in contest registration forms.

## Updating

Edit `index.html`, replace/add images in `assets/` (keep each under ~300 KB,
1280px wide is plenty), commit and push. Pages redeploys automatically.
