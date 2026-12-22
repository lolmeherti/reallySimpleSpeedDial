# Single Page Speed Dial

A single, self-contained HTML start page for Chrome, Edge, Brave and Firefox — no ads, no accounts, no tracking.

[https://github.com/user-attachments/assets/ecf39942-0249-410f-80cf-37bb0f8f8856](https://github.com/user-attachments/assets/ecf39942-0249-410f-80cf-37bb0f8f8856)

<p align="center"><a href="https://lolmeherti.github.io/reallySimpleSpeedDial/"><strong>You can try it out yourself by clicking here</strong></a></p>

## Setup

1. [**Download here**](https://github.com/lolmeherti/reallySimpleSpeedDial/releases/latest/download/speedDial.html) (`speedDial.html`).
2. Open `speedDial.html` in Chrome, Edge, Brave or Firefox.
3. Start page: set it as your **homepage / page on startup**. New Tab: Firefox takes it in Settings (*Homepage*); Chrome / Edge need an extension (e.g. *Custom New Tab URL*).

State is kept in your browser's `localStorage`.

## Features

### Search
Start typing anywhere on the page.

- Domains (`wikipedia.com`) open directly.
- Plain text (`wikipedia`) falls back to Google Search.
- Group names (`daily`) show links in that group.
- Hidden keywords match in search without displaying on the card.

Keys: `↑ ↓` move, `↵` open, `Ctrl + ↵` InPrivate/Incognito, `Esc` close.

### Slash commands
Type `/` to list all commands with previews and tab counts.

- `/add` — open the new shortcut dialog
- `/daily` — open every link in that group in new tabs
- `/mail 2` — open the first two links in that group

### Drag and drop
Click **Edit** (`Undo`, `Cancel`, and `Save` appear in the top right).

- Reorder cards within a row.
- Drag cards between categories.
- Reorder category rows.
- Drag a browser tab into a slot to create a shortcut.

### Cards & layout
- Automatic favicons, or set a custom Icon URL.
- **… → Google favicons** — on: Google's favicon service. Off: site's own `/favicon.ico`, else a letter tile.
- Middle-click opens in a new tab.
- Right-click opens `Edit...` and `Duplicate`. `Delete` is inside the edit dialog. (`Shift + Right-click` opens the browser menu.)

### Backups (`...` menu)
- **Save HTML with current links...** — outputs a single `speedDial.html` with your current layout baked in.
- **Export / Import links (JSON)**
- **New group...**
- **Reset to built-in list**

## Important disclaimers

- **Pop-up blocker:** If `/mail` or `/daily` only opens one tab, allow pop-ups *for this page* in your address bar.
- **No cloud sync:** Local file only. Moving between devices means exporting/importing JSON or saving a new HTML file.
- **InPrivate:** Needs a `speeddial-incognito:` protocol helper on your PC (Windows + Edge: `msedge.exe --inprivate`). Not included.
- **Favicons:** Will be fetched and cached for 7 days automatically from Google favicons and your added domain host or from your added site's own root file.

## Tech Stack

- HTML
- CSS
- JavaScript

## License

MIT
