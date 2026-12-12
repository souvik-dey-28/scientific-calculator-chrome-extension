# TCS Scientific Calculator (Chrome Extension — Manifest V3)

A Google Chrome / Edge / Brave Extension (Manifest V3) port of the original TCS iON Scientific Calculator (`../ScientificCalculator`).

## Download & Install Guide
- **Supported Browsers**:
  - Google Chrome: https://www.google.com/chrome/
  - Microsoft Edge: https://www.microsoft.com/edge
  - Brave: https://brave.com/download/

### Load Unpacked (Ready Now)
1. Open `chrome://extensions/` (or `edge://extensions/`).
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked**.
4. Select the folder `F:\newfolder\scientific-calculator-chrome-extension`.
5. Pin **TCS Scientific Calculator** to the browser toolbar and click its icon to launch the popup.

### Package as `.zip` / `.crx` for Chrome Web Store
- Zip the contents of `scientific-calculator-chrome-extension/` (excluding `tests/`) to upload to the Chrome Web Store Developer Dashboard (https://chrome.google.com/webstore/devconsole).

## Run Unit Tests
Requires Node.js (https://nodejs.org/):
```bash
node tests/test_calculator.js
```

## Folder Structure
```text
scientific-calculator-chrome-extension/
├── manifest.json              # Manifest V3 extension definition (zero extra permissions)
├── popup.html                 # MV3 CSP-compliant TCS calculator popup markup
├── css/
│   └── calclayout.css         # TCS styling, Sprite.png positions, and M badge alignment
├── js/
│   ├── calculator.js          # Vanilla JS UMD calculation engine (browser + Node tests)
│   └── popup.js               # DOM event wiring, Help/Back, Minimize/Restore, Close
├── images/
│   └── Sprite.png             # TCS header button sprite sheet
├── icons/
│   ├── icon16.png             # Toolbar icon (16x16)
│   ├── icon48.png             # Extensions page icon (48x48)
│   └── icon128.png            # Chrome Web Store icon (128x128)
├── tests/
│   └── test_calculator.js     # Node.js automated assertion tests
├── README.md                  # Markdown guide
└── DOWNLOAD_AND_GUIDE.txt     # Plain-text download, structure & improvement guide
```

## Future Improvements
1. **Persist State with `chrome.storage.local`**: Save display, history, memory (`M`), and `Deg`/`Rad` mode across popup close/reopen.
2. **Chrome Side Panel Support (`side_panel`)**: Add an optional Chrome Side Panel mode so the calculator stays visible alongside web pages like an "Always on Top" panel inside Chrome.
3. **Keyboard Input & Clipboard Copy**: Allow typing numbers/operators when the popup is focused and copying results with one click.
4. **Automated `.zip` Release Packaging**: Add a script/GitHub Action to export a clean Web Store `.zip` bundle.
