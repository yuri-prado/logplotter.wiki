# Performance & Large Log Handling

The `app/"loading logs.txt"` guide explains how LogPlotter stays responsive with multi-hundred-MB logs.

## Main strategies
1. **Chunked processing**: Use `FileReader.readAsText` or `readAsArrayBuffer` with 1 MB slices (`file.slice(offset, offset + CHUNK_SIZE)`) so the browser never loads the entire file at once. Each chunk is parsed and translated into the unified log before the next chunk is read.
2. **Web Workers**: Move heavy parsing to a Web Worker (`logProcessor.js`) that uses `FileReaderSync`, reports progress, and sends parsed data back. This prevents UI freezes.
3. **Streaming parsers**: Libraries like PapaParse can stream CSV-style logs; enabling `worker: true` keeps parsing off the main thread while the `step` callback lets the tool translate each row immediately.
4. **IndexedDB caching**: When repeated access to parsed entries is needed, store them in IndexedDB to avoid re-parsing and keep the in-memory footprint low.

## Recommended architecture
- Load the CAN database (JSON) into a global object once, so every log chunk can reference signal metadata quickly.
- Process log files in chunks, translate them with the database, then append to the shared `log` array via `buildUnifiedLog()`.
- Use Web Workers or streaming libraries to keep parsing non-blocking and send progress updates for UI feedback.
- Update the Plotly graph incrementally as chunks finish, so users see partial results rather than waiting for the entire file.

This combo of chunking, background parsing, and browser storage keeps LogPlotter usable even when datasets grow very large.
