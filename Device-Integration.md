# Device Integration

> **Update 12 Oct 2026:** parts of this page are out of date. The Pi now runs a BLE (Bluetooth Low Energy) server, the app has connected to it over BLE from a real Android phone, and iPhones can use the same BLE connection. See **[Current State and Testing](Current-State-and-Testing)**, which is the up-to-date page.

## Status

The real Android transport is implemented and passes every check that doesn't require physical hardware (type checking, linting, unit tests, bundling). It has **not yet been run against a real Pi** — that needs a physical Android phone and a cloud-built development client, which is the next concrete step for this project.

## The Raspberry Pi's actual protocol

The Pi runs a **classic Bluetooth RFCOMM/SPP server** (service UUID `00001101-0000-1000-8000-00805f9b34fb`) and exchanges JSON objects with **no delimiter between messages** — the firmware just writes `json.dumps(...)` straight to the socket, nothing appended.

**Commands the phone sends:**
```jsonc
{ "command": "Drill", "name": "drill_test", "coordinateCount": 3, "cordinates": [[x, y], ...] }
{ "command": "Drill_preview", "name": "drill_test", "coordinateCount": 3, "cordinates": [[x, y], ...] }
{ "command": "Drill_Stop" }
{ "command": "Time", "year": "2026", "month": "9", "date": "21", "hour": "14", "minutes": "30", "second": "0" }
```
Coordinates are in meters within an 8m-diameter training circle. The Pi converts them to servo angles itself — the phone never sends raw angles and never touches GPIO/I2C directly. That hardware/software boundary already existed in the original system and this app preserves it.

**Events the Pi sends back:**
```jsonc
{ "type": "device_info", "device_id": "...", "device_name": "...", "mac_addr": "...", "device_manufature": "..." }
{ "type": "system_info", "cpuUsage": ..., "memoryUsage": ..., "diskUsage": ..., "temperature": ..., "uptime": ... } // every 60s
{ "type": "Drill_result", "name": "...", "coordinateCount": N, "point0": <seconds>, "point1": <seconds>, ... }
```

## Two real firmware limitations (not bugs in this app)

1. **No delimiter between messages.** The Bluetooth library used (`react-native-bluetooth-classic`) defaults to buffering incoming data until it sees a line break, which never arrives here. This app connects in a raw-passthrough mode instead (verified against the library's own documentation, not assumed) and reassembles complete JSON objects from the raw byte stream in JavaScript — handling messages that arrive split across multiple reads or concatenated together. **No Pi firmware change was needed** to make this work.
2. **No acknowledgment for start or stop.** The Pi never confirms a `Drill` or `Drill_Stop` command — its only outbound message is a result sent once per completed lap. So "session started" / "session stopped" in this app are necessarily optimistic: fired once the write to the Bluetooth socket succeeds, not once the hardware confirms. Also, the Pi's drill loop **repeats forever** until told to stop — it doesn't complete after one pass through the targets, so a drill result maps to "one lap completed," not "session completed." A firmware enhancement to send explicit acks for both commands would close this gap, but that's Pi-side work, outside this app's scope.

## Why iOS can't do this

See [Architecture](Architecture)'s decision #1 — CoreBluetooth has no API for classic RFCOMM/SPP sockets to third-party devices. This app always uses a simulated device on iOS.

## How the code is organized

- `DeviceTransport` — the interface every implementation follows: connect, disconnect, send/preview/stop a drill, and subscribe to connection state, telemetry, and system health events.
- A simulated implementation — fully functional, generates a realistic connect → drill → telemetry → complete cycle in memory. Never touches real hardware. Used on iOS always, and on Android during development.
- The real Android implementation, built in layers:
  - A pure JSON-stream reassembly utility (unit tested, including a real double-processing bug that was caught and fixed during development).
  - Pure command builders and response parsers matching the Pi's exact wire shapes, including its field-name quirks (unit tested).
  - A bonded-device lister and a runtime Bluetooth-permission requester, for the in-app pairing screen.
  - The transport class itself, which wires all of the above together: connects, sends the handshake the Pi expects, and routes incoming messages to the right listeners.
- A pairing screen (Android only) that lists devices already paired at the OS level and lets the user pick which one is their GymBeam unit — pairing at the OS/Bluetooth-settings level still has to happen first, same as it did in the legacy app.
- The device's connection is persisted on-device, so the app remembers which unit you paired with between app restarts.

## Known risk to watch for during the first real test

The Bluetooth library used here is flagged by the React Native ecosystem's directory as **untested (not confirmed broken) against React Native's New Architecture**, which is on by default in this project's Expo SDK version. It's a plain native module (methods and events, no custom native UI component), which is exactly the shape that tends to work fine through the compatibility layer — so it's *likely* fine, but this has not been confirmed on a real device yet. If a development build crashes or the native module fails to load, this is the first thing to suspect.

## First real test — step by step

1. **Pair the Pi at the OS level first** — Android Settings → Bluetooth → pair with the GymBeam unit.
2. **Build a development client** via a cloud build (no local Android Studio needed) — requires being logged into an Expo/EAS account first.
3. **Install that build** on a physical Android phone (Bluetooth Classic doesn't work reliably in emulators).
4. **Switch the app out of mock mode**, then open the app from the installed development build (not the regular Expo Go app — this has native code Expo Go can't load).
5. In the app: **Devices → Pair a device** → grant the Bluetooth permission prompt → select the Pi from the bonded-devices list.
6. **Devices → Connect.** This sends the handshake the Pi expects automatically; watch for the status to reach "ready."
7. **Sessions → Start demo drill.** The Pi's laser should move through the demo targets, and completed-lap telemetry should stream back into the app.

If step 6 or 7 doesn't work, check in order: Bluetooth is on, the Pi is powered with its Bluetooth service running, the phone has a genuine OS-level pairing (not just "seen" but "paired"), and the app's own debug logs for anything the Bluetooth transport printed.
