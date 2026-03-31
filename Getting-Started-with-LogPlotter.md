# Getting Started with LogPlotter

1. **Clone the repo**
   ```bash
   git clone https://github.com/ypprado/logplotter.git
   cd logplotter
   ```
2. **Install Node.js (>=18 LTS recommended)** so Babel, Jest, and the modern module syntax run reliably.
3. **Install dependencies**
   ```bash
   npm install
   ```
4. **Run the app locally**
   ```bash
   npm start
   ```
   The static SPA lives under `app/index.html`, which acts as the production entry point, while the `scripts/` folder contains the JavaScript that wires together the user interface (main.js, sidebar-* helpers, parser modules, and Plotly glue).
5. **Open your browser** and navigate to `http://localhost:3000` (npm/start uses the default `serve` behavior) to access the tool.

The npm project uses ES modules and Babel presets for compatibility, and `package.json` defines `jest` as the test runner. The `node_modules/` tree in `app/` contains shared Plotly assets and parser dependencies, so keeping the repo up-to-date via `npm install` is sufficient to get all required tooling.
