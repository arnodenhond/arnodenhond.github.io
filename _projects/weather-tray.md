---
title: Weather Tray
description: Shows the current temperature in the Raspberry Pi desktop panel, with hourly and seven-day forecasts a click away.
platforms: Raspberry Pi OS
technologies: Python, GTK 3, Cairo, D-Bus, Open-Meteo
source_url: https://codeberg.org/arnodenhond/weather-tray
cover_image: /assets/img/weather-tray.png
cover_fit: contain
portfolio_order: 8
---

# Weather Tray

<img src="{{ page.cover_image | relative_url }}" alt="Weather Tray showing the temperature and seven-day forecast menu" width="793" style="display: block; margin: 1.5rem auto;">

Weather Tray puts the current temperature right in the system tray. Open the menu for a quick look at the week ahead, or open the forecast window to see how conditions will change hour by hour.

Choose a place by name or enter coordinates in Settings. Weather Tray uses Open-Meteo for location searches and forecasts and draws the temperature icon locally with Cairo.

[Source code, screenshots and installation instructions on Codeberg]({{ page.source_url }})
