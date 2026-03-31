# Supported File Formats & Parsers

## Database inputs
- `.dbc` and `.sym` files are accepted by `main-db-loader.js`. Files are read via `FileReader` with Windows-1252 encoding, parsed with `parser-dbc.js` or `parser-sym.js`, and normalized into the `databaseHandler` structure: messages with IDs, senders, descriptions, and signal metadata (start/length, byte order, value ranges, scaling, and multiplexing hints).
- `databaseHandler.extractDropdownContent()` builds quick-filters for IDs, message names, senders, and signal names so the UI can reuse the data without reparsing.

## Log inputs
- Log files use the `.asc`, `.trc`, or `.blf` extensions, matched inside `main-log-loader.js`. Each format delegates to the respective parser (`parseASC`, `parseTRC`, or `parseBLF`).
- `parseFileLOG()` normalizes parser output by calling `buildUnifiedLog()` to convert timestamps into ISO strings, translate arbitration IDs to uppercase hex (e.g., `0x100`), and store payload bytes as arrays. Each unified message also records channel, extended ID flag, remote frame flag, and Rx indicator.

## Unified format
- `app/unifiedformat.json` demonstrates the normalized structure, with `network` metadata (baud rate, protocol, message count), `messages` detailing ID/description/signal definitions, and `nodes` that list transmit/receive responsibilities.
- This unified format drives the Plotly traces and CSV exports: every parsed message becomes an entry in the global `log` array, while the database metadata determines how to interpret the signal bits.

## Parser coverage
- Parser tests (`app/tests/parser-*.test.js`) exercise each parser module and their edge cases (multiplexed signals, alternate byte orders, scaling offsets).
- The log and database loaders have their own Jest suites (`main-db-loader.test.js`, `main-log-loader.test.js`, `helper.test.js`) to ensure they handle file errors, resets, and dropdown extraction correctly.
