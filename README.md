# GifShrinker

A free GIF compressor that runs entirely in your browser. Drop a batch of GIFs, pick the ceiling you are fighting — 256 KB for a Discord emoji, 1 MB for an email attachment, or any number you type — and each file is re-encoded until it fits under that number.

**Live tool: https://gifshrinker.com/**

> This repository is the public home of the web tool at gifshrinker.com. It is not the `GifShrinker.cs` class you may find elsewhere on GitHub.

## What it does

- **Target-size compression.** You give a number; the encoder walks a ladder of settings from "almost untouched" to "very small" and stops at the first rung that lands under it, then reports which settings it used.
- **Batch.** Up to 20 GIFs per batch, 40 MB each, processed one after another on your device, downloadable one by one or as a single ZIP.
- **Nothing uploaded.** Decoding and re-encoding happen inside the tab. No upload request, no account, no watermark, no daily quota — the practical ceiling is your device's memory.
- **Honest output.** If even the smallest setting cannot reach your target, the tool says so instead of pretending it hit the number.

## How the compression works

1. **Colour depth** — all frames are re-quantised into one shared palette (256 → 96 colours is usually invisible on flat artwork and screen recordings).
2. **Unchanged pixels** — from the second frame on, only changed pixels are written; the rest reuse the previous frame.
3. **Dimensions** — when colour alone is not enough, the animation is scaled down with a box filter.

Frame order, frame delays and the loop count are read from the original file and written back, so the animation still plays as it did.

## Platform limits

The table on the site was checked on 5 December 2026 against Discord's Help Center, X's Help Center, Google's Gmail help and Slack's Help Center. Platforms change these figures without announcement — Discord raised its free upload limit from 10 MB to 20 MB in August 2026 — so when a number on the site disagrees with a platform's own page, the platform is right.

## What it does not do

No upload, no watermark, no signup, no GIF → MP4 / WebP conversion, no APNG or animated WebP input.

## Verify the privacy claim yourself

Open your browser's developer tools, switch to the Network panel, and compress a GIF. No request carries the file anywhere.
