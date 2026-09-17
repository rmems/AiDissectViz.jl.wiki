<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-gpu-kernels mirrored_by=KAI (2026-09-16 refresh) -->

# GPU Visual Kernels

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml)
- [format/Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/format/Manifest.toml)
</details>

# GPU Visual Kernels

## Introduction

GPU Visual Kernels in the XAIDissectViz.jl project are specialized computational routines designed to accelerate the animation of the "atmosphere" view for the Grok-1 Mixture-of-Experts (MoE) architecture. These kernels specifically handle the simulation of an activity field—representing routing dynamics—across 64 blocks and 8 experts. Unlike standard neural network kernels, these are visual-only; they do not perform model inference or process proprietary weights, but rather animate synthetic data on top of real metadata extracted from `xai-dissect` JSON reports.

Sources: [README.md:10-18](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:44-50](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

The system utilizes `CUDA.jl` for hardware acceleration on compatible NVIDIA GPUs, specifically targeting architectures like Blackwell (SM 12.0). When a GPU is unavailable, the system transparently falls back to a canonical CPU implementation, ensuring cross-platform compatibility for headless CI environments and workstations without specialized hardware.

Sources: [REVIEW.md:79-84](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [README.md:46-48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Architecture and Backend Dispatch

The project employs a dispatch-based backend architecture to switch between CPU and GPU execution. This is managed through the `CUDABackend` and `CPUBackend` types. The kernels are loaded lazily to minimize startup overhead on systems where CUDA is not present.

### Backend Selection Logic

The following diagram illustrates the decision flow for selecting a computational backend and executing visual kernels.

```mermaid
flowchart TD
    Start[Request Kernel Execution] --> CheckCUDA{cuda_available?}
    CheckCUDA -- Yes --> CUDAB[Use CUDABackend]
    CheckCUDA -- No --> CPUB[Use CPUBackend]
    CUDAB --> LoadKernels[Lazy Load CUDA Kernels]
    LoadKernels --> ExecGPU[Execute on CuArray]
    CPUB --> ExecCPU[Execute on Array]
    ExecGPU --> Sync[CUDA.synchronize]
    ExecCPU --> End[Update Activity Matrix]
    Sync --> End
```
The system performs a soft probe for CUDA availability, ensuring that `using XAIDissectViz` remains efficient even if the CUDA toolkit is not installed.

Sources: [README.md:46-52](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:129-135](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [AGENTS.md:25-27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

## Core Visual Kernels

The GPU acceleration focuses on three specific kernels that transform the activity field matrix. These operations are chained together to simulate the "decay and activation" look of the MoE atmosphere.

### Kernel Operations

| Kernel Name | Description | Purpose |
| :--- | :--- | :--- |
| `activity_decay_kernel!` | Gradually reduces values in the activity field. | Simulates the fading effect of past expert activations. |
| `topk_boost_kernel!` | Increases values for specific indices based on router selection. | Highlights the currently active experts in each block. |
| `clamp_kernel!` | Restricts values to a specific range (e.g., [0, 1]). | Prevents numerical instability and ensures valid color mapping. |

Sources: [README.md:51-54](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Implementation Details
The kernels operate on a synthetic `n_blocks × n_experts` activity field. The GPU implementation utilizes `CuArray` structures to store these values, allowing for high-throughput parallel updates during the interactive playback of reports.

Sources: [README.md:44-46](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:112-120](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Performance and Optimization

To ensure smooth interactive visualization, the system separates the heavy computation of router metadata from the animation loop.

### Precomputation and Caching
A `RouterFrameCache` is used to store precomputed token data, including top-k indices, entropy, and confidence levels. This allows the visual kernels to run as a "tick" loop without re-simulating the synthetic router forward pass for every frame.

```mermaid
sequenceDiagram
    participant App as Atmosphere UI
    participant Cache as RouterFrameCache
    participant GPU as CUDABackend
    App->>Cache: build_frame_cache(n_tokens)
    Note over Cache: Precompute top-k & entropy
    Loop Animation Loop
        App->>Cache: get_frame(cache, block, token_idx)
        Cache-->>App: topk_matrix
        App->>GPU: update_activity_field!(activity_gpu, topk_gpu)
        Note right of GPU: Decay -> Boost -> Clamp
        GPU-->>App: updated_activity_field
        App->>App: Render Frame (GLMakie)
    End
```
Sources: [README.md:57-60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:65-72](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Performance Metrics
The system includes specialized scripts for benchmarking, such as `examples/bench_cuda_atmosphere.jl`. This script compares the speedup of `update_activity_field!` on GPU versus CPU and verifies numerical parity within a tolerance of `1e-5`.

Sources: [README.md:76-81](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:103-106](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Dependencies and Setup

GPU support is optional and managed through `Project.toml` and `Manifest.toml`.

| Dependency | Purpose | Version Requirement |
| :--- | :--- | :--- |
| `CUDA` | GPU interface and kernel management. | `6.1.0` |
| `GLMakie` | OpenGL-based visualization (Interactive UI). | `0.13.10` |
| `GPUCompiler` | Compiling Julia functions to PTX/GPU kernels. | `1.9.1` |

Sources: [Project.toml:8-19](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml), [Manifest.toml:27-32](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml), [Manifest.toml:342-348](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml)

For headless environments (such as CI servers), precompilation of the visual stack requires an X display context, typically provided via `xvfb-run`.

Sources: [AGENTS.md:31-35](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:46-49](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Summary

The GPU Visual Kernels provide a high-performance path for animating the Grok-1 MoE architecture's routing dynamics. By leveraging `CUDA.jl` for activity field updates and a `RouterFrameCache` for precomputed metadata, XAIDissectViz.jl achieves smooth, interactive visualization of complex xai-dissect reports without requiring model weights or proprietary software.

Sources: [README.md:88-98](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:129-135](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
