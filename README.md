# Quarto starter — arunachalamev.github.io

A ready-to-push Quarto website for **https://arunachalamev.github.io**.
Clean Cosmo theme, home page with an article listing, About page, and a sample
article showing a code block, a GIF, and a working image slider.

Publishing is by GitHub Actions: you push only the source (`.qmd` files),
GitHub renders the site and publishes it. No rendered HTML is committed,
and no `gh-pages` branch is needed.

## Make it live

1. On GitHub, create a public repository named exactly
   `arunachalamev.github.io`. Leave Add a README unchecked.
   If that repo already has the Jekyll starter in it, delete those files
   first — do not mix Jekyll (`_config.yml`, `_posts/`) and Quarto in one repo.
2. Unzip this starter on your Mac. In Terminal, go into the folder and push it:
   ```
   cd ~/Downloads/quarto-starter
   git init
   git add .
   git commit -m "Quarto site"
   git branch -M main
   git remote add origin https://github.com/arunachalamev/arunachalamev.github.io.git
   git push -u origin main
   ```
   If you already cloned the repo, copy these files into that folder instead
   of `git init`, then `git add .`, commit, and push.
3. In the repo, go to **Settings → Pages**. Under "Build and deployment",
   set Source to **GitHub Actions**.
4. Go to the **Actions** tab, wait for "Publish Quarto site to Pages" to
   finish green, then open **https://arunachalamev.github.io**.

## Preview on your Mac first (recommended)

You already have the Quarto CLI installed, so from the starter folder run:

```
quarto preview
```

That opens the site locally and rebuilds as you edit. `quarto render` on its
own renders to `_site/` without publishing — a good check before you push.

## Add an article

1. Create a folder `posts/YYYY-MM-DD-your-title/`
2. Inside it, create `index.qmd` starting with:
   ```yaml
   ---
   title: "Your title here"
   description: "One-line summary."
   date: 2026-12-05
   categories: [Machine Learning]
   ---
   ```
3. Write in Markdown. Put any images/GIFs in the same folder and link them
   by file name, e.g. `![Caption](my-chart.png)`.
4. Commit and push. The Action rebuilds the site in about a minute.

## GIFs and sliders

- GIF: drop the file in the article folder, link it as above.
- Slider: copy the slider HTML block from the sample article
  (`posts/2026-12-05-welcome-to-quarto/index.qmd`), put your images in the
  same folder, and change the file names. The slider is self-contained in
  each article, so it works at any folder depth.

## Running code

The sample uses plain ```` ```python ```` blocks, which need no Python in the
Action. If you want executable code (```` ```{python} ````), add a
setup-python step to `.github/workflows/publish.yml` first — otherwise the
Action will fail because Python is not installed there.

## Files

- `_quarto.yml` — site title, navbar, theme (`cosmo`)
- `index.qmd` — home page (lists articles in `posts/`)
- `about.qmd` — about page
- `styles.css` — small custom tweaks
- `posts/2026-12-05-welcome-to-quarto/index.qmd` — sample article (replace it)
- `.github/workflows/publish.yml` — renders and publishes on every push to `main`
- `.nojekyll` — tells GitHub Pages not to run Jekyll on the rendered site
