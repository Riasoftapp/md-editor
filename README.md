# md-editor — Desktop Markdown Editor

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Fork of** [ThinkerDan/browser-markdown-editor](https://github.com/ThinkerDan/browser-markdown-editor) — Converted from a single-file HTML browser app to a **native Windows desktop application** using **Tauri v2 + Rust**.

---

## About

md-editor is a standalone **Windows desktop Markdown editor** built with Tauri v2, Rust, and WebView2. Originally a single `.html` file for restricted environments (corporate PCs without install permissions), this fork turns it into a native `.exe` with full file system access, multi-language support, and modern UI.

### Features

- **Live Markdown Preview:** Real-time split pane (Editor | Preview) using [marked.js](https://marked.js.org/)
- **Multi-Note Management:** Tabs, sidebar, dropdown menu
- **Note Organization:** Pin, sort, tag (`#tag`)
- **File Operations:**
  - Save/open single note as `.md`
  - Import multiple `.md`/`.txt` files
  - Import entire folders (including subdirectories)
  - Export all notes as **ZIP**
- **Editing Tools:** Formatting toolbar, Find/Replace, auto-pairing, auto-list continuation
- **Session Persistence:** Notes auto-save to `localStorage`
- **Light/Dark Theme**
- **Multi-Language Support:** English (built-in), with external `.lang` files for Turkish, French, German, Spanish, Italian, Latin, and more
- **Viewer Mode:** Full-screen preview without editor/toolbar — ideal for reading
- **Keyboard Shortcuts:** `Ctrl+S` (Save), `Ctrl+N` (New), `Ctrl+F` (Find), `Ctrl+B` (Bold), `Ctrl+I` (Italic)

---

## Requirements

- **Windows 10/11** (WebView2 must be installed — included by default on Windows 11, usually present on Windows 10)
- No admin rights or additional runtime required

---

## Usage

### Quick Start (Download)

Download the latest release from the **Releases** page:

- **`md-editor.exe`** — Portable, single file, run directly
- **`Markdown Editor_...-setup.exe`** — NSIS installer
- **`Markdown Editor_...msi`** — MSI package

### Build from Source

```bash
# Install dependencies
npm install

# Run in development mode
npm run tauri:dev

# Build release (.exe + installer)
npm run tauri:build
```

Build outputs:
- **Portable EXE:** `src-tauri/target/release/md-editor.exe`
- **NSIS Installer:** `src-tauri/target/release/bundle/nsis/`
- **MSI Package:** `src-tauri/target/release/bundle/msi/`

---

## Multi-Language Support

md-editor supports **language files** (`.lang`) that can be loaded without rebuilding the application.

### Built-in Language
- **English** — always available, no file needed. Click **EN** in Settings to reset.

### Installing a Language File

1. Download a `.lang` file (e.g., `md-editor-tr.lang` for Turkish)
2. Open the app → click **Menu** → **Settings**
3. Click **Browse...** and select the `.lang` file
4. Click **Apply** — the app will restart in the selected language

> The `.lang` file is copied to the application directory automatically. You only need to do this once.

### Creating a Custom Language File

Language files use a simple `key=value` format:

```
app.title=Markdown Editor
menu.btn=Menu
menu.new_note=New Note (Ctrl+N)
...
```

All available keys are listed in the built-in English defaults. You can create a `.lang` file with your own translations and distribute it alongside the app.

### Available Language Files

| File | Language |
|------|----------|
| Built-in | English |
| `md-editor-tr.lang` | Türkçe (Turkish) |
| `md-editor-fr.lang` | Français (French) |
| `md-editor-de.lang` | Deutsch (German) |
| `md-editor-es.lang` | Español (Spanish) |
| `md-editor-it.lang` | Italiano (Italian) |
| `md-editor-la.lang` | Latina (Latin) |

---

## Viewer Mode

md-editor has a special **Viewer Mode** for distraction-free reading:

- Click **Viewer** button in the control bar to switch
- The editor, toolbar, resizer, and find bar are hidden
- Preview goes full-screen
- A small "Viewer Mode" badge appears at the bottom
- Switch back to **Edit** to resume editing

---

## Project Structure

```
md-editor/
├── index.html                # Frontend (HTML/CSS/JS + marked.js)
├── vite.config.js            # Vite build config
├── package.json              # npm scripts & dependencies
├── md-editor-tr.lang         # Turkish language file
├── md-editor-fr.lang         # French language file
├── md-editor-de.lang         # German language file
├── md-editor-es.lang         # Spanish language file
├── md-editor-it.lang         # Italian language file
├── md-editor-la.lang         # Latin language file
├── tests/
│   └── validate-lang.mjs     # Language file validator
├── src-tauri/
│   ├── Cargo.toml            # Rust dependencies
│   ├── tauri.conf.json       # Tauri configuration
│   ├── capabilities/         # Permission definitions
│   ├── icons/                # App icons
│   └── src/
│       ├── main.rs           # Entry point
│       └── lib.rs            # Rust backend commands
│           ├── fn_read_file      # Read file
│           ├── fn_write_file     # Write file
│           ├── fn_import_folder  # Import folder (recursive)
│           ├── fn_export_zip     # Export all notes as ZIP
│           ├── fn_read_config    # Read config INI
│           ├── fn_write_config   # Write config INI
│           ├── fn_get_config_dir # Get config directory
│           └── fn_open_url       # Open URL in default browser
```

---

## Changes from the Original Project

1. **Platform:** Browser → Native Windows (Tauri v2 + WebView2)
2. **File I/O:** Browser File API → Rust `std::fs` + `tauri-plugin-dialog`
3. **Folder Import:** `showDirectoryPicker()` → Rust recursive walk
4. **ZIP Export:** JSZip (CDN) → Rust `zip` crate
5. **Build System:** Plain HTML → Vite + `tauri build`
6. **Multi-Language:** Added `.lang` file system (6 languages)
7. **Viewer Mode:** New distraction-free full-screen preview
8. **Config:** Persistent `md-editor.ini` in exe directory

---

## License

MIT License. Based on the original project [ThinkerDan/browser-markdown-editor](https://github.com/ThinkerDan/browser-markdown-editor).
