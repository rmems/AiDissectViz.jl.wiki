<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-cuda-backend mirrored_by=KAI (2026-09-16 refresh) -->

# CUDA Backend Implementation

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

# CUDA Backend Implementation

The CUDA backend in XAIDissectViz.jl provides optional GPU acceleration for visual activity field simulations within the Grok-1 Mixture-of-Experts (MoE) atmosphere viewer. While the project is written in pure Julia and defaults to a canonical CPU path, the CUDA implementation specifically optimizes the rendering of router dynamics, such as activity decay and expert boosting, using `CuArray`s and custom GPU kernels.

This backend does not perform model inference or load Grok-1 weights; instead, it animates synthetic activity fields based on metadata provided by `xai-dissect` reports. The system is designed to be lazily loaded, ensuring that the package remains lightweight on systems without compatible NVIDIA hardware or drivers.

Sources: [README.md:14-23](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:38-46](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:7-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

## Architecture and Dispatch Logic

The project utilizes a multiple dispatch pattern to switch between `CPUBackend()` and `CUDABackend()`. The backend selection is typically determined at runtime by checking hardware availability via `cuda_available()`.

```mermaid
flowchart TD
    Start[Initialization] --> Probe{cuda_available?}
    Probe -- Yes --> CUDA[CUDABackend]
    Probe -- No --> CPU[CPUBackend]
    
    CUDA --> Dispatch[update_activity_field!]
    CPU --> Dispatch
    
    Dispatch -- CUDABackend --> Kernels[CUDA Kernels: Decay, Boost, Clamp]
    Dispatch -- CPUBackend --> Ref[Reference CPU Implementation]
```
The diagram shows the logic for selecting the computation backend and how `update_activity_field!` dispatches to either GPU kernels or CPU reference code.
Sources: [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl), [README.md:27-31](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:120-125](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Hardware Support and Gating
The CUDA implementation is specifically validated for NVIDIA Blackwell architecture (SM 12.0), though it maintains broad compatibility through `CUDA.jl`. Tests and features are protected by a three-layer gating mechanism to prevent runtime errors on non-GPU environments.

| Gate Level | Mechanism | Effect |
| :--- | :--- | :--- |
| **Environment** | `XAIVIZ_CUDA_AVAILABLE=false` | Force skips all CUDA imports and tests. |
| **Package** | `Base.find_package("CUDA")` | Soft probe to check if the CUDA.jl package is installed. |
| **Runtime** | `CUDA.functional()` | Verifies presence of a functional NVIDIA driver and GPU. |

Sources: [REVIEW.md:120-125](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [REVIEW.md:78-90](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [Project.toml:8](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml)

## Activity Field Simulation

The primary purpose of the CUDA backend is to accelerate the animation of the `n_blocks × n_experts` activity field. This is achieved through a sequence of specific kernels that simulate "neurons" firing and decaying over time.

### GPU Kernels
The simulation pipeline consists of three main stages executed on the GPU:
1.  **Activity Decay**: Gradually reduces activity levels across the field to simulate temporal fading.
2.  **Top-k Boost**: Increases the activity of specific experts selected by the router for a given token.
3.  **Clamping**: Ensures activity values remain within valid visual ranges (typically 0.0 to 1.0).

```mermaid
sequenceDiagram
    participant App as Atmosphere Viewer
    participant Wrap as update_activity_field!
    participant GPU as GPU Device
    
    App->>Wrap: Request Update (CUDABackend)
    activate Wrap
    Wrap->>GPU: activity_decay_kernel!
    Wrap->>GPU: topk_boost_kernel!
    Wrap->>GPU: clamp_kernel!
    GPU-->>Wrap: Synchronize
    deactivate Wrap
    Wrap-->>App: Updated CuArray
```
This sequence illustrates the execution flow of specialized kernels when the CUDABackend is active.
Sources: [README.md:46-50](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:104-114](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl)

### Router Frame Cache
To maintain high frame rates in the interactive GUI, the system precomputes router dynamics using a `RouterFrameCache`. This cache stores per-token top-k selections, entropy, and confidence values.

```julia
# Precomputing the timeline
cache = build_frame_cache(bundle, n_tokens)

# Runtime loop
for token in 1:n_tokens
    topk = topk_matrix_for_token(cache, token)
    update_activity_field!(backend, activity_field, topk)
end
```
Sources: [README.md:55-66](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl)

## Performance and Validation

The CUDA backend is required to match the CPU reference implementation within a strict tolerance (`atol=1e-5`). This ensures that visual interpretations of `xai-dissect` reports are consistent regardless of the hardware used.

### Verification Workflow
Developers can verify the CUDA implementation using the provided benchmark suite, which compares a `CUDABackend` step against the `CPUBackend` reference.

```bash
# Execute benchmark and verification
julia --project examples/bench_cuda_atmosphere.jl
```
Sources: [REVIEW.md:104-116](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [README.md:68-71](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Key Data Structures
| Structure | Description | Storage |
| :--- | :--- | :--- |
| `CUDABackend` | Dispatch type for GPU-accelerated operations. | Metadata only |
| `CuArray` | Buffer for the activity field on GPU memory. | GPU VRAM |
| `RouterFrameCache` | Precomputed batch of top-k indices and router stats. | System RAM/VRAM |

Sources: [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl), [README.md:58-62](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [Manifest.toml:225-240](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml)

## Conclusion
The CUDA Backend Implementation serves as an optimization layer for the XAIDissectViz.jl atmosphere viewer. By offloading visual activity simulations to GPU kernels while maintaining a strict CPU reference, the system achieves high-performance interactivity without compromising the accuracy of the underlying xai-dissect report visualizations. The implementation is robustly gated, ensuring compatibility across diverse development and CI environments.

Sources: [README.md:73-82](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:120-125](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
