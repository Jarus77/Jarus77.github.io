# suraj_homepage

Personal site for Suraj Prasad. Plain HTML and one stylesheet. No build step,
no dependencies, no JavaScript framework.

## Branches

- **`main`** is what is published. Every page on it is finished.
- **`drafts`** carries the full working state, including pages that are not
  live: `building.html`, `reading.html`, `book.html`, `poetry.html`,
  `music.html`, `writing/relational-foundation-models.html`, and
  `writing/hello-world.html` (the post template).

To bring a page live, finish it on `drafts`, then cherry-pick or merge it to
`main` and add it back to the nav (see below).

## Layout

```
index.html            intro, Srota-Turn demo, projects, writing and papers
writing/index.html    essay archive
writing/*.html        one file per essay
style.css             shared styles, essays and .home styles
assets/               profile photo, CV, Srota demo and essay figures
.nojekyll             tells GitHub Pages to serve the files as-is
```

## Conventions

- **Nav** lives in the homepage `<nav>` and each essay's `.subnav`.
  Add essays to `writing/index.html` and feature selected ones in `#writing`.
- **No em dashes** anywhere, in prose, captions, alt text or titles.
- **Maths** is plain ASCII: `<span class="math">` inline, `<p class="mathblock">`
  for display blocks. No MathJax.
- **Figures** are 1280x634 PNGs on a dark background, in `assets/<series>/`,
  named `NN-slug.png` in reading order.

## Srota-Turn demo

The homepage plays a 3.2-second excerpt of one speaker from
[otoearth's otoSpeech](https://huggingface.co/datasets/otoearth/otoSpeech-full-duplex-task-oriented-20h)
([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The excerpt was
trimmed to 34.72–37.92 s of the demo call, faded and encoded as MP3.
The two markers show recorded model scores from the original stereo call.
The waveform uses 20 ms intervals. Without JavaScript, the browser provides
the audio controls.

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
