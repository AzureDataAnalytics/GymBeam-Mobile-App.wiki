# Codebase Guide

## Stack

Expo SDK 57, React Native, TypeScript in strict mode, Expo Router for navigation, Zustand for state, Zod for runtime validation, React Hook Form for forms, Jest for unit tests. ESLint and Prettier are configured and enforced.

## Folder structure

```
src/
  app/                  Expo Router routes — every file here is a screen
    (auth)/              Welcome, login, register, forgot-password
    (tabs)/              Home, Exercises, Sessions, Devices, Profile
    devices/pair.tsx     The Bluetooth pairing screen
  design-system/         Design tokens + reusable UI primitives (Button, Card, Text, etc.)
  features/              Feature-specific pure logic (e.g. the session state machine)
  services/
    auth/                 The auth interface and its on-device implementation
    device-transport/     The device interface and its two implementations
  state/                  Zustand stores (auth, device)
  storage/                Secure/local storage wrappers
  types/                  Domain and telemetry types, all runtime-validated
  utils/                  Logger, etc.
tests/unit/               Jest unit tests
docs/                     Technical reference docs (architecture, API contract, device protocol, build progress)
```

Routes live under `src/app/`, not a root-level `app/` folder — confirmed against Expo's own tooling rather than assumed, since Expo's conventions change across SDK releases.

## Design system

Colors, spacing, typography, radius, and shadows are defined once as tokens and consumed through a theme provider that respects the OS's light/dark preference by default. Every screen is built from a small set of shared primitives (`Text`, `Button`, `Card`, `Badge`, `TextField`, `Screen`, and dedicated `EmptyState` / `LoadingState` / `ErrorState` components) rather than each screen inventing its own styling — so empty states, loading states, and error states look and behave consistently everywhere instead of varying screen to screen.

## State management

Two Zustand stores:
- **Auth store** — tracks sign-in status and the current user, backed by the on-device auth service. Any route group that requires authentication redirects based on this store's state.
- **Device store** — holds whichever `DeviceTransport` is currently active (simulated or real), the connection state, the session state, a rolling telemetry log, and the latest device health metrics. When the user pairs a different device, the store disconnects the old transport, persists the new device's address, and re-subscribes to the new transport — so the rest of the app never has to know which transport is active.

## Error handling

Errors are normalized into a small set of categories (network, auth, validation, not-found, server, unknown) rather than being handled ad hoc per screen, so the UI can show a consistent, non-technical message regardless of which underlying call failed, while full technical detail still goes to the developer-facing logger.

## Testing approach

33 unit tests, focused deliberately on the logic that's genuinely easy to get subtly wrong and hard to verify by eye:
- The session state machine — a pure function mapping telemetry events to session states, so the UI never has to guess a transition, only reflect one a real event reported.
- The Bluetooth JSON stream reassembly logic — including a real bug caught during development, where an early version re-scanned the entire accumulated buffer on every incoming chunk instead of only the new data, which would have silently corrupted longer sessions.
- The Raspberry Pi's wire protocol — command builders and response parsers, checked against the firmware's exact (sometimes misspelled) field names.
- The on-device auth service — registration, login, wrong-password rejection, duplicate-username rejection, and session persistence/clearing — tested against manual mocks of the secure-storage and cryptography modules, since those aren't available in the test environment.

Every change is checked with TypeScript's strict type checker, ESLint, the full Jest suite, and `expo-doctor` (which catches dependency and config drift) before being considered done — and, where native code is involved, by actually bundling the app for both Android and iOS to confirm nothing is missing at the module-resolution level, since that's the one thing unit tests alone don't catch.
