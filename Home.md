# GymBeam Mobile

React Native / Expo companion app for the GymBeam Raspberry Pi laser-target training system.

This wiki covers the architecture, how the app talks to the Pi, how it's coded, and where the project currently stands. For day-to-day developer commands (install, run, test), see the repo's [README](https://github.com/AzureDataAnalytics/GymBeam-Mobile-App#readme) — this wiki focuses on the *why* and *how*, not the command reference.

## Current scope (important)

This phase of the project is **device ↔ app only — there is no backend**. That's a deliberate decision, not a gap: see [Architecture](Architecture) and [Backend Status](Backend-Status) for the full story, including a real mistake that was caught and corrected along the way.

## Pages

- **[Current State and Testing](Current-State-and-Testing)** — **start here**: what's in the code, the real BLE test against the Pi (with screenshots), what's missing, and how to pick up
- **[Architecture](Architecture)** — system diagram, key decisions, why things are built the way they are
- **[Device Integration](Device-Integration)** — the Raspberry Pi's actual Bluetooth protocol, and how the app talks to it
- **[Backend Status](Backend-Status)** — why there's no backend right now, what happened to the old one, and the contract sketched out for whenever that phase starts
- **[Codebase Guide](Codebase-Guide)** — folder structure, design system, state management, testing approach
- **[Project Status](Project-Status)** — what's built, what's verified, what's next
- **[Hardware: Top Arm V2.1](Hardware-Top-Arm-V2.1)** — CAD files (STEP/STL), outside and inside dimension drawings, and how to regenerate them

## TL;DR

- **Stack:** Expo SDK 57, TypeScript (strict), Expo Router, Zustand, Zod.
- **Auth:** entirely on-device (no backend) via `expo-secure-store`.
- **Device link:** a `DeviceTransport` interface with two implementations — a fully-functional simulated device (used on iOS always, and optionally on Android for development), and a real classic-Bluetooth connection to the Pi's existing, unmodified firmware (Android only — iOS's CoreBluetooth can't do classic Bluetooth SPP, which is a platform limitation, not something fixable in this app).
- **Testing:** 33 unit tests covering the trickiest logic (the Bluetooth JSON stream reassembly, the Pi's wire protocol, the session state machine, local auth) — all passing, verified with `tsc`, ESLint, and `expo-doctor` before every claim of "done."
