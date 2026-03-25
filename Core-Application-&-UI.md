# Core Application & UI (`main.py`)

The `main.py` file is the entry point of the Music Overlay application. It initializes the UI, manages all the background threads, and handles the drawing of the overlay. 

Because real-time audio capture, network requests, and media tracking are blocking operations, this file acts as a traffic controller, offloading heavy tasks to background worker threads and safely receiving the results to update the display.

---

## High-Level Overview

Here are the essential concepts in main.py:

### The PyQt6 Event Loop
PyQt operates on a **main event loop**. 
* The UI runs on a single main thread. 
* It constantly waits for "events" (mouse clicks, timer ticks, or custom signals).
* You can never run a heavy, blocking task (like analyzing audio or fetching network data) directly on this main thread, or the UI will freeze.

### Thread Communication: Signals and Slots
Because of the rule above, background threads must talk to the UI safely. Qt uses a "Pub/Sub" mechanism called Signals and Slots. 

For example, when the audio thread finishes processing a chunk of sound, it emits an `audio_signal`. The `MusicOverlay` class catches this signal in a "slot" method called `update_visualizer`, updates its internal data arrays, and triggers a screen repaint.

### The `MusicOverlay` Class (Window, Drawing, and Central Hub)
This is the primary widget of the application. It strips away standard OS window borders and hooks directly into the Windows 11 Desktop Window Manager (DWM) to apply the acrylic blur. 
Because the window is frameless, there are no standard buttons or backgrounds. **Everything** you see, the gradients, the scrolling marquee text, the visualizer rectangles, is drawn manually every frame inside the `paintEvent` method using `QPainter`.

To make state changes feel fluid (like expanding the lyrics or swapping album art), the app uses `QVariantAnimation`. Instead of jumping instantly from A to B, these animations smoothly interpolate values over a set duration, forcing a UI redraw on every tick.

It also handles a lot of the central hub tasks like dispatching to other classes, as well as managing the aggregation of data from lyrics, jams, and playback state.

---

## Deep Dive: Class & Method Reference

Below is a comprehensive breakdown of every class and its methods within `main.py`.

### Windows 11 UI Structs
To achieve the frosted glass look, we bypass standard Qt styling and hook directly into the DWM.
* **`ACCENT_POLICY`**: A `ctypes.Structure` defining the Windows 11 acrylic blur state.
* **`WINDOWCOMPOSITIONATTRIBDATA`**: A `ctypes.Structure` used to pass the accent policy to the user32 API.

### Class: `BeatDetector`
A mathematical helper class used to detect spikes in audio frequencies. It maintains a rolling history of the audio to determine if a current frame is significantly louder than recent frames. It does **not** perform the FFT itself.
* **`__init__(self, history_size=25)`**: Initializes the history arrays for bass and broad frequency bands. Sets sensitivity thresholds.
* **`is_beat(self, fft_data)`**: Takes Fast Fourier Transform (FFT) data. Calculates the mean of the bass band (bins 1-5) and broad band (bins 5-150). Compares the current frame against the historical average and returns a tuple of booleans: `(is_bass_hit, is_broad_hit)`.

### Class: `AudioThread(QThread)`
Handles real-time system audio capture. To prevent UI freezing, this runs on a separate thread and communicates with the main window using PyQt signals. This class also performs the FFT for the `BeatDetector` and `MusicOverlay` classes.
* **Signals Emitted**: `audio_signal` (sends visualizer bars and beat data), `silence_signal` (flags if audio is silent), `audio_tick` (sends duration of audio processed).
* **`__init__(self)`**: Sets up the `BeatDetector`, rolling peaks, decay rates, and a `deque` ring buffer for thread-safe data handoffs.
* **`run(self)`**: The main entry point for the QThread. It spawns a secondary OS-level thread (`_capture_loop`) and acts as the consumer, popping data from the ring buffer and calling `_process_frame`.
* **`_capture_loop(self)`**: A tight loop that uses the `soundcard` library to record the default system loopback microphone. It pushes raw audio frames to the buffer.
* **`_process_frame(self, payload)`**: Takes raw audio data, checks for silence, applies a hanning window, and performs an FFT using `numpy`. Normalizes the data into 150 visualizer bars and emits the `audio_signal`.
* **`stop(self)`**: Safely breaks the while loops and shuts down the thread.

### Class: `MediaThread(QThread)`
Hooks into the Windows 11 Global System Media Transport Controls (SMTC) to read the currently playing song, artist, album cover, and playback position.
* **Signals Emitted**: `media_signal` (track info and album art), `playback_state_signal` (play/pause status), `position_signal` (current time in seconds).
* **`__init__(self)`**: Initializes the thread state, variables for drift calculation, and internal playback position.
* **`set_audio_silence(self, is_silent)`**: A PyQt slot that receives the silence status from the `AudioThread`.
* **`on_audio_tick(self, duration)`**: Accumulates hardware audio ticks to keep track of micro-progress between OS media updates.
* **`run(self)`**: Sets up an `asyncio` event loop to run `fetch_media()`. 
* **`fetch_media(async)`**: The core loop. It requests the SMTC session, parses the playback info, downloads the album thumbnail as bytes, and calculates the timeline position. Includes complex logic to handle "drift" (the difference between the OS reported time and the app's internal hardware tick time).
* **`stop(self)`**: Stops the asyncio event loop and waits for thread cleanup.

### Class: `ThrottledSizeGrip(QSizeGrip)`
A minor UI helper class overriding the default Qt resize grip.
* **`mouseMoveEvent(self, event)`**: Throttles mouse drag events to a maximum of once every 8ms to prevent the UI thread from being overwhelmed during window resizing.

### Class: `MusicOverlay(QWidget)`
The massive, central UI class. It manages the frameless window, handles all animations, routes Jam network events, and paints the interface.

**Initialization & Setup**
* **`__init__(self)`**: Configures the frameless window, applies the Win11 DWM blur, initializes dozens of state variables (animations, colors, geometry), starts the `AudioThread`, `MediaThread`, `LyricsThread`, and the `PlayerRouter`, and sets up all QTimer objects.

**Jam Session Handlers**
* **`handle_room_not_found(self)`**: Shows a Qt warning if a Jam join code is invalid.
* **`handle_jam_sync(self, position, at_utc, title, artist, is_playing)`**: Receives network syncs. Calculates clock drift and instructs the local player to seek or change tracks if desynced from the host.
* **`handle_host_left(self)`**: Resumes local playback sync when the host drops.
* **`handle_join_jam(self, room_code)`**: Passes the room code to the `JamController`.
* **`jam_broadcast_tick(self)`**: Fired every second by a QTimer. Broadcasts the current local playback position to the relay server if the user is the host.

**Visual Modifiers & Color Processing**
* **`_update_hover_alpha(self, val)`**: Animation tick to fade in/out the bottom lyrics handle on mouse hover.
* **`_trigger_brightness_sample(self)`**: Spawns a background thread to sample the screen brightness behind the window.
* **`_sample_brightness_thread(self, geom)`**: Uses `mss` to take a tiny screenshot behind the app to determine if the background is light or dark.
* **`_apply_brightness_lerp(self)`**: Smoothly interpolates the UI text brightness to ensure it is readable against light or dark desktop backgrounds.
* **`get_secondary_text_color(self, alpha_mult)`**: Calculates the specific RGB value for non-active lyric lines based on the sampled background brightness.
* **`extract_dominant_color(self)`**: Downscales the current album art to find the most saturated, dominant pixel color. Triggers `color_anim` to smoothly transition the background gradient to this new color.
* **`update_color(self, color)`**: Applies the interpolated color from the animation to the active state.

**Metadata & Playback State**
* **`handle_playback_state(self, is_playing)`**: Fired by the MediaThread. Triggers auto-minimize timers if paused, or broadcasts state if hosting a Jam.
* **`on_music_paused(self)`**: Fired by `pause_timer`. Starts the animation to shrink the window into "compact" mode.
* **`update_metadata(self, title, artist, image_bytes, app_id, duration)`**: Fired on song change. Starts the content fade-out animation and kicks off a new lyrics fetch request.
* **`update_playback_position(self, pos_seconds)`**: Updates the active lyric index based on the current song timestamp and triggers the lyric scroll animation.

**Lyrics Pipeline**
* **`on_lyrics_received(self, lyrics_list, lrc_id)`**: Fired by the `LyricsThread`. Caches the new lyrics and triggers the fade-in animation.
* **`_update_lyrics_opacity(self, val)`**: Animation tick for lyric fading.
* **`_on_lyrics_fade_finished(self)`**: Swaps the underlying lyric array while the opacity is at 0, then starts the fade-in.

**Window Geometry & Mouse Events**
* **`load_position(self)`** / **`save_position(self)`**: Reads/writes window coordinates, base height, and configuration to `ui_config.json`.
* **`_toggle_native_rounding(self, enabled)`**: Uses DWM APIs to toggle Windows 11 rounded corners on or off.
* **`_apply_minimize(self)`**: Instantly snaps the window to the left or right edge of the screen in compact mode.
* **`resizeEvent(self, event)`**: Handles manual window resizing and repositions the `ThrottledSizeGrip`.
* **`mousePressEvent` / `mouseMoveEvent` / `mouseReleaseEvent`**: Complex logic to handle dragging the frameless window, dragging the lyrics expansion bar, toggling the lyrics menu, and showing the context menu.
* **`leaveEvent(self, event)`**: Triggers the fade-out of the hover menu when the mouse leaves the window bounds.
* **`contextMenuEvent(self, event)`**: Builds and executes the right-click menu (Jam hosting, lyrics whitelisting, locking position).

**Animations**
* **`setup_animation_keyframes(self)`**: Calculates the start, middle, and end rectangles for the complex "pop out" animation when the app restores from the edge of the screen.
* **`start_expand_animation(self, auto_reverse)`** / **`start_minimize_animation(self)`**: Kicks off the `pop_anim` state machine.
* **`_animate_pop(self, val)`**: The animation tick that interpolates the window size and opacity during the expand/minimize action.
* **`on_pop_anim_finished(self)`**: Cleans up window state when the pop animation completes.
* **`toggle_lyrics(self)`**: Starts the animation to expand or collapse the bottom lyrics pane.
* **`_animate_lyrics_height(self, val)`** / **`on_lyrics_anim_finished(self)`**: Handles the physical resizing of the window during the lyrics expansion.
* **`animate_lyric_scroll(self)`** / **`update_lyric_scroll(self, val)`**: Smoothly interpolates the Y-offset of the lyrics text so it glides between lines rather than snapping.
* **`start_text_scroll(self)`** / **`update_text_offset(self, val)`** / **`on_scroll_finished(self)`**: Calculates the width of the song title. If it is too long to fit, it creates a marquee scrolling effect.
* **`update_content_opacity(self, val)`**: Fades the album art and text out/in during a song transition.

**The Render Loop**
* **`update_visualizer(self, normalized_bars, is_bass, is_broad)`**: Takes the FFT array from the `AudioThread`. Calculates the intensity for the background pulse effect and applies decay to smooth out the visualizer bars. Calls `self.update()` to trigger a repaint.
* **`paintEvent(self, event)`**: The core drawing function. It executes every frame to manually draw the background gradients, the scrolling marquee text, the rounded album art, the visualizer rectangles (and their reflections), the centered active lyrics, and the hover overlays using `QPainter`.

**Lifecycle**
* **`closeEvent(self, event)`**: Saves the window position, shuts down the `PlayerRouter`, stops all QThreads, and safely exits the application using `os._exit(0)`.