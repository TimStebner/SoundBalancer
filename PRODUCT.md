# PRODUCT.md – SoundBalancer

> Goals and basic structure. Update when these change, not after every session.
> First version 2026-12-04, derived from `README.md`, `Package.swift`, `Config/Info.plist`, `Makefile` and `scripts/`.

## Goal

Per-app volume control and quick audio device switching on macOS, without virtual audio drivers or kernel extensions.

## How it should work

- Menu bar app without a Dock icon.
- Per app: volume from 0 to 400 %, mute, reset; any app can be routed natively through macOS instead.
- Apps using the microphone are routed natively by default to keep echo cancellation; saved settings return after the call.
- A soft limiter absorbs peaks above 100 %.
- Input and output devices are selected separately (for example AirPods output with the built-in microphone).
- Quitting removes all taps; no daemons, drivers or leftovers.
- Fully local: no network calls, no telemetry.

## Structure

- Swift 6, SwiftUI, Swift Package Manager; Core Audio process tap API (`CATapDescription`, `AudioHardwareCreateProcessTap`).
- `Sources/SoundBalancer/`: `App/`, `Audio/`, `Model/`, `UI/`.
- `Config/`: Info.plist and entitlements. `scripts/`: app bundle and DMG. `release/`: prebuilt DMG.

## Requirements

macOS 15.0 or newer, Apple Silicon, System Audio Recording permission.

## State when first written (2026-12-04)

Version 1.0.0, prebuilt DMG in `release/`, no GitHub release, MIT license.
