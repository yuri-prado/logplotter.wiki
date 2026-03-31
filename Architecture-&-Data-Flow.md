# Architecture & Data Flow

1. **Control flow**
   - `app/index.html` bootstraps the view by loading `scripts/navbar.js` and `scripts/main.js`. The landing hero and CTA are purely static, but all interactive behavior lives under `app/scripts/`.
   - `main.js` wires drag-and-drop events, calls into `databaseHandler`/`log` globals, and orchestrates sidebar population plus Plotly rendering.

2. **State holders**
   - `databaseHandler` (from `main-db-loader.js`) maintains the loaded database and exposes helper methods like `getDropdownContent()`, `resetDatabase()`, and `extractDropdownContent()`.
   - The `log` array (in `main-log-loader.js`) stores parsed CAN messages, managed via `isLogLoaded()`, `resetLog()`, and `buildUnifiedLog()`.
   - `window` helpers such as `showTooltip`, `hideTooltip`, and `databaseHandler` exist for legacy scripts (sidebar modules and tooltips).

3. **Plot generation**
   - Sidebar modules (`sidebar-main.js`, `sidebar-brush.js`, `sidebar-gear.js`) translate UI choices into Plotly trace requests.
   - Plot-related scripts (`plot.js`, `plot-axismanager.js`, `plot-deltacursor.js`) drive the Plotly charts, handling axes, cursor deltas, and trace creation.
   - `csv-export.js` takes those traces, normalizes the timestamps (Excel serial numbers), and uses the browser download API when exporting.

4. **Diagram reference**
   - `LogPlotter.drawio` captures this pipeline visually; refer to it for how the database + log files flow through parser modules, into `databaseHandler`/`log`, and ultimately into Plotly.

This architecture keeps parsing, UI, and plot rendering separated so that new parsers, custom brushes, or export formats can be introduced without rewriting the entire flow.
