<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-gui-controls mirrored_by=KAI (2026-09-16 refresh) -->

# Interactive GUI Controls

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
</details>

# Interactive GUI Controls

## Introduction
The Interactive GUI Controls in `XAIDissectViz.jl` provide a visual interface for exploring Explainable AI (XAI) reports generated for the Grok-1 Mixture-of-Experts (MoE) architecture. The system, referred to as the "Atmosphere View," allows users to interact with 64-block, 8-expert routing data through a dynamic map. This interface is built primarily using the **GLMakie** and **Observables** ecosystems, enabling real-time updates of activity fields and performance metrics.

The GUI serves as a bridge between raw JSON report metadata and a simulated router environment. It enables users to visualize routing risks, inventory stats, and SAAQ-readiness while providing a "play loop" that animates expert selection and activity decay. Sources: [README.md:5-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:47-50](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Architecture and Data Flow
The GUI architecture is built on a reactive paradigm where user inputs and timeline progression trigger updates to an underlying `RouterFrameCache`. The display requires an X11 or OpenGL context, often wrapped in `xvfb-run` for headless environments. Sources: [AGENTS.md:27-31](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [README.md:65-68](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Visual Engine Pipeline
The interaction flow starts with the loading of an `XAIReportBundle`. Once the bundle is initialized, the system selects a compute backend (CPU or CUDA) to manage the visual activity field.

```mermaid
flowchart TD
    A[load_report_bundle] --> B[Select Backend]
    B --> C{cuda_available?}
    C -- Yes --> D[CUDABackend]
    C -- No --> E[CPUBackend]
    D --> F[launch_atmosphere]
    E --> F
    F --> G[Interactive GUI]
    G --> H[Play Loop / Timeline]
    H --> I[update_activity_field!]
```
The play loop specifically ticks the `update_activity_field!` function, which handles the decay, boost, and clamping of visual activity levels for the 64 blocks and 8 experts. Sources: [README.md:19-24](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:56-60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Key GUI Components
The atmosphere viewer integrates several interactive elements to assist in model analysis:

| Component | Functionality | Data Source |
| :--- | :--- | :--- |
| **Atmosphere Map** | 2D/3D visualization of the 64-block MoE architecture. | `XAIReportBundle` |
| **Play Loop** | Animates the timeline of token routing. | `RouterFrameCache` |
| **FPS Counter** | Real-time performance monitoring of the GUI. | Visual Engine |
| **Inspector Frame** | Detail view for specific block/expert metrics. | `simulate_router_topk_batch` |
| **Risk Heatmap** | Visualizes router risk and SAAQ readiness. | `xai-dissect` JSON |

Sources: [README.md:58-63](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:86-90](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Interactive Logic and Backend Dispatch
The GUI relies on `Observables.jl` to handle state changes without full window re-renders. The simulation of router dynamics (synthetic weights `W` and hidden states `h`) is performed on top of real metadata to keep the atmosphere view animated.

### Play Loop and Caching
To ensure high-performance interactivity, the GUI utilizes a `RouterFrameCache`. This cache precomputes per-token top-k selection, entropy, and confidence at launch. Sources: [README.md:56-60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

```mermaid
sequenceDiagram
    participant User as User Interaction
    participant Cache as RouterFrameCache
    participant GUI as Makie Interface
    participant BE as Backend (CPU/CUDA)

    User->>GUI: Seek Timeline/Play
    GUI->>Cache: get_frame(block, token)
    Cache-->>GUI: Cached State (Top-K/Entropy)
    GUI->>BE: update_activity_field!
    BE-->>GUI: Updated Matrix
    Note over GUI: Render Frame (FPS Counter updates)
```

### Backend Control
Users can influence performance by selecting the compute backend during the launch command:
- `launch_atmosphere(bundle; backend = CPUBackend())`: Canonical reference implementation.
- `launch_atmosphere(bundle; backend = CUDABackend())`: Accelerated visual kernels (decay, boost, clamp) for smoother animations on Blackwell/NVIDIA hardware.

Sources: [README.md:54-60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:154-159](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Implementation Details
The GUI controls are defined by the interaction between the public API and the Makie-based visualization layer.

### Primary Interaction API
```julia
launch_atmosphere(bundle; backend = backend) # Initializes the main GUI window
# GUI-driven functions:
update_activity_field!    # Updates activity matrix based on timeline
get_frame                 # Retrieves cached (block, token) state for inspector
build_frame_cache         # Fills the cache used by timeline sliders
```
Sources: [README.md:23](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:65-72](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Dependency Stack
The GUI functionality is dependent on the following Julia packages as defined in the project configuration:
- **GLMakie.jl**: The primary OpenGL backend for interactive plotting.
- **Observables.jl**: Handles the reactive state of sliders and buttons.
- **GraphMakie.jl**: Used for rendering the MoE block relationships.
- **CUDA.jl**: Optional acceleration for the visual activity field animation.

Sources: [Project.toml:9-20](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml), [Manifest.toml:343-350](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml)

## Conclusion
The Interactive GUI Controls of `XAIDissectViz.jl` transform static JSON reports into a dynamic, explorable environment. By leveraging a precomputed `RouterFrameCache` and reactive `Observables`, the system maintains high frame rates even when simulating complex 64-block MoE dynamics. The dual-backend support ensures that the GUI remains accessible on standard CPU hardware while offering significant performance gains on CUDA-enabled systems for educational and architectural exploration of the Grok-1 model. Sources: [README.md:85-93](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
