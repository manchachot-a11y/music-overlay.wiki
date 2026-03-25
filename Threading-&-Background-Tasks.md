# Threading & Background Tasks

To maintain a smooth visualizer and a responsive UI, Music Overlay cannot perform heavy, blocking operations on the main thread. This application relies heavily on **PyQt's `QThread`** to run background tasks.

This page covers the 3 primary background threads: `AudioThread`, `MediaThread`, and `LyricsThread`.

---

## High-Level Overview

### Why QThread?
In PyQt, only the main thread is allowed to update the UI. If a background thread tries to change a UI element directly, the app will crash. `QThread` solves this by using **Signals and Slots**. Background threads "emit" data as a signal, and the main thread queues that data safely into its event loop to update the screen.

### 3 Main Threads:
1. **`AudioThread` (`main.py`)**: A high-performance loop that captures desktop audio using a loopback microphone. It uses a "Producer/Consumer" pattern to grab raw audio bytes and process them into frequency bands (FFT) for the visualizer.
2. **`MediaThread` (`main.py`)**: Connects to the Windows 11 Media APIs (SMTC). Because Windows only updates the "current song position" every few seconds, this thread uses a clever trick: it counts the micro-ticks of audio frames coming from the `AudioThread` to calculate a perfectly smooth, real-time playhead for syncing lyrics.
3. **`LyricsThread` (`lyrics_engine.py`)**: A standard network worker. It makes HTTP requests to an external API (LRCLIB) to fetch lyrics, parses them, and returns them to the UI without freezing the app during network lag.

---

## Class & Method Reference

### Class: `AudioThread(QThread)`
**File**: `main.py`
This thread actually runs *two* loops. To prevent the Windows audio scheduler from dropping frames, which was a problem before, it spawns a raw OS-level `threading.Thread` to act as a data **Producer**, while the PyQt `run()` loop acts as the **Consumer**.

* **`__init__(self)`**: Sets up variables like the `BeatDetector`, visualizer decay rates, and a `deque` (a thread-safe ring buffer) to pass data between the OS capture loop and the processing loop. Initializes `_buffer_lock` to prevent race conditions.
* **`run(self)`**: The main entry point for the QThread. It starts the `_capture_loop` OS thread. Then, it sits in a `while` loop, waiting for the `_data_ready` flag. When data is available, it pops it from the `deque` and passes it to `_process_frame`.
* **`_capture_loop(self)`**: The **Producer**. Elevates its own Windows thread priority to `THREAD_PRIORITY_HIGHEST`. Opens the default system loopback microphone using the `soundcard` library. It reads 1024 frames of audio at a time, locks the buffer, appends the raw bytes, and triggers the `_data_ready` event.
* **`_process_frame(self, payload)`**: The **Consumer**. 
    * Checks if the audio is completely silent (to pause the visualizer).
    * Applies a Hanning window (to smooth the edges of the audio sample).
         * Sidenote, this essentially fixes a problem where an FFT will create spikes of infinite energy because it assumes that an audio waveform starts and ends at the same position. This creates a bell shaped curve of the volume, minimizing this effect.
    * Computes a Fast Fourier Transform (`np.fft.rfft`) to convert the audio wave into frequency bins.
    * Normalizes the data against a rolling peak volume so quiet songs still look visually impactful.
    * Emits `audio_signal`, `silence_signal`, and `audio_tick`.
* **`stop(self)`**: Safely unblocks the threads, stops the while loops, and terminates the thread.

### Class: `MediaThread(QThread)`
**File**: `main.py`
This thread tracks what Windows is playing. The Windows SMTC API is asynchronous, meaning it uses `async/await`. Since `QThread` doesn't natively support `async`, this class creates its own `asyncio` event loop inside the worker thread.

* **`__init__(self)`**: Sets up the async loop, internal position trackers, and boolean flags for playback state.
* **`set_audio_silence(self, is_silent)`** *(Slot)*: Receives updates from the `AudioThread`. If the audio is silent, it assumes the song is paused or between tracks.
* **`on_audio_tick(self, duration)`** *(Slot)*: Every time the `AudioThread` processes a frame (roughly every 21ms), this method adds that exact duration to a `_pending_tick` counter. This is what enables smooth lyric scrolling between actual OS updates.
* **`run(self)`**: Creates a new `asyncio` event loop and executes `fetch_media()`.
* **`fetch_media(async)`**: The core tracking loop, checking the OS every 50ms.
    * Grabs the `GlobalSystemMediaTransportControlsSessionManager`.
    * Checks if the `playback_status` is PLAYING or PAUSED.
    * Reads the song title, artist, and grabs the thumbnail bytes.
    * **The Drift Calculator:** Windows only updates `timeline.position` occasionally. This function compares its internal "audio tick" playhead against the OS playhead. If they drift too far apart (e.g., the user scrubbed the timeline), it "hard snaps" to the OS time. Otherwise, it micro-adjusts the internal clock to smoothly catch up to the OS without jittering.
    * Emits `media_signal` (on song change), `playback_state_signal`, and `position_signal` (constantly).
* **`stop(self)`**: Safely kills the `asyncio` loop and shuts down the thread.

### Class: `LyricsThread(QThread)`
**File**: `lyrics_engine.py`
A straightforward asynchronous network worker that fetches and parses LRC (lyric) files from [LRCLIB](https://github.com/tranxuanthang/lrclib).

* **`__init__(self)`**: Initializes state variables for the current track, artist, song duration, and cached API results.
* **`fetch(self, track, artist, duration=0.0, saved_id=None)`**: The public method called by the main UI. Updates the target song variables. If the thread isn't already running, it calls `start()`.
* **`run(self)`**: Contains a `while True` loop to handle the edge case where a user skips a song *while* a network request is currently pending.
    * Hits the `lrclib.net/api/search` endpoint.
    * If the track variables change mid-download, it aborts processing and immediately loops back to fetch the new song.
    * Filters the JSON response to only include results with `syncedLyrics`.
    * If a `saved_id` is provided (meaning the user previously whitelisted a specific lyric version), it locks onto that index. Otherwise, it calls `_sort_and_pick_best()`.
* **`_sort_and_pick_best(self, current_duration)`**: Sorts the array of cached API results by comparing the API's reported song length against the actual local media duration, ensuring remasters/radio edits get the correctly timed lyrics.
* **`cycle_version(self, direction=1)`**: Allows the user to manually flip through different lyric variations if the auto-selected one is poorly timed.
* **`parse_lrc(self, lrc_string)`**: A regex parser. It takes the raw `[mm:ss.xx] Lyric text` string, converts the timestamp into total seconds, and packages it into a list of `LyricLine` NamedTuples for the UI to digest.
* **`_emit_current(self)`** / **`_emit_failed(self)`**: Helper methods to package the parsed lyrics and emit the `lyrics_loaded` signal back to `main.py`.