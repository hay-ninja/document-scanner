# Document Scanner

A CamScanner-style document scanner that runs on `localhost` and uses your laptop webcam.
The screen turns bright white to light the paper. The page is detected and captured automatically
once you hold it still, then flattened and cleaned into a crisp white document.

Everything runs in your browser. No images are uploaded anywhere.

## Run it

Double-click **`Scanner.bat`**. The first run installs dependencies, then it opens
<http://localhost:5317> in your default browser. Use Chrome or Edge to get the "Save as" dialog.

Or from a terminal:

```bash
npm install
npm start
```

## Capture styles (Capture card)

- **Simple** (default): the page is outlined live as a straight upright box (no auto-capture). Press `Space`: the crop opens with that box already fitted. Adjust it or draw a new one, then `Enter`. `Esc` cancels the capture.
  In multi-page mode it goes straight back to scanning after each crop.
- **Precision**: finds the page and auto-captures with perspective correction. Fix it afterwards with free corners or edge snapping.

## Modes

| Key | Mode | What it does |
|---|---|---|
| `1` | **Single page** | Hold a page up with all 4 corners in view. When the ring fills (about 1 s still), it captures and opens the review screen. |
| `2` | **Multi-page** | Captures each page as you hold it up, then waits for the next one. Pages collect in a strip where you can click to edit, drag to reorder, or × to delete. **Finish & save** (`Enter`) makes one PDF. |
| `3` | **Custom area** | Drag a box over the live view (move it or resize from the corners), then press `Enter`. Gets the same white-paper cleanup. |

## Review screen

- **Filters** (`F`): Magic color (default, keeps pen and highlighter colors), Grayscale, B&W, Original
- **Rotate** (`R` / `Shift+R`)
- **Crop** (`C`): **Box** drags a straight box (edges/corners to resize, inside to move, outside to redraw).
  **Precision** (`M` switches) lets you drag each corner freely for perspective, or drag an edge's middle dot to snap that side straight.
- **Copy image** (`Ctrl+C`): copies the page as a PNG, ready to paste anywhere. Every page in the multi-page strip and in History has its own Copy button too.
- **Save** (`Enter`): choose PDF / JPG / PNG. A Save-as dialog opens in **Downloads** by default.
  Multi-page JPG/PNG asks for a folder.
- **Searchable text (OCR)**: adds an invisible text layer to PDFs so you can search and copy from them.

## Other bits

- **Light / Warmth sliders** dim or warm up the white light (helps with glare on glossy paper)
- **Fullscreen** for the most light
- **History** (`H`): the last 20 scans, saved or discarded, stay in the browser.
  Use "Save again" to re-export one, or "Open" to load it back into multi-page and add more pages.
- **Auto-capture** toggle (`A`). `Space` always captures right away.
- `?demo` (for example <http://localhost:5317/?demo>) swaps the webcam for a simulated page, for testing.

## Tips

- **Distance:** hold the page about 35–50 cm from the screen, so it fills about 70–80% of the view with all four corners visible. Most laptop webcams are fixed-focus and blur anything closer.
- **Steadiness:** you don't need to hold perfectly still. Capture takes a quick burst of frames, keeps the sharpest, and merges the rest.
- **Washed out:** lower **Brightness** or the camera **Exposure** (in the Camera card, if your webcam supports it), or tilt the page to move the glare.
- **Pencil:** raise **Ink darkness** in the review screen.
- **Much sharper scans:** use your phone as the webcam (Windows Phone Link → "Use as a connected camera", or Camo / DroidCam) and pick it from the Camera dropdown.
- **Resolution:** laptop webcams are about 720p–1080p. The Camera card shows what you're actually getting.

## How it works

- **OpenCV.js** (WASM) in a web worker ([public/cv-worker.js](public/cv-worker.js)) handles detection, warp, and filters:
  - **Detection**: three contour passes (edges, bright region, adaptive threshold) plus a straight-line pass (Hough lines combined into quads).
    Every candidate is scored by how much of its outline sits on a real edge with brighter paper inside than outside.
    That keeps it working when fingers cover an edge, the paper has a torn spiral edge, or the background is bright.
  - **Auto-capture**: as soon as the page has been found for about half a second (moving within about 10% of the frame is fine), it grabs the next few video frames back to back. It keeps the sharpest and merges up to 3 that agree on the page position (corner homography plus ECC alignment, then averaged) to cut webcam grain. If the page left the frame mid-burst, nothing is saved.
  - **Warp**: a perspective transform to a flat rectangle, upscaled to about 2200 px.
  - **Magic color**: removes colour noise, divides out the estimated paper background so the paper turns uniformly white, then applies an ink-darkness tone curve, boosts real colour, and sharpens.
- **pdf-lib** builds the PDFs. **tesseract.js** does the OCR (English). Its language data downloads once from a CDN, then gets cached.
- **idb-keyval** (IndexedDB) stores the history.
- **Vite + TypeScript**, no framework.
