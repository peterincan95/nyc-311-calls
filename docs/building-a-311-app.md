# Building a 311 explorer: notes from the NYC app

A handoff for building a similar app from another city's 311 data (first up: Boston). This doc covers **what** to build and **why**: the decisions, the dead ends and the bugs. The code in this repo shows **how**. Read this first, then use the repo as the reference implementation and copy from it freely.

Live NYC app: https://peterincan95.github.io/nyc-311-calls/

---

## 1. Working agreements

These apply to the new project from day one.

- **Outline before building.** On a new project, start with a plan and open questions, and write no code until Peter replies. Throughout, if you're unsure about anything, ask before implementing.
- **Mockups set the layout, not the details.** Follow a mockup's overall arrangement, but use good web design judgment for spacing, sizing and styling.
- **Copy.** Don't write user-facing copy unless asked. Use Lorem ipsum placeholders gathered in one place, such as a `COPY` object. When Peter asks for real copy, write a draft and still keep it in one place (see `src/InfoPanel.tsx`).
- **Suggest first when asked.** When Peter asks for options or recommendations ("walk me through", "make recommendations first"), recommend and wait. Don't implement.
- **Commits.** Commit, push and open PRs only when asked.
- **Branches.** `dev` is the default branch and `main` is production. Never commit straight to `main`.
- **"Commit and publish" means the full release, every time:**
  1. Branch from `dev`, commit, push, and open a PR into `dev`. Merge it with a merge commit and `--delete-branch`.
  2. Open a `dev` → `main` PR listing the PRs going live. Merge it with a merge commit, and never delete `dev`.
  3. Wait for the "Deploy to GitHub Pages" run (`gh run watch`).
  4. Check the live site: the bundle hash matches a local build, data loads, and filters and the timeline work.
  5. Open a `main` → `dev` sync PR and merge it without `--delete-branch`.
  6. Pull `dev` locally.
  - A Pages deploy sometimes fails with "Deployment failed, try again later." That's on GitHub's side, so rerun the failed job.
- **Attribution.** Commit messages end with a `Co-Authored-By` line, and PR bodies end with the Claude Code line (see the git history here).
- **Never commit large raw data.** The raw CSV, the prepped CSV and the raw centerline GeoJSON stay out of git (see `.gitignore`). The processed files in `public/data` are committed.
- **Put the repo's own rules in its `CLAUDE.md`** (see this repo's).

---

## 2. What the app is

One screen, dark theme, with two linked plots of one year of 311 requests:

```
┌──────────────────────────────────────────────────────────────┬───┐
│ 311 Requests  regarding [complaint ▾]  in [place ▾]  N requests ⓘ│ S │
├──────────────────────────────┬───────────────────────────────┤ u │
│ [⚙] [Box select] [Labels]  [Opacity]│ Chart (longitude × date, │ m │
│                              │  time of day × date, or a     │ m │
│        Map of points         │  day-of-week × hour grid)     │ a │
│                              │          [view ▾]  [Opacity]  │ r │
├──────────────────────────────┴───────────────────────────────┤ y │
│ Timeline: daily counts, range handles, 1 Month / 1 Week / 1 Day / reset │   │
└──────────────────────────────────────────────────────────────┴───┘
```

### Header
- The header is a sentence: "311 Requests regarding [complaint] in [place]", followed by the request count and the info button.
- "Requests", not "Calls", everywhere in the UI, except where the data's own wording is used.
- **Fonts:** the headline is Montserrat, with lighter "regarding" and "in". Everything else is IBM Plex Sans Condensed. The other lines of the headline are 20px.

### Complaint menu (`ColumnMenu`)
- Three columns: Category, then Complaint, then Detail.
- **Categories:** grouped by what the caller reports, not by agency. They're defined by hand in `scripts/problem_groups.py`.
- **Picking:** clicking any column's item filters to it.
- **Search:** a search box across all three columns.
- **Counts:**
  - Each item shows its count, formatted like `165`, `17k` (rounded, no decimal) or `3.8M` (one decimal).
  - Each column sorts by count (the default, descending) or alphabetically.
  - Switching the sort stays at the top of the list; it doesn't scroll to the selected item.
- **Defaults and hidden items:** the default is "All requests". Items with no located calls are hidden.
- **Moving between columns:** there's a short delay so the pointer can cross items on its way to the next column. Peter asked for it to be quick, since it originally felt laggy.

### Place menu
- Two columns: Geography type, then Places.
- The default is the whole city.
- The NYC types are Boroughs and Neighborhoods; Boston's are different (section 6).
- Sort buttons that wouldn't change anything, such as on the short geography-type column, are left off.

### Map
- **Points:** every request is a point, drawn with WebGL. Light adds up and turns into a black → red → orange → cream glow.
- **Basemap:** minimal and greyscale, drawn on a 2D canvas over the points:
  - Borough lines, 2px.
  - Neighborhood lines, 2px. Off by default, with a switch.
  - Neighborhood labels.
  - Streets in 3 tiers, with labels along the streets. Labels fade between tiers as you zoom.
- **Zoom and pan:**
  - Scroll or pinch to zoom, and drag to pan.
  - There's some room to pan at the home zoom, so people discover that the map pans.
  - Maximum zoom is a few city blocks (`MAP_MAX_ZOOM` 64).
- **Labels button:** toggles all labels.
- **Opacity slider:** always visible in the top-right corner of the map, with a reset button.

### Chart
- **Three views, picked from a dropdown:**
  - Longitude against date, with dates running oldest to newest from top to bottom.
  - Time of day against date.
  - Day of week × hour grid, with Monday first so the weekend is together at the end.
- **Zoom and pan:** both point views zoom and pan. The grid doesn't, and its camera is locked.
- **Opacity:** the chart has its own opacity slider, hidden in grid view.
- **The grid is HTML cells colored by the gradient, with no gaps:**
  - Click a cell to pick it, and shift-click to add or remove cells.
  - Box select also picks cells.
  - Hours are labeled every 3 hours.
  - Cells outside the pick are **hidden** on the map, the same as dates outside the timeline range.

### Box select
- Draw a box on either plot to filter by it.
- **On the map:** points outside the box are faded and desaturated.
- **On the chart:** points outside the date range are faded and desaturated.
- That pairing was a deliberate choice: the map shows the spatial selection, and the chart shows the time selection.

### Timeline
- A filled chart of daily counts in the gradient's second-highest color.
- Month dividers drop down from the top, sit behind the handles, and line up with the start of each month.
- **Range handles:** drag either handle, or the band between them to move the range. Double-pressing resets it; this is counted from presses so it works on touch screens.
- **Buttons:** 1 Month, 1 Week and 1 Day set the range length, and reset restores the full year.
- The timeline collapses to the bottom of the screen.
- **No scroll-to-zoom.** It was tried and removed because it overcomplicated things.

### Summary panel (right)
- Collapsible.
- Lists complaint types by count with the current time and box filters applied, always sorted highest first.
- **Style:** rows alternate between black and slightly lighter, with no bars or category text. The header is "Summary".
- **Filtering:**
  - Clicking a row filters to that complaint, and an ✕ on the row cancels it.
  - Cancelling a summary filter goes back to the header filter, not to "all".

### Visualization options (⚙ button)
- A switch for coloring by borough. It turns hues by borough, and Peter asked for the Bronx to be shifted toward yellow.
- Switches for Streets (on by default) and Neighborhoods (off by default).
- **Gradient editor:**
  - A preview bar with 4 color swatches that open the native color picker, plus a reset button.
  - Black, the first stop, is fixed so empty areas match the background.
  - The map, the chart, the week grid and the timeline all follow these colors.

### Info panel
- A native `<dialog>` with 2 sentences about the data and a few how-to bullets.
- Opens by itself only on a browser's first visit (`localStorage`), and the ⓘ button in the header reopens it.

### Phones (≤760px)
- The opacity sliders are hidden entirely.
- The open summary panel covers the plots instead of sharing the width.
- The header and controls get tighter padding and smaller text.

### Ideas that were rejected
- A per-category hue shift of the gradient. Peter wasn't keen on it.
- Scroll-to-zoom on the timeline.
- Fading unselected points on the map when only the dates change.

---

## 3. Architecture

**Stack:** Vite, React 19 and TypeScript, with a hand-written WebGL2 renderer. There is **no map library and no ArcGIS JS API**; this was chosen for smooth handling of millions of points. The data is static files, and it's hosted on Cloudflare R2 from the start (section 5).

### Data pipeline (`scripts/`)
1. **`prep_data.py`:** raw CSV → prepped CSV plus lookup tables.
   - String fields become integer IDs (sorted case-insensitively). Values that differ only in spacing or case are merged, and the most common spelling is used as the name.
   - Dates become Unix seconds. Source times are New York wall-clock time, so DST edge cases are handled explicitly.
   - Exact duplicate rows are removed, and the long resolution text field is dropped.
2. **`export_binary.py`:** writes the files the app loads.
   - **`calls.bin`, 8 bytes per call:** `uint16 x`, `uint16 y` (longitude and latitude scaled to 0–65535 across the data's bounds), and `uint32 t` (seconds since `tStart`).
     - Calls are **sorted by problem, then time**, so any problem plus a date range is a run of consecutive rows. Filtering on the CPU is just picking runs.
   - **`tags.bin`, 4 bytes per call:** detail (10 bits), neighborhood (9 bits) and borough (3 bits). The GPU tests these with a mask and match, so detail and place filters cost nothing on the CPU.
   - **`meta.json`:** the count, bounds, `tStart`/`tEnd`, month and day starts (local midnights), each problem's start row and count, the categories, and the place names.
   - Calls without coordinates are dropped, along with problems or details that have no other calls.
3. **`build_boundaries.py`:** borough and neighborhood GeoJSON → `boundaries.json` on the same grid, with label points from `polylabel`.
4. **`build_streets.py`:** city centerline GeoJSON → `streets.bin` and `streets.json`.
   - Streets are sorted into 3 tiers: highways, then major roads (truck routes, display-level roads, or width ≥ a threshold), then local streets. Paths, alleys and ferry routes are dropped.
   - Label anchors are placed along streets, with each label's "reach" stored so labels can be placed without colliding.
5. **`upload_data.ps1`:** gzips `public/data` and uploads it to R2 (section 5).

### Front end (`src/`)
| File | Role |
| --- | --- |
| `data.ts` | Loads the binaries with streaming progress (sizes from `meta.json`). `VITE_DATA_URL` picks the data's address. |
| `selection.ts` | Turns filters, dates and the box into runs of calls. Handles counts, week-cell math, local time and DST (`winterTime`, `startWeekday`). |
| `filters.ts` | Builds the menus and tag mask/match filters. |
| `renderer.ts` | WebGL2: density buffer, glow, composite, streets, point sizing. Both plots share one canvas and one copy of the data. |
| `mapView.ts` | 2D canvas basemap: lines, neighborhood labels, street labels, box outline. |
| `panZoom.ts` | Camera for each plot: wheel and pinch zoom, drag pan, limits, `setLocked`. |
| `App.tsx` | State and layout. |
| `ColumnMenu`, `Timeline`, `SummaryPanel`, `WeekGrid`, `VisualOptions`, `OpacitySlider`, `InfoPanel`, `box.tsx`, `scatterAxes.ts` | UI pieces, as named. |

### Rendering model (`renderer.ts`)
1. **Density:** every point is drawn additively into an RGBA16F buffer.
   - Red holds density.
   - Green and blue hold the borough hue as a direction, so hues blend where boroughs meet.
   - Alpha holds the density of unselected calls (for fading and desaturating).
2. **Tone mapping:** `1 − exp(−density)`.
3. **Glow:** blurred at two sizes (near 0.3, far 0.75).
4. **Composite:** maps light to the gradient (passed as a `u_stops` uniform, so people can change it) and applies hue rotation for color-by-borough. Streets are drawn into an R8 target and combined with `max()`, so they show under the points without adding light.
5. **Brightness per point:** a coverage model.
   - `coverage = count × size² / plot pixels`, and weight = `POINT_WEIGHT × min(1, (0.6 / coverage)^0.95)`. Dense views stay detailed and look alike at any window size.
   - It uses the whole year's count, so brightness doesn't flicker while the date range is dragged.
   - On the map, brightness gets a boost for each doubling of zoom (`MAP_ZOOM_BRIGHTNESS`), scaled down in crowded views.
6. **Point size:**
   - Grows with zoom as `zoom^(ln 3.46 / ln maxZoom)`.
   - **Drawn at fractional sizes.** The point is drawn one pixel larger than its size, and the fragment shader lights each edge pixel by how much of it the point covers. That keeps each point's total light exact.
   - Points blend from square to round between 3 and 5 pixels, with circles brightened by 4/π to match.
   - On the zoomed-out map, points are 1 device pixel smaller, easing to full size by 4× zoom.
7. **Opacity sliders:** scale brightness by `8^((value − 50) / 50)`. The map's default is a further `8^−0.4` (what 30% on the slider used to give), because the map read too bright next to the chart.

---

## 4. Problems we hit, and what fixed them

- **Size and brightness jumped as you zoomed, worst on the first step.**
  - Cause: point sizes were rounded to whole pixels. A point sat at 1px, then jumped to 2px (4× the area), while the coverage model made it about 3× dimmer in the same step.
  - Fix: fractional sizes with coverage-weighted edge pixels, plus a slower home-shrink ease (above). Model the ramp per wheel step in a quick script before tuning; one notch is about 1.22× zoom.
- **The map started too bright.** It was lowered twice, first to the old 40%, then to 30%. Expect to tune this by eye against the new data.
- **The camera broke when a panel had no size,** for example when the window was hidden at load. Fix: a NaN guard in `panZoom.limited()`.
- **The wheel still zoomed the hidden chart camera in grid view.** Fix: `PanZoom.setLocked()`.
- **A drag registered as a click on a grid cell.** Fix: ignore clicks where the pointer moved more than 4px since it was pressed.
- **The box tool versus panning:** panning is turned off while drawing a box. Drags under 4px are slips, not boxes.
- **The grid's spacing was uneven with gaps.** Use a CSS grid with no gap.
- **The place could change while a box was drawn elsewhere** (logged in the UX review, not fixed). A box in one neighborhood combined with picking a different borough gives zero results.
- **Hot-reload errors after changing exports.** Vite may log failed reloads after you rename an export. Do a full reload before trusting console errors.
- **Hard-coded NYC data quirks:** the "Housing Conditions" category's names arrive in capitals, so `filters.ts` title-cases them. Expect similar quirks in other data.
- **Windows shell:** multi-line edits via heredoc and `sed` were fragile. Small Python edit scripts in the scratchpad worked reliably.

A UX review of the NYC app (14 pain points with recommendations, none fixed yet) is in a Claude Doc: https://claude.ai/artifact/DY5Vitdcy8Nscg6pv87EHt. Several items are worth building into a new app from the start:
- Zoom to and outline the chosen place.
- Keep the view in the URL.
- Hover readouts on the timeline and grid.
- A legend for brightness.

---

## 5. Hosting

- **GitHub Pages serves the app.** `vite.config.ts` uses `base: "./"`, and `.github/workflows/deploy-pages.yml` builds on each push to `main`.
- **Cloudflare R2 serves the data**, which keeps Pages under its 100 GB/month soft limit. The NYC data is about 29 MB gzipped per visit.
  - **Set this up from the start in a new app.** One bucket per app.
  - **Address:** a custom subdomain on `peteratwoodmaps.com`, named `<app>-data.peteratwoodmaps.com`. Use one level only, since the free certificate doesn't cover deeper subdomains. Not r2.dev, which is rate-limited.
  - **CORS rule on the bucket:** GET and HEAD from `https://peterincan95.github.io` and `http://localhost:5173`.
  - **Upload:** `scripts/upload_data.ps1 -Bucket <bucket> -Version <folder>`. It gzips each file and stores it with `Content-Encoding: gzip`, the right content type, and `Cache-Control: public, max-age=31536000, immutable`.
    - It uses a versioned folder (`2026-11/`). New data goes into a new folder, then the workflow's address changes.
    - It needs a one-time `npx wrangler login`, which is already done on Peter's machine.
  - **App:** `src/data.ts` reads `VITE_DATA_URL`, and falls back to `data/` beside the app for local development.
  - **Workflow:** sets `VITE_DATA_URL` for the build, then runs `rm -r dist/data`.
  - **Check after uploading:** each file's headers through the domain, and a SHA-256 of each downloaded file against the local copy.

---

## 6. Adapting to Boston

Everything below is a starting checklist. Verify each item against the actual export before designing around it.

### Data source and fields
- Boston publishes 311 service requests on Analyze Boston (data.boston.gov). Check which dataset or system covers the chosen year. Boston has changed 311 systems, and the column names differ between exports.
- **Column mapping:** rewrite the `FIELDS`, `DATES` and `DATE_FORMAT` mapping in `prep_data.py` for Boston's columns. You need, roughly:
  - The open time (and close time).
  - A type hierarchy that can fill category → complaint → detail. Boston's type and subject fields may give two levels rather than three; decide the menu columns with Peter.
  - The department.
  - Neighborhood, plus other geographies (city council district, ward, police district, ZIP).
  - Latitude and longitude. Check for placeholder coordinates such as City Hall or 0,0 defaults, and drop or flag them.
- **Time zone:** America/New_York, the same as NYC, so the DST handling carries over unchanged. Keep the year starting on a summer-time midnight (July → June). `winterTime` and `startWeekday` assume the year starts in summer time and contains exactly one winter-time stretch.
- **Volume:** expect far fewer requests than NYC's 3.8 million. Check the count.
  - The coverage model scales brightness by count automatically.
  - Re-tune `POINT_SIZE`, `MAX_ZOOM_GROWTH`, `MAP_MAX_ZOOM` and the map's default opacity by eye.
  - The download will be much smaller, but still use R2.
- **Grid precision:** Boston's bounds are much smaller than NYC's, so the uint16 grid is finer (well under a meter). Nothing needs to change.

### Places (the borough question)
- Boston has no boroughs. The tag's 3 "borough" bits (8 values) and color-by-borough need a replacement. Options:
  - A coarse grouping with no more than 7 values, plus 0 for none.
  - Repurpose the bits for a different geography.
  - Drop color-by-borough.
  - Ask Peter.
- Boston has about 25 neighborhoods, which fits the 9 neighborhood bits easily.
- **Place menu:** geography types would likely be Neighborhoods plus one or two of council districts, wards or police districts. Each needs a field in the data and boundary GeoJSON for its outlines and labels.
- **Hard-coded names to change:**
  - "New York City" in `filters.ts` (`buildPlaceMenu`) and `App.tsx` (map aria-label).
  - "Search boroughs and neighborhoods".
  - Borough names in `mapView.ts` and `renderer.ts` (line style, `BOROUGH_HUE_DEGREES`).
  - `InfoPanel` copy and `SEEN_KEY`.

### Basemap data
- **Boundaries:** find Boston neighborhood (and district) GeoJSON on Analyze Boston, then adapt `build_boundaries.py`'s file names and name fields.
- **Streets:** find a Boston (or MassGIS) street centerline dataset.
  - `build_streets.py` is written for NYC's CSCL fields (road type, truck routes, display level, width).
  - Map Boston's road class field onto the 3 tiers, and expect to rewrite the tiering rules.
  - Peter's NYC approach was to drop in the raw GeoJSON and let Claude filter and simplify it.
- **Map shape:** Boston's outline has lots of water and harbor islands. Check `MAP_FILL` and the pan margin at the home view.

### Categories
- Write a new `problem_groups.py` for Boston's types, grouped by what the caller reports (not by department). Propose the groups to Peter before using them.

### Suggested build order
This follows the NYC path without the detours.
1. Outline and questions.
2. Data prep.
3. Two plots with points.
4. Header menus.
5. Timeline.
6. Box select.
7. Zoom and pan.
8. Basemap and labels.
9. Summary panel.
10. Visualization options.
11. Chart views, including the week grid.
12. Streets.
13. Info panel.

Set up R2 hosting and the `dev`/`main` release flow before the first publish.
