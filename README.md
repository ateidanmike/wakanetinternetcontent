# Wakanet Poster and Flyer Studio

A single-page tool for making on-brand Wakanet Internet Solutions posters and flyers, built by Atei Devops.

Open `index.html` in a browser (or host it with GitHub Pages) — no install or build step.

## What it does

- **23 templates**: Package offer, Package list, Coverage, Tech tip, Customer quote, Holiday greeting, Notice, Photo + feature cards, Split promo + price, Big bold statement, Did you know?, Question + options, Full photo + caption, How it works steps, Offer countdown, Speed comparison, Review card, We are hiring, Key numbers, Letter notice, Birthday, Downtime notice, Uptime notice
- **Formats**: Feed 1080×1350, Story 1080×1920, Square 1080×1080, A5 and A4 print with 3 mm bleed
- **Brand built in**: all eight Wakanet logo versions, navy `#162447` / orange `#E66239`, real packages (20 Mbps KES 1,500 → 55 Mbps KES 5,500), contacts +254 799 611 864 and 0119 225 500
- **Content calendar**: upload an `.xlsx` or `.csv` calendar and every row becomes a poster; re-upload to update (hand edits are kept); download all posters as a zip and the calendar back with poster columns added
- **Photo library**: add many photos at once (or drop them on the preview); they are saved in the browser and can be assigned to each calendar post, or auto-assigned
- **Editing**: drag text or photo on the preview, text size slider, photo brightness/contrast/darken/colour wash, package picker, undo/redo
- **QR codes** that open WhatsApp, a call, the website or a custom link
- **Exports**: PNG, JPG, all social sizes as a zip, print PDF at 300/450/600 dpi
- **Guides**: print safe area, Story app-bar zones, profile grid crop

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The studio (fonts and libraries load from jsDelivr/cdnjs) |
| `logos/` | Wakanet logo PNGs, also embedded in `index.html` |
| `templates/wakanet-content-calendar-template.xlsx` | Calendar starter with the column names the studio detects, plus a post-type guide |

## Calendar columns

The studio matches columns by name and lets you adjust the matching after upload:
Date · Hook / Headline · Caption (or "On-poster text") · Post Type · Pillar · CTA.

Settings, contact details and the uploaded calendar are kept in the browser's local storage. Photos are stored in the browser's IndexedDB, so they stay until you delete them or clear site data.
