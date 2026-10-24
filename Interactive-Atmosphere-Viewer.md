<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-atmosphere mirrored_by=KAI (2026-09-16 refresh) -->

# Interactive Atmosphere Viewer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
</details>

# Interactive Atmosphere Viewer

The **Interactive Atmosphere Viewer** is a core visualization component of the `XAIDissectViz.jl` package, designed to provide an explorable interactive map of the Grok-1 Mixture-of-Experts (MoE) architecture. It specifically visualizes `xai-dissect` JSON reports, covering aspects such as routing, inventory, SAAQ-readiness, and expert statistics for the 64-block, 8-expert architecture.

Sources: [README.md:5-9](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:31-32](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

The viewer operates by animating a synthetic `n_blocks × n_experts` activity field derived from real report metadata. While it simulates router dynamics (synthetic weights and activations), it does not execute model inference or load proprietary model weights, ensuring a strict boundary between visualization and model execution.

Sources: [README.md:12-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:46-48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## System Architecture and Data Flow

The Atmosphere Viewer utilizes a hybrid execution model, supporting both CPU and CUDA-accelerated backends. The CPU path serves as the reference implementation, while CUDA kernels are employed to accelerate the visual activity field updates.

### Visualization Pipeline

The following diagram illustrates the data flow from raw JSON reports to the interactive GLMakie interface.

```mermaid
flowchart TD
    JSON[xai-dissect JSONs] --> Load[load_report_bundle]
    Load --> Bundle[XAIReportBundle]
    Bundle --> Cache[build_frame_cache]
    Cache --> RouterCache[RouterFrameCache]
    RouterCache --> PlayLoop[Interactive Play Loop]
    PlayLoop --> Update[update_activity_field!]
    Update --> GLMakie[GLMakie Display]
    
    subgraph Simulation
        Update -- CPU --> CPU_Kernels[Reference Kernels]
        Update -- CUDA --> CUDA_Kernels[Visual Activity Kernels]
    end
```
Sources: [README.md:16-22](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:46-60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:204-219](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Core Components and APIs

The viewer relies on several specialized structures and functions to maintain high-performance interactivity:

| Component | Description |
| :--- | :--- |
| `XAIReportBundle` | Data structure holding the 5 mandatory JSON report files (routing, inventory, stats, SAAQ, experts). |
| `RouterFrameCache` | A precomputed timeline cache that stores token-level top-k, entropy, and confidence data to minimize runtime computation. |
| `update_activity_field!` | Dispatch wrapper that applies decay, boost, and clamp operations to the visual grid using either CPU or CUDA backends. |
| `launch_atmosphere` | The entry point for the interactive GUI, integrating the cached play loop and performance counters. |

Sources: [README.md:12-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:65-71](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:92-94](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Execution Backends

### CPU Backend
The `CPUBackend()` is the default, canonical path. It is required for headless environments (when wrapped in `xvfb-run`) and serves as the baseline for visual accuracy.
Sources: [README.md:46-48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:27-30](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

### CUDA Atmosphere Engine
When a functional GPU is detected (via `cuda_available()`), the `CUDABackend()` utilizes `CuArray`s and custom kernels to accelerate the visual activity field. These kernels do not perform model inference.

**CUDA Kernels:**
1.  **`activity_decay_kernel!`**: Gradually reduces activity intensity over time.
2.  **`topk_boost_kernel!`**: Increases activity for the experts selected by the router for a specific token.
3.  **`clamp_kernel!`**: Normalizes activity values within displayable bounds.

Sources: [README.md:52-55](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:206-210](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

```mermaid
sequenceDiagram
    participant App as launch_atmosphere
    participant Cache as RouterFrameCache
    participant Backend as update_activity_field!
    participant GPU as CUDA Device

    App->>Cache: get_frame(block, token)
    Cache-->>App: top-k expert indices
    App->>Backend: Dispatch update(indices)
    alt CUDABackend
        Backend->>GPU: Launch activity_decay_kernel!
        Backend->>GPU: Launch topk_boost_kernel!
        Backend->>GPU: Launch clamp_kernel!
        GPU-->>Backend: Synchronize
    else CPUBackend
        Backend->>Backend: Execute reference loops
    end
    Backend-->>App: Updated activity matrix
```
Sources: [README.md:61-63](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:73-77](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:204-219](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Environment and Dependency Requirements

The viewer has strict system requirements due to its reliance on `GLMakie` and specific Julia versions.

| Requirement | Value / Detail |
| :--- | :--- |
| Julia Version | **1.12** (pinned to 1.12.6 in `Manifest.toml`; package compat Julia 1.12) |
| Linux Display | `xvfb-run` required for headless precompilation or launch |
| Graphics API | OpenGL (via `GLMakie`) |
| Optional GPU | Blackwell SM 12.0+ recommended for CUDA path |
| Input Reports | `ENV["XAI_DISSECT_REPORTS"]` pointing to 5 valid JSONs |

Sources: [AGENTS.md:11-13](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [AGENTS.md:27-30](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [README.md:16-19](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:175-180](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Smoke Load and Initialization
To verify the viewer's environment without launching the GUI:
```julia
using XAIDissectViz
bundle = load_report_bundle(ENV["XAI_DISSECT_REPORTS"])
cache = build_frame_cache(bundle, n_tokens=100)
```
Sources: [README.md:16-22](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:73-77](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Summary
The Interactive Atmosphere Viewer provides a high-performance visual layer for analyzing Grok-1 MoE architecture reports. By decoupling the visualization engine from model weights and utilizing a precomputed `RouterFrameCache`, it enables fluid exploration of complex routing dynamics on both CPU and GPU hardware.

Sources: [README.md:12-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:92-95](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
