# Changelog

All notable changes to **Tile Grid Map Pro** are documented here.

This project follows the Power BI custom visual four-part versioning scheme
(`major.minor.patch.build`).

---

## [1.3.1.0] — unreleased

### Fixed
- **Buying Pro did not turn Pro on.** The visual checked for the plan `tile-grid-map-pro-tcviz` while the offer sold
  the plan `tile-grid-map-pro`, so a buyer stayed on the free tier. Both plans now unlock Pro.
- **Clicking an empty cell cleared the selection.** Cells without data are drawn like the others, so a click on one
  looked like "the second tile does not get selected". It now does nothing; only a click outside the tiles clears.
  The whole cell of a tile counts as the tile (circles, *Size*, gaps, with the report zoomed too), and the dashed
  focus ring only shows when you move with the keyboard. Hovering an empty cell says *No data*.
- **Low values looked like empty cells.** The lightest colour of the default ramp was almost the grey of the cells
  without data, so with skewed data (a few large values) the map looked empty. The ramp now starts at a visible tint
  in every style; colours you set yourself do not change.
- **Square and hexagon tiles looked blurred.** The grid step had decimals (13.1 px), so the gap between tiles was
  1 or 2 px and the edges were soft. The grid now sits on whole pixels: even gaps and sharp edges.
- **With *Show Cell Borders* on, the map read as a mesh.** Every empty cell had an outline, hundreds of them, and the
  tiles with data got lost unless you zoomed in. Borders now go on tiles with data only; empty cells stay flat
  (high contrast keeps every outline).
- **Right-click on a tile that adds up several rows** opened the menu for the first row only, so *Include*, *Exclude*
  and *Drill through* acted on one row of the tile. It now opens the visual's menu, as the other TCViz visuals do; a
  tile with a single row keeps its own menu.

### Changed
- **Text sizes are in points, like the native visuals.** *Label Font Size* and the legend *Text Size* are now read in
  pt (they were px), so the same number gives the same size as in any other visual of the report. Defaults: 9 pt for
  labels and legend. A size you set by hand looks a third larger than before.
- The default font is the one Power BI uses (Segoe UI, with its web font in the service and on Mac).

## [1.3.0.0] — 2026-11-22

### Added
- **Style template**, the first card of the format pane, as in the rest of the TCViz collection. *Report theme* (the
  default) takes the colour ramp from the first data colour of the report theme, the diverging ends from its good/bad
  sentiment colours and the legend ink from its secondary text colour. Six collection styles (Pro): Boardroom, Ledger,
  Editorial, Signal, Aurora and Terrace, each with its own ramp, empty-tile colour, legend ink (serif font in Ledger and
  Editorial), border colour, selection ring and visual background (dark in Boardroom and Aurora), with a small margin so the map does not touch
  its edge. A colour you set yourself still wins, and
  choosing a style clears the saved colours it defines. Without a licence, choosing one draws it under the Pro preview
  watermark; reading view shows Report theme.

- **The Pro preview watermark is the one of the whole TCViz collection**: a centred notice with a light band that
  names the Pro features in use, instead of a large rotated outline over the map.

- **Pick a range in the legend.** Click a class, a colour rule or a category in the legend, or drag across the
  colour gradient, and the map keeps only the tiles in that range at full colour and says how many they are and what
  share of the total they add up to ("12 of 45 tiles in the range · 63% of the total"). Click it again, or click the
  gradient without dragging, to clear it. It only affects the map: it does not filter the report and is not saved.

- **Target (Pro).** A new *Target* field well: each tile is coloured by its variance against the target, on a
  diverging scale centred on 0 % (below target / on target / above target) and symmetric, so +10 % and −10 % weigh the
  same. The scale ends at the 95th percentile of the variances, so one tile with a tiny target does not wash out
  the rest; tiles beyond it saturate and the legend says so (≤ / ≥). The legend, tile labels and colour rules read in variance (rule thresholds typed as shown: 10 means +10 %); the tooltip shows the actual value, the target and
  the variance. Without a licence it is drawn under the Pro preview watermark.

- **Label content.** *Map Settings → Label Content*: Auto (as before), Value, Name, or Name and value in two lines,
  like the tile maps in newspapers. Names that do not fit are shortened with "…"; nothing is drawn below 8 px or
  wider than its tile.

- **Highlighting from other visuals.** Click a bar or a slice in another visual and the map keeps every tile in
  place, showing the matching ones in full colour and dimming the rest, like the built-in visuals, instead of
  filtering the map down. Needs a measure in Value, Size, Target or Tooltips; a highlight that matches no tile dims
  the whole map.

- **On-object formatting.** With *On-object interaction* on in Power BI Desktop, select the tiles, the tile labels or
  the legend on the canvas and format them there: tile shape, labels, empty tiles and borders, empty-tile and border
  colour; label size; legend position, font, size and colour. Each one links to its card in the format pane. While
  formatting, a click selects what to format and does not filter the report.

- **Twelve languages.** The format pane, the start screen, the on-canvas messages (rows not shown, file errors), the
  tooltips, the Pro preview watermark and the licence notice follow the language of Power BI: English, Spanish,
  Portuguese (Brazil and Portugal), French, German, Italian, Dutch, Polish, Japanese, Chinese (Simplified) and Korean.
  Until now only the format pane was translated, and only into Spanish.

### Changed
- **Thinner borders on small tiles.** *Border Width* is now a maximum: on small tiles the border thins with them (2 % of
  the tile, never below 0.15 px) so it no longer eats the colour, and the setting goes down to 0.1.
- **The free colour ramp follows the report theme** instead of a fixed blue, also in published reports that never set
  a colour.
- **Numbers use your model's format and the report language.** Tiles, legend, colour-rule legend and tooltips now
  show each measure with its own format string (currency, percentage, decimals) and the report's locale, like the
  built-in visuals, with automatic units (K, M, bn). Percentages are never scaled. *Decimal Places* in Map Settings
  still applies when you set it; otherwise the measure's decimals are used. Tiles that count rows show whole numbers.
- **Text shrinks with the visual.** Below about 760×440 the legend, messages and the start screen scale down with the
  visual (to 60 %, never below 8 px), so the map keeps its room in the small tiles of a real report page. Larger
  visuals keep the sizes you chose.
- **Tile labels are never smaller than 8 px.** They used to go down to 5 px; a label that does not fit at 8 px is not
  drawn. The default label size is now 8 px.

### Fixed
- "Other" in the legend and "(Blank)" for an empty category were always in English; they follow the language now.
- Esc cleared the selection even where the report does not allow interaction.
- The visual's stylesheet was never packaged (it imported a file that no longer exists in the Power BI API), so the
  package shipped without CSS. It did not show because everything else is styled inline.
- Resolving the licence or dropping a TopoJSON file repainted the visual through a second update, which sent Power BI
  an extra rendering event. Each update now reports exactly one start and one finish.

---

## [1.2.0.0] — 2026-09-23

### Fixed

- **The purchase path was broken.** `notifyLicenseRequired` was raised first and `notifyFeatureBlocked` second, in the same update. Power BI shows one notification at a time and the last call replaces the previous one, so the banner wiped out the persistent Upgrade bar; when the banner faded some ten seconds later, a free user who had just reached for a Pro feature was left with **no way to buy at all**. The sequence is now: clear any standing notice, raise the banner naming the feature, and raise the Upgrade bar 10.5 seconds later, once the banner has gone. The timer is cancelled in `destroy()`, because Power BI recreates the visual on every page change and a live timer would notify on behalf of a map that no longer exists.

### Fixed (also new in this release)

- **The watermark did not go away when the Pro settings were turned off.** Two causes. The
  colour overrides were detected by the *presence* of the property in `metadata.objects`, and
  Power BI keeps a property written there for good once it has been touched — even after the
  user puts the colour back to its original value — so "custom scale colours" stayed on the
  list for ever. It now compares the **value** against the free default. A legitimate value can
  never be a sentinel; this is the same fault that cost a release in Pareto Chart Pro. The
  second cause was introduced with the preview itself: the labels were computed *before* the
  render, but `_hasSize` and the row count are filled in *during* it, inside `scan()`, so
  removing the Size field left the watermark up for one more update. The keys are still
  computed first, because the render needs them to decide what to draw, but the labels are
  recomputed afterwards with fresh data. A third case came from the same root: `_stats` was
  never reset when the data went away, so removing the Latitude field left the "more than
  500 rows" watermark up for good — the landing page renders without calling `scan()`, and
  the previous row count simply survived. The counters are reset on that path, and the
  watermark is never drawn over the landing page: with no data there is no Pro feature being
  drawn, so there is nothing to mark.

### Added

- **Pro preview.** A free user who chose a hexagon tile, a diverging scale, custom colours or a size measure saw the setting **silently reverted** — the map simply carried on as before. That does not read as "there is something here to buy", it reads as a visual that ignores you. Those features are now drawn *working*, under a "Pro preview" watermark that names them, while you edit a report without a licence. In reading view — and anywhere the licence cannot be read, such as Publish to Web, embedding or export — the free result renders with no watermark and no prompt, so a published report never uses a feature nobody paid for. The preview is granted **per feature**, never in bulk: inserting the visual hands out nothing, because nothing has been asked for yet.

### Changed

- **The format pane is available in Spanish.** It was always going to be English: `capabilities.json` had **zero** `displayNameKey`, `settings.ts` had none either, `stringResources` in the manifest was an empty array, and `FormattingSettingsService` was built without a localization manager — so even the `en-US` folder that existed was a dead file nobody read. There are now 100 keys in `en-US` and `es-ES`, covering the five cards, the 34 pane settings, the seven field wells, their descriptions, every enumeration value and all 27 grid names. Six entries are identical in both languages because the country is spelled the same.
- **Toolchain on current versions.** Tools 7.2.1, API 5.11.1 (the manifest still declared 5.10.0), TypeScript 5.5.4 and the `qs`/`uuid` overrides. `npm audit` reports 0 vulnerabilities, lint runs over four files with no errors, and `pbiviz package --certification-audit` — the official check for `fetch`, `XMLHttpRequest` and `eval`, which needs tools 6.1.0 and could not be run before — finds no external requests.

---

## [1.1.0.0] — 2026-09-14

### Fixed
- **Licence never matched a paying customer.** `spIdentifier` is the full Service
  ID (`publisher.offer.plan`); it is now accepted when it ends with
  `.tile-grid-map-pro-tcviz`.
- A Pro customer stayed limited to 500 rows after the licence arrived (the row
  cache was not rebuilt).
- Coastal points (Barcelona, Valencia, Porto, New York, Miami, Perth, Osaka…) were
  silently dropped by the land masks. They are now snapped to the nearest land cell
  within 3 cells, and rows truly outside the map are counted on screen.
- Blank values were counted as 0 (wrong averages and minimums) and blank
  coordinates as 0,0.
- The default aggregation summed already-aggregated fields. New default
  **Auto (from field)** follows the field-well aggregation (Sum / Average / Min /
  Max / Count); model measures default to Sum, and the tooltip names the
  aggregation used.
- The legend is now drawn from the same scale as the tiles (diverging midpoint,
  free palette, minimum excludes empty cells). With colour rules on it shows one
  swatch per active rule with its condition (e.g. "< 0", "0 – 100", "> 100",
  thresholds formatted like the field) plus "Other"; with the categorical scale it
  lists the categories and their colours.
- High contrast now encodes the value by opacity.
- Ctrl multi-select highlighted only one tile.
- Clicking the background left the selection ring visible.
- TopoJSON: MultiPolygon regions are one region; the tooltip shows the region name;
  projected-coordinate files are detected and explained; invalid or oversized files
  are explained.
- Number formatting respects the locale, the field's percent format and 0 decimals;
  no more "1000K".
- Colour rules (the visual's own 3-rule card): rule 3 default changed to `> 100` (was `>= 0`, which
  matched everything); empty thresholds are ignored; the Enable switch moved to the
  card header; thresholds for a percent field are typed as shown (25 for 25%).
- Labels are only drawn when they fit.
- "Show Empty Cells" and legend "Position" (Top / Bottom; Right removed) now work.
- Legend text font, size and colour are configurable (Format → Legend).
- Tiny viewports no longer draw broken tiles.

### Added
- **Tile Shape** (Map Settings): Square (Free), Circle (Pro), Hexagon (Pro).
  Hexagons use offset rows (odd rows shifted half a tile).
- **Legend text options** (Format → Legend): Font, Text Size, Text Color (Free).
- **Category** data role (Grouping, max 1), used by the **Categorical (Pro)** scale:
  each tile takes the category with the most rows; the 12 categories covering most
  rows get the report theme's colours (stable per category across filters) and the
  rest share a grey "Other". The legend lists the categories (up to 2 rows, long
  names shortened) and the tooltip shows "Category: X (+N more)". Without a
  Category field, Categorical colours by the first Label, with no legend.
- **Size (Pro)** data role (Measure, max 1): a second measure scales each tile's
  area (colour = Value, size = Size). Shown in the tooltip. Not applied in Custom
  TopoJSON mode.
- **Quantile (Pro)** scale type: 5 classes with an equal number of cells each,
  coloured from Color Min to Color Max; the legend shows the classes with their
  break values, so one outlier no longer washes out the map.
- **Correct Latitude Distortion** (Map Settings, Free, on by default): tiles take the
  real ground proportion of each cell at the map's mid-latitude, so northern
  countries (Norway, Sweden, Canada) are no longer stretched.
- **Keyboard navigation:** arrow keys move focus, Enter / Space select,
  Ctrl+Enter multi-selects, Esc clears, Shift+F10 or the context-menu key opens the
  context menu.
- Bookmarks and external selections are reflected on the tiles.
- On-screen row notes: "Showing the first 500 of N rows", "Power BI sent the first
  30,000 rows", and how many rows were not shown (outside the map / without
  coordinates).

### Changed
- Finer default grids for Canarias and Hawaii: each cell is split 4×4 (about 380
  and 240 tiles instead of 24 and 15), so the islands read in detail.

### Removed
- TopoJSON URL option — the visual no longer makes any network request. Custom
  TopoJSON is loaded only by drag & drop and saved in the report.
- "Pro Settings → Show Pro Pill" and the in-visual "Upgrade" message; Power BI's
  own licence notifications are used instead.
- Unused format options, the unimplemented `supportsHighlight` /
  `supportsSynchronizingFilterState` flags, unused dependencies and dead code.

### Security / compliance
- No `innerHTML`; ESLint (`eslint-plugin-powerbi-visuals`) clean.

---

## [1.0.0.5] — 2026-08-09

### Added
- **30-day free trial** — users without a paid license are granted full Pro
  access for 30 days via the AppSource trial plan, unlocking all Pro features
  during the trial period.

---

## [1.0.0.4] — 2026-08-02

### Added
- **Configurable tooltip decimals** — new *Tooltip Decimal Places* setting in
  Map Settings (0–6, default 2).
- **TopoJSON persistence** — boundary files loaded by drag-and-drop are now
  stored inside the `.pbix` and survive closing and reopening the report. No
  need to re-upload after every session.
- **Drag-and-drop TopoJSON loading** — drop a `.json` / `.topojson` file
  directly onto the visual instead of hosting it at a URL.
- **Per-field tooltip aggregation** — each tooltip measure is now aggregated
  using its own aggregation type, so a Sum field and an Average field in the
  same tooltip both report correctly.

### Changed
- **Faster TopoJSON rendering** — added a bounding-box prefilter before
  point-in-polygon testing, and cached the scan result per dataView. Settings
  changes no longer re-run the geometry pass.
- **Automatic aggregation detection** — the visual reads the aggregation type
  from the field's metadata (query name, display name and aggregate values)
  rather than assuming Sum. *Value Aggregation* remains available as a manual
  override.

### Fixed
- Tooltip values were computed from the first row in a cell instead of the
  aggregate of all rows.
- Sum aggregation was applied to fields defined as Average.
- Clicking a selected cell or polygon a second time did not deselect it.
- Deselection failed on cells containing more than one data point, because the
  cross-filter re-render cleared the selection state from the DOM.
- Selecting "All" in a slicer did not clear the map selection — it required an
  extra click on empty space in the visual.
- Conditional formatting Rule 2 did not behave as a between-range test.

### Documentation
- Rewrote the support page: it previously described Location/ISO-code field
  wells and features that do not exist in this visual.
- Added a video walkthrough: https://www.youtube.com/watch?v=LnTb3qHsHdg
- Privacy Policy now documents the drag-and-drop file path and `.pbix`
  persistence explicitly.
- Terms of Use now list Custom TopoJSON under the Pro tier, and add a clause on
  user-supplied boundary files.

---

## [1.0.0.3] — 2026

### Added
- Custom TopoJSON mode (Pro) with point-in-polygon assignment of coordinates.
- Conditional formatting with three rules, including a between-range rule.
- Accessibility card: cell borders, border colour and width, selection ring
  colour and width.
- Configurable label minimum tile size for responsive label hiding.

### Changed
- Rendering rewritten to build SVG as a single string and parse it in one pass,
  replacing per-cell DOM node creation.
- Event handling moved to delegation — one listener on the SVG root instead of
  one per cell.

---

## [1.0.0.0] — 2026

Initial release.

- Tile grid maps for 27 countries and regions.
- Latitude / longitude binding with automatic grid cell assignment.
- Value aggregation: Sum, Average, Count, Min, Max.
- Sequential, diverging and categorical colour scales.
- Tooltips with up to 10 additional measures.
- Legend with configurable position.
- High contrast support, cross-filtering, multi-selection and context menu.
- Free tier limited to 500 data points; Pro tier without the 500-point cap.

---

[1.1.0.0]: https://github.com/tinocallarisa-web/tile-grid-map-pro
[1.0.0.5]: https://github.com/tinocallarisa-web/tile-grid-map-pro
[1.0.0.4]: https://github.com/tinocallarisa-web/tile-grid-map-pro
[1.0.0.3]: https://github.com/tinocallarisa-web/tile-grid-map-pro
[1.0.0.0]: https://github.com/tinocallarisa-web/tile-grid-map-pro
