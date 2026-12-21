# VASTlint - Chrome Extension

Created by [Aleksander Sekowski](https://github.com/aleksUIX).

Detects VAST XML anywhere on a page and displays inline validation errors, warnings, and info messages powered by the **VASTlint WASM core**. Covers IAB VAST 2.0–4.4, SIMID interactive creatives, and VPAID detection.

For [VAST 4.4.1](https://vastlint.org/docs/vast-4-4/), keep `<VAST version="4.4">`. A SIMID `InteractiveCreativeFile` accepts either a URI or one non-empty `HTMLResource`. Combining them triggers `VAST-4.4-simid-payload`.

Full documentation, web validator, and rule reference: [vastlint.org](https://vastlint.org) · [vastlint.org/docs/rules](https://vastlint.org/docs/rules/)

## How it works

1. The content script scans the DOM for VAST XML blobs (`<pre>`, `<textarea>`, inline `<script type="text/xml">`, plain-text XML pages, arbitrary text nodes).
2. Each unique VAST payload is validated via the VASTlint WASM binary (the same core used by the CLI and VS Code extension).
3. A collapsible **Shadow DOM panel** is injected immediately after the element containing the VAST - fully style-isolated from the host page.
4. The toolbar badge shows the total error count for the tab. The popup gives a per-severity summary, a **Website** button to vastlint.org, a paste field that opens the [VAST tag tester](https://vastlint.org/tester/) with the XML (or tag URL) already in the editor, and links to the analysis studio and SIMID studio.

## Project structure

```
chrome/
  manifest.json              MV3 manifest
  esbuild.config.mjs         Build script
  src/
    background/
      service-worker.ts      Badge + storage updates
    content/
      index.ts               DOM scanning & orchestration
      panel.ts               Shadow DOM overlay renderer
    popup/
      popup.html             Toolbar popup UI
      popup.ts               Popup logic
    vastlint/
      detect.ts              VAST signature regex
      validator.ts           WASM init + validate() wrapper
    types/
      vastlint.ts            Shared TS types
  dist/                      Build output (git-ignored)
```

## Development

### Prerequisites

- Node.js 22 or later.
- The published engine is installed by `npm ci`; no Rust checkout is needed.

### Install and build

From the repository root:

```sh
cd chrome
npm ci
npm run build
npm test
npm run dev
```

### Load in Chrome

1. Open `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked** → select the `chrome/dist/` folder
4. Navigate to any page that serves VAST XML

### Release build

```bash
npm run build
# zip dist/ and upload to the Chrome Web Store
(cd dist && zip -r ../vastlint-chrome.zip .)
```

## Architecture notes

- The `.wasm` binary is declared as a `web_accessible_resource` so the content script can `fetch()` it via `chrome.runtime.getURL`.
- The WASM module is initialised lazily on the first VAST detection - zero overhead on pages with no VAST.
- All extension UI uses **Shadow DOM** (`mode: 'open'`) so host-page CSS cannot interfere.
- The service worker accumulates issue counts across multiple VAST blobs on the same tab and resets on navigation.
