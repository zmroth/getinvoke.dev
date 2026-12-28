# getinvoke.dev

The website for [Invoke](https://getinvoke.dev), a voice-to-prompt app for developers. It's a Jekyll site on GitHub Pages, with plain HTML and CSS and no JavaScript build step.

Looking for the app? Get it from [getinvoke.dev/download](https://getinvoke.dev/download/) or [invoke-releases](https://github.com/zmroth/invoke-releases).

## Run it locally

With Docker, from the repo root:

```bash
docker run --rm -p 4000:4000 -v "$PWD":/srv/jekyll jekyll/jekyll:4 \
  jekyll serve --host 0.0.0.0
```

Then open http://localhost:4000. Pages rebuild when you save, but changes to `_config.yml` need a restart.

## Where things are

| Path | What it is |
|---|---|
| `index.html` | The landing page, with its CSS and JavaScript inline |
| `download/`, `faq/`, `privacy/`, `terms/`, `refund/` | The other pages |
| `_posts/` | Articles, published at `/learn/<title>/` |
| `learn/` | The article list, and one page per topic |
| `_data/faq.yml` | Every FAQ answer. The landing page and `/faq/` both read from it. |
| `_layouts/`, `_includes/` | Shared templates, the analytics snippet and call-to-action boxes |
| `_config.yml` | Site settings and the list of topics |

## Add an article

Create `_posts/YYYY-MM-DD-your-title.md`:

```yaml
---
title: "Your title"
date: 2026-01-31
author: Zach Roth
layout: post
topic: whisper
excerpt: "One line for the article list and search results."
---
```

- `topic` has to be `voice-coding`, `whisper` or `comparisons`.
- Keep the title to 51 characters or fewer, because the site adds ` | Invoke` to it.
- Add the new URL to `sitemap.xml`. It isn't generated for you.

## Deploy

Push to `main`. GitHub Pages builds the site and publishes it to getinvoke.dev, usually within a couple of minutes.

[`CLAUDE.md`](CLAUDE.md) has the detailed notes on analytics, checkout and writing style.
