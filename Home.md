# Welcome to the Music Overlay Documentation

**Music Overlay** is a real-time, desktop audio visualizer and media controller built in Python. It features live audio reactivity, synchronized lyrics fetching, and a "Jam" session feature that allows multiple users to sync their playback states across the internet (Inspired by Spotify, but this one's free).

This documentation will essentially explain every aspect of how the code works. The docs are partially written by me, and partially AI generated.

---

## High-Level Architecture

At its core, the application is driven by an event loop managed by **PyQt6**. Because real-time audio capture, network requests, and WebSocket connections are blocking operations, the architecture heavily relies on multithreading using PyQt. 

Instead of passing shared memory or locks directly to the UI, background threads communicate with the main application loop using a pub/sub pattern (PyQt's "Signals and Slots").

Here is a breakdown of the primary modules:

### 1. The Core UI (`main.py`)
The main hub of the program. It handles way too much, and should be refactored in a future update. It initializes the transparent, borderless window and handles all rendering (drawing the visualizer bars, rendering text, and applying Win11 blur effects). It acts as the ultimate consumer of the data produced by the background threads.

### 2. Threading & Background Tasks (`main.py` & `lyrics_engine.py`)
To keep the UI running at a smooth framerate, heavy lifting is offloaded:
* **AudioThread:** Runs a tight, OS-level loop using `soundcard` to capture system audio, performs Fast Fourier Transforms (FFT) using `numpy`, and emits normalized EQ data.
* **MediaThread:** Hooks into the Windows 11 Media API (SMTC) to track the currently playing song, play/pause state, and track position.
* **LyricsThread:** Handles asynchronous network requests to fetch LRC data from the LRCLIB API without hanging the UI.

### 3. The Jam Sync System (`jam_controller.py`)
A networking layer that allows users to host or join "Jam" sessions. It uses `websockets` to connect to a remote relay server. The controller handles latency calculation (clock drift) to ensure that audio seeks and play/pause commands are synchronized perfectly across different clients.
The relay server is managed by [this other repo](https://github.com/manchachot-a11y/lyric-overlay-relay) currently being hosted on Railway.

### 4. Media Routing & Extensions (`player_controller.py` & setup)
Since the Windows Media API only provides read access, this app uses local WebSocket servers.
* **PlayerRouter:** Dynamically routes commands to the correct browser extension or desktop app.
* **Spicetify:** A local WebSocket connection communicates with a custom Spicetify extension to control the desktop Spotify client. Spicetify is just an application to allow injection of js extensions into Spotify Desktop.
* **YouTube Music:** A Chrome extension listens for WebSocket commands to manipulate the YouTube Music DOM directly.

---

## Table of Contents

* [1. Core Application & UI (`main.py`)](Core-Application-&-UI)
* [2. Threading & Background Tasks](Threading-&-Background-Tasks)
* [3. The Jam Sync System (`jam_controller.py`)](https://github.com/manchachot-a11y/music-overlay/wiki/Jam%E2%80%90Sync%E2%80%90System)
* [4. Lyrics Engine (`lyrics_engine.py`)](https://github.com/manchachot-a11y/music-overlay/wiki/Lyrics%E2%80%90Engine)
* [5. Media Routing & Extensions](Media-Routing-&-Extensions)