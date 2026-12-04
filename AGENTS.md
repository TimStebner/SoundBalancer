# AGENTS.md – SoundBalancer

Rules for coding agents working in this public repository. Goals and structure: [PROJECT.md](PROJECT.md). A `PRODUCT.md` belongs to the impeccable design skill.

## Project

Native macOS 15+ menu bar app (Swift 6, SwiftUI, Swift Package Manager) for Apple Silicon.

## Build and check

- `make app` builds and ad-hoc signs `build/SoundBalancer.app`.
- `make run` builds and opens it.
- `make dmg` writes `release/SoundBalancer-arm64.dmg`. That file is tracked: do not commit a rebuilt DMG unless the maintainer asks.
- The repository has no automated tests. Verify changes by building and trying them on a Mac; say so if you could not.

## Rules

- No virtual audio drivers or kernel extensions; use the Core Audio process tap APIs.
- No network access and no telemetry.
- Quitting the app must remove all audio taps.
- Keep `README.md` and `README.de.md` consistent.
- This repository is public: never commit secrets, private notes, or progress and handoff files such as `PROGRESS.md`.
- Commit and push only when the maintainer asks.
