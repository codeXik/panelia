# Panelia

**Give it one Wikipedia link. Get a finished animated-history video, four Shorts and a full YouTube package.**

Panelia is an end-to-end automation system for animated history channels. It runs the whole line (research, script, fact check, battle animation, narration, Shorts and publishing metadata) and shows every stage live on one dashboard. It runs the *War Across the Ages* (animated battles) and *Atlas of Ages* (geography Shorts) channels.

> This repository is a showcase: screenshots and a description. The system itself is private.

## From one link to a finished video

1. **Input:** one sentence and one Wikipedia article link.
2. **Script:** the full narration is written from that article alone. Every sentence is tied to an exact quotation from the source.
3. **Verification:** quotes are checked against the article text, and every date, number and name in a sentence must appear in its quote. Anything that does not match is rejected before a single frame is drawn.
4. **Battle scenes:** the script is turned into an animated map and battlefield: armies, fleets, movements, labels, cards and camera. Physics and geography rules (no troops in water, no overlapping units) are checked automatically by a scan.
5. **Narration and sound:** an AI narrator voices the script, and effects are mixed to the action on screen.
6. **Render:** a long horizontal video is rendered in parallel on the GPU.
7. **Shorts:** four vertical Shorts are cut and redrawn from the same story.
8. **YouTube package:** English subtitles, title, description, chapters and tags in 13 languages, plus cover and sources, all generated from the script.

The last step is deliberately left to a human: Panelia prepares everything for upload, and a person presses publish.

## The dashboard

- **One line, many stages.** Every episode moves through cover, script, audit, battle scenes, video, publish package and YouTube. Each stage is read from the files on disk, so nothing is tracked by hand.
- **Live render view.** Overall percentage, elapsed and remaining time, the render split into parallel pieces and the active stage.
- **Render queue.** Add, reorder, pause and resume episodes. One render at a time.
- **Shorts tracker.** Each long video's four Shorts, listed as drawing, ready or on YouTube.
- **Machine gauges.** Round dials for CPU, RAM, GPU, VRAM and GPU temperature.
- **One colour language.** Green is done or live, yellow is in production, red needs attention, grey is planned.

## Screenshots

| | |
|---|---|
| ![Main panel](screenshots/panelia-01-ana-panel.png) | ![Live render](screenshots/panelia-02-canli-cizim.png) |
| Main panel | Live render with parallel pieces |
| ![Series view](screenshots/panelia-03-war-serisi.png) | ![Upcoming jobs](screenshots/panelia-04-yaklasan-isler.png) |
| A series with per-stage progress | Upcoming and recently published jobs |

![Channels](screenshots/panelia-05-kanallar.png)

## Under the hood

A small Python server (standard library only) reads the pipeline's folders and serves a single-page dashboard. The animation engine is a custom renderer; the whole system runs on one local machine and does not send project data anywhere.

## Status

In daily use. Not open source; these screenshots are shared to show the product.
