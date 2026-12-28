---
title: "My New Raspberry Pi 5"
subtitle: "A somewhat elaborate way of listening to Spotify."
description: "I like to listen to Spotify while I sleep. I can now turn off my laptop and, for the first time in quite a few years, I’m running a BBS again."
date: 2026-12-28
slug: my-new-raspberry-pi-5
tags:
  - hardware
  - linux
  - raspberry_pi
  - self_hosting
  - docker
  - open_source
  - ai_assisted_development
image: "/museum/hardware/raspberry-pi-5.jpg"
---

I like to listen to Spotify while I sleep.

One of the advantages of having a Raspberry Pi is that I can now turn off my laptop when I go to bed.

I’ve connected my new Raspberry Pi 5 to the TV with an HDMI cable and installed the Brave browser with Widevine support so I can use the Spotify web player and listen to music on the speakers of my TV.

I got the one with 8 GB of RAM.

It would be a shame to use it just for that.

---

## Hardware

I’m running Raspberry Pi OS Trixie on a 64 GB Raspberry Pi branded SD card. I got the standard Raspberry Pi Active Cooler.

I’ve plugged a microphone into one of the USB ports and connected a DHT22 temperature and humidity sensor to the GPIO pins. I’ve also connected a camera module which I don’t use (yet).

I have a Geekworm X1200 UPS with two 2600 mAh batteries.

When fully charged the batteries will keep the Raspberry Pi running for quite a while. I’ve configured it to stop charging them at 45%.

The only reason I got a UPS was to give the Raspberry Pi enough time to shut down properly so my drives don’t get corrupted when the power goes out.

Using mod-lock’s `x120x-dkms` kernel driver I’ve configured the UPS to start charging again at 40%. I’m trying to prolong the life of the batteries by keeping them between 40 and 45 percent.

For the same reason I don’t want to discharge them too much either. When the charge drops to 25% the Raspberry Pi shuts down. I’ve deliberately configured it to never suspend.

I had two very old and very slow 2 GB USB flash drives lying around. I’ve configured them as a RAID 1 array and I’m using the Flash-Friendly File System (F2FS).

I now have 2 GB of very slow redundant storage.

If the RAID array detects an error I get an email.

---

## Desktop

I usually connect to the Raspberry Pi from my laptop using VNC.

I use KDE Connect on all my devices. To get remote input to work on the Raspberry Pi I’ve installed `hypr-kdeconnect-fix`.

I’m also using two of my own apps, [Diary Wallpaper](/diary-wallpaper/) and [Weather Tray](/weather-tray/).

I use the Floccus browser extension to synchronize my bookmarks with a Git repository. I’ve also installed Obsidian and use the Obsidian Git plugin to synchronize my vaults with their respective Git repositories.

I use Conky to keep an eye on what the Raspberry Pi is doing.

I’ve used Codex to develop several apps and to configure quite a few things on the Raspberry Pi. It performed marvelously.

To keep things as nerdy as possible I’ve disabled the splash screen so I can watch the entire startup sequence on TV.

---

## What Else Can I Run on It?

I’ve installed Docker and use Portainer to manage the following containers.

* [Matomo](https://matomo.org/) for web and app analytics
* [Acrarium](https://github.com/F43nd1r/Acrarium) for crash reports from my Android apps
* [OwnTracks](https://owntracks.org/) as a replacement for Google Timeline

I’m also running an audio classifier in the background which uses Google’s MediaPipe to identify sounds picked up by the microphone. I don’t do anything with the log file it generates (yet).

In the old days I used to run a BBS.

Apparently I still do.

I’ve installed nginx and you’re welcome to call [The Ancient Derelict](https://raspi.arnodenhond.com/).

Please configure your browser for 8 data bits, no parity and 1 stop bit.

I use a Cloudflare Tunnel to make the BBS, Matomo, Acrarium and OwnTracks accessible from the Internet.

---

## What’s Next?

I intend to use the camera to make time-lapse videos by taking one picture every day at noon. At 30 frames per second it’ll take me about a month to make one second of video.

I’m planning to get a bigger and faster USB flash drive so I can mount the SD card read-only and use the USB drive for the writable overlay. I intend to use LUKS disk encryption on both the SD card and the new USB drive.

I’ll install Tailscale so I can use SSH and VNC when I’m away from home. I might also install Dawarich to get a better overview of the data collected by OwnTracks.

As I mentioned in my [article about TaskWarrior](/2025/07/27/taskwarrior), I’m trying to reduce my use of Google products. I might install Nextcloud or Radicale so I can stop using Google Contacts and Google Calendar.

I’m considering adding a *Yell for SysOp* option to the BBS. I could train a simple chatbot on samples of my writing so you’d get the impression you were talking to me.

That way you could yell for the SysOp without waking me up.

I might even host a Nostr relay at some point.

I’m also thinking of getting an infrared transceiver so I can use the Raspberry Pi to operate some of the devices I have a remote control for.

It would be nice if, when I’ve finished listening to Spotify, the Raspberry Pi could turn off the TV.

I’ll be asleep by then.

---

*Raspberry Pi is a trademark of Raspberry Pi Ltd.*
