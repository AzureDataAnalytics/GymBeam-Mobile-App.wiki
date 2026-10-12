# Architecture

> **Update 12 Oct 2026:** parts of this page are out of date. The Pi now runs a BLE (Bluetooth Low Energy) server, the app has connected to it over BLE from a real Android phone, and iPhones can use the same BLE connection. See **[Current State and Testing](Current-State-and-Testing)**, which is the up-to-date page.

## What exists elsewhere, and what this app is

This app was built **from scratch** — no code or UI was ported from an earlier Flutter app that previously served this product. It does, however, have to interoperate with real hardware that already exists: a Raspberry Pi running Python firmware (`GymBeamDevice`) that drives a laser, servos, and a camera for reaction-training drills.

| What | Status |
| --- | --- |
| Legacy Flutter mobile app | Not reused for code or UI. Read only as historical reference for the Bluetooth wire protocol, and — initially, mistakenly — for a backend that turned out to be dead (see [Backend Status](Backend-Status)). |
| Raspberry Pi firmware (`GymBeamDevice`) | Still real, still running, still the ground truth for the device protocol. This app connects to it as-is — no firmware changes required. |
| Backend | None right now, by explicit project decision. See [Backend Status](Backend-Status). |

## System diagram (current phase)

```
 ┌────────────────────┐        Bluetooth Classic (RFCOMM/SPP)       ┌──────────────────────┐
 │   Android phone     │ ───────────────────────────────────────── │   Raspberry Pi        │
 │  (this app, Android │   JSON commands: Drill / Drill_preview /   │  laser + servo + cam  │
 │   dev build)        │   Drill_Stop / Time                        │                        │
 └─────────┬───────────┘ ◄───────────────────────────────────────── └──────────────────────┘
           │
           │  (telemetry/system health events flow back the same way)

 ┌────────────────────┐
 │     iPhone           │   Uses a simulated device — CoreBluetooth cannot open
 │  (this app, mock      │   classic RFCOMM/SPP sockets to third-party accessories.
 │   device only)        │   Platform limitation, not a library gap. See Device Integration.
 └────────────────────┘

 No backend anywhere in this diagram. Auth is local-only (on-device secure storage).
```

## Key decisions, and why

### 1. iOS ships now, with a simulated device; real hardware is Android-only

iOS's CoreBluetooth framework only exposes BLE GATT services or MFi-certified External Accessories to third-party apps. There is **no API for opening a classic RFCOMM/SPP socket** to an arbitrary Bluetooth Classic device — which is exactly what the Pi runs. This is a hard platform wall, not a missing library; no React Native package can route around it.

Rather than block the whole app on that, the device link is built behind a `DeviceTransport` interface with two implementations:
- A simulated device, used on iOS always, and optionally on Android for development.
- A real Bluetooth Classic connection to the Pi, Android only.

Swapping which one is active is a one-line change (`createDeviceTransport.ts`), not a UI rewrite.

### 2. The old Flutter app is not ported

No UI, navigation, or application code carried over. Only its Bluetooth wire protocol was treated as ground truth for what the physical hardware actually speaks — because that part describes real hardware behavior, not a design choice up for revisiting.

### 3. No backend, by explicit direction

An earlier version of this app integrated with a backend inherited from the legacy app's assumptions, **without first verifying it was still reachable**. It wasn't — the host was dead. That mistake was caught, the dependency was removed entirely (rather than patched around), and auth was rebuilt as fully on-device. See [Backend Status](Backend-Status) for the full account, including the lesson applied afterward: verify any external endpoint is actually live before writing integration code against it.

### 4. Routes live in `src/app/`, not root `app/`

Confirmed by reading the Expo CLI's own router-root detection logic rather than assumed from memory — Expo's tooling auto-prefers `src/app` when present, and the project follows that.

## Known risks / open items

- **Bundle identifiers are placeholders** (`com.gymbeam.trainer`) — need confirming before any app store submission.
- **Local auth is a device gate, not real account security.** No cross-device recovery, no server-side verification. Fine for this phase; must be replaced (not extended) once a backend exists.
- **The Bluetooth library used for the real Android transport is unconfirmed (not known-broken, just untested) against React Native's New Architecture**, which is on by default in the Expo SDK this project uses. Flagged for attention during the first real hardware test — see [Device Integration](Device-Integration).
