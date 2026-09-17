<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-extending-metrics mirrored_by=KAI (2026-09-16 refresh) -->

# Customizing Visuals and Metrics

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
</details>

# Customizing Visuals and Metrics

The XAIDissect_Viz.jl package provides a sophisticated visualization suite for Grok-1 Mixture-of-Experts (MoE) architecture reports. This system, referred to as the "Atmosphere," allows developers and researchers to interactively explore routing dynamics, expert activity, and model health metrics through a high-performance Julia-based GUI.

The framework focuses on transforming static `xai-dissect` JSON reports into an animated activity field. While it does not execute model weights or run inference, it simulates router dynamics (synthetic logits) on top of real report metadata to provide a representative visual experience of how tokens traverse the 64-block architecture.

Sources: [README.md:1-15](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:5-7](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

## Core Visualization Architecture

The visualization system is built upon the Makie.jl ecosystem, specifically utilizing `GLMakie` for interactive rendering and `GraphMakie` for architectural layouts. The primary entry point for the visual environment is the `launch_atmosphere` function.

### Visual Components Hierarchy

The Atmosphere view integrates several distinct visual representations derived from the report bundle:
- **Routing Map**: Visualizes the flow and top-k expert selection per block.
- **Inventory & Stats**: Displays metadata regarding model configuration.
- **SAAQ-Readiness Heatmap**: Renders the risk and readiness state of the model routers.
- **Activity Field**: A dynamic $n_{blocks} \times n_{experts}$ matrix showing simulated expert engagement.

Sources: [README.md:3-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [Project.toml:8-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml), [AGENTS.md:21-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

### Data and Render Flow

The system operates by loading a report bundle and dispatching rendering tasks based on the available hardware backend.

```mermaid
flowchart TD
    A[xai-dissect JSON Reports] --> B[load_report_bundle]
    B --> C{Backend Selection}
    C -- CPU --> D[CPUBackend]
    C -- CUDA --> E[CUDABackend]
    D --> F[launch_atmosphere]
    E --> F
    F --> G[Interactive GLMakie Window]
    G --> H[Activity Field Animation]
    G --> I[Metric Dashboards]
```
The diagram shows the flow from raw JSON reports through backend dispatching to the final interactive GUI components.
Sources: [README.md:17-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:144-150](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Activity Field Customization

A central feature of the visualization is the **Visual Activity Field**. This field animates expert selection using a decay-boost-clamp logic. This process ensures that the visualization remains fluid and responsive to the simulated token timeline.

### Update Logic
The `update_activity_field!` function serves as a dispatch wrapper that executes different kernels depending on whether the `CPUBackend` or `CUDABackend` is active. The pipeline consists of three primary stages:

1.  **Decay**: Gradually reduces the brightness/activity of experts over time.
2.  **Boost**: Increases the activity levels of the experts selected by the router for the current token (Top-K).
3.  **Clamp**: Normalizes values to ensure they remain within valid visual ranges (typically 0.0 to 1.0).

Sources: [README.md:35-45](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:173-180](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Performance Kernels
On CUDA-enabled systems, these stages are mapped to specific kernels to maximize throughput for the visual field:
- `activity_decay_kernel!`
- `topk_boost_kernel!`
- `clamp_kernel!`

Sources: [README.md:40-42](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:173-175](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Metrics and Metadata Integration

The visualization environment tracks and displays several critical metrics derived from the simulated router passes and real report metadata.

### Router Performance Metrics
The package precomputes metrics through the `RouterFrameCache` to ensure smooth playback in the GUI.

| Metric | Description | Derived From |
| :--- | :--- | :--- |
| **Entropy** | Measures the uncertainty of expert distribution. | `simulate_router_topk_batch` |
| **Confidence** | Quantifies the router's certainty in its top-k selection. | `simulate_router_topk_batch` |
| **FPS Counter** | Real-time display of rendering performance. | `launch_atmosphere` loop |
| **Top-K Matrix** | A $n_{blocks} \times top\_k$ matrix of selected expert IDs. | `topk_matrix_for_token` |

Sources: [README.md:57-63](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:47-50](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### System and Hardware Metrics
The system allows customization based on hardware capabilities, specifically targeting GPU acceleration for visual kernels.

```mermaid
sequenceDiagram
    participant User
    participant Viz as XAIDissectViz
    participant GPU as CUDABackend
    participant Cache as RouterFrameCache

    User->>Viz: launch_atmosphere(bundle)
    Viz->>Viz: soft_cuda_probe()
    Viz->>Cache: build_frame_cache(n_tokens)
    Cache-->>Viz: timeline data
    loop Play Loop
        Viz->>GPU: update_activity_field!(activity_matrix)
        GPU-->>Viz: refreshed matrix
        Viz->>User: Render Frame + FPS + Entropy
    end
```
This diagram illustrates how the system probes for CUDA capability and utilizes a frame cache to maintain high-performance metrics during the animation loop.
Sources: [README.md:47-63](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:213-225](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Technical Requirements for Visuals

The visualization relies on specific Julia and system-level configurations to function correctly, particularly in headless environments.

- **Julia Version**: 1.12.x is required as pinned in the `Manifest.toml`.
- **Display Context**: `GLMakie` requires an X display. On headless Linux, `xvfb-run` must be used to provide a virtual display context for precompilation and rendering.
- **GPU Targets**: CUDA acceleration is optimized for NVIDIA architectures, including support and validation for Blackwell (SM 12.0) GPUs.

Sources: [AGENTS.md:9-15](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:105-115](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [Manifest.toml:4](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml)

## Summary of Customization API

Developers can customize the visual experience using the following public API functions:

| Function | Purpose |
| :--- | :--- |
| `launch_atmosphere` | Launches the interactive GUI with chosen backend. |
| `build_frame_cache` | Precomputes router metrics for a specific number of tokens. |
| `update_activity_field!` | Manually trigger or override the expert activity animation logic. |
| `get_frame` | Retrieve the specific (block, token) state from the cached timeline. |
| `activity_matrix_for_token` | Reconstruct the full expert activity state at a specific token point. |

Sources: [README.md:57-71](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

The customization of visuals and metrics in XAIDissect_Viz.jl provides a bridge between complex MoE report data and human-interpretable animations, allowing for the educational exploration of Grok-1's internal routing dynamics.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
