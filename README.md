# Aether website

Source of <https://aetherproject.org>, built with [Hugo](https://gohugo.io) and published to GitHub Pages.

## Preview locally

Install Hugo (the version in `.github/workflows/pages.yml`), then run `hugo server` and open <http://localhost:1313>.

## Common changes

| To change | Edit |
|---|---|
| Add a blog post | New file `content/blog/<url-name>.md` |
| Add a press release or news article | Same, in `content/press-release/` or `content/news-article/` |
| Add an event | New file `content/event/<url-name>.md` |
| Technical Steering Team | `data/tst.yaml` |
| Deployments and the home page logos | `data/deployments.yaml` |
| SD-Core, Aether Near-RT RIC, OnRamp, SMaRT-5G | `content/sd-core.md`, `content/sd-ran.md` and so on |
| Title and summary of a page in web search engines and link previews | `headTitle` (optional) and `description` at the top of the page's file |
| Menu | `hugo.toml` |
| Colours and layout | `assets/css/main.css` |

A post starts with:

```yaml
---
title: Aether v3.0 released
date: 2026-12-22
tags: [SDCore, 5G]
---
```

Its address is `/blog/<year>/<month>/<url-name>/`. Posts dated in the future stay hidden until the first build after that date.

An event starts with:

```yaml
---
title: Open RAN Global Forum
date: 2026-12-22      # when the entry was written
start: 2027-02-10
end: 2027-02-11
time: 11:30–12:10 UTC # optional
website: https://example.org # optional
---
```

Put images and PDFs in `static/wp-content/uploads/` and link to them as `/wp-content/uploads/...`. The folder name is kept so that addresses from the previous WordPress site still work. Hugo resizes images during the build. Embed a video with `{{< youtube id="VIDEO_ID" title="What it shows" >}}`.

## Publishing

Every pull request is built as a check. Merging to `main` publishes the site, but only in the `opennetworkinglab` organization. Forks build the site without publishing it.

One-time setup, in the repository's **Settings → Pages**:

1. Set **Source** to **GitHub Actions**.
2. When ready to go live, set **Custom domain** to `aetherproject.org`, point DNS at GitHub Pages, then turn on **Enforce HTTPS**.

Until the domain is set, the site is published at the repository's `github.io` address and all links work there too.
