# Panelia

**A control panel for an automated animated-history video pipeline.**

Panelia watches a whole production line, from script to YouTube, and shows it as one live dashboard. It drives the *War Across the Ages* (animated battles) and *Atlas of Ages* (geography Shorts) channels.

> This repository is a showcase: screenshots and a description. The pipeline itself is private.

## What it does

- **One line, many stages.** Every episode moves through cover → script → audit → battle scenes → video render → publish package → YouTube. The panel derives each stage from the files on disk, so nothing is tracked by hand.
- **Live render view.** The current job shows its overall percentage, elapsed and remaining time, and the render split into parallel pieces, with the active stage highlighted.
- **Render queue.** Add, reorder, pause and resume episodes. One render at a time, with long and vertical (Shorts) renders in the same flow.
- **1 long video + 4 Shorts.** Each long episode produces four vertical Shorts. The panel lists them as drawing, ready or on YouTube.
- **Publishing package.** Per episode: English subtitles, title and description in 13 languages, chapters, tags and sources, generated from the script and render.
- **Machine gauges.** Round dial gauges for CPU, RAM, GPU, VRAM and GPU temperature, so you can see what the render is doing to the machine.
- **One colour language.** Green is done or live, yellow is in production, red needs attention, grey is planned only.

## Screenshots

| | |
|---|---|
| ![Main panel](screenshots/panelia-01-ana-panel.png) | ![Live render](screenshots/panelia-02-canli-cizim.png) |
| Main panel | Live render with parallel pieces |
| ![Series view](screenshots/panelia-03-war-serisi.png) | ![Upcoming jobs](screenshots/panelia-04-yaklasan-isler.png) |
| A series with per-stage progress | Upcoming and recently published jobs |

![Channels](screenshots/panelia-05-kanallar.png)

## Under the hood

A small Python server (standard library only) reads the pipeline's folders and serves a single-page dashboard. It runs on the same machine as the renders and never sends project data anywhere.

## Status

In daily use. Not open source; the screenshots are shared to show the product.
