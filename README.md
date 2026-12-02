# javier.gr

Source of [javier.gr](https://javier.gr), built with [Hugo](https://gohugo.io/).

## Run it locally

Tools are pinned in `mise.toml`. With [mise](https://mise.jdx.dev/) installed:

```sh
mise trust      # first time only
mise install
hugo server
```

Then open http://localhost:1313. `hugo` alone builds the site into `public/`.

## Where things are

- `hugo.toml`: site settings, nav menu and the "Find me" links.
- `content/`: the home intro (`_index.md`), the about page and the blog posts.
- `static/`: files copied as they are (portraits, favicon, `CNAME`, `robots.txt`).
- `themes/javier/`: the layout and CSS. To use another theme, change `theme` in `hugo.toml`.

## Write a post

Create `content/blog/YYYY/MM/slug/index.md`, with any images in the same folder:

```toml
+++
title = "My post"
date = 2026-12-02
description = "One line shown in the post lists and the feed."
+++
```

The first post of a new year also needs `content/blog/YYYY/_index.md`, or that year gets no archive page:

```toml
+++
title = "Archives for 2026"
linkTitle = "2026"
+++
```

## Deploy

Every push to `master` builds and publishes the site with GitHub Actions (`.github/workflows/hugo.yml`),
using the same tools from `mise.toml`.
