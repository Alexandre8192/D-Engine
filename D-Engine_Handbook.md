# D-Engine Handbook (Single Source of Truth)

> This file is the canonical place for D-Engine's vision, non-negotiables,
> technical policies, and roadmap.
>
> Other documents that used to define policies/roadmaps now act as thin
> pointers to sections of this handbook to avoid contradictions.

Last updated: 2026-07-04

-------------------------------------------------------------------------------

## How to read this handbook

This document is intentionally long. It exists to prevent "wishful architecture"
and to keep D-Engine coherent as it grows.

### Read it in layers

1) **Product charter + reality checks** (Sections 0-2)
   - What D-Engine is trying to be.
   - What it explicitly does NOT promise.
   - The chosen product wedge (performance runtime first, mass-action proof next)
     and why it is realistic.

2) **Principles + architecture** (Sections 3-6)
   - The non-negotiables.
   - The canonical "Contract / Null backend / System" model.
   - How modules, layering, and costs are meant to work.

3) **Normative policies** (Sections 7-16)
   - These are the rules that keep the codebase stable and predictable.
   - If a rule says MUST/SHALL, it is enforced (lint/tests/CI) or treated as a bug.

4) **Roadmap + implementation snapshot** (Sections 17-20)
   - Roadmap: where we want to go next (planning).
   - Snapshot: what the code actually does today (reality).
   - Commercial path: how the engine can become sellable without pretending to
     be a full Unreal/Unity replacement.

### Suggested reading paths

- **New to the project (10-15 min):**
  Read 0-3, skim 4-6, then jump to 17 (Roadmap).

- **Implementing a subsystem or backend (30-60 min):**
  Read 4-6, then the relevant policies (8-16), then 19 (Review checklist).

- **Interested in determinism / replay / profiling:**
  Read 10-12 carefully, plus the enforcement notes in 16.

- **Interested in plugins or Rust interop:**
  Read 14-15, then the ABI section in 16 (bench + test expectations still apply).

### What to trust when things disagree

- This handbook is the **single source of truth** for intent and rules.
- The implementation snapshot is the **single source of truth** for current code.
- If they disagree, treat it as a bug in documentation: update one side until they match.

### Terms used in this doc (quick glossary)

- **Contract**: a backend-agnostic API surface with explicit ownership, error behavior,
  determinism notes, and a visible cost model.
- **Backend**: a concrete implementation of a contract (Null, Win32, DX12, etc.).
- **System**: the orchestrator that owns lifecycle and ties contracts together safely.
- **Replay mode**: a configuration where simulation is structured to be reproducible.
- **Wedge**: a narrow, demonstrable use case used to prove value.
- **Performance Runtime Proof**: the V0 product proof for D-Engine: stable
  runtime loop, frame-time measurement, minimal rendering, explicit frame memory
  budget, a prototype target of hundreds of simple visible/simulated entities,
  no hidden hot-path allocations, no blocking gameplay loads, no late
  shader/pipeline creation, and the first
  simulation/presentation boundary.
- **Determinism foundation**: internal technical discipline used for fixed ticks,
  replay/debug, reproducible profiling, state hashing, regression tests,
  headless validation, and simulation/presentation separation.
- **Commercial path**: the route by which D-Engine can plausibly make money:
  prove a specialized runtime and vertical slice, package useful tooling and
  integration pieces, then monetize licenses, support, or advanced tools.
- **AI-readable architecture**: project structure, docs, contracts, naming,
  tests, and metadata designed so human developers and AI assistants can reason
  about the engine with low ambiguity.
- **Vertical slice**: a small but complete demo proving a claim end-to-end.

-------------------------------------------------------------------------------

## Table of contents

0. [Why D-Engine exists (product charter)](#0-why-d-engine-exists-product-charter)
1. [The product wedge: Performance Runtime first, mass-action proof next](#1-the-product-wedge-performance-runtime-first-mass-action-proof-next)
2. [What D-Engine does NOT promise (explicit non-goals)](#2-what-d-engine-does-not-promise-explicit-non-goals)
3. [Guiding principles (the "dream engine" rules)](#3-guiding-principles-the-dream-engine-rules)
4. [Architecture model](#4-architecture-model)
5. [Repository layout and layering](#5-repository-layout-and-layering)
6. [Contracts-first rules](#6-contracts-first-rules)
7. [Policy matrix (map of all rules)](#7-policy-matrix-map-of-all-rules)
8. [Core language policy (no exceptions, no RTTI, STL constraints)](#8-core-language-policy-no-exceptions-no-rtti-stl-constraints)
9. [Header-first strategy (fast build, thin facades)](#9-header-first-strategy-fast-build-thin-facades)
10. [Determinism policy](#10-determinism-policy)
11. [Threading rules (Replay determinism compatible)](#11-threading-rules-replay-determinism-compatible)
12. [Time policy (SimulationClock vs RealClock)](#12-time-policy-simulationclock-vs-realclock)
13. [Memory policy (defaults, precedence, invariants)](#13-memory-policy-defaults-precedence-invariants)
14. [ABI and interop policy (stable C ABI for modules)](#14-abi-and-interop-policy-stable-c-abi-for-modules)
15. [ABI review checklist](#15-abi-review-checklist)
16. [Benchmark protocol](#16-benchmark-protocol)
17. [Roadmap (Performance Runtime Proof + Mass Action Vertical Slice)](#17-roadmap-performance-runtime-proof--mass-action-vertical-slice)
18. [Implementation snapshot (code-backed reality)](#18-implementation-snapshot-code-backed-reality)
19. [Contribution workflow and review checklist](#19-contribution-workflow-and-review-checklist)
20. [Appendix: historical snapshots and where to look next](#20-appendix-historical-snapshots-and-where-to-look-next)

-------------------------------------------------------------------------------

## 0. Why D-Engine exists (product charter)

D-Engine exists because some programmers want an engine that feels controllable,
understandable, replaceable, and honest about cost.

The project is not only a technical dream. It also has a commercial goal:
D-Engine should eventually be able to generate revenue. This must be stated
explicitly because it changes the strategy.

The commercial strategy is NOT:

- "build a full Unreal/Unity competitor first, then hope people pay for it"
- "add AI and call it a product"
- "copy every major engine feature"
- "win by being bigger"

The commercial strategy is:

1) Build a narrow technical core that is genuinely differentiated.
2) Prove it with reproducible demos and benchmarks.
3) Package the useful runtime/tooling pieces without forcing a heavy ecosystem.
4) Add integrations and tooling that save developers time or reduce risk.
5) Monetize licenses, advanced tooling, support, consulting, or hosted services.

D-Engine is a lightweight performance-first game engine for mass-action solo
games, with explicit costs, stable frame pacing, C++-first architecture, and
AI-friendly tooling. It is built around these promises:

1) **Contracts-first modularity**: every subsystem starts as a backend-agnostic
   contract with explicit ownership, error behavior, determinism notes, and a
   visible cost model.
2) **Stable runtime behavior**: the engine should avoid engine-caused
   structural stutter through explicit budgets, preload discipline, no hidden
   allocations, no blocking loads in gameplay, and controlled GPU
   pipeline/shader preparation.
3) **Determinism and auditability as foundations**: simulation should support
   fixed ticks, replay/debug, reproducible profiling, state hashing, regression
   tests, headless validation, and simulation/presentation separation.
4) **AI-readable architecture**: the engine should be structured so humans and
   AI assistants can understand, modify, and extend it without guessing hidden
   rules.
5) **Header-first clarity**: the public surface is readable and self-contained.
   "What does this do and what does it cost?" should be answerable by reading a
   header.
6) **Performance by design, not by luck**: no hidden allocations on hot paths,
   explicit data layouts, and benchmarks treated as first-class tests.
7) **Freedom without magic**: D-Engine should give programmers control instead of
   forcing them through opaque editor-driven systems or implicit engine behavior.

Platform scope (current): **Windows-only**.

This handbook exists to prevent "wishful architecture" that feels inspiring but
cannot ship. When in doubt, prefer the smallest demonstrable proof over the
largest theoretical engine design.

### 0.1 The emotional promise

The engine should feel good to use because it is:

- understandable,
- explicit,
- replaceable,
- predictable,
- inspectable,
- and honest about trade-offs.

This emotional promise must be translated into technical rules:

- small contracts instead of giant opaque systems,
- Null backends before real backends,
- visible allocation behavior,
- fixed-step simulation where determinism matters,
- replay and state hashes for debugging,
- strong documentation at module boundaries,
- and no hidden "engine magic" in the Core.

### 0.2 The market reality

A solo or very small team should not try to monetize D-Engine first as a full
general-purpose game engine. That is one of the hardest possible routes.

The more realistic path is to create a specialized product from D-Engine:

- a lightweight performance runtime for action games,
- a mass-action solo vertical slice,
- a headless gameplay/runtime validation harness,
- replay/debug/profiling tools built on deterministic foundations,
- a benchmark framework for crowd and frame-pacing scenarios,
- or optional integrations for existing engines.

The engine can still grow into a broader engine later. But the first credible
artifact should be specialized, visual, measurable, and useful before D-Engine
has a full editor or asset pipeline.

-------------------------------------------------------------------------------

## 1. The product wedge: Performance Runtime first, mass-action proof next

D-Engine does not need to "beat Unreal/Unity at everything" to be valuable.
The strategy is to win on a narrow axis: a lightweight, programmer-first runtime
for solo mass-action games where cost, frame pacing, and code readability are
explicit instead of hidden behind a large ecosystem.

### 1.1 Primary wedge: Performance Runtime Proof

The first product-shaped proof is the **D-Engine Performance Runtime Proof**.
It is not a full game engine yet. It is the smallest visual/runtime proof that
D-Engine can run a stable loop, render something useful, simulate many simple
entities, and expose costs clearly.

Minimum V0 proof:

- stable runtime loop,
- frame-time measurement,
- minimal rendering path,
- explicit frame memory budget,
- prototype target: hundreds of simple visible/simulated entities,
- no hidden allocations in hot paths,
- no blocking load during gameplay,
- no late shader/pipeline creation during gameplay,
- first simulation/presentation boundary.

V0 must not introduce:

- full ECS,
- full editor,
- full asset pipeline,
- advanced animation system,
- advanced physics,
- networking,
- rollback,
- destruction,
- advanced render graph,
- GPU-driven renderer as a requirement.

### 1.2 Target genre: mass-action solo games

D-Engine is aimed first at solo action games with many simple visible and
simulated units, such as Dynasty Warriors / Hyrule Warriors style scenes.

Entity-count goals are planning targets, not achieved guarantees:

- Prototype target: hundreds of simple visible/simulated entities.
- V1 target: 1k-2k simple visible/simulated entities, subject to a documented
  benchmark definition.
- Future R&D: 5k+ entities and more advanced animation/rendering paths.

These targets are useful only when tied to a benchmark definition: hardware,
scene rules, update cost per entity, visibility rules, animation/rendering path,
frame-time budget, memory budget, and instrumentation method.

### 1.3 Determinism as a foundation, not the product pitch

Determinism remains important, but it is not the main identity of D-Engine.
It is an internal technical foundation for:

- fixed tick simulation,
- replay/debug,
- reproducible profiling,
- state hashing,
- regression tests,
- headless validation,
- simulation/presentation separation.

The determinism policies in Sections 10-12 still matter. They protect the
runtime from hard-to-reproduce bugs and make performance work more trustworthy.
They should not drive V0/V1 toward rollback replication, true multiplayer, or a
network-first architecture.

### 1.4 Structural stutter policy

D-Engine should avoid engine-caused structural stutter through explicit budgets,
preload discipline, no hidden allocations, no blocking loads in gameplay, and
controlled GPU pipeline/shader preparation.

This is not an absolute "zero stutter" promise. Operating systems, drivers,
hardware, content choices, and project code can still cause spikes. The engine's
job is to make its own costs visible and controllable.

### 1.5 Rendering direction

The rendering path should be modern, controllable, and measurable, starting
minimal, with explicit shader/pipeline preparation and frame instrumentation.

Near-term rendering is not a promise of an AAA renderer. GPU-driven rendering,
virtual geometry, advanced GI, complex material systems, and large render graphs
belong in future R&D until the basic runtime proof is stable.

### 1.6 Workbench, not full Unreal-like editor

The initial tool should be a **D-Engine Workbench**, not a full editor.

Initial Workbench goals:

- viewport,
- play/pause/step,
- frame profiler,
- debug overlays,
- entity/system inspection,
- simple presets,
- AI-readable diagnostics.

Initial Workbench non-goals:

- universal undo/redo,
- node material editor,
- full animation editor,
- marketplace,
- visual scripting ecosystem,
- Unreal-like editor scope.

### 1.7 Why this wedge can plausibly differentiate

General-purpose engines pay overhead for:

- broad feature sets,
- editor-first pipelines,
- dynamic reflection/serialization,
- flexible but expensive entity models,
- large runtime surfaces,
- and multi-purpose scheduling and tooling.

D-Engine can choose to be:

- narrow in scope at first,
- explicit about data, ownership, and cost,
- strict about hot-path allocation behavior,
- designed for replay/debug/profiling from day one,
- C++-first and friendly to real programming languages,
- readable by humans and AI assistants,
- optimized for mass-action solo scenarios before generality.

This does not guarantee commercial success. It makes a measurable, explainable,
and marketable win plausible.
-------------------------------------------------------------------------------

## 2. What D-Engine does NOT promise (explicit non-goals)

These non-goals are part of the charter. They reduce doubt and prevent the
roadmap from drifting into impossibility.

### 2.1 Not a full Unreal/Unity replacement

D-Engine aims to be a serious alternative for some teams, some genres, and some
technical problems. It is not designed to cover the full Unreal/Unity surface
area.

D-Engine is especially NOT trying to compete first on:

- virtual production,
- cinema,
- archviz,
- photoreal character pipelines,
- full AAA editor tooling,
- asset marketplaces,
- or a complete beginner-friendly visual workflow.

### 2.2 Not "Unreal Engine 2.0" as a clone

The phrase "Unreal Engine 2.0" can be useful emotionally, but it must not become
a design trap.

The correct interpretation is:

- D-Engine wants to fix some frustrations programmers have with large engines.
- D-Engine wants to be lighter, more controllable, more modular, more performance-explicit, and more readable.
- D-Engine does not try to reproduce every Unreal feature.

D-Engine should be a counter-position, not a clone.

### 2.3 Not "AI native" as a vague product

AI is important, but "AI native" is too vague to be a product strategy.

D-Engine should not compete first on:

- generic chatbots inside the editor,
- asset generation,
- NPC personality platforms,
- or model hosting.

Instead, D-Engine should be **AI-readable by construction**:

- small contracts,
- stable naming,
- explicit docs,
- predictable folder layout,
- testable examples,
- deterministic repro cases,
- and prompts/guides that help AI assistants make safe changes.

AI can later become a first-class tool layer, but the Core must remain useful
without AI.

### 2.4 Not instantly studio-ready

Large studios choose engines based on:

- shipping track record,
- tooling maturity,
- long-term support guarantees,
- stability of API/ABI,
- debug/profiling pipelines,
- hiring and onboarding cost.

D-Engine can become attractive over time, but "studio-ready" is earned through
working products, demos, documentation, tests, and shipped projects.

### 2.5 Not designer-friendly by magic

D-Engine is intentionally programmer-first.

Designer friendliness can be added later through:

- editor tooling,
- safe scripting,
- content pipelines,
- visual inspection tools,
- and templates.

It is not a V0/V1 requirement.

### 2.6 Not bitwise identical simulation across all machines by default

Replay determinism is defined in this handbook, but "bitwise identical across
different hardware, OS versions, and compilers" is out of scope by default.

Stronger determinism can become an experimental mode later.

### 2.7 Not network-first, destruction-first, or physics-first

The main roadmap does not start with:

- true multiplayer,
- rollback replication,
- real-time destruction,
- general advanced physics.

These topics may remain future R&D, but they must not drive V0 or V1 before the
runtime and mass-action simulation foundation is proven.
-------------------------------------------------------------------------------

## 3. Guiding principles (the "dream engine" rules)

These are the non-negotiables that shape every subsystem.

### 3.1 Contracts first, backends second

- Start every subsystem by writing the contract.
- The contract must be readable, stable, and explicit.
- Then implement:
  - a Null backend,
  - a System/orchestrator layer,
  - and only then a real platform backend.

A contract is not just an interface. It is a promise about:

- inputs,
- outputs,
- ownership,
- allocation,
- errors,
- determinism,
- threading,
- lifetime,
- and cost.

### 3.2 Modularity by replacement, not by wishful abstraction

The engine should allow a subsystem to be replaced if the contract is respected.

Examples:

- Renderer can be Null, DX12, Vulkan, or external.
- Audio can be Null or real backend.
- Physics can be simple, custom, or third-party when the roadmap justifies it.
- AI can be local, scripted, or external service-backed.
- Netcode can stay absent for a long time; multiplayer is future R&D, not a V0/V1 driver.

But replacement is only valid when the contract defines enough behavior to make
the swap safe.

### 3.3 No hidden allocations and visible costs

- Public APIs must document allocation behavior.
- Hot paths must avoid hidden allocations.
- Prefer caller-provided buffers or explicit arenas.
- If an option costs CPU, memory, bandwidth, or determinism, document it.

### 3.4 Determinism as an internal foundation

- Replay mode exists to make bugs reproducible.
- Deterministic structure supports replay/debug, reproducible profiling, state
  hashing, regression tests, headless validation, and simulation/presentation
  separation.
- Stable ordering rules are mandatory when results depend on order.
- Multithreading is allowed only with deterministic merge rules.
- Simulation must not depend on renderer, audio, OS timing, or pointer addresses.

### 3.5 Header-first, self-contained public surface

- Contracts are in headers.
- Every public header compiles in isolation.
- Heavy templates stay in `detail/` or implementation files.
- The public surface should be readable by humans and AI assistants.

### 3.6 Minimal magic, maximum clarity

- Avoid opaque macros.
- Prefer explicit types, explicit ownership, explicit error returns.
- Teach through code: Purpose/Contract/Notes are expected.
- Do not hide lifecycle, allocation, or global state behind convenience APIs.

### 3.7 AI-readable architecture

D-Engine should be built so that AI assistants can help without destroying the
architecture.

Rules:

- Keep contracts small and explicit.
- Keep file responsibilities narrow.
- Keep naming stable.
- Put invariants in headers and tests.
- Prefer mechanical patterns that can be repeated safely.
- Provide examples and smoke tests for every subsystem.
- Document why a rule exists, not only what the rule is.
- Do not rely on undocumented project lore.

This is not only for AI. It also helps future maintainers and contributors.

### 3.8 Commercial realism

A feature is more valuable if it can eventually support at least one of these:

- saves development time,
- reduces production risk,
- improves debugging,
- improves replay/debug/profiling reliability,
- improves performance predictability,
- makes integration easier,
- or helps a team ship.

Not every feature must be commercial. But the roadmap must keep the future
product path visible.

-------------------------------------------------------------------------------

## 4. Architecture model

The engine is organized around five conceptual layers.

1) **Contract layer** (source-level, C++):
   - backend-agnostic types and functions,
   - stable shape for in-repo backends,
   - explicit ownership, cost, and determinism notes.

2) **System layer** (C++):
   - orchestrates initialization, lifetime, validation, and dispatch,
   - owns policy decisions such as Replay mode, error handling, and threading
     mode.

3) **Backend layer**:
   - Null backend,
   - platform backend,
   - external backend,
   - optional loadable module via C ABI.

4) **Tooling layer**:
   - tests,
   - benches,
   - replay tools,
   - desync tools,
   - diagnostics,
   - code generation,
   - editor or CLI tools.

5) **Integration layer**:
   - optional wrappers for existing engines,
   - optional language bindings,
   - optional services,
   - product packaging.

This separation keeps the Core understandable and makes evolution safer.

### 4.1 Product-shaped architecture

The architecture should support two futures at the same time:

- D-Engine as a standalone engine.
- D-Engine Core as a reusable SDK embedded in another engine or tool.

This means the Core must not assume:

- a specific renderer,
- a specific editor,
- a specific asset pipeline,
- a specific scripting language,
- or a specific networking model.

### 4.2 Contract / Null backend / System pattern

Every serious subsystem should follow this sequence:

1) Contract first.
2) Null backend second.
3) System/orchestrator third.
4) Smoke tests fourth.
5) Real backend fifth.
6) Bench/replay tests when the subsystem can affect performance or determinism.

The Null backend is not a placeholder. It is the deterministic reference and the
simplest way to test lifecycle, API shape, and tooling.

### 4.3 Static and dynamic replacement

D-Engine supports two replacement styles:

- **Static replacement**: compile-time C++ backend selection, concepts, CRTP, or
  direct system wiring.
- **Dynamic replacement**: C ABI module boundary with function tables and explicit
  lifetime.

Default preference:

- static for hot paths and internal engine code,
- dynamic for plugins, external modules, and language interop.

-------------------------------------------------------------------------------

## 5. Repository layout and layering

High-level map:

- `Source/Core/Contracts/` : subsystem contracts (public API)
- `Source/Core/<Subsystem>/` : system + null backend
- `Source/Core/Abi/` : stable C ABI headers
- `Source/Core/Interop/` : C++ wrappers around ABI
- `Source/Modules/` : optional modules/backends
- `tests/` : header self-containment + smoke tests + bench runner
- `Docs/` : thin pointers and historical snapshots

Core rule: **Contracts live in `Source/Core/Contracts/`**.

### 5.1 Layering rules

The Core must stay usable without:

- editor,
- renderer,
- audio,
- networking,
- scripting,
- third-party services,
- or AI tools.

This keeps the Core embeddable and testable.

### 5.2 Product docs vs historical docs

This handbook is the canonical source for:

- vision,
- policies,
- roadmap,
- non-goals,
- and review rules.

Other docs may explain a subsystem, but they must not redefine global policy.
Historical docs should either point here or clearly mark themselves as stale.

-------------------------------------------------------------------------------

## 6. Contracts-first rules

Every contract header must contain a file header block like:

```cpp
// ============================================================================
// D-Engine - <Module>/<Path>/<File>.hpp
// ----------------------------------------------------------------------------
// Purpose : <big-picture intent>
// Contract: <inputs/outputs/ownership; thread-safety; noexcept; allocations;
//           determinism; compile-time/runtime guarantees>
// Notes   : <rationale; pitfalls; alternatives; references; cost model>
// ============================================================================
```

Contract requirements (minimum):

- **Ownership**: who owns what, who frees what.
- **Error model**: status codes, no exceptions.
- **Thread-safety**: what is safe, what is not.
- **Determinism notes**: what is stable in Replay mode.
- **Allocation model**: explicit call-outs for any allocation.
- **Ordering guarantees**: if ordering affects results, define it.
- **Cost model**: CPU, memory, bandwidth, sync, or compile-time costs.
- **AI modification notes**: what must not be changed casually.

### 6.1 Contract quality checklist

A contract is not ready if a reader cannot answer:

- What are the inputs and outputs?
- Who owns memory?
- Who frees memory?
- Can it allocate?
- Can it fail?
- What status is returned on failure?
- Is it usable in Replay mode?
- Does call order matter?
- Is it thread-safe?
- What is the expected hot path?
- What is intentionally not supported?

### 6.2 Backend quality checklist

A backend is not ready if it lacks:

- a Null or reference equivalent,
- lifecycle tests,
- error path tests,
- allocation documentation,
- and integration notes.

### 6.3 AI-safe modification notes

For important contracts, include notes that help AI-assisted tools preserve
architecture:

- invariants that must remain true,
- forbidden shortcuts,
- expected extension points,
- tests that must be updated when behavior changes,
- and examples of valid/invalid backend behavior.

-------------------------------------------------------------------------------

## 7. Policy matrix (map of all rules)

This is the engine's policy map. It is repeated here so there is one place to
read everything.

| Policy | Scope | Requirement (one-liner) | Enforcement |
| --- | --- | --- | --- |
| Core language policy | Core C++ usage | No exceptions/RTTI in Core; allocator-aware STL only; explicit status-based APIs | Build flags + lint + review |
| Header-first strategy | Public headers/build hygiene | Contracts in self-contained headers; heavy templates stay out of the public inclusion cone | Header self-contain tests + review |
| Determinism policy | Simulation determinism | Replay mode uses deterministic time/RNG and stable ordering; no nondeterministic sources in simulation paths | Replay tests + review |
| Threading rules | Parallel simulation work | Jobs write to private lanes and merge deterministically; forbid timing/order-dependent patterns in Replay | Replay tests + review |
| Time policy | Time sources/ticks | Simulation uses fixed-step SimulationClock; RealClock only for rendering/tools; command buffers per tick | Design review + tests |
| Memory policy | Allocators/defaults | No hidden allocs in hot paths; precedence rules (API -> env -> macros); stable invariants | Smokes + benches + review |
| ABI and interop policy | Cross-language boundary | Stable C ABI only, function tables + POD; explicit ownership; no unwind; versioned v1+ | ABI smoke tests + review |
| ABI review checklist | ABI change gate | Any ABI change must pass checklist items A-G | Review gate |
| Benchmark protocol | Perf regression detection | Repro-stable bench execution + JSON outputs + CI comparisons | Bench CI + review |

-------------------------------------------------------------------------------

## 8. Core language policy (no exceptions, no RTTI, STL constraints)

Goal: deterministic, auditable, portable C++23/26 with zero hidden costs.

### 8.1 Exceptions

Policy:

- Forbidden in `Source/Core/**`: no `throw`, no `try/catch`.
- Allowed only at interop boundaries (separate module) to catch and translate
  third-party exceptions into explicit status for the Core. Exceptions must
  never cross into Core code.
- Global `operator new/new[]` in Core are fatal on OOM (call `std::terminate`).
  Nothrow forms return `nullptr`. Core does not emit `std::bad_alloc`.

Build flags (Core targets):

- MSVC: `/EHs-` (no C++ EH), keep SEH as needed; do not use `/EHsc` in Core.
- Clang/GCC: `-fno-exceptions`.

Pattern:

```cpp
// Core API (status-based)
struct [[nodiscard]] Status
{
    bool ok;
    const char* msg; // optional, static or caller-managed
};

[[nodiscard]] inline Status LoadFoo(BufferView src, Foo& out) noexcept;
```

### 8.2 RTTI

Policy:

- Forbidden in Core: no `dynamic_cast`, no `typeid`.

Alternatives:

- Static polymorphism: concepts/CRTP/templates.
- Tiny dynamic facades: explicit V-tables (structs of function pointers).

Build flags (Core targets):

- MSVC: `/GR-`
- Clang/GCC: `-fno-rtti`

### 8.3 STL usage

Allowed with constraints:

- Public headers prefer views and POD (`std::span`, pointers+sizes, simple
  structs). Avoid exposing owning standard containers in public ABI.
- Internal implementation can use a curated subset.

Curated subset (typical):

- Fundamentals: `<array> <span> <bit> <type_traits> <limits> <utility> <tuple>
  <optional> <variant> <string_view>`
- Containers if needed and wired to the engine allocator via an adapter:
  `<vector> <deque> <string> <unordered_map> <unordered_set>`
- Avoid heavy subsystems unless justified: no `<regex>`, `<filesystem>`,
  `<iostream>`, `<locale>`, `<future>`, `<thread>` in Core by default.

Rules:

- No hidden allocations on hot paths.
- Do not introduce public API that implicitly requires exceptions/RTTI.

### 8.4 Namespaces and globals

- Everything lives under `namespace dng { ... }`.
- No anonymous namespaces in public headers.
- No mutable global state in headers.

### 8.5 Assertions and logging

- Programmer errors: `DNG_ASSERT(cond)`.
- Recoverable conditions: `DNG_CHECK(cond)` + return status.
- Heavy logging guarded by `Logger::IsEnabled("Category")`.

### 8.6 Policy lint gates (what CI enforces today)

The repository includes a lightweight policy linter (`tools/policy_lint.py`).
It currently scans `Source/Core/**` (and optionally `Source/Modules/**`) and
enforces these rules:

- Forbidden exception/RTTI tokens in Core: `throw`, `try`, `catch`,
  `dynamic_cast`, `typeid`.
- Raw `new`/`delete` expressions are forbidden in Core (placement-new is allowed).
- "Heavy" includes are forbidden unless explicitly allowlisted:
  - `<regex>`, `<filesystem>`, `<iostream>`, `<locale>`
- Code files must be **ASCII-only bytes** (no UTF-8 punctuation, no BOM).
- The linter also flags:
  - `using namespace` in Core code
  - `std::shared_ptr` / `std::weak_ptr` (discouraged)
  - raw `assert(...)` usage (prefer `DNG_ASSERT` / `DNG_CHECK`)
  - CRT alloc calls (`malloc/free/realloc/calloc`) outside blessed files

Blessed exceptions (narrow, documented):

- `Source/Core/Memory/GlobalNewDelete.cpp` may call `malloc/free` to avoid
  recursion when implementing global new/delete.

### 8.7 Suggested build profiles

- `core_debug`: `-O0`, asserts ON, logs ON, no exceptions/RTTI
- `core_release`: `-O3`, asserts OFF (or light), logs minimal, no exceptions/RTTI
- `interop_exceptions` (optional): isolated target with exceptions ON to wrap
  third-party libs; must translate to status before returning to Core

-------------------------------------------------------------------------------

## 9. Header-first strategy (fast build, thin facades)

Objective: contracts in self-contained headers while confining heavy
implementation details outside the public inclusion cone.

### 9.1 The "thin facade" pattern

- `Public.hpp`: declares only the contract (PODs, handles, spans, small inline).
- `detail/*.hpp`: heavy templates and implementation details, never included by
  other modules, only by the module's own `.cpp`.
- `detail/*.inl` (optional): inline chunks included from the module `.cpp` or a
  private TU, never from public headers.

### 9.2 Explicit instantiation

For templates with a finite set of combinations, use `extern template` to avoid
re-instantiation.

```cpp
namespace dng
{
    template<class T>
    void ProcessPodArray(Span<const T> in, Span<T> out) noexcept;

    // Prevent instantiation in consumer TUs
    extern template void ProcessPodArray<float>(Span<const float>, Span<float>) noexcept;
}
```

Implementation TU:

```cpp
#include "Public.hpp"
#include "detail/HeavyAlgo.hpp" // Heavy templates live here

namespace dng
{
    // Explicit instantiation: compiled once, linked everywhere
    template void ProcessPodArray<float>(Span<const float>, Span<float>) noexcept;
}
```

### 9.3 Build hygiene

- Self-contained headers: compile-only tests in `tests/SelfContain/`.
- IWYU: no transitive includes.
- PCH: lightweight, platform types and logging macros only.

### 9.4 Template vs v-table policy

- Internal templates in `detail/` for hot paths.
- Small public v-tables to stabilize headers and limit recompilation.
- ABI surface: prefer C ABI tables.

-------------------------------------------------------------------------------

## 10. Determinism policy

Purpose: define what determinism means in D-Engine and the rules required for
Replay-mode reproducibility.

### 10.1 Determinism levels

- Off: performance-first, no guarantees.
- Replay (default for debug/tests): same inputs + same build + same machine =>
  same simulation outputs.
- Strict (experimental): stronger reproducibility via extra restrictions.

### 10.2 Core guarantees (Replay)

In Replay mode:

1) Simulation time is derived only from SimulationClock.
2) RNG is explicit and deterministically seeded.
3) Results do not depend on OS time, thread timing, pointer addresses, unordered
   iteration, or nondeterministic job completion order.
4) Parallel simulation work follows the Threading Rules (private lanes +
   deterministic merge).

### 10.3 Stable ordering rules

If order affects results, it must be stable:

- iterate arrays/vectors with stable order,
- sort keys/handles/IDs before applying effects,
- merge per-entity/per-chunk buffers in ascending ID order.

Do not rely on hash container iteration order.

### 10.4 Verification

Minimum recommended test:

- run N simulation ticks,
- feed a deterministic CommandBuffer per tick,
- compute a stable hash of simulation state every M ticks,
- compare against a baseline.

### 10.5 Subsystem contract requirements (mandatory fields)

Every subsystem contract MUST explicitly declare:

- `SupportsReplayDeterminism`: yes/no
- `SupportsStrictDeterminism`: yes/no
- `DeterminismNotes`: known nondeterminism sources and mitigations
- `ThreadSafetyNotes`: what the caller must guarantee

Examples (conceptual):

- Audio: Replay determinism may guarantee event timeline stability, not
  sample-bitwise identical mixing.
- Renderer: visuals may be nondeterministic; renderer must not affect simulation
  state in Replay mode.
- IO/Streaming: must not feed nondeterministic data into simulation without
  recording.

-------------------------------------------------------------------------------

## 11. Threading rules (Replay determinism compatible)

Core principle:

In Replay mode, parallelism must be structured so the result does not depend on
execution timing and final effects are merged in deterministic order.

### 11.1 Allowed patterns

Pattern A: write to your own lane + deterministic merge

- each job writes to a private buffer (per-job/per-entity/per-chunk)
- merge applies results in stable order (ascending IDs)

Pattern B: stable reduction trees

- fixed partitioning and stable pairings
- beware float non-associativity

Pattern C: truly order-independent operations (e.g., integer bitset OR)

### 11.2 Forbidden patterns (Replay)

- multiple jobs writing directly to shared simulation state without deterministic
  ordering
- "who finishes first" logic
- parallel float reductions without stable ordering
- relying on thread ids, OS scheduling, address ordering, unordered iteration

### 11.3 Phase structure (recommended)

Per tick:

1) read-only gather (parallel OK)
2) compute phase writing private outputs (parallel OK)
3) deterministic merge/apply (single-thread default in Replay)
4) post-tick validation

### 11.4 Ownership and mutation rules

Simulation state is owned by systems or phases. Mutations must be controlled.

Rules:

1) Avoid shared mutable state between jobs.
2) If multiple jobs contribute to the same logical output, use a deterministic merge.
3) Do not use atomics as "gameplay logic ordering" in Replay mode.

### 11.5 Container and iteration rules

If iteration order affects simulation results:

- DO:
  - use stable containers (arrays/vectors)
  - sort key lists before applying effects
  - keep stable ID assignment and stable ordering

- DO NOT:
  - iterate directly over hash maps/sets and apply effects in that order
  - iterate over pointer-based containers with nondeterministic ordering

If you need a map in simulation code:

- prefer an ordered map or a sorted view of keys
- or keep hash maps for lookup only, and separately maintain a stable key list

### 11.6 Scheduling rules (Replay)

In Replay mode:

- Job submission order must be stable.
- Partitioning must be stable (fixed chunk sizes or deterministic chunking rules).
- No auto-tuning that changes partitioning without being recorded.

Default recommendation:

- Replay simulation runs single-thread.
- Parallelism in Replay is only enabled when the engine provides a proven
  deterministic scheduler and merge framework.

### 11.7 Diagnostics

When possible, provide debug checks:

- detect direct shared-state writes from jobs in Replay mode
- assert stable ordering assumptions in merges
- optional tracing that records merge order for debugging

### 11.8 Rationale

These rules prevent two major classes of bugs:

1) Data races and nondeterministic ordering causing hard-to-repro issues.
2) Floating-point and ordering effects causing Replay drift across runs.

-------------------------------------------------------------------------------

## 12. Time policy (SimulationClock vs RealClock)

Two time sources:

### 12.1 SimulationClock (deterministic)

- used by simulation logic
- advances in fixed steps
- Replay mode: only allowed time source for simulation

Properties:

- TickIndex: monotonic integer tick counter
- FixedDeltaSeconds: constant step size (default 1/60)
- SimTimeSeconds: derived = TickIndex * FixedDeltaSeconds

### 12.2 RealClock (nondeterministic)

- used by tools, UI, profiling display, wall-clock timers
- derived from OS time, not deterministic
- must not drive simulation in Replay

### 12.3 Fixed-step simulation loop

- accumulator pattern
- SimulationStep depends only on SimulationClock + recorded inputs + explicit RNG
- rendering interpolates between previous/current simulation state

Timers/cooldowns should prefer ticks (EndTick = CurrentTick + DurationTicks).

### 12.4 Default fixed step

Recommended engine default:

- FixedDeltaSeconds = 1/60

Project-level configuration may choose 1/120 for high-demand action titles.
Engine policy: fixed-step is configurable; the existence of fixed-step is not
optional.

### 12.5 Input sampling policy (repro friendly)

For realtime action:

- Sample raw input as late as possible before each simulation tick.
- Convert raw input into a deterministic CommandBuffer for that tick.
- Simulation consumes CommandBuffer only.

In Replay mode:

- CommandBuffers are recorded or generated deterministically.
- Raw OS events are not used as a direct simulation input source.

### 12.6 Timers and cooldowns

Timers in simulation should be expressed in:

- ticks (preferred), or
- fixed-step time derived from ticks

Avoid:

- comparing against RealClock time
- fractional time accumulation that depends on variable dt

Recommended:

- store "end tick" for cooldowns: EndTick = CurrentTick + DurationTicks
- compute remaining time from tick difference if needed for UI

### 12.7 Editor and tools

The editor may use RealClock for UI and interaction.
When the editor drives simulation:

- it should advance SimulationClock deterministically (fixed-step)
- it should not inject RealClock into simulation decisions

### 12.8 Logging and profiling

- Profiling timestamps can use RealClock.
- Simulation logs should tag events with TickIndex for reproducibility.
- Avoid mixing wall time into simulation event ordering.

-------------------------------------------------------------------------------

## 13. Memory policy (defaults, precedence, invariants)

Purpose: production defaults for memory subsystem knobs and how runtime
precedence works for effective values.

Contract:

- Applies to Release | x64 unless overridden.
- Effective values are determined at startup by: API -> environment -> macros.
- Changes are logged once at `MemorySystem` initialization.

### 13.1 At a glance

- Effective defaults (Release | x64): tracking sampling=1, tracking shards=8,
  SmallObject batch=64
- Determinism-first: no hidden costs

### 13.2 Choosing the right allocator

| Usage pattern | Recommended allocator(s) | Rationale |
| --- | --- | --- |
| Temporary, transient work (default) | `SmallObjectAllocator` + `FrameScope` | Hot-path bump-style flow; `FrameScope` guarantees rewind at scope exit. |
| Persistent systems | `DefaultAllocator` or `PoolAllocator` | General-purpose fallback or fixed pools with predictable reuse. |
| High-safety diagnostics | `GuardAllocator`, `TrackingAllocator` | Higher cost but maximum visibility. |
| High alignment / large payloads | parent allocator | `SmallObjectAllocator` caps natural alignment; bypass for >= 32-byte alignment. |

### 13.3 Effective defaults (Release)

- Tracking sampling: 1 (`DNG_MEM_TRACKING_SAMPLING_RATE`)
- Tracking shards: 8 (`DNG_MEM_TRACKING_SHARDS`)
- SmallObject batch: 64 (`DNG_SOALLOC_BATCH`)

### 13.4 Precedence and observability

Resolution order:

1) API override via `dng::core::MemoryConfig` passed to `MemorySystem::Init()`
2) Environment variables at process start:
   - `DNG_MEM_TRACKING_SAMPLING_RATE`
   - `DNG_MEM_TRACKING_SHARDS`
   - `DNG_SOALLOC_BATCH`
3) Compile-time macros (see `Source/Core/Memory/MemoryConfig.hpp`)

MemorySystem logs the final effective values and their source once at init.

### 13.5 Constraints and clamping

- sampling >= 1; values > 1 currently clamp to 1
- shards must be power-of-two; invalid values fall back to macro default
- batch clamped to `[1, DNG_SOA_TLS_MAG_CAPACITY]`

### 13.6 Notes and rationale (why these defaults exist)

- Sampling > 1 is planned for future work, but until the accounting model and
  reporting format can represent sampled tracking safely, the engine clamps to 1.
- Sharding is used to reduce contention in tracking structures and reduce cache
  line bouncing.
- SmallObjectAllocator batching is a throughput knob: higher batch reduces calls
  to parent allocator but increases per-thread retained memory.

Rules of thumb:

- If you see contention in tracking, increase shards.
- If you see too much retained memory (TLS magazines), reduce batch.
- For deterministic CI, prefer sampling=1.

### 13.7 Engine invariants (must hold)

- Every allocation has a matching free with the same size and alignment.
- Alignment helpers must be used consistently:
  - `NormalizeAlignment`
  - `AlignUp`
  - `IsPowerOfTwo`
- Allocators must document:
  - thread-safety
  - ownership and lifetime
  - whether they can return nullptr
  - OOM behavior

-------------------------------------------------------------------------------

## 14. ABI and interop policy (stable C ABI for modules)

Purpose:

- define a stable, language-agnostic plugin boundary
- keep Core in C++ while enabling modules/backends in other languages
- make interop boring, explicit, deterministic-friendly, reviewable

Hard rules:

- the only official cross-language boundary is a C ABI
- no exceptions/RTTI in Core; absolutely no unwinding across ABI
- no hidden allocations at ABI boundary; ownership is explicit
- ABI v1 is frozen; incompatible evolution uses v2/v3 names

### 14.1 Terminology

- Core: engine runtime in C++
- Contract: C++ backend-agnostic interface (source-level stable)
- ABI contract: stable binary boundary (C ABI)
- Host: engine side that loads modules
- Module: dynamically loaded library implementing subsystem backends

### 14.2 The one true ABI shape

- function table + context (vtable-in-C)
- status codes, not exceptions
- POD-only data

### 14.3 ABI type rules (review rules)

- fixed-width integer types
- no `bool` in ABI (use `uint8_t`)
- strings are (ptr + len)
- arrays are (ptr + count)
- handles are integers, not pointers
- struct layout is stable; no implicit packing

### 14.4 Ownership and allocation

- "who allocates frees"
- prefer caller-allocated output (two-call pattern)
- host allocator services: `alloc(size, align)` and `free(ptr, size, align)`
- avoid hidden allocation in hot paths

### 14.5 Versioning

- v1 is immutable once published
- breaks create new names (`*_v2`, `dngModuleGetApi_v2`)
- if using struct extension, append fields only and validate `struct_size`

-------------------------------------------------------------------------------

## 15. ABI review checklist

If any item fails, the change is rejected or redesigned.

### A. Interface shape

- [A1] Cross-language boundary is C ABI only
- [A2] Function table + context pattern
- [A3] Functions return `dng_status_t` + out-params
- [A4] Explicit thread-safety notes
- [A5] Callbacks are `noexcept` and documented as non-throwing

### B. Unwinding and safety

- [B1] No exceptions/panics can escape
- [B2] Exceptions are caught and converted to status
- [B3] Callbacks documented to never unwind

### C. Data and layout

- [C1] POD-only, fixed-width primitives
- [C2] Enums explicit size
- [C3] Bool as `uint8_t`
- [C4] Strings (ptr + len)
- [C5] Arrays (ptr + count)
- [C6] Handles are integers
- [C7] Alignment/packing documented
- [C8] `sizeof/alignof` invariants checked
- [C9] Extensible structs use `struct_size` and validate it
- [C10] Reserved/padding fields are append-only

### D. Ownership and allocation

- [D1] Ownership explicit
- [D2] Matching free path or host allocator usage
- [D3] Hot paths avoid hidden allocations
- [D4] Scratch buffers/arenas used where appropriate

### E. Versioning

- [E1] No modifications to released v1 structs/signatures
- [E2] Breaking change introduces v2 names
- [E3] Append-only extension validates `struct_size`
- [E4] ABI version exposed and checked at load time

### F. Determinism

- [F1] Nondeterminism sources documented
- [F2] Deterministic modes described in caps/flags
- [F3] Ordering guarantees spelled out

### G. Tests

- [G1] Header self-contained test for new headers
- [G2] Compile-time layout check where relevant
- [G3] Smoke test loads module and calls minimal sequence
- [G4] ABI headers covered by `extern "C"` compile-only TU

-------------------------------------------------------------------------------

## 16. Benchmark protocol

### 16.1 Purpose

- Document how BenchRunner is executed in local gates and CI.
- Keep performance comparisons reproducible enough for regression detection.
- Describe the JSON payload emitted by the current benchmark harness.

### 16.2 Execution model

BenchRunner (`tests/BenchRunner/BenchRunner_main.cpp`) runs a fixed suite and exposes:

- `--warmup N`
- `--target-rsd P`
- `--max-repeat M`
- `--repeat M` (alias for `--max-repeat`)
- `--iterations K`
- `--cpu-info`
- `--strict-stability`

For each scenario, the runner:

1. executes warmup runs,
2. measures repeated batches,
3. computes `ns/op`,
4. stops early when `RSD <= target-rsd` or when `max-repeat` is reached,
5. marks the scenario as `unstable` when target RSD is still not met.

### 16.3 Affinity and priority

The runner itself does not currently pin affinity or set process priority.

Stabilization is applied by the caller in gates/CI:

- `tools/run_all_gates.ps1` launches BenchRunner via:
  - `cmd /c start /wait /affinity 1 /high ...`
- `.github/workflows/bench-ci.yml` uses the same pattern.

### 16.4 Recommended invocation

- Core compare run:
  - `x64\Release\D-Engine-BenchRunner.exe --warmup 1 --target-rsd 3 --max-repeat 20 --cpu-info`
- Memory compare run:
  - `x64\Release\D-Engine-BenchRunner.exe --warmup 2 --target-rsd 8 --max-repeat 24 --cpu-info --memory-only --memory-matrix`

Related helpers:

- Local memory sweep helper:
  - `python tools/memory_bench_sweep.py --strict-stability --stabilize --compare-baseline`
- Baseline capture helper (safe default, no overwrite):
  - `powershell -ExecutionPolicy Bypass -File tools/bench_update_baseline.ps1 -Mode both`
- Baseline promotion helper (explicit overwrite):
  - `powershell -ExecutionPolicy Bypass -File tools/bench_update_baseline.ps1 -Mode both -Promote`

### 16.5 CI compare policy

- Core baseline:
  - `bench/baselines/bench-runner-release-windows-x64-msvc.baseline.json`
- Memory baseline:
  - `bench/baselines/bench-runner-memory-release-windows-x64-msvc.baseline.json`

Notes:

- Core compare suppresses unstable-only noise for `baseline_loop`.
- Memory compare uses an 8% threshold (tracking and non-tracking paths) and
  allows unstable statuses when the baseline is already unstable.
- Current memory noise watchlist (ignored in compare):
  - `small_object_alloc_free_16b`
  - `small_object_alloc_free_small`

Bench profile knobs can be tuned without script edits:

- `BENCH_AFFINITY_MASK`, `BENCH_NORMAL_PRIORITY`
- `BENCH_CORE_WARMUP`, `BENCH_CORE_TARGET_RSD`, `BENCH_CORE_MAX_REPEAT`
- `BENCH_MEMORY_WARMUP`, `BENCH_MEMORY_TARGET_RSD`, `BENCH_MEMORY_MAX_REPEAT`

### 16.6 Leak gate

Bench and smoke logs are scanned for hard leak markers:

- `=== MEMORY LEAKS DETECTED ===`
- `TOTAL LEAKS:`

Presence of either marker fails the gate.

### 16.7 JSON output (schema v2)

BenchRunner writes `artifacts/bench/bench-<epoch-seconds>.bench.json`:

```json
{
  "schemaVersion": 2,
  "benchmarks": [
    {
      "name": "baseline_loop",
      "value": 2.085922,
      "rsdPct": 5.424463,
      "bytesPerOp": 0.0,
      "allocsPerOp": 0.0,
      "status": "ok",
      "reason": "",
      "repeatsUsed": 4,
      "targetRsdPct": 3.0
    }
  ],
  "summary": {
    "okCount": 10,
    "skippedCount": 1,
    "unstableCount": 0,
    "errorCount": 0
  },
  "metadata": {
    "note": "BenchRunner v2",
    "strictStability": true,
    "schemaVersion": 2,
    "unit": "ns/op"
  }
}
```

Notes:

- `value` is measured `ns/op`.
- `bytesPerOp` and `allocsPerOp` are measured at runtime through `Core/Diagnostics/Bench.hpp`.
- `status` and `reason` make skipped/unavailable scenarios explicit.

-------------------------------------------------------------------------------

## 17. Roadmap (Performance Runtime Proof + Mass Action Vertical Slice)

The roadmap is split into four tracks:

- Track A: engine foundation (contracts, ABI, memory, runtime, determinism policies)
- Track B: V0 Performance Runtime Proof
- Track C: V1 Mass Action Vertical Slice
- Track D: D-Engine Workbench and AI-readable tooling

The roadmap must keep scope tight. V0 proves runtime behavior. V1 proves a
small mass-action slice. Networking, rollback replication, real-time destruction,
advanced physics, GPU-driven rendering, virtual geometry, advanced GI, complex
material systems, and Unreal-like editor scope stay in future R&D until the
runtime foundation justifies them.

### 17.1 Track A - Foundation

Phase A0 (done or mostly done): Contract SDK stabilization

- contracts and ABI shape established
- Null backends + systems + smoke coverage
- policy lint + header self-containment gates
- bench runner + baselines

Phase A1 (next): Runtime solidity

- runtime orchestration (init/shutdown) remains clean and failure-safe
- memory system continues to harden (tracking, OOM policy, reporting)
- frame memory budget model becomes explicit
- deterministic job mode remains available for replay/debug/profiling reliability
- ABI loader hardening and optional module packaging continue where useful
- repository entry points updated to reflect the performance-first direction

Phase A2: Platform-ready windowing and minimal renderer (Windows)

- Win32 windowing + swapchain + input path
- minimal rendering path sufficient for V0 visual proof
- GPU resource lifetime rules and frame submission contract
- explicit shader/pipeline preparation before gameplay
- renderer must not feed nondeterminism back into simulation

### 17.2 Track B - V0 Performance Runtime Proof

V0 proves that D-Engine can run a small visual runtime without obvious
engine-caused structural stutter.

Required proof points:

- stable runtime loop
- frame-time measurement
- minimal rendering path
- explicit frame memory budget
- prototype target: hundreds of simple visible/simulated entities
- no hidden allocations in hot paths
- no blocking load during gameplay
- no late shader/pipeline creation during gameplay
- first simulation/presentation boundary

Prototype entity-count target:

- hundreds of simple visible/simulated entities

This is a planning target, not a guarantee already achieved. It must be tied to
a benchmark definition before it becomes a release claim.

V0 exclusions:

- full ECS
- full editor
- full asset pipeline
- advanced animation system
- advanced physics
- networking
- rollback
- destruction
- advanced render graph
- GPU-driven renderer as a requirement

Deliverable:

- a documented runtime proof that opens a window, runs a stable loop, renders a
  minimal scene, updates hundreds-target simple entities, reports frame time and
  frame memory behavior, and documents preload/pipeline preparation assumptions.

### 17.3 Track C - V1 Mass Action Vertical Slice

V1 proves the product direction with a small solo mass-action scene.

V1 target:

- 1k-2k simple visible/simulated entities, subject to a documented benchmark
  definition.

Required slice elements:

- solo scene with 1k-2k target simple units, subject to benchmark definition
- data-oriented update
- simple spatial partitioning
- simple behavior LOD
- simple animation or pose/visual LOD
- RenderFrame boundary between simulation output and presentation
- readable profiling output
- documented architecture and AI-friendly diagnostics

The benchmark definition must specify hardware assumptions, entity behavior,
visibility rules, animation/rendering path, frame-time budget, memory budget,
and instrumentation method.

Deliverable:

- a documented, reproducible mass-action benchmark scene and report.

### 17.4 Track D - D-Engine Workbench and AI-readable tooling

This track supports every other track. It is not about building a full editor or
adding a generic chatbot. It is about making the engine inspectable, debuggable,
and safe to modify with AI assistance.

Initial Workbench goals:

- viewport
- play/pause/step
- frame profiler
- debug overlays
- entity/system inspection
- simple presets
- AI-readable diagnostics

Initial Workbench non-goals:

- universal undo/redo
- node material editor
- full animation editor
- marketplace
- visual scripting ecosystem
- Unreal-like editor scope

AI-readable tooling milestones:

- architecture rules documented in this handbook
- prompts for common contribution tasks
- examples of correct contract/backend/system pattern
- per-subsystem review checklist
- tests that must be run after common changes
- stable naming conventions
- documentation update checklist

### 17.5 Future R&D

Future R&D may include:

- 5k+ entity targets and more advanced animation/rendering paths
- GPU-driven rendering
- virtual geometry
- advanced GI
- complex material systems
- advanced render graph
- real-time destruction
- general advanced physics
- true multiplayer
- rollback replication
- broader editor features

These topics must not become implicit V0/V1 requirements.

### 17.6 Commercial path

The commercial path should evolve in this order:

1) **Runtime proof**: stable loop, measured frame time, explicit frame memory,
   minimal rendering, and visible simple entities.
2) **Mass-action demo**: a small solo vertical slice proves why the runtime
   direction matters.
3) **Workbench**: debugging/profiling/inspection tools reduce iteration cost.
4) **Packaging**: useful runtime and tooling pieces become adoptable without a
   heavy ecosystem.
5) **Integration**: wrappers or plugins make adoption easier where useful.
6) **Licensing/support**: commercial users can pay for support, features, or
   licensing once the product saves them time or reduces risk.

Do not monetize too early in a way that kills adoption. The early goal is trust.

-------------------------------------------------------------------------------

## 18. Implementation snapshot (code-backed reality)

This section is derived from the repository's code layout and smoke targets.

Current architecture:

- Core pattern per subsystem:
  - Contract: `Source/Core/Contracts/<Subsystem>.hpp`
  - Null backend: `Source/Core/<Subsystem>/Null<Subsystem>.hpp`
  - Orchestrator: `Source/Core/<Subsystem>/<Subsystem>System.hpp`
- Runtime orchestration:
  - `Source/Core/Runtime/CoreRuntime.hpp`

Test/target reality:

- `tests/AllSmokes/AllSmokes_main.cpp` -> `AllSmokes.exe`
- `tests/MemoryStressSmokes/MemoryStressSmokes_main.cpp` -> `MemoryStressSmokes.exe`
- `tests/Abi/ModuleSmoke.cpp` -> `ModuleSmoke.exe`
- `tests/BenchRunner/...` -> `D-Engine-BenchRunner.exe`
- header self-containment: `tests/SelfContain/`
- policy tests: `tests/Policy/`

Strategic reality as of this handbook update:

- D-Engine is not yet a complete commercial engine.
- The most realistic first product proof is the Performance Runtime Proof.
- The mass-action solo vertical slice is the first major product proof after
  the runtime foundation is stable.
- Determinism remains a technical foundation for replay/debug, reproducible
  profiling, state hashing, regression tests, headless validation, and
  simulation/presentation separation.
- AI should be treated as an architecture multiplier and tooling layer, not as a
  vague product promise.
- The contract model remains the central design advantage.

If this section becomes wrong, it must be updated when code changes.

-------------------------------------------------------------------------------

## 19. Contribution workflow and review checklist

### 19.1 Workflow (practical)

1) Extend/add a contract in `Source/Core/Contracts/`.
2) Implement/update Null backend and system layer.
3) Wire runtime integration in `Source/Core/Runtime/CoreRuntime.hpp` when needed.
4) Add smoke coverage in `tests/Smoke/...` and aggregator wiring if runnable
   behavior changed.
5) Add/adjust header self-containment tests.
6) Run policy lint and gates.
7) Update this handbook if any policy/roadmap/architecture rule changes.
8) Update AI-readable notes/prompts when a subsystem pattern changes.

### 19.2 Review checklist (engine-wide)

Documentation coherence:

- this handbook remains the canonical source
- new docs do not duplicate policies; they link here

Code coherence:

- contracts live in `Source/Core/Contracts/`
- every subsystem has contract + null backend + system + tests
- no exceptions and no RTTI in Core
- no hidden allocations across contract boundaries
- headers are self-contained (self-contain tests green)

Tooling coherence:

- gates and bench CI match benchmark protocol
- policy lint remains strict
- replay/desync/perf claims have tests or benches

Commercial coherence:

- the change supports the Performance Runtime Proof, the mass-action solo slice,
  the Workbench, or a documented future integration path
- the change does not expand scope without a clear proof or product reason

AI-readable coherence:

- contract changes include enough notes for AI-assisted modification
- examples and tests remain easy to discover
- prompts/checklists are updated when architectural patterns change

-------------------------------------------------------------------------------

## 20. Appendix: historical snapshots and where to look next

If you are new:

- start at `README.md` (build quickstart)
- read this handbook
- inspect a contract header in `Source/Core/Contracts/`

Historical milestone snapshots (may be stale):

- `Docs/Progress_Summary_v0.1.md`
- `Docs/*_M0_Status.md`

ABI author guide:

- see `Docs/ABI_Module_Authoring.md` (pointer) and this handbook's ABI section.
