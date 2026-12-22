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
code_repository: https://github.com/example/project
packagename: com.example.project
google_play: true
screenshots:
  - src: /assets/img/project-preview.png
    alt: Project dashboard on a phone
    width: 1080
    height: 1920
---

## Features

Project details...
```

The portfolio card and `_layouts/project.html` share the project details. The layout renders the title, so start Markdown sections at `##`. Keep project-specific sections like requirements, release notes and privacy policies in the Markdown body.

Omit fields that don't apply. Use `code_repository` for any source host. Set `google_play: true` with `packagename` for a published listing. Use `aptoide_url` for an additional store link. Each optional screenshot needs a `src` and descriptive `alt` text.

The project header picks a badge from the repository hostname and falls back to a text link for other hosts. The PNGs in `assets/img/store-badges/` come from the original [Google Play](https://cdn.hashnode.com/res/hashnode/image/upload/v1757311109260/43de1621-e22b-45a5-b9bf-b8a9eaa86e85.png) and [Aptoide](https://cdn.hashnode.com/res/hashnode/image/upload/v1757503810394/aef9f675-27ba-4a3f-8a31-3a90c373ee79.png) uploads, [rubenpgrady's GitHub badge](https://github.com/rubenpgrady/get-it-on-github), [Ultrasonic's GitLab badge](https://ultrasonic.gitlab.io/assets/img/get-it-on-gitlab.png) and [Codeberg's badge generator](https://get-it-on.codeberg.org/).

## Site data

- Navigation items live in `_data/navigation.yml`.
- CV content is split across YAML files in `_data/cv/`.
- Projects and posts are configured through front matter.
- Jekyll SEO Tag metadata is included in `_includes/head.html`; custom schema.org data is in `_includes/structured-data.html`.

## Deployment

The Jekyll build produces static files in `_site/`. That directory can be deployed to a static host or Cloudflare's static hosting service. Rebuild after adding or changing content.

The site follows [Cloudflare Workers' default HTML handling](https://developers.cloudflare.com/workers/static-assets/routing/advanced/html-handling/) (`auto-trailing-slash`). Link to standalone HTML files without the extension, such as `/portfolio` and `/2025/07/27/taskwarrior`. Keep the trailing slash for directory indexes such as `/about/` and `/astroclock/`. Jekyll still writes HTML files on disk. Use `jekyll build` for deployment so canonical links, the feed and the sitemap use the production domain.
