<!-- NAV_START -->
> **Navigation:** [🏠 Code (`main`)](https://github.com/souvik-dey-28/scientific-calculator-chrome-extension/tree/main) | [📥 `downloads` Branch](https://github.com/souvik-dey-28/scientific-calculator-chrome-extension/tree/downloads) | [📦 Releases & Assets](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1) | [🌐 Live Web / Download Center](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/) | [📖 `DOWNLOAD.md`](https://github.com/souvik-dey-28/scientific-calculator-chrome-extension/blob/main/DOWNLOAD.md) | [🚀 Unified Hub](https://github.com/souvik-dey-28/TCS-Scientific-Calculator)
>
> **Direct Assets (`v1.0.1`):** [⬇️ Setup (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) · [⬇️ Installer (.MSI)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) · [⬇️ Portable (.EXE)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) · [⬇️ Chrome Extension (.ZIP)](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) · [🌐 Open Web Calculator](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
<!-- NAV_END -->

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



## Direct Downloads & Assets (`v1.0.1`)

- **All-in-One Download Portal**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/)
- **Live TCS Web Calculator**: [https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/live-web/Calculator.html)
- **GitHub Releases (All Installers)**: [https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/tag/v1.0.1)

| Download | File Name | Direct Link |
| :--- | :--- | :--- |
| Unified Web & Download Center | Hosted via GitHub Pages | [Open Unified Site](https://souvik-dey-28.github.io/TCS-Scientific-Calculator/) |
| Platform Package (`.ZIP`) | `tcs-scientific-calculator-chrome-extension.zip` | [Download from `downloads` branch](https://github.com/souvik-dey-28/scientific-calculator-chrome-extension/raw/downloads/packages/tcs-scientific-calculator-chrome-extension.zip) |
| Windows Setup Wizard (`.EXE`) | `TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe` (`49.25 MB`) | [Download Setup .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Setup-1.0.1-win-x64.exe) |
| Windows Installer (`.MSI`) | `TCS-Scientific-Calculator-1.0.1-win-x64.msi` (`48.46 MB`) | [Download .MSI](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-1.0.1-win-x64.msi) |
| Windows Portable Always-on-Top (`.EXE`) | `TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe` (`133.29 MB`) | [Download Portable .EXE](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/TCS-Scientific-Calculator-Portable-1.0.1-win-x64.exe) |
| Chrome Extension (`.ZIP`) | `tcs-scientific-calculator-chrome-extension.zip` (`30 KB`) | [Download Extension .ZIP](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/tcs-scientific-calculator-chrome-extension.zip) |
| Local Download Card (`.HTML`) | `download.html` | [Download HTML](https://github.com/souvik-dey-28/TCS-Scientific-Calculator/releases/download/v1.0.1/download.html) |

> **Why installers are in Releases & `downloads` branch:** GitHub rejects commits containing files over `100 MB` (Portable `.EXE` is `133.29 MB`), so binaries are served directly through **GitHub Releases** and linked from [`downloads`](https://github.com/souvik-dey-28/scientific-calculator-chrome-extension/tree/downloads) & [`DOWNLOAD.md`](./DOWNLOAD.md).