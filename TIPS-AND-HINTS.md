# Tile Grid Map Pro — Tips & Hints
**Version 1.3.1.0 · Free and Pro · tcviz.com**

---

## What's new in 1.3.1.0

- **Buying Pro** now turns Pro on with either plan of the offer.
- **Selecting** — the whole cell of a tile selects it (small circles, Size). Empty cells: hover one, *No data*; a click on it no longer clears your selection.
- **Right-click** on a tile of several rows opens the visual's menu.
- **Sizes in points** — Label Font Size and legend Text Size work like in the native visuals (9 pt by default).
- **Clearer map** — the lightest colour no longer looks like an empty cell; squares and hexagons are sharper.

## What's new in 1.3.0.0

- **Pick a range in the legend** — click a class, rule or category, or drag across the colour bar. Only the tiles in that range stay in full colour, and the note under the map says how many they are and their share of the total. Click again to clear. The report is not filtered.
- **Target (Pro)** — drop your budget into Target. Tiles below plan take the negative colour of the theme (red in most), the others the positive one; the tooltip shows actual, target and variance. There is no switch: remove the field to go back.
- **Label Content** — Name and value puts the name above and the value below, like a newspaper tile map.
- **Style template** — Report theme (free) follows your report theme; six collection styles (Pro).
- **Highlighting** — click another visual: the map keeps every tile and dims the ones that do not match.
- **On the canvas** — with On-object interaction on in Desktop, click the tiles, the labels or the legend to format them right there.

**Updating from 1.3.0:** Label Font Size and legend Text Size are now points, like the native visuals. A size you set by hand looks a third larger: lower it (e.g. 12 → 9).

**Updating from 1.2:** reports keep their settings. The free colour ramp now follows the report theme instead of a fixed blue.

## Getting started

1. Add **Tile Grid Map Pro** from the Visualizations pane.
2. Put a latitude column in **Latitude** and a longitude column in **Longitude** (decimal degrees, e.g. 40.4168 and -3.7038).
3. Put a number in **Value** — it colours each tile.
4. Format pane > **Map Settings** > **Country / Region**.

No shapefiles, no GIS setup, no code.

Walkthrough video: https://www.youtube.com/watch?v=iCXAk3kI9nE

## How the map is built

1. **Coordinates** — rows with a blank latitude or longitude are skipped ("without coordinates").
2. **Tile** — each point goes to its map cell. A coastal point that lands in the sea moves to the nearest land cell within 3 cells. Farther points count as "outside the map" — filter other countries out with a slicer.
3. **Aggregate** — the rows in a tile are combined (Auto follows the field well; model measures use Sum). Blanks are ignored.
4. **Colour** — colour rules first (if enabled), then Target (Pro) or the colour scale. Tiles without a value use No Data Color.

Notes under the map tell you how many rows were not shown and why.

## Field wells

| Field well | What it does |
|---|---|
| Latitude / Longitude | Required. Decimal degrees, WGS84. |
| Value | Number that colours each tile. Needed for Target. |
| Size (Pro) | Second measure: bigger value, bigger tile. Not used with Custom TopoJSON. |
| Target (Pro) | Budget or plan: each tile is coloured by its variance against it. |
| Tooltips | Up to 10 extra fields on hover. Report page tooltips work too. |
| Label | City or region name, shown in tooltips and on the tiles (see Label Content). |
| Category | Group for the Categorical (Pro) scale: each tile takes its most frequent category. |

**Rows:** Free uses the first 500 rows; Pro uses all rows up to 30,000 (Power BI's limit).

## Format pane

- **Style template** — Report theme (follows your report theme) · Boardroom, Ledger, Editorial, Signal, Aurora, Terrace (Pro)
- **Map Settings** — Country / Region (27 maps + Custom TopoJSON Pro) · Tile Shape (Square; Circle, Hexagon Pro) · Correct Latitude Distortion · Value Aggregation (Auto, Sum, Average, Count, Min, Max) · Show Empty Cells · Show Cell Labels · Label Content (Auto, Value, Name, Name and value) · Label Font Size · Label Min Tile Size · Decimal Places
- **Color Scale** — Sequential · Quantile (Pro) · Diverging (Pro) · Categorical (Pro) · Color Min / Mid / Max (Pro) · No Data Color
- **Conditional Formatting** — the visual's own 3 colour rules. Turn on Enable Rules in the card header. For a percent field (or with Target) type 25 for 25%.
- **Accessibility** — cell borders (Border Width is a maximum: thinner on small tiles), selection ring colour and width
- **Legend** — Show Legend · Position (Bottom / Top) · Font · Text Size · Text Color

## Free vs Pro

| Feature | Free | Pro |
|---|---|---|
| 27 built-in maps | yes | yes |
| Rows used | first 500 | up to 30,000 |
| Style template | Report theme | + 6 styles |
| Tile shape | square | + circle, hexagon |
| Pick a range in the legend | yes | yes |
| Label content (value, name, both) | yes | yes |
| Colour rules (3) with legend | yes | yes |
| Aggregation, labels, legend, tooltips | yes | yes |
| Highlighting, on-object formatting, 12 languages | yes | yes |
| Keyboard, high contrast, cross-filter | yes | yes |
| Sequential colours | report theme ramp | your colours |
| Target (variance against a target) | no | yes |
| Quantile, diverging, categorical scales | no | yes |
| Size role | no | yes |
| Custom TopoJSON regions | no | yes |

**Try Pro before you buy:** while you edit a report without a licence, a Pro feature you turn on is drawn working, under a "Pro preview" notice that names it, and Power BI shows its own notice with the Upgrade option. Turn the setting off and the notice goes with it. In reading view — and wherever Power BI cannot check licences, such as Publish to Web, embedding or export — the free result is drawn with no notice, so a published report never uses a feature you have not paid for.

## Tips

1. **Plan vs actual** — actuals in Value, budget in Target (Pro), Label Content > Name and value.
2. **Where are we strongest?** — drag across the right end of the legend bar: the note gives the count of tiles and their share of the total.
3. **Averages** — a model measure is summed per tile. Choose Average in Value Aggregation for ratios.
4. **Pick the scale** — Sequential for volume · Quantile (Pro) when one outlier washes out the rest · Diverging (Pro) for values around zero · Categorical (Pro) for groups.
5. **Colour rules win** — rules are tested 1 > 2 > 3; the first match colours the tile. The legend lists each rule plus "Other".
6. **Volume and rate** — rate in Value (colour), volume in Size (Pro).
7. **Labels** appear only where they fit (8 px or more) — enlarge the visual, lower Label Min Tile Size or choose Name.
8. **Drill-down without building one** — a report page tooltip (Format > General > Tooltips) is filtered to the tile under the pointer.
9. **Keyboard** — arrows move, Enter/Space select, Ctrl+Enter adds, Esc clears, Shift+F10 context menu.

## Your own regions (Pro)

1. Country / Region > Custom TopoJSON (Pro).
2. Drag a TopoJSON file onto the visual (longitude/latitude, WGS84, max 5 MB).
3. Each polygon or multipolygon is one region; its name comes from the file's name property.
4. The file is saved in the report — save the .pbix after dropping it.

No network requests. Simplify big files at mapshaper.org first.

## Troubleshooting

- **Rows "outside the map"** — wrong Country / Region, Latitude and Longitude swapped, or rows from other countries (filter them).
- **Most of the map is dimmed** — a range is picked in the legend (click it again), a tile is selected (click the background) or another visual is highlighting the map.
- **All tiles the same colour / rules not applying** — check Enable Rules in the card header; for percent fields type 25, not 0.25; Rule 2's range may catch everything first.
- **Legend missing** — Show Legend off, no tile has a value, or Categorical without a Category field.
- **Average looks like a sum** — set Value Aggregation to Average.
- **Labels not showing** — turn on Show Cell Labels; labels only appear where they fit.
- **TopoJSON not loading** — needs Pro (or the Pro preview while editing), a TopoJSON (not GeoJSON) file with polygons, under 5 MB, in longitude/latitude. The note under the map says what failed.

---

Support: https://tinocallarisa-web.github.io/tile-grid-map-pro/support.html · support@tcviz.com
