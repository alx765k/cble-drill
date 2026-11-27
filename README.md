# CBLE Lookup Drill

A timed lookup drill for the **Customs Broker License Exam (CBLE)**.

The CBLE isn't a recall test — it's a **reference-navigation test under a clock**. You get
roughly **3 minutes 22 seconds per question**, and the people who fail usually fail because
they can't find a section fast enough, not because they don't know the material.

This app trains exactly that: one section at a time, a live timer, and a flag on anything
that took too long.

## What it does

- Shows a random 19 CFR section from **your own list**
- You find it in your physical CFR, press **Space** the instant you land on it
- Timers under 15s are green, 15–30s amber, over 30s red
- After each drill it shows your **average**, **total**, and **how many went over 30 seconds**
- Slow lookups get tagged **"tab this"** — those are the pages to add tabs to
- History is saved locally so you can see progress across sessions

## Usage

1. Paste your section list into the box, one per line
2. Format: `141.11 — Entry required`
3. Lines starting with `#` are comments (handy for grouping by part)
4. Press **Start drill**
5. Press **Space** the instant you find the section in your book

Your list and history are stored in `localStorage` — nothing leaves your browser,
there's no account, no server, and no tracking.

## The list is editable on purpose

The starter list covers Parts **141 / 142 / 143** (entry, entry process, immediate delivery),
but the whole point is that you drive it. Once you move to the valuation and classification
parts, replace the list. Same drill, different material.

## Stack

Single `index.html`. No build step, no dependencies, no framework, no server.

That's deliberate: it deploys anywhere in seconds and it will still work in ten years.

## Deploying

Hosted with GitHub Pages from the repository root. Push to `main` and it redeploys.

## License

MIT — do whatever you want with it.
