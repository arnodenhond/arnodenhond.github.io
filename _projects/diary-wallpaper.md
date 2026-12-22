---
title: Diary Wallpaper
description: Turns the Obsidian note you wrote a year ago today into a new desktop wallpaper every midnight.
platforms: Raspberry Pi OS (Trixie)
technologies: Python, Obsidian, OpenAI API, systemd
source_url: https://codeberg.org/arnodenhond/diary-wallpaper
cover_image: /assets/img/diary-wallpaper.png
cover_fit: contain
portfolio_order: 7
---

# Diary Wallpaper

<img src="{{ page.cover_image | relative_url }}" alt="Diary Wallpaper launcher icon" width="224" style="display: block; margin: 1.5rem auto;">

At midnight, Diary Wallpaper looks up what you wrote in Obsidian on this day last year. It turns that entry into an illustration for your desktop. Weekly and monthly notes can add context to the scene.

A systemd timer runs the script once a day. When the desktop starts, it restores the saved wallpaper without generating another image.

The script sends the selected diary text to OpenAI for image generation. It requires an API key and uses paid API credits.

[Source code and installation instructions on Codeberg]({{ page.source_url }})

<small>Wallpaper icon by Sam Hewitt, © 2018 · <a href="https://github.com/ubuntu/yaru">Yaru</a> · <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a></small>
