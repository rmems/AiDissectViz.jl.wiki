<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-cpu-cuda mirrored_by=KAI (2026-09-16 refresh) -->

# Backend Selection: CPU vs CUDA

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/src/backend.jl)
- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
</details>

# Backend Selection: CPU vs CUDA

XAIDissectViz.jl implements a dual-backend architecture to facilitate the visualization of Grok-1 Mixture-of-Experts (MoE) atmosphere data. The system allows users to toggle between a canonical CPU implementation and an accelerated CUDA path for simulating router dynamics and visual activity fields.

The backend selection logic is designed to be "soft," meaning the package remains lightweight on headless or non-GPU systems by lazily loading CUDA dependencies only when a functional GPU environment is detected. While the CPU path serves as the reference implementation, the CUDA backend significantly accelerates the animation of activity fields across the 64-block, 8-expert architecture.

Sources: [README.md:38-44](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:14-16](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl)

## Architecture and Backend Dispatch

The project utilizes Julia's multiple dispatch to handle different computational backends through a unified API. The primary entry point for backend-specific logic is the `update_activity_field!` function, which routes computations to either the CPU or the GPU.

### Backend Types
The system defines two primary singleton types to represent the compute environment:
*   `CPUBackend`: The default, canonical path used for all standard environments and CI.
*   `CUDABackend`: The accelerated path used when NVIDIA hardware and drivers are available.

Sources: [README.md:58-61](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl)

### Logic Flow for Backend Selection
The following diagram illustrates how the system determines which backend to use at runtime:

```mermaid
flowchart TD
    Start[User Calls launch_atmosphere] --> Probe{cuda_available?}
    Probe -- No --> UseCPU[Select CPUBackend]
    Probe -- Yes --> UseCUDA[Select CUDABackend]
    UseCPU --> RunRef[Execute Reference CPU Kernels]
    UseCUDA --> LazyLoad[Load CUDA.jl Kernels]
    LazyLoad --> RunGPU[Execute CuArray Kernels]
```
The selection process involves a multi-layered probe to ensure stability across different hardware configurations.
Sources: [README.md:18-20](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:118-124](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Functional Gating and Detection

Backend selection is governed by a "three-layer" gating mechanism to prevent runtime errors on systems without GPUs.

| Gate Level | Mechanism | Purpose |
| :--- | :--- | :--- |
| **Environment** | `XAIVIZ_CUDA_AVAILABLE=false` | Force-disables CUDA in CI/headless environments to avoid overhead. |
| **Package Probe** | `Base.find_package("CUDA")` | Checks if `CUDA.jl` is installed without triggering an immediate load. |
| **Runtime Check** | `CUDA.functional()` | Verifies that the NVIDIA driver and hardware are responsive. |

Sources: [REVIEW.md:118-124](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [AGENTS.md:14-16](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

### CUDA Hardware Target
The CUDA backend is specifically validated for NVIDIA Blackwell architecture (Compute Capability 12.0 / `sm_120`), though it maintains compatibility with earlier versions.
Sources: [REVIEW.md:83-85](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Component Comparisons

The backends differ primarily in how they handle the "Atmosphere Engine" — the layer responsible for animating the activity field of experts.

### Execution Logic
*   **CPUBackend**: Executes canonical loops for decay, boost, and clamping operations. It is the reference for accuracy, with GPU results required to match CPU output within a tolerance of `atol=1e-5`.
*   **CUDABackend**: Dispatches specialized kernels:
    *   `activity_decay_kernel!`: Handles temporal fading of expert activity.
    *   `topk_boost_kernel!`: Highlights active experts based on router selection.
    *   `clamp_kernel!`: Ensures activity values remain within visual bounds.

Sources: [README.md:44-48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:104-114](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Data Structures
| Component | CPU Structure | CUDA Structure |
| :--- | :--- | :--- |
| Activity Field | `Array{Float32, 2}` | `CuArray{Float32, 2}` |
| Token Mapping | `Array{Int32, 2}` | `CuArray{Int32, 2}` |
| Timeline Cache | `RouterFrameCache` | `RouterFrameCache` (precomputed) |

Sources: [README.md:52-56](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:104-107](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [Project.toml:10-20](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml)

## Implementation Example: Dispatch Wrapper

The `update_activity_field!` function serves as the common interface. It is implemented to accept the backend as its first argument to trigger the appropriate implementation.

```julia
# Conceptual dispatch from src/backend.jl
function update_activity_field!(::CPUBackend, activity, topk)
    # CPU loop implementation
end

function update_activity_field!(::CUDABackend, activity, topk)
    # CUDA kernel launches
end
```
Sources: [README.md:58-61](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl)

## Performance and Benchmarking

The project provides a dedicated script, `bench_cuda_atmosphere.jl`, to compare the two backends. This script performs:
1.  A "Warmup" phase to ensure JIT/PTX compilation overhead is excluded.
2.  Synchronized execution using `CUDA.@sync`.
3.  Verification that one CUDA step exactly matches the CPU reference to prevent visual artifacts.

Sources: [README.md:65-70](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:95-116](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Summary

Backend selection in XAIDissectViz.jl provides a robust bridge between accessibility and performance. By treating the CPU path as the canonical reference and the CUDA path as a transparent, lazily-loaded accelerator, the project ensures that Grok-1 visualizations are available to all users while offering high-performance animation for those with compatible hardware.

Sources: [README.md:38-48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:14-16](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
