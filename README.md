# arnodenhond.com

[![Website](https://img.shields.io/website?url=https%3A%2F%2Farnodenhond.com)](https://arnodenhond.com)

Source for [arnodenhond.com](https://arnodenhond.com), Arno den Hond's personal blog and portfolio. The site is built with Jekyll and focuses on Android development, AI-assisted coding, hardware, and personal technology projects.

## Technology

- Jekyll with Kramdown/GFM
- Liquid templates
- Markdown content with YAML front matter
- `jekyll-feed` for the Atom feed
- `jekyll-sitemap` for the sitemap
- `jekyll-seo-tag` for titles, descriptions, canonical URLs, social metadata, and JSON-LD
- Cloudflare for hosting and HTTPS

## Local development

Jekyll requires Ruby and RubyGems.

```bash
gem install jekyll jekyll-feed jekyll-sitemap jekyll-seo-tag
jekyll serve --livereload
```

Open `http://127.0.0.1:4000/`. The generated site is written to `_site/`, which is excluded from Git.

To produce the static site without starting a server:

```bash
jekyll build
```

## Repository layout

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site title, domain, plugins, and Jekyll collection settings |
| `_data/` | Navigation and CV data |
| `_includes/` | Reusable HTML for headers, metadata, footer, and integrations |
| `_layouts/` | Page and post templates |
| `_posts/` | Date-based blog articles |
| `_projects/` | Portfolio project pages |
| `assets/` | Stylesheets, images, badges, and JavaScript |
| `index.md` | Blog home page |
| `portfolio.md` | Portfolio overview |
| `about/` | About page and vCard |
| `museum/` | Hardware and software museum |

## Adding content

### Blog post

Create a file in `_posts/` named `YYYY-MM-DD-post-slug.md`:

```markdown
---
title: "Post title"
subtitle: "Optional short summary"
description: "Optional description for search and social metadata"
date: 2026-12-22
tags:
  - android
  - kotlin
image: "/assets/img/blog/example/cover.png"
---

Article text...
```

Posts use the `post` layout and are sorted automatically by date.

### Portfolio project

Create a Markdown file in `_projects/`:

```markdown
---
title: "Project name"
description: "Short project description"
platforms: "Android"
technologies: "Kotlin, Jetpack Compose"
first_release: "2026-01-01"
latest_release: "2026-12-22"
portfolio_order: 10
image: "/assets/img/project-cover.png"
---

Project details...
```

The same project file supplies both the portfolio card and the generated project page.

## Site data

- Navigation items live in `_data/navigation.yml`.
- CV content is split across YAML files in `_data/cv/`.
- Projects and posts are configured through front matter.
- Jekyll SEO Tag metadata is included in `_includes/head.html`; custom schema.org data is in `_includes/structured-data.html`.

## Deployment

The Jekyll build produces static files in `_site/`. That directory can be deployed to a static host or Cloudflare's static hosting service. Rebuild after adding or changing content.
