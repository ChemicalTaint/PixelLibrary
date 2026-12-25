# Pixel Library

A self-hosted "game shelf" for your own collection. It stores everything locally in the browser — no accounts, no cloud, no telemetry.

<img width="1917" height="943" alt="image" src="https://github.com/user-attachments/assets/59c26965-93b2-4318-9efd-3c52c5d56635" />


## What it does

- **Library view** — tall (2:3) cover-art shelves with platform badges, sortable by Title, Date, Publisher, or System, plus a Recent sort.
- **Add from Web** — looks games up on Wikipedia and fills in box art, description, release date, publisher, and a wiki link. Thumbnails are fetched directly from Wikipedia's CDN.
- **Add from Folder** — point it at a parent folder (e.g. `Xbox Games`) and each subfolder becomes a game. After importing, it automatically scrapes any games that still lack art or info. Duplicates across imports are skipped; there's also a one-shot **Clean duplicates** action.
- **Per-game editor** — edit title, platform, publisher, date, notes, wiki link (with an *Update* button that applies the official name and scrapes art), and a **Game Shortcut** field.
- **Launch Game** — from the game detail screen, launches the game using your own shortcut path or protocol URI: any local path ending in `.exe`/`.bat`, or a launcher URI like `steam://run/1234`.

## Requirements

- **Chrome / Edge 89+** (or any Chromium-based browser) — uses IndexedDB for persistence and the File System Access API (`showDirectoryPicker`) where available, with a directory-input fallback for Firefox/Safari.
- A static file server. The app fetches local assets over `http://`, so it **cannot run from a `file://` URL**.

## Running it

1. Unzip the package.
2. Open a terminal in the folder containing `index.html` and start any static server, for example:
   ```bash
   python -m http.server 8123
   ```
3. Visit `http://127.0.0.1:8123/index.html`.

That's it — the five sample games (with art and metadata) load immediately so you can see everything working before adding your own collection.

## Your data lives in the browser

Game records, images, and shortcuts are stored in your browser's **IndexedDB** for this origin. Nothing is written to disk outside the app itself, and nothing is sent anywhere except thumbnail requests to Wikipedia during scraping. Deleting a game removes it from storage permanently, including its art.

Because data is per-origin, moving between servers or ports will not carry over your library — import again from a folder if you migrate.
