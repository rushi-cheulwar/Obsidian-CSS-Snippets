# Website

This folder holds the files for the GitHub Pages version of the collection:

- the README as the homepage
- a gallery at `/gallery/` with a card for every snippet
- one page per snippet

The site is built by Jekyll from the files the vault already has. Nothing in `snippets/`, `attachments/` or the root `README.md` has to change for it.

## Enabling GitHub Pages

1. On GitHub, open the repository's **Settings → Pages**.
2. Under **Build and deployment → Source**, pick **Deploy from a branch**.
3. Pick the **`Collection`** branch and the **`/ (root)`** folder, then **Save**.
4. Wait a minute or two. The **Actions** tab shows a "pages build and deployment" run. When it finishes, the site is at `https://<user>.github.io/Obsidian-CSS-Snippets/`.

After that, every push to `Collection` rebuilds the site automatically. You don't need a workflow file or any other setup.

## Adding a snippet

Nothing extra. Add the note to `snippets/` as usual, with the usual frontmatter. The `cover:` value is the image the gallery shows:

```yaml
---
author: someone
source: https://...
cover: "[[img-my snippet.webp]]"   # file in attachments/
---
```

## Files

| Path | What it does |
| --- | --- |
| `../_config.yml` | Jekyll settings. It has to stay at the repo root, because GitHub Pages only builds from the root or `/docs`. |
| `_layouts/default.html` | The page layout used everywhere: navbar, copy buttons on code blocks, and the README link fixes. |
| `_layouts/snippet.html` | The layout for snippet pages: author, source and the transition hookup. |
| `gallery.html` | The gallery page (`/gallery/`), including the search filter. |
| `assets/site.css` | Site styles, including the view transitions. |

## Previewing locally (optional)

```sh
gem install --user-install github-pages
jekyll serve --livereload      # run from the repo root
```

Then open http://localhost:4000/.
