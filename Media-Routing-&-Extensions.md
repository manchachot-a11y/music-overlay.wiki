# Media Routing & Extensions

The Windows 11 Media API (SMTC) read-only, so it is heavily restricted when it comes to *controlling* playback (especially forcing a specific track to play). 

To solve this, Music Overlay uses **Local WebSocket Servers** hosted in Python that talk directly to custom JavaScript extensions injected into the media players (Spotify via Spicetify, and YouTube Music via a Chrome Extension).

---

## High-Level Overview

### 1. Python Backend
Inside `player_controller.py`, the app spins up two separate local WebSocket servers running on `asyncio` event loops:
* **Port 9001**: Listens for the Spicetify (Spotify) extension.
* **Port 9002**: Listens for the YouTube Music Chrome extension.

### 2. Router
The `PlayerRouter` checks the `app_id` (provided by the `MediaThread`) to figure out if the user is listening on Chrome or Spotify, and routes commands to the correct local server.

### 3. Extensions
* **Spotify (Spicetify)**: A custom JavaScript file (`spicetify_extension.py`) is injected into the desktop Spotify client. It uses Spotify's internal GraphQL endpoints to search for songs and the `Spicetify.Player` API to seek and pause.
* **YouTube Music**: A standard Chrome extension (`ytmusic_extension.py`). It runs a content script on `music.youtube.com`, finds the hidden HTML5 `<video>` element, and manipulates its `.currentTime` and `.play()` properties directly.

---

## Deep Dive: Class & Method Reference

### File: `player_controller.py`

**Class: `PlayerRouter`**
The top-level controller used by `main.py`.
* **`__init__(self)`**: Initializes both the `SpicetifyController` and `YTMusicController`.
* **`set_app_id(self, app_id)`**: Called by the `MediaThread`. Stores the active Windows application ID (e.g., "spotify.exe" or "chrome.exe") to determine where to route commands.
* **`_get_controller(self)`**: Helper method that returns the active controller based on the `app_id` or connection status.
* **`seek(self, pos)` / `toggle_play(self)`**: Routes basic playback commands to the active controller.
* **`play_song(self, title, artist, seek_to)`**: Routes a track change command. If the active controller doesn't support it, it falls back to just seeking.

**Class: `SpicetifyController` & `YTMusicController`**
These classes are largely identical in structure, acting as the WebSocket servers.
* **`start(self)` / `stop(self)`**: Spawns (or kills) a background `threading.Thread` to run the `asyncio` event loop so the WebSocket server doesn't block the UI.
* **`_serve(async)`**: Uses `websockets.serve` to open a local port (9001 or 9002) and waits for the browser/app extension to connect.
* **`_handle_extension(async)`**: The connection handler. It manages a queue of `_pending` commands. If Python tries to send a command before the extension connects, it queues it up and flushes it here once the connection is established.
* **`play_song(self, title, artist, seek_to)` *(YTMusic Only)***: For YouTube Music, the Python backend uses the `ytmusicapi` library to search for the song, grabs the `videoId`, and sends that ID to the Chrome extension. (Spicetify does its searching client-side in JS).

### File: `spicetify_extension.py`
Contains a raw JavaScript string (`SPICETIFY_EXTENSION_JS`) that gets installed into Spotify.
* **`connect()`**: Opens the `ws://localhost:9001` connection to Python and sets up the `onmessage` listener.
* **`searchAndPlay(title, artist, seek_after)`**: Uses `Spicetify.GraphQL.Request` to hit Spotify's internal search API. If it finds a matching track URI, it calls `Spicetify.Player.playUri()`. 
* **Session Storage Hack**: Because playing a new track takes time to load, the extension temporarily stores the `seek_after` target in browser `sessionStorage`, waiting for `Spicetify.Player.getProgress() > 0` before executing the seek.

### File: `ytmusic_extension.py`
Contains the `manifest.json` and `content.js` for the Chrome extension.
* **Event Listener Hijacking**: YT Music tries to block navigation if a song is playing. The script overrides `window.addEventListener('beforeunload', ...)` to prevent YouTube from showing "Are you sure you want to leave?" popups when the extension forces a track change.
* **`connect()`**: Opens the `ws://localhost:9002` connection.
* **DOM Manipulation**: Finds the `<video>` tag on the page to execute `video.currentTime = seek` and `video.play()`. If a new song is commanded, it physically redirects the browser to `window.location.href = /watch?v=...`.

### File: `setup_wizard.py`
Since setting up browser extensions and Spicetify is complicated, this file contains a full PyQt6 wizard (`SetupWizard`) to automate it.
* **`SpicetifyInstallThread`**: A `QThread` that uses `subprocess.run` to execute PowerShell commands. It downloads the Spicetify CLI, writes the custom `music_overlay.js` file to the Spicetify extensions folder, and runs `spicetify apply`.
* **`YTMusicPage`**: Extracts the raw extension code to `%APPDATA%\music-overlay\ytmusic-extension` and opens Chrome so the user can load it as an "unpacked extension."