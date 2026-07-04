# D-Engine Renderer Vision

## Goals

- Provide a modular, backend-agnostic rendering contract.
- Build a modern, controllable, measurable rendering path, starting minimal.
- Make shader/pipeline preparation explicit before gameplay, not hidden in a
  late frame hitch.
- Provide frame instrumentation that makes CPU/GPU cost visible.
- Allow projects to choose which rendering module(s) to enable:
  - Basic forward renderer.
  - Null renderer for headless / tests.
  - Future R&D renderers when justified by measured needs.
- Keep the Core/Contracts layer free of API-specific concepts (no Vulkan/D3D names).

## Contract Philosophy

- Inputs:
  - Cameras (view/projection matrices).
  - Instances: (mesh handle, material handle, transform).
  - Lights and environment parameters.
- Outputs:
  - Rendered frames (backbuffer or render targets).
  - Optional statistics (draw calls, GPU time).

- The contract only defines:
  - POD handles (BufferHandle, TextureHandle, PipelineHandle, etc.).
  - Simple descriptors (BufferDesc, TextureDesc).
  - A small RendererAPI v-table (Init, Shutdown, BeginFrame, EndFrame, Create/Destroy resources, Submit draws).
- No hidden allocations, no exceptions, no RTTI in the contract itself.
- No blocking resource loads or late shader/pipeline creation in gameplay hot
  paths.

## Modularity

- Core/Contracts/Renderer.hpp:
  - Defines the abstract RendererAPI.
  - Does not know about any specific backend.

- Modules/Renderer/Rendering/*:
  - `NullRenderer`: does nothing, for tests/headless.
  - `BasicForwardRenderer`: classic mesh+material drawing.
  - Future R&D: GPU-driven, virtual geometry, advanced GI, complex material
    systems, etc.

All rendering modules must implement RendererAPI and can be swapped at compile-time or runtime.

## Long-term Rendering Strategy (beyond basic forward)

D-Engine does not aim to clone Unreal Engine 5's Nanite, Lumen, or editor-driven
material ecosystem. The near-term goal is a minimal rendering path that is
measurable, predictable, and sufficient for performance-runtime proofs.

Advanced rendering remains future R&D until the basic runtime can prove stable
frame pacing, explicit memory behavior, and visible mass-action scenes.
Candidate long-term building blocks include:

- GPU-driven rendering (indirect draw calls, data-driven draw lists).
- Meshlet or cluster-based geometry layouts when needed.
- Visibility buffer or similar decoupled shading approaches to reduce bandwidth.
- Robust occlusion culling (software HiZ / Masked Occlusion Culling, or GPU-based).
- Automatic LOD and simplification tools (e.g., meshoptimizer) for classic meshes.

The renderer contract in `Core/Contracts/Renderer.hpp` is designed to support this path:

- The engine only talks to:
  - opaque handles (BufferHandle, TextureHandle, PipelineHandle, MeshHandle, MaterialHandle),
  - and a simple `FrameRenderData` struct (cameras + render instances).
- Backends are free to map `MeshHandle` to:
  - traditional vertex/index buffers,
  - meshlet/cluster hierarchies,
  - or virtualized geometry representations.

Capabilities are exposed via `RendererCaps` (mesh shading, ray tracing, virtual geometry, visibility buffer, GPU-driven culling, software occlusion, etc.). A basic forward renderer can start with all advanced flags set to `false`, while future R&D modules can opt-in to additional features as they are implemented.

This keeps the contract stable and "API-agnostic" while allowing the rendering stack to evolve from a simple CPU-driven forward path to a modern hybrid (GPU-driven, meshlet-based, virtual geometry) pipeline over time.
