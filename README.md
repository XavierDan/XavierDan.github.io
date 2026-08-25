# Danny Johnson — Portfolio Site

This folder is your entire website. No build tools, no installs — just three files
(`index.html`, `style.css`, and the `assets/` folder) that any web browser can open directly.

## What's in here

- `index.html` — the page content (text, layout, sections)
- `style.css` — the visual design (colors, fonts, spacing)
- `assets/hero-photo.jpg` — your photo. **This is a placeholder** — swap in a new headshot
  anytime by replacing this file with a same-named `.jpg` (or edit the filename in
  `index.html`, search for `hero-photo.jpg`)
- `assets/Danny-Johnson-Resume.pdf` — the file people download when they click "Download résumé"

## How to preview it on your own computer

Double-click `index.html`. It opens in your browser and looks exactly like the live
site will. No server needed.

## How to publish it for free with GitHub Pages

GitHub Pages is a free service from GitHub that takes a folder of files like this one
and gives it a public web address. Here's the simplest path, using GitHub's website
(no command line required):

1. **Create the repository.** Go to [github.com/new](https://github.com/new). For
   "Repository name," enter exactly: `XavierDan.github.io` — that exact name is what
   makes GitHub host it at `https://xavierdan.github.io`. Set it to **Public**, then
   click **Create repository**.

2. **Upload the files.** On the new repo's page, click **"uploading an existing file."**
   Drag in `index.html`, `style.css`, the `assets` folder, and this `README.md`. Scroll
   down and click **Commit changes**.

3. **Turn on Pages.** In the repo, click **Settings** → **Pages** (left sidebar). Under
   "Build and deployment," set **Source** to **Deploy from a branch**, branch **main**,
   folder **/(root)**. Click **Save**.

4. **Wait about a minute**, then visit `https://xavierdan.github.io`. That's your live site.

Any time you want to change something — swap the photo, edit a sentence, update the
resume PDF — upload the replacement file the same way (Step 2) and the live site
updates automatically within a minute or two.

### If you'd rather use git from the command line

```bash
cd "XavierDan.github.io"
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/XavierDan/XavierDan.github.io.git
git push -u origin main
```

Then do step 3 above (turn on Pages in Settings).
