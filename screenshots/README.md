# Marketing site screenshots

`app.html` expects six PNGs in this folder. **A file that isn't here is dropped from
the page entirely** — its figure is removed and the grid reflows around what's left.
Nothing is shown in its place, so the page is safe to publish at any point while this
folder is still being filled in, and screenshots can be added one at a time.

| File | Status | What it should show |
|---|---|---|
| `01-library.png` | ✅ done | The timer library — ready-made timers grouped by activity |
| `02-running.png` | ✅ done | A round counting down mid-session (round number + work interval) |
| `04-stats.png` | ✅ done | Stats screen — rounds, work time, streaks, heatmap calendar |
| `05-live-activity.png` | ⬜ missing | Lock Screen / Dynamic Island Live Activity |
| `06-record-mode.png` | ⬜ missing | Record Mode filming with the timer overlaid |

Both missing ones need a real iPhone. Neither could be captured in the Simulator:
it has no camera for Record Mode, and no practical way to reach the Lock Screen
Live Activity. Grab them from the TestFlight build (Volume Up + Side button).

### About `03-combos.png`

There was a sixth planned shot for boxing combo callouts. Combos are audio-only
in the app, so no screen shows them and the figure has been removed from
`app.html`.

If a future build does put combos on screen, restore it by adding this back to
the `.shots` grid in `app.html`, between `02-running` and `04-stats`:

```html
<figure class="shot">
  <img src="screenshots/03-combos.png" alt="Boxing combo callouts displayed during a round." loading="lazy" width="1206" height="2622">
  <figcaption>Guided boxing combos</figcaption>
</figure>
```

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
