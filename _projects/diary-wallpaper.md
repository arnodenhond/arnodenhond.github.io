---
title: Diary Wallpaper
description: Turns the Obsidian note you wrote a year ago today into a new desktop wallpaper every midnight.
platforms: Raspberry Pi OS (Trixie)
technologies: Python, Obsidian, OpenAI API, systemd
source_url: https://codeberg.org/arnodenhond/diary-wallpaper
cover_image: /assets/img/canal-evening.png
cover_fit: contain
portfolio_order: 7
---

# Diary Wallpaper

<img src="{{ page.cover_image | relative_url }}" alt="A ginger cat sits beside tea, bread and yellow tulips at a window overlooking a canal at dusk." width="1672" height="941" style="display: block; margin: 1.5rem auto;">

At midnight, Diary Wallpaper looks up what you wrote in Obsidian on this day last year. It turns that entry into an illustration for your desktop. Weekly and monthly notes can add context to the scene.

This wallpaper was generated from a fictional diary entry.

> I cycled home from work just as the rain stopped. I picked up a loaf of bread and a bunch of yellow tulips. Made tea and sat by the window with the cat, watching the lights come on across the canal.

<a href="{{ page.cover_image | relative_url }}" download>Download the wallpaper (PNG, 1672 × 941)</a>

A systemd timer runs the script once a day. When the desktop starts, it restores the saved wallpaper without generating another image.

The script sends the selected diary text to OpenAI for image generation. It requires an API key and uses paid API credits.

[Source code and installation instructions on Codeberg]({{ page.source_url }})
