---
title: Diary Wallpaper
description: Turns your Obsidian diary entries from this day in years past into desktop wallpapers.
platforms: Raspberry Pi OS (Trixie), Ubuntu GNOME on Framework Laptop 16
technologies: Python, Obsidian, systemd, OpenAI API, Qwen3, Qwen-Image
code_repository: https://codeberg.org/arnodenhond/diary-wallpaper
image: /assets/img/canal-evening.png
cover_fit: contain
portfolio_order: 7
---

<img src="{{ page.image | relative_url }}" alt="A ginger cat sits beside tea, bread and yellow tulips at a window overlooking a canal at dusk." width="1672" height="941" style="display: block; margin: 1.5rem auto;">

Each illustration starts with a daily note. Weekly and monthly notes can add context to the scene. The wallpaper above came from this fictional diary entry.

> I cycled home from work just as the rain stopped. I picked up a loaf of bread and a bunch of yellow tulips. Made tea and sat by the window with the cat, watching the lights come on across the canal.

<a href="{{ page.image | relative_url }}" download>Download the wallpaper (PNG, 1672 × 941)</a>

## Raspberry Pi

At midnight, a systemd timer runs Diary Wallpaper on the Pi. The script sends last year's entry for this date and any weekly and monthly context to OpenAI to generate one wallpaper. This requires an API key and uses paid API credits. When the desktop starts, it restores the saved wallpaper without generating another image.

[Raspberry Pi source code and installation instructions (`main`)]({{ page.code_repository }}/src/branch/main)

## Framework Laptop 16

At midnight, NightJournal prepares up to four wallpapers, one for this date in each of the past four years. Qwen3 writes a scene for each entry and Qwen-Image illustrates it locally using the NVIDIA GPU. GNOME rotates through the wallpapers at 06:00, 10:00, 14:00 and 18:00, starting with last year's entry.

The nightly run keeps your diary on the laptop. If you choose to use the paid OpenAI API in manual mode, you can review and edit the scene first. Only the text you approve goes to OpenAI.

[Framework 16 source code and installation instructions (`framework-16`)]({{ page.code_repository }}/src/branch/framework-16)
