# Testing & Development Workflow

- **Test runner**: `app/jest.config.js` configures Jest with Babel so ES module code can be validated. Run `npm test` from the repo root to execute the suite.
- **Coverage focus**: Tests cover helpers, database and log loaders, and every parser implementation (`parser-asc.test.js`, `parser-blf.test.js`, `parser-dbc.test.js`, `parser-sym.test.js`, `parser-trc.test.js`). They ensure correct parsing, proper dropdown extraction, valid resets, and payload translation.
- **Helper suite**: `app/tests/helper.test.js` validates shared utilities (e.g., raw value extraction) that power both loaders and export logic.
- **Development cycle**: Update scripts in `app/scripts/`, rerun `npm test`, and inspect Plotly outputs in the browser by refreshing `app/index.html`. Tests give a quick gauge that low-level parsing still aligns with what the UI expects.
