# Roll Print Studio

Crop photos to standard frame sizes (4x6 up to 20x24), pack them onto a 24" roll, and export a print-ready PDF for a large-format printer.

**Features**

- Crops each photo to a frame size on import; drag or zoom to adjust the crop.
- Packs prints onto the roll to use as little paper as possible; drag prints to fine-tune.
- **Download PDF** names the file with its size and print count, e.g. `24x31.5-9-prints-2026-12-01.pdf` (several sheets: `24x31.5+24x18-…`).
- **Save project** (header) writes one `.zip` with the original photos, crops and layout. Use **Open project** later (or drop it on the page) to pick up where you left off.
- **Resized JPEGs**: the download icon on each photo saves that photo at its frame size; **All JPEGs** above the list saves them all as a zip.
- **Packing**, in the roll toolbar: **Best fit** uses the least paper; **Straight cuts** makes every layout come apart with edge-to-edge cuts on a trimmer, and shows the cut lines on the preview. Both lay out instantly, then spend under a second looking for a tighter arrangement.
- **Estimated cost** in the header: linear inches of roll × a fixed $0.40 per inch (set as `RATE` in `public/index.html`), also shown per sheet and in the Reprint window.
- **Reprint…** makes a short sheet with only the prints you need to redo, with the same crops and sizes.

It's a static site. All the image work happens in the visitor's browser, and photos are never uploaded, so it needs no server code, storage or secrets.

```
public/
  index.html     the whole app (HTML, CSS, JS in one file)
  favicon.svg
  _headers       security + cache headers (works on both Workers and Pages)
wrangler.jsonc   Workers config (serves ./public as static assets)
package.json     dev/deploy scripts
```

## Setup (once)

1. Install Node.js 18 or newer.
2. In this folder, run `npm install`.
3. Run `npx wrangler login`. A browser opens so you can sign in to Cloudflare.

## Option A: Cloudflare Workers (recommended)

```
npm run dev       # local preview at http://localhost:8787
npm run deploy    # publishes to https://printrollstudio.<your-subdomain>.workers.dev
```

To use your own domain, open Workers & Pages → printrollstudio → Settings → Domains & Routes in the Cloudflare dashboard.

## Option B: Cloudflare Pages

```
npm run dev:pages      # local preview at http://localhost:8788
npm run deploy:pages   # publishes to https://printrollstudio.pages.dev
```

The first deploy creates the Pages project and may ask which production branch to use. Any answer works (e.g. `main`). Wrangler may warn that `wrangler.jsonc` has no `pages_build_output_dir`. That's expected: the Pages commands ignore that file.

**No command line?** In the dashboard, go to Workers & Pages → Create → Pages → Upload assets, and drag in the `public` folder.

**From GitHub:** push this folder to a repo, then connect it under Workers & Pages → Create → Pages → Connect to Git. Leave the build command empty and set the build output directory to `public`.

## Notes

- The page loads the Archivo font from Google Fonts. If the font can't load, it falls back to the system font. To self-host the font, put the font files in `public/` and remove `fonts.googleapis.com` / `fonts.gstatic.com` from `_headers`.
- If you add scripts or images from other sites, add those sites to the `Content-Security-Policy` line in `public/_headers`, or the browser will block them.
- Settings (roll width, margins, gap, resolution, etc.) are remembered in each visitor's browser.
