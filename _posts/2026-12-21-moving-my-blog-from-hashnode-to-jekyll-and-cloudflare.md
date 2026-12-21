---
title: "Moving My Blog from Hashnode to Jekyll and Cloudflare"
subtitle: "How opening a page in a new window eventually led me to rebuild my entire website."
description: "I used Visual Studio Code and GitHub Copilot to rebuild my blog and portfolio with Jekyll, keeping the source on GitHub and hosting the site on Cloudflare Workers."
date: 2026-12-21
slug: moving-my-blog-from-hashnode-to-jekyll-and-cloudflare
tags:
  - jekyll
  - cloudflare
  - github
  - github_copilot
  - ai_assisted_development
  - web_development
cover_image: "/assets/img/blog/2026-12-21-moving-my-blog-from-hashnode-to-jekyll-and-cloudflare/cover.png"
---

If you’re reading this on my website, try clicking on *Portfolio* at the top of the page and then use the back button to return to this article.

It’s hardly an impressive demonstration of web development, but it’s one of the reasons I decided to move my blog away from Hashnode.

On Hashnode, opening another page from the navigation menu always resulted in a new browser window. While Hashnode made it easy to publish articles, the possibilities for customizing the site were limited. Unfortunately, something as trivial as deciding where a link should open was one of the things I wanted to customize.

I also prefer to keep my stuff in one place. I was already using GitHub for several other projects, so why not put the website there as well?

---

## Writing a Blog in Visual Studio Code

In a [previous article](/2025/09/23/rebuilding-marble-solitaire-with-gemini-my-first-experience-with-an-agentic-ai-in-android-studio), I described my experience rebuilding Marble Solitaire with Gemini in Android Studio. This time I used Visual Studio Code and GitHub Copilot to build the website you’re looking at.

An interesting side effect of using Jekyll is that Visual Studio Code also doubles as my blog editor. If, halfway through writing an article, I decide I’d like to change the way all my articles are displayed, I can simply open another file in the same project.

Each article is a Markdown file with a small section of YAML at the top, called *front matter*. Among other things, it contains the title, subtitle, date and tags. I’ve configured Kramdown, the Markdown processor used by Jekyll, to accept GitHub Flavored Markdown.

So what happens to those tags?

---

## How Random Are the Related Posts?

At the bottom of this article you may find a link to the article about Marble Solitaire. At first glance, an Android game has very little to do with hosting a website. However, both articles describe my experience with AI-assisted development.

Using Liquid, Jekyll’s templating language, the layout for a blog post goes through all the other articles, selects the ones that have at least one tag in common with the current article and randomly picks up to three of them.

Interestingly, refreshing the page won’t give you a different selection. The randomization takes place when Jekyll generates the site. Publishing a new article, on the other hand, can change the related posts underneath an article I wrote years ago.

---

## What About the Apps Themselves?

While it makes sense to list my blog posts in reverse chronological order, I wouldn’t want the order of the apps in my portfolio to depend on when I last wrote about them.

Jekyll allows you to define your own collections. I created a collection called `projects`, with a Markdown file for each project. The front matter contains information such as the supported platforms, technologies used, release dates and even the Android package name. The latter is used to display a Google Play download badge.

The same file provides the information for the overview in my portfolio as well as the content of the individual project page. Changing the order in which the apps appear is as simple as changing the `portfolio_order` field.

Which brings me back to the navigation menu. The layouts for blog posts and project pages share the same header and footer using Jekyll *includes*. The menu items are stored in a data file in the `_data` directory. A few lines of Liquid keep *Portfolio* highlighted while you’re looking at an individual app, even though the URL of the app doesn’t contain the word “portfolio” anywhere.

---

## Hosting a Static Website on Cloudflare

By the time Jekyll has finished generating the HTML files, even the [Atom feed](/feed.xml) and [sitemap](/sitemap.xml) are ready, thanks to two plugins, `jekyll-feed` and `jekyll-sitemap`.

Somewhat confusingly, the [GitHub repository](https://github.com/arnodenhond/arnodenhond.github.io) is called `arnodenhond.github.io`, while the website itself is hosted on Cloudflare Workers.

Both `arnodenhond.com` and `www.arnodenhond.com` are configured as custom domains for the same Worker. Cloudflare takes care of the DNS records and HTTPS certificates and serves the static files. There’s no need to run Jekyll on a web server every time someone requests a page.

I’m well aware of the irony of setting up a static site generator, using a templating language and configuring a Cloudflare Worker to get a hyperlink to behave the way it does by default.

Of course, if you’d prefer to open my portfolio in a new window, you still can. I’ll leave that up to you.
