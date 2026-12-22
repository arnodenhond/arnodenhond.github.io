---
title: Diary Wallpaper
description: Turns the Obsidian note you wrote a year ago today into a new desktop wallpaper every midnight.
platforms: Raspberry Pi OS (Trixie)
technologies: Python, Obsidian, OpenAI API, systemd
source_url: https://codeberg.org/arnodenhond/diary-wallpaper
portfolio_order: 7
---

# Diary Wallpaper

At midnight, Diary Wallpaper looks up what you wrote in Obsidian on this day last year. It turns that entry into an illustration for your desktop. Weekly and monthly notes can add context to the scene.

A systemd timer runs the script once a day. When the desktop starts, it restores the saved wallpaper without generating another image.

The script sends the selected diary text to OpenAI for image generation. It requires an API key and uses paid API credits.

[Source code and installation instructions on Codeberg]({{ page.source_url }})
