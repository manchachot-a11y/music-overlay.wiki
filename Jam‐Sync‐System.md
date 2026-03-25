# The Jam Sync System (`jam_controller.py`)

The `jam_controller.py` module handles the networking layer of the application. It allows multiple users to connect to a shared "room" and synchronize their music playback state (track, position, and play/pause status) over the internet in real-time. Again, this was heavily inspired by Spotify Jams, although I wanted a free solution.

It achieves this using asynchronous WebSockets to communicate with a remote Node.js/Python relay server hosted on Railway (`wss://lyric-overlay-relay-production.up.railway.app`) [Here's the repo](https://github.com/manchachot-a11y/lyric-overlay-relay).

---

## High-Level Overview

### WebSocket Relay
Because typical home networks use NAT (Network Address Translation) and block incoming traffic, P2P would require a lot of workarounds for that. Instead, this app uses a central **Relay Server**. 
* The **Host** sends their current playback data to the relay.
* The **Relay** immediately duplicates and blasts that data to all **Guests** connected to the same room code.

### Latency Issue
When the Host broadcasts their position, that message might take 50 milliseconds to reach the Guest. If the Guest simply sets their player to the broadcasted time, they will actually be 50ms behind the Host. 
To fix this, we use a ping/pong handshake to calculate the **Clock Offset** (the exact time difference between the Host's system clock and the Guest's system clock, minus the network travel time). 

---

## Deep Dive: Class & Method Reference

Below is the breakdown of the `JamController` class and its methods.

### Initialization & Setup
* **`__init__(self, on_sync, on_host_left, on_peer_joined, on_peer_left, on_room_not_found)`**: Sets up the controller. It takes several callback functions as arguments so it can notify the main UI when network events happen. It initializes state variables (like `is_host`, `room_code`) and prepares the background thread.

### Connection Management
Because WebSockets block execution while waiting for messages, this controller spawns a dedicated background thread with an `asyncio` event loop (similar to the `MediaThread`).

* **`host(self, room_code)`** / **`join(self, room_code)`**: The public entry points. They set the internal `is_host` boolean and trigger the `_start()` method.
* **`_start(self, room_code, is_host)`**: Spawns the standard OS `threading.Thread`.
* **`_run_loop(self)`**: Creates the `asyncio` event loop and executes `_connect_loop()`.
* **`_connect_loop(self)`**: The core networking loop.
    * Connects to the `RELAY_URL`.
    * Sends an initial JSON payload: `{"room": "CODE", "host": true/false}`.
    * Waits for the server to confirm the room exists (if joining). Triggers the `on_room_not_found` callback and aborts if the code is invalid.
    * If the user is a Guest, it halts and runs `_sync_clock()` before proceeding.
    * Enters an `async for raw in ws:` loop to constantly listen for incoming messages.
    * Contains auto-reconnect logic. If the connection drops, it catches the exception, waits 3 seconds, and tries again.
* **`disconnect(self)`**: Safely closes the WebSocket connection and shuts down the asyncio loop.

### Sending & Receiving Data
* **`broadcast(self, position, at_utc, title, artist, is_playing)`**: The public method used by the Host. Packages the current playback state into a JSON object and sends it to the relay server.
* **`_send(self, data)`**: A thread-safe helper method that schedules the WebSocket send operation onto the running `asyncio` loop.
* **`_handle_message(self, data)`**: The router for incoming JSON. 
    * If the message is a `sync` event, it passes the data to the `on_sync` UI callback.
    * If it's a `peer_joined`, `peer_left`, or `host_left` event, it triggers the respective UI callbacks.
    * If it's a `ping` event (and this user is the Host), it instantly fires back a `pong` message containing the Host's exact current system time.

### The Latency Solver
* **`_sync_clock(self, ws)`**: This method executes immediately after a Guest successfully joins a room. It performs 5 rapid ping/pong cycles with the Host.
    1. The Guest records `t0` (time sent).
    2. The Host receives it and stamps `t1` (host time received), then sends it back.
    3. The Guest receives the pong and records `t2` (time returned).
    4. Round Trip Time (RTT) is calculated as `t2 - t0`.
    5. The one-way latency is assumed to be `RTT / 2`.
    6. The true offset between the two system clocks is calculated as: `t1 - (t0 + RTT / 2)`.
    
    The method averages the result of the 5 pings to smooth out random network jitter, storing it in `self.clock_offset`. The main UI then uses this offset to calculate the target seek time. As of right now, this only happens on connection, but I may implement a continuous rolling version.