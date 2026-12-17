# MUTEA

Landing page for MUTEA, a minimalist iced tea in three flavors: Ruby Red, Leaf Green and Sunny Yellow.

## What's in it

- **Expanding hero loader.** While the video steeps, its first frame sits in a rounded card that grows with download progress, then expands to full screen.
- **Scroll-scrubbed story.** Scrolling plays `mutea-scrub.mp4` forward and backward (bottles tilt, pour over ice, final glass). The text sits in a 50% frosted-glass drawer at the bottom that you can toggle in and out.
- **Pick Your Mood.** A full-screen section using `mutea-inside.mp4`. Tapping a color plays that flavor's ingredient burst and opens its flavor profile (ingredients plus Sweet, Tart and Fresh levels).
- **Flavor comparison grid and shop** with a 3-, 6- and 12-pack selector.
- **WhatsApp ordering.** Every order button opens a form (flavor, pack, quantity, name, phone, address, city, optional email, date and notes). Sending opens WhatsApp with the full order filled in, addressed to +263 77 428 0811, while a green check mark draws to confirm the order. Change the number in `const WA` in `index.html`.
- Respects `prefers-reduced-motion` and works with iOS Safari inline video.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page (HTML, CSS, vanilla JS) |
| `mutea-scrub.mp4` / `mutea-poster.jpg` | Pour video and its first frame |
| `mutea-inside.mp4` / `mutea-inside-poster.jpg` | Ingredients video and its first frame |

## Run it locally

Browsers block video loading from `file://`, so serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Hosting

Upload all five files to the same folder (for example `public_html`). Every path is relative. GitHub Pages also works: Settings → Pages → Deploy from branch → `main` / root.

## Re-encoding videos for smooth scrubbing

Every frame must be a keyframe so seeking is instant in both directions:

```bash
ffmpeg -i input.mp4 -an -c:v libx264 -preset slow -crf 22 -g 1 -pix_fmt yuv420p -movflags +faststart mutea-scrub.mp4
ffmpeg -ss 0 -i mutea-scrub.mp4 -frames:v 1 -q:v 3 mutea-poster.jpg
```

## Still to replace

Prices, nutrition figures and the flavor-profile levels are sample values.
