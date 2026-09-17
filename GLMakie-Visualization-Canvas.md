<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-glmakie-canvas mirrored_by=KAI (2026-09-16 refresh) -->

# GLMakie Visualization Canvas

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
</details>

# GLMakie Visualization Canvas

The **GLMakie Visualization Canvas** serves as the interactive graphical interface for the XAIDissectViz.jl package. Its primary purpose is to render "Atmosphere" maps—visual representations of xai-dissect JSON reports generated from the Grok-1 Mixture-of-Experts (MoE) architecture. The canvas facilitates the exploration of model metadata, including routing dynamics, expert inventory, and system statistics, without requiring the original model weights.

The system is built as a pure Julia implementation, leveraging the Makie.jl ecosystem for high-performance interactive plotting. It supports both CPU and CUDA-accelerated backends to manage the visual activity field, ensuring smooth animations of expert selection and router dynamics.

Sources: [README.md:1-12](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:5-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

## Architecture and Backend Support

The visualization canvas utilizes a dual-backend architecture. While the logic and non-visual API can operate in headless environments, the interactive GUI requires a running X display context or a virtual framebuffer.

### Backend Dispatch
The system employs a dispatch wrapper, `update_activity_field!`, which routes operations to either the `CPUBackend` (canonical reference) or the `CUDABackend`. The CUDA path is used to accelerate the visual activity field calculations, such as decay and boosting kernels, using `CuArray` structures.

```mermaid
flowchart TD
    Start[launch_atmosphere] --> CheckCUDA{CUDA available?}
    CheckCUDA -- Yes --> CUDAB[CUDABackend]
    CheckCUDA -- No --> CPUB[CPUBackend]
    
    CUDAB --> Kernel[update_activity_field!]
    CPUB --> Kernel
    
    Kernel --> Render[GLMakie Canvas]
```
The diagram shows the initialization flow where the system selects a backend based on hardware availability before rendering to the GLMakie canvas.
Sources: [README.md:38-55](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:144-155](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Rendering Constraints
Running the interactive GUI (`launch_atmosphere`) on headless Linux environments requires `xvfb-run` to provide a valid OpenGL context for GLMakie.

| Requirement | Description | Source |
| :--- | :--- | :--- |
| Julia Version | 1.12.6 (dev pin in Manifest.toml; package compat Julia 1.11) | [AGENTS.md:12-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md) |
| OS Deps | `xvfb`, `libgl1`, `mesa-utils` | [AGENTS.md:29-31](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md) |
| Display | X display context or `xvfb-run` | [AGENTS.md:21-27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md) |

## Core Components and Data Flow

The canvas visualizes a synthetic activity field (dimensions: `n_blocks × n_experts`) mapped onto real metadata extracted from Grok-1 checkpoints.

### Data Model and Loaders
The visualization depends on a strict real-JSON loader that requires a bundle of five specific files. 

```mermaid
graph TD
    JSON[xai-dissect JSONs] --> Load[load_report_bundle]
    Load --> Bundle[XAIReportBundle]
    Bundle --> Sim[Router Simulation]
    Sim --> Cache[RouterFrameCache]
    Cache --> Canvas[GLMakie Atmosphere View]
```
The flow illustrates how static JSON reports are transformed into a dynamic cache used by the GLMakie canvas.
Sources: [README.md:10-18](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:52-58](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Key Visualization Features
*   **Atmosphere Map:** An interactive view showing router, blocks, and experts.
*   **Router Dynamics:** Animation of top-k expert selection and entropy.
*   **Heatmaps:** Rendering of router risk and readiness levels.
*   **Activity Field:** A `64 block × 8 expert` field showing expert utilization over time.

Sources: [README.md:5-9](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:90-95](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Performance and Optimization

To maintain high frame rates during interactive exploration, the system implements a caching layer and specialized kernels.

### Router Frame Cache
Instead of performing a full synthetic forward pass during every frame of the play loop, the `RouterFrameCache` precomputes per-token data via `simulate_router_topk_batch`. This allows the GLMakie canvas to simply update the activity field and inspector frames.

| Function | Purpose |
| :--- | :--- |
| `build_frame_cache` | Fills the cache for a specific number of tokens. |
| `get_frame` | Retrieves the (block, token) state from the cache. |
| `topk_matrix_for_token` | Returns a `n_blocks × top_k` matrix for a specific token. |
| `activity_matrix_for_token`| Reconstructs the activity field at a specific token. |

Sources: [README.md:52-70](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### CUDA Visual Kernels
When the `CUDABackend` is active, the following kernels update the activity field:
1.  **`activity_decay_kernel!`**: Gradually reduces activity levels over time.
2.  **`topk_boost_kernel!`**: Increases activity for experts selected by the router.
3.  **`clamp_kernel!`**: Ensures activity values remain within visual bounds.

Sources: [README.md:46-51](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Conclusion
The GLMakie Visualization Canvas provides a sophisticated, high-performance interface for analyzing Grok-1 MoE routing behaviors. By separating the visual simulation from the model weights and utilizing a tiered backend strategy (CPU/CUDA) with precomputed frame caching, it enables detailed technical exploration of xai-dissect reports in both local and remote environments.

Sources: [README.md:1-5](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:5-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
