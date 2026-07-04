# D-Engine

D-Engine is a lightweight performance-first game engine for mass-action solo games, with explicit costs, stable frame pacing, C++-first architecture, and AI-friendly tooling.

Current status: D-Engine is still an early engine/runtime foundation, not a complete game engine or a proven mass-action production runtime yet.

The project keeps determinism as an internal runtime/debug foundation: fixed-step simulation, replay/debug, state hashing, reproducible profiling, regression tests, headless validation, and a clean simulation/presentation boundary.

## Quickstart
- Open D-Engine.sln in Visual Studio 2022 (or run `msbuild D-Engine.sln /p:Configuration=Debug /p:Platform=x64`).
- Build Debug or Release on x64 to run the smoke/build checks.
- Run `x64\Debug\AllSmokes.exe` for standard smoke coverage and `x64\Debug\MemoryStressSmokes.exe` for aggressive memory stress coverage.

## Read next
- Handbook (single source of truth): D-Engine_Handbook.md
- Short positioning summary: Docs/Positioning.md
- Docs index (historical + pointers): Docs/INDEX.md

## Historical milestone snapshots (can be stale)
- Docs/Progress_Summary_v0.1.md
- Docs/Window_M0_Status.md
- Docs/Renderer_M0_Status.md
- Docs/Time_M0_Status.md
- Docs/Jobs_M0_Status.md
- Docs/Input_M0_Status.md
- Docs/FileSystem_M0_Status.md
- Docs/Audio_M0_Status.md

## Repository map
- Source/Core/: contracts, foundations, null backends, and interop helpers
- Source/Modules/: optional modules and examples
- Docs/: historical milestone snapshots and backwards-compat pointers
- tests/: smoke/build-only checks and header self-containment
