---
title: "My New Framework Laptop 16"
subtitle: "Anybody need a 48 GB RAM module?"
description: "My System76 Serval WS died. I ordered a Framework Laptop 16 without RAM as I’d already bought quite a bit more of it than I needed."
date: 2027-01-01
slug: my-new-framework-laptop-16
tags:
  - hardware
  - system_76
  - framework
  - linux
  - open_source
  - ai_assisted_development
image: "/assets/img/blog/2027-01-01-my-new-framework-laptop-16/framework16.png"
---

In July 2024 I wrote a [review of my new System76 Serval WS]({% post_url 2024-07-14-new-hardware-review %}).

The last sentence I wrote about the laptop was

> System76 fully supports the right to repair.

When the laptop was just over a year old it started crashing randomly.

I ran `memtester` with only one of the two 48 GB RAM modules installed at a time and got memory errors.

By the time I contacted System76 the warranty had expired a few months earlier.

System76 support advised me to buy a new 48 GB DDR5 5600 MHz RAM module.

€550 later my laptop was still crashing randomly.

It turned out that the problem was with the motherboard.

System76 support advised me to get a new motherboard.

I couldn’t get one from System76 as they didn’t have any.

Apparently having the right to repair something and being able to repair it are two different things.

I’m very disappointed with System76.

---

## Framework Laptop 16

So I ordered a [Framework Laptop 16](https://frame.work/laptop16) without RAM and without an NVMe SSD.

I already had a 4 TB Samsung 990 PRO SSD and 96 GB of RAM.

Actually I had 144 GB of RAM.

I transferred the SSD and 96 GB of RAM from the System76 to the Framework.

I wiped the SSD and did a clean install of Ubuntu 26.04. It works great and I like it much better than Pop!_OS.

I got the AMD Ryzen AI 9 HX 370 with 12 cores, 24 threads and a maximum clock speed of 5.1 GHz. It has a 50 TOPS Neural Processing Unit.

For the Expansion Bay I got the NVIDIA GeForce RTX 5070 Graphics Module with 8 GB of video memory, 4,608 CUDA cores and 798 AI TOPS.

I’m using a chatbot and an image generator to change my desktop wallpaper.

Every night at midnight Qwen3 reads what I wrote in my diary on this day in previous years and describes a scene for each of the entries. Qwen-Image then illustrates them.

Both run locally on my laptop so I can do this without sending my diary entries to anybody.

I’ve written more about this on my [Diary Wallpaper](/diary-wallpaper/) page.

The 16" display has a resolution of 2560 x 1600 and a refresh rate of 165 Hz.

It has WiFi 7.

The laptop weighs a full kilogram less than my old System76.

---

## Expansion Cards

On my old MacBook Pro I had two USB-C ports.

On the Framework I also have two USB-C ports but this time I got to decide how many I wanted and where to put them.

For the other four slots I got a USB-A port, a microSD card reader, HDMI and DisplayPort.

If I decide I’d rather have one of the USB-C ports on the other side of the laptop I can just swap two of the cards.

---

## RGB Macropad

One of the things I liked about the System76 was that I could change the colors of the keyboard backlight.

The lights on the optional RGB Macropad I got with the Framework are so much nicer and I can program them!

With the help of Codex I’ve modified the QMK firmware.

So far I’ve made some animations for the navigation keys.

{% include youtube.html id="u-I9ZIQ8M2c" title="Navigation key animations on my Framework Laptop 16 RGB Macropad" %}

I have big plans for this.

---

## Anybody Need Some RAM?

I took both RAM modules out of the Framework, put in the spare 48 GB module and booted Memtest86+ from a USB drive.

After two hours of testing it hadn’t found a single error.

Let me know if you need a 48 GB DDR5 5600 MHz RAM module.
