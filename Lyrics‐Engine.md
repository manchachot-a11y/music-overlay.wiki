# Lyrics Engine (`lyrics_engine.py`)

The `lyrics_engine.py` module is responsible for fetching, parsing, and caching time-synced lyrics. It runs as a background `QThread` to ensure that slow network requests to external APIs never freeze the main Music Overlay UI.

---

## High-Level Overview

If you're skimming, here's how the lyrics system works:

### The API (LRCLIB)
The application pulls data from [**LRCLIB**](https://github.com/tranxuanthang/lrclib) (`https://github.com/tranxuanthang/lrclib`), a free and open-source API for synced lyrics. It searches using the track name and artist. 

### Rapid Skip Edge Case
When a user skips a song, `LyricsThread` constantly checks if the "currently playing" track matches the track it originally requested. If the user skipped ahead, it instantly discards the incoming data and loops back to fetch the new song.

### Smart Versioning
Many songs have multiple versions (Radio Edits, Remasters, Extended Mixes). LRCLIB might return 5 different lyric files for one search. To pick the right one, the app compares the exact duration of the local media file against the durations reported by the API, auto-selecting the closest match. Users can also manually cycle through versions and "whitelist" a specific ID to save for the future.

### LRC Format
Synced lyrics are delivered in the standard `.lrc` format, which looks like this: `[01:15.50] This is a lyric line`. The engine uses Regular Expressions (Regex) to rip this string apart, convert the minutes and seconds into a raw float (`75.50`), and pass it to the UI.

---

## Deep Dive: Class & Method Reference

### Data Structure: `LyricLine`
At the top of the file, there is a `namedtuple` called `LyricLine`. 
* **`LyricLine(timestamp, content)`**: A lightweight data structure. Instead of passing messy dictionaries around, the parser packages every lyric into this strict format. `timestamp` is a float (total seconds), and `content` is a string (the lyrics).

### Class: `LyricsThread(QThread)`
The main worker thread that handles the network and parsing logic.

**Initialization & Setup**
* **Signals Emitted**: `lyrics_loaded(list, object)` (Sends the list of parsed `LyricLine` objects, and the specific LRCLIB ID used).
* **`__init__(self)`**: Initializes state variables for the `track`, `artist`, `duration`, `saved_id`, the cache of API results, and the index of the currently selected version.

**Public Methods (Called by UI)**
* **`fetch(self, track, artist, duration, saved_id)`**: The primary entry point. Updates the internal variables with the new song data. If the thread isn't actively doing something, it calls `self.start()` to kick off the network loop.
* **`cycle_version(self, direction=1)`**: Allows the user to manually change the lyric version. It increments or decrements the `current_result_idx`, wrapping around the `cached_results` list, and triggers `_emit_current()`.

**The Worker Loop**
* **`run(self)`**: The core `QThread` execution method. It runs a `while True:` loop to handle race conditions.
    * Takes a snapshot of the requested `track` and `artist`.
    * Makes a synchronous `requests.get` call to the LRCLIB search endpoint.
    * **Race Condition Check**: If `self.track` changed while waiting for the HTTP response, the loop `continue`s, instantly firing a new request for the new track.
    * Filters the JSON response to only keep entries that contain `syncedLyrics`.
    * If a `saved_id` was provided by the UI, it searches the cache for that exact ID. If not found, it falls back to `_sort_and_pick_best`.
    * Calls `_emit_current()` to send the data to the UI, then `break`s the loop until the next song.

**Data Processing Helpers**
* **`_sort_and_pick_best(self, current_duration)`**: Sorts the `cached_results` list based on how closely the API's reported song duration matches the local media's `current_duration`. Sets `current_result_idx` to `0` (the best match).
* **`parse_lrc(self, lrc_string)`**: The text engine.
    * Uses `re.compile(r'\[(\d+):(\d+(?:\.\d+)?)\](.*)')` to capture the minutes (Group 1), seconds (Group 2), and lyric text (Group 3).
    * If a line is blank (instrumental break), it replaces it with a musical note (`♪`) so the UI doesn't look empty.
    * Math: `(minutes * 60) + seconds`.
    * Appends everything to a list of `LyricLine` objects and returns it.
* **`_emit_current(self)`**: Grabs the currently selected LRC string from the cache, runs it through `parse_lrc`, and emits the `lyrics_loaded` signal.
* **`_emit_failed(self)`**: A fallback method that emits a dummy `LyricLine` at timestamp `0.0` with the text "No Lyrics Available" if the search fails or errors out.