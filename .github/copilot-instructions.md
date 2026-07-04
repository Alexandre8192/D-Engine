# D-Engine - Copilot Instructions

Single source of truth:

- `D-Engine_Handbook.md`

When in doubt, do not invent new policies. Update the handbook instead.

Quick non-negotiables (high risk if violated):

- Core: no exceptions, no RTTI.
- Core: no raw `new`/`delete` expressions (placement-new allowed).
- Core: ASCII-only bytes in code files.
- Follow contracts-first structure (contract + null backend + system + tests).
- Product direction: lightweight performance-first engine for mass-action solo
  games, not a general Unreal clone.
- V0 direction: Performance Runtime Proof only. Do not expand V0 with full ECS,
  full editor, full asset pipeline, advanced animation, advanced physics,
  networking, rollback, destruction, advanced render graph, or required
  GPU-driven rendering.
- Determinism remains a technical foundation for replay/debug, profiling,
  state hashing, regression tests, headless validation, and
  simulation/presentation separation; it is not the main product pitch.
- Runtime/perf-facing changes must keep costs explicit: no hidden hot-path
  allocations, no blocking gameplay loads, and no late shader/pipeline creation
  during gameplay.
