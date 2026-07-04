# D-Engine Positioning Summary

This is a short non-canonical summary for quick orientation. The canonical
source of truth for vision, policies, and roadmap is `../D-Engine_Handbook.md`.

D-Engine is a lightweight performance-first game engine for mass-action solo
games, with explicit costs, stable frame pacing, C++-first architecture, and
AI-friendly tooling.

The target genre is action games that need many simple units on screen and in
simulation, such as Dynasty Warriors / Hyrule Warriors style scenes. Current
entity-count targets are planning targets, not achieved guarantees:

- Prototype target: hundreds of simple visible/simulated entities.
- V1 target: 1k-2k simple visible/simulated entities, subject to a documented
  benchmark definition.
- Future R&D: 5k+ entities and more advanced animation/rendering paths.

D-Engine is not trying to become a general Unreal clone. It should stay lighter,
more explicit, more controllable, and friendlier to real programming languages
and AI-assisted code work.

Determinism remains important, but it is not the product pitch. It is an
internal foundation for replay/debug, reproducible profiling, state hashing,
regression tests, headless validation, and simulation/presentation separation.

Early rendering direction: modern, controllable, measurable rendering path,
starting minimal, with explicit shader/pipeline preparation and frame
instrumentation. GPU-driven rendering, virtual geometry, advanced GI, and
complex material systems are future R&D, not V0/V1 requirements.