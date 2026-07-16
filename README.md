# Temp Notes 📝

A dead-simple scratchpad that lives in a browser tab. No app to open, no account, no sync, no loading screen. It is just a black full-screen textarea that's ready the instant the tab loads.

I kept opening and closing a notes app just to jot things down while working, which wastes time and battery. This runs entirely in one lightweight tab: no background processes, no network requests, nothing running when the tab isn't focused.

## Features

- **Instant** - plain HTML, loads in milliseconds
- **Auto-saves** - every keystroke is saved to your browser's localStorage, so your notes survive closing the tab or restarting the browser
- **Battery friendly** - zero JavaScript running in the background, no polling, no sync
- **Distraction-free** - full-screen dark theme, monospace font, nothing else on screen
- **Private** - notes never leave your machine

## Usage

**Option 1 - Use it online:**
Open the live version here: `https://YOUR-USERNAME.github.io/temp-notes/`
Bookmark it or pin the tab for one-click access.

**Option 2 - Use it locally (fully offline):**
1. Download `index.html`
2. Double-click to open it in your browser
3. Bookmark the local file path

## How it works

The entire app is one HTML file. A `<textarea>` fills the viewport, and an `input` event listener writes the content to `localStorage` on every keystroke. 
On load, it reads the saved value back. 
## Notes

- Notes are stored per-browser, per-device (localStorage). Clearing site data will erase them.
- Works in Chrome, Firefox, Edge, and Safari.
