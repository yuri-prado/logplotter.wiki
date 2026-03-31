# Using the LogPlotter Web App

The SPA centers around two drop zones, brushes, and a Plotly canvas.

## Workflow
1. **Database drop area** (`drop-area`): Accepts `.dbc` or `.sym` files. When a file lands, `main-db-loader.js` validates the extension, displays the name, and populates filters by calling `databaseHandler.extractDropdownContent()`. Unique IDs, message names, senders, and signals appear in the filter controls so you can narrow down the signals you want to graph.
2. **Log drop area** (`drop-area-log`): Accepts `.blf`, `.trc`, or `.asc` logs. `main-log-loader.js` parses the file (`parseBLF`, `parseTRC`, or `parseASC`), builds the unified log array via `buildUnifiedLog()`, and enables the “Generate Plot” button once both files are ready.
3. **Signal selection UI**: `sidebar-main.js` populates checkbox groups, filter dropdowns, and the brush sidebar so you can pick exactly which signals to include. The gear sidebar exposes axis or color controls, while `sidebar-brush.js` lets you define ranges of interest.
4. **Plot generation**: `plot.js`, `plot-axismanager.js`, and `plot-deltacursor.js` combine the selected signals into a Plotly trace that supports zooming, panning, and hover tooltips. The hero section links to `images/demo.png` for a sense of the polished UI.
5. **CSV exports**: `csv-export.js`’s `downloadTracesAsCSV()` walks through every trace’s `x`/`y` data, assembles a time-sorted table, converts timestamps to Excel serial numbers for compatibility, and triggers a browser download. It gracefully warns when invoked before a graph exists.

## Controls & Feedback
- UI notifications surface via `showToast()` when invalid files arrive.
- Database drag-and-drop updates the text to `Load your Database here.` when nothing is selected and shows file names when parsed.
- Plot generation remains disabled until both database and log are validated, preventing partial state.
- Tooltips (`showTooltip`/`hideTooltip`) provide inline context above the Plotly canvas.
