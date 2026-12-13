# Visual Analysis

From dimensions and measures to interactive dashboards — everything is drag and drop, no frontend code required. Erupt Cube provides full BI capabilities: multiple chart types, multi-dimensional filters, and a flexible grid layout system.

## Dashboard Overview

A store-sales dashboard built on the semantic model: filters for city, category and open date across the top, then KPI cards for revenue and store count, a map of revenue by state, a pie chart by category and a bar chart by city.

<img src="/cube/dashboard.png" width="900">

## Drag-and-Drop Workflow

Drag a dimension or measure from the field panel onto the canvas to generate a chart instantly — no configuration code at any point.

1. **Drag in dimensions** — pick dimensions (channel, city, date, ...) from the left field panel and drop them on the chart's X axis or grouping area.
2. **Drag in measures** — pick numeric measures (order count, revenue, ...) and drop them on the Y axis or value area; the chart refreshes with aggregated results.
3. **Switch chart types** — click the type switcher in the chart's top-right corner to flip between bar, line, pie, and more with one click, no reconfiguration.
4. **Adjust layout and size** — move chart cards around the grid, drag corners to resize, then save to publish the dashboard.

## Chart Types

Ready out of the box, covering common business analysis scenarios — no extra plugins.

| Chart type | Best for |
| --- | --- |
| 📊 Bar chart | Category comparison, rankings |
| 📈 Line chart | Trends, time series |
| 🥧 Pie chart | Proportions, category breakdown |
| 🔵 Scatter plot | Correlation, distribution |
| 📉 Area chart | Cumulative volume, stacked trends |
| 🟦 Heat map | Density, cross analysis |
| ⬜ Table | Detail rows, multi-dimensional comparison |
| 🔢 KPI card | Core metrics, period-over-period trends |
| 🗺️ Map <Badge type="tip" text="v2.1.1+" /> | Regional distribution, geographic analysis |
| 🏆 Ranking `RANKING` <Badge type="tip" text="v2.5.0+" /> | A dimension ordered by a measure, a bar under each row, optional auto scroll; clicking a row filters by its value |
| 🔢 Flip counter `FLIP` <Badge type="tip" text="v2.5.0+" /> | A KPI whose digits roll |
| 🧮 KPI group `KPI_GROUP` <Badge type="tip" text="v2.5.0+" /> | Several measures side by side, each with its trend |
| 💧 Liquid chart `LIQUID` <Badge type="tip" text="v2.5.0+" /> | A percentage as the level of a liquid |

These four work on dashboards and [data screens](#data-screen) alike. The flip counter, the KPI group and the KPI card share the number format, the font and the comparison settings. As of 2.5.0 the year-over-year / month-over-month comparison sends its dates as the filter wrote them (no longer as UTC text), moves by calendar month, and works for a date range that is a cube parameter; the report dialog says when the compared filter has no range yet.

### Map Report <Badge type="tip" text="v2.1.1+" />

A choropleth map backed by ECharts geo rendering:

- **GeoJSON source**: select from the built-in map registry (code + name + uploaded GeoJSON file) or provide a GeoJSON URL manually
- **Region matching**: match data by region name or administrative division code (adcode)
- **Interaction options**: toggle zoom/roam and region labels
- **Drill-down linkage**: clicking a map region triggers drill-down filtering, with all other charts responding in sync

## Filter Types

A variety of filter widgets with linked filtering — all charts respond to the same filter context.

| Filter | Description |
| --- | --- |
| 🔽 Dropdown | Single-value enum filter |
| 📅 Date range | Start/end date interval |
| 🔢 Numeric range | Min/max bounds |
| 🔍 Fuzzy search | Keyword matching |
| ☑️ Multi-select | Multi-value IN filter |
| 🔘 Radio | Mutually exclusive options |
| 📆 Relative time | Presets like last 7 days / this month |

## Layout & Interaction

| Capability | Description |
| --- | --- |
| 🖱️ Drag to build | Drop dimensions and measures from the field list to create charts instantly |
| ⊞ Grid layout | Dashboards align to a grid system; cards snap neatly into place |
| ↔️ Free resizing | Drag card corners to resize and allocate space per chart |
| 👁️ WYSIWYG | Edit and preview modes stay in sync in real time — changes show immediately |
| 🔽 Linked filtering | Any filter change updates every chart on the dashboard simultaneously |

## Data Screen <Badge type="tip" text="v2.5.0+" />

A data screen is a type of dashboard: a canvas at a fixed design resolution, scaled to the display, on which reports and decorative widgets are **placed freely** instead of on the grid — made for a wall display in a control room or a showroom.

![Data screen](/cube/data-screen.png)

### Creating one

When adding a dashboard, pick **Data Screen** as its "Type" (`CubeDashboard.type = SCREEN`; the other choice is a plain `DASHBOARD`). The type is chosen at creation and read-only afterwards; dashboards created before the upgrade have none and are read as plain dashboards. A screen is the same entity, routes and menu type as a dashboard and shares its draft / publish workflow.

The row operation "Preview" opens the published screen without the admin layout (`/fill/cube/{code}`): that is the URL to put on a wall display.

### Canvas and layout

| Setting | Description |
| --- | --- |
| Design resolution | `width` × `height`, 1920 × 1080 by default |
| Fit | `contain` (keep the ratio, whole screen visible) / `width` (keep the ratio, fill the width, scroll vertically) / `stretch` (fill both ways) |
| Background image | Uploaded in the designer (png / jpg / jpeg / webp / gif, up to 10 MB), stretched over the display |

Besides its grid position, each report carries a `frame` in pixels of the design resolution (`x`, `y`, `width`, `height`, `rotate`), so the two layouts never overwrite each other and switching loses neither. Reports may overlap; the order of `reports` is the layer order, the last one in front.

### Editor

- **Drag, resize, rotate and snap**, accurate at any stage zoom; multi-select (shift / ctrl click, marquee, select all), align and distribute, group / ungroup
- **Layer panel** (left): order, lock, hide; a locked report lets a click through to what lies below. **Property panel** (right): frame, opacity, panel style, a KPI's number format, and everything a widget shows
- **Rulers and guides**: rulers follow zoom and pan, and guides pulled out of them are snapped to (kept per dashboard in the browser, not in the DSL)
- **Context menu** on a report, its layer row or the empty canvas, acting on the selection
- Undo / redo (screen settings and filter definitions included), copy / paste / duplicate, arrow-key nudge, delete; zoom and pan of the stage
- `?` opens the shortcut sheet; `Ctrl` / `Cmd` + `S` saves and stays in edit mode; unsaved edits ask before the tab is closed or the designer is left

### Widgets

Besides charts a screen holds widgets that read no data: text `LABEL`, image `IMAGE`, border `BORDER`, divider `DIVIDER`, clock `CLOCK`, web page `IFRAME` (sandboxed) and video `VIDEO`.

### Look

The overall look of a screen is set in three tabs of the settings dialog:

| Setting | Description |
| --- | --- |
| Accent color | One color for the stage chrome (marks, brackets, rules, glow, progress bars) |
| Chart palette | `tech`, `neon`, `ocean`, `warm`, or `accent` (tints derived from the accent color); a single-series chart takes the first color |
| Title bar | Four layouts: `left` (title left, clock right), `center` (title centered over a rule), `plate` (title centered on a plate hanging from the top edge), `lines` (title centered between two lines); title size and color, a logo in place of the mark, clock switch and format |
| Type | Panel title size and color; number font `mono` / `condensed` / `sans` (default); chart font size |
| Panel style | `none`, `border`, `corner`, `bracket`, `glow`, `chamfer`, `headline`, `glass`, `grid`, `aurora`, `scan` (hologram), `flow` (flowing light), `raised`; a single report may pick its own or "same as screen" |

A figure rolls to each new value when the data refreshes, and a table can scroll its rows by itself. A screen's filters sit on one scrolling line with dark controls of their own, leaving the application theme alone; an eye button at the right end of the filter bar hides it, and a filter button brings it back (among the hover tools on a published screen, in the zoom control in the designer). That choice is kept per dashboard in the browser.

## Prerequisites

Visual analysis relies on the semantic model layer. Complete the setup in this order:

1. **[Connect a data source](/en/modules/pro/erupt-cube/datasource)** — configure the JDBC connection (MySQL, ClickHouse, PostgreSQL, ...) in the Data Source module.
2. **[Define semantic models](/en/modules/pro/erupt-cube/semantic-model)** — configure dimensions, measures, and SQL templates in the semantic layer to give charts business-friendly fields.
3. **Create a dashboard** — open the Dashboard module, click "New", and build your board by drag and drop.
