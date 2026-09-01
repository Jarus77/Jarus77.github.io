# suraj_homepage

Personal site for Suraj Prasad. Plain HTML and one stylesheet. No build step,
no dependencies, no JavaScript framework.

## Branches

- **`main`** is what is published. Every page on it is finished.
- **`drafts`** carries the full working state, including pages that are not
  ready: `book.html`, `poetry.html`, `music.html`,
  `writing/relational-foundation-models.html`, and `writing/hello-world.html`
  (the post template).

To bring a page live, finish it on `drafts`, then cherry-pick or merge it to
`main` and add it back to the nav (see below).

## Layout

```
index.html            homepage: About, News, Research, Writing, Life & Misc
building.html         standing page: what I'm building, and why
reading.html          standing page: books and what I took from them
writing/index.html    essay archive
writing/*.html        one file per essay
style.css             everything; edit the :root variables to restyle
assets/               profile photo, cv.pdf, and one folder of figures per essay
.nojekyll             tells GitHub Pages to serve the files as-is
```

## Conventions

- **Nav** is hand-maintained in the `<p class="subnav">` of every page under
  `writing/` and on each standing page, plus the sidebar `<ul class="contact">`
  in `index.html`. Adding or removing a page means editing all of them.
- **No em dashes** anywhere, in prose, captions, alt text or titles.
- **Maths** is plain ASCII: `<span class="math">` inline, `<p class="mathblock">`
  for display blocks. No MathJax.
- **Figures** are 1280x634 PNGs on a dark background, in `assets/<series>/`,
  named `NN-slug.png` in reading order.

## Private drafts

Several `.md` files in this folder are personal writing, not website source.
They are listed in `.gitignore` and are deliberately **not** tracked: this repo
is public and GitHub Pages would serve them as raw URLs.

## Run locally

    python3 -m http.server 8000        # then open http://localhost:8000

## Deploy

Push `main`, then in the repo: Settings, Pages, Source "Deploy from a branch",
Branch `main` / `/ (root)`. For a custom domain add a `CNAME` file at the root
with the domain in it.
