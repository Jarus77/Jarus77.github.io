# suraj_homepage

Personal homepage. Plain HTML + CSS, no build step, no dependencies.

```
index.html            # homepage — About, News, Research, Writing, Life & Misc
book.html             # standing page: the book in progress
poetry.html           # standing page: poems written + admired
building.html         # standing page: entrepreneurship, thesis, what I'm building
music.html            # standing page: sitar & folk music
reading.html          # standing page: books + key takeaways
style.css             # all styling; edit the :root variables to restyle everything
assets/               # profile photo, cv.pdf, paper figures
writing/index.html    # dated-essay archive
writing/*.html        # one file per essay — copy hello-world.html to start a new one
.nojekyll             # tells GitHub Pages to serve the files as-is
```

Two kinds of page, on purpose:

- **Standing pages** (`building`, `music`, `reading`) are about who you are and get *edited*
  over time. They live at the top level and share a `.subnav` strip.
- **Essays** (`writing/*.html`) are dated, finished, and get *added* to.

## Editing

Everything marked `[like this]` is a placeholder to replace. Colors, fonts and
spacing live in the `:root` block at the top of `style.css`.

- **Add a paper** — copy an `<article class="pub">` block in `index.html`.
  Give it `class="pub selected"` to show it under *Show Selected*.
- **Add a post** — copy `writing/hello-world.html`, rename, then link it from
  `writing/index.html` and the Writing section of `index.html`.
- **Photo** — drop a square image at `assets/profile.jpg` and point the
  `<img class="avatar">` src at it.

## Preview locally

    python3 -m http.server 8000    # then open http://localhost:8000

## Deploy to GitHub Pages

1. Create a repo named `<your-username>.github.io` (gives you the bare
   `username.github.io` URL) or any repo name (gives `username.github.io/repo`).
2. From this folder:

        git init
        git add -A
        git commit -m "Initial homepage"
        git branch -M main
        git remote add origin git@github.com:<username>/<repo>.git
        git push -u origin main

3. Repo → **Settings → Pages** → Source: *Deploy from a branch*, Branch:
   `main` / `/ (root)`. Live in about a minute.
4. Custom domain (optional): add it under Settings → Pages, and put the same
   domain in a file named `CNAME` at the repo root.
