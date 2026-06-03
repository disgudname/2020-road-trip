# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## What this project is

A personal web viewer for a cross-country road trip (Charlottesville VA → Independence, CA and back, May 31 – June 5, 2020). The first of a recurring solo western road trip tradition, taken during COVID. Web-only — no Python viewer.

## Running the viewer

```
python -m http.server 8080
```

Then open `http://localhost:8080` in a browser. Must be served (not file://) for fetch() to work.

## Media files (57 total)

| Type | Count | Naming |
|---|---|---|
| Photos | 27 | `IMG_YYYYMMDD_HHMMSS.jpg` (local time) |
| Videos | 29 | `VID_YYYYMMDD_HHMMSS.mp4` (local time) |
| Screenshot | 1 | `Screenshot_20200602-144123.png` |

Days: May 31 – June 5, 2020 (6 days)

## Data files

| File | Purpose |
|---|---|
| `web_catalog.json` | 57 entries: filename, ISO timestamp, lat/lon, location, description, is_video |
| `day_by_day.json` | 6 day entries: label, summary, highlight filename, image list |
| `timeline_trip.json` | Extracted from full Google Maps history — 188 segments, 1,275 GPS points for the trip dates |
| `thumbs/` | 90×68px JPEG thumbnails for the film strip (one per media file, named `<basename>.jpg`) |

## Key architecture notes

**Timestamp format**: `web_catalog.json` uses ISO 8601 with timezone offset. Filenames record local time; skeleton entries use approximate timezone offsets (EDT→PDT as trip moved west) — verify/correct as you fill in locations.

**Timezone offsets used in skeleton**:
- 2020-05-31: `-04:00` (EDT, Charlottesville departure)
- 2020-06-01: `-05:00` (CDT, midwest)
- 2020-06-02: `-05:00` (CDT, southwest)
- 2020-06-03 onward: `-07:00` (PDT, California area)

**GPS**: Set `lat`/`lon` in `web_catalog.json` per entry. The map marker moves to the current photo's coordinates. Route polyline is drawn from `timeline_trip.json` automatically.

**Thumbnails**: The film strip loads from `thumbs/<basename>.jpg` for every entry (photos and videos both). Generate with ffmpeg or Pillow. For videos, extract a frame; for photos, resize to 90×68.

**No filename normalization needed**: Unlike the 2024 trip (Google Pixel with `.NIGHT.jpg` variants), the 2020 files use consistent Android naming — `filename == src` for all entries.

## UI layout

Same layout as the 2024 viewer — see that project's CLAUDE.md for the full diagram. Title reads "2020 ROAD TRIP".

## Workflow to fill in content

1. **Read each photo using the Read tool** (Claude can view images directly). For videos, extract a representative frame first with ffmpeg and read that. Use what you see to write a one-sentence description in the style of the 2024 catalog: concrete visual details + brief contextual note if the subject is identifiable. Example from the 2024 trip: *"Highway shot through windshield on I-64 West, lush green tree corridor, light traffic."*
2. Update `web_catalog.json` for each entry: set `location` (human-readable place name), `description` (the caption), `lat`/`lon`, and correct `timestamp` timezone offset if needed.
3. Update `day_by_day.json`: fill in day labels (e.g. "Day 2 — Memphis to Oklahoma City"), summaries, and pick a highlight photo per day.
4. Generate thumbnails into `thumbs/` (90×68 JPEG, one per media file named `<basename>.jpg`).

**Caption style guide** (match the 2024 catalog tone):
- One sentence, present tense, visual-first: describe what's actually in the frame before adding context.
- For road/driving shots: note the road, direction, terrain, sky.
- For landmarks: name them if recognizable, describe appearance.
- For videos: describe the action or subject visible in the clip.
- Avoid generic filler ("a beautiful view of…"). Be specific.
