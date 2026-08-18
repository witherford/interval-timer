# Marketing site screenshots

`app.html` expects six PNGs in this folder. Until a file exists, the page shows a
dashed placeholder with the filename instead of a broken-image icon — so it is safe
to deploy before these are added, and safe to add them one at a time.

| File | What it should show |
|---|---|
| `01-library.png` | The timer library — ready-made timers grouped by activity |
| `02-running.png` | A round counting down mid-session (round number + work interval) |
| `03-combos.png` | Boxing combo callouts during a round |
| `04-stats.png` | Stats screen — rounds, work time, streaks, heatmap calendar |
| `05-live-activity.png` | Lock Screen / Dynamic Island Live Activity |
| `06-record-mode.png` | Record Mode filming with the timer overlaid |

## Specs

- **Format:** PNG, no alpha, no device bezel (the page rounds the corners itself).
- **Size:** the App Store 6.7" or 6.9" portrait screenshots work as-is
  (1290 × 2796 or 1320 × 2868). These are the same files you uploaded to
  App Store Connect — no need to re-shoot.
- **Weight:** compress before committing. Aim under ~300 KB each; six raw
  screenshots will otherwise add several MB to the repo and slow the page down.
  `pngquant --quality 65-85` or ImageOptim both do the job.

The `width`/`height` attributes in `app.html` are set to 1290 × 2796 purely to
reserve layout space and stop the page jumping as images load. A slightly
different ratio (e.g. 6.9") still renders correctly — CSS scales to the column
width — but if you standardise on 1320 × 2868 you may as well update the two
attributes to match.

## Changing the captions

Captions live next to each `<img>` in `app.html`, in the `<figcaption>` element.
The `alt` text on each image is what screen readers and search engines read —
keep it descriptive of what is actually on screen if you swap a screenshot out.
