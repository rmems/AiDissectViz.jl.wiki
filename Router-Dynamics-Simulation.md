<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-router-dynamics mirrored_by=KAI (2026-09-16 refresh) -->

# Router Dynamics Simulation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
</details>

# Router Dynamics Simulation

The **Router Dynamics Simulation** is a core component of the XAIDissectViz.jl package designed to animate and visualize the expert selection process of the Grok-1 Mixture-of-Experts (MoE) architecture. Rather than running the actual Grok-1 model or loading its multi-terabyte weights, this system simulates high-level routing behavior using synthetic weights ($W$) and hidden states ($h$) derived from real metadata found in `xai-dissect` JSON reports. This allows for an interactive, real-time "atmosphere" view of how the 64 blocks and 8 experts interact during inference.

The simulation maintains a strict boundary between real architectural metadata (routing stats, inventory, and readiness) and the synthetic animation layer. It provides a visual activity field that decays, boosts, and clamps based on simulated router logits, ensuring the visualization remains dynamic even without access to proprietary model weights.

Sources: [README.md:10-15](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:46-52](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Simulation Architecture

The simulation logic is decoupled into a precomputation phase and a real-time animation loop. To ensure high performance during interactive visualization, the system uses a `RouterFrameCache` to store precomputed token-level metrics.

### System Components

The following table summarizes the primary components involved in the router dynamics simulation:

| Component | Description |
| :--- | :--- |
| `RouterFrameCache` | A cache storing precomputed timeline data (top-k, entropy, confidence) for a specific number of tokens. |
| `Activity Field` | A synthetic `n_blocks × n_experts` matrix representing current visual activation levels. |
| `XAIReportBundle` | The collection of 5 real JSON reports that provide the architectural metadata for the simulation. |
| `Simulation Kernels` | Mathematical functions (`decay`, `boost`, `clamp`) that update the activity field state. |

Sources: [README.md:56-66](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:12-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Data Flow

The simulation processes metadata from JSON reports and applies synthetic dynamics to generate the visualization frames.

```mermaid
graph TD
    A[xai-dissect JSON Reports] --> B[load_report_bundle]
    B --> C[XAIReportBundle]
    C --> D[build_frame_cache]
    D --> E[simulate_router_topk_batch]
    E --> F[RouterFrameCache]
    F --> G[Play Loop: get_frame]
    G --> H[update_activity_field!]
    H --> I[GLMakie Atmosphere View]
```
*The diagram illustrates the flow from static JSON report loading to the dynamic update of the visual activity field.* 

Sources: [README.md:18-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:56-62](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Activity Field Dynamics

The visual representation of the router is governed by an activity field. This field is updated every frame through a sequence of transformations. The simulation supports both CPU and CUDA-accelerated paths to handle the `n_blocks × n_experts` field updates.

### Update Sequence

The `update_activity_field!` function applies three distinct stages to the activity matrix:
1.  **Decay**: Gradually reduces the intensity of previous activations.
2.  **Top-k Boost**: Increases intensity for the experts selected by the router for the current token.
3.  **Clamp**: Ensures activity values remain within valid visualization bounds (e.g., 0.0 to 1.0).

Sources: [README.md:50-52](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:73-75](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Hardware Acceleration (CUDA)

While the CPU path is the canonical reference implementation, the package utilizes `CUDA.jl` for GPU acceleration of the visual activity field when a `CUDABackend` is specified.

```mermaid
sequenceDiagram
    participant App as Atmosphere Engine
    participant Wrapper as update_activity_field!
    participant CPU as CPU Kernels
    participant GPU as CUDA Kernels (CuArray)

    App->>Wrapper: Dispatch(backend, activity_matrix, topk)
    alt is CPUBackend
        Wrapper->>CPU: execute reference loops
        CPU-->>Wrapper: Updated Matrix
    else is CUDABackend
        Wrapper->>GPU: activity_decay_kernel!
        Wrapper->>GPU: topk_boost_kernel!
        Wrapper->>GPU: clamp_kernel!
        GPU-->>Wrapper: GPU Sync
    end
    Wrapper-->>App: Final Frame State
```
*The sequence shows how the system dispatches kernel operations based on the selected compute backend.*

Sources: [README.md:46-52](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:120-135](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Router Metrics & Precomputation

To avoid redundant calculations during playback, the simulation utilizes batched precomputation. This process simulates the selection of experts and calculates entropy/confidence metrics for every token in the visualization sequence.

### Key API Functions

The simulation logic is exposed through several public functions:

- `simulate_router_topk_batch`: Performs a cheap batched calculation of top-k experts, entropy, and router confidence based on synthetic logits.
- `build_frame_cache`: Initializes and fills a `RouterFrameCache` for a specified number of tokens ($n\_tokens$).
- `get_frame`: Retrieves the cached state for a specific `(block, token)` pair.
- `topk_matrix_for_token`: Generates an `n_blocks × top_k` integer matrix representing selected experts.

Sources: [README.md:66-72](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Router Readiness Visualization
In addition to the synthetic dynamics, the simulation renders "Router Risk" and "SAAQ-readiness" heatmaps. These are derived from the real metadata in the `xai-dissect` reports, allowing users to identify potential architectural bottlenecks or uninitialized experts in the Grok-1 MoE structure.

Sources: [README.md:9-11](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:92-94](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Execution Requirements

The simulation environment is strictly constrained to ensure stability across different hardware configurations.

| Requirement | Value / Detail |
| :--- | :--- |
| Julia Version | 1.12.x (pinned to 1.12.6 in Manifest; package compat Julia 1.11) |
| System Dependencies | `xvfb`, `libgl1`, `mesa-utils` (for headless GLMakie) |
| Graphics Backend | OpenGL (via GLMakie) |
| GPU Architecture | NVIDIA Blackwell (SM 12.0) supported via `sm_120` |

Sources: [AGENTS.md:11-13](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [AGENTS.md:27-29](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:105-108](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [Project.toml:25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml)

## Summary

The Router Dynamics Simulation in XAIDissectViz.jl provides a performant, interactive gateway into the complex routing behavior of the Grok-1 MoE architecture. By combining real-world report metadata with synthetic simulation kernels, it achieves a high-fidelity visualization without the need for the original model weights. The dual-backend approach (CPU/CUDA) ensures the simulation is accessible on standard workstations while remaining capable of high-frame-rate rendering on modern GPU hardware.

Sources: [README.md:46-52](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:7-9](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
