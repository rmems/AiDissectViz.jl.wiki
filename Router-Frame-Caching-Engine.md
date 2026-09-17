<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-frame-cache mirrored_by=KAI (2026-09-16 refresh) -->

# Router Frame Caching Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
</details>

# Router Frame Caching Engine

The Router Frame Caching Engine is a core performance-optimization component of the **XAIDissectViz.jl** package. Its primary purpose is to precompute and store high-dimensional router dynamics for the Grok-1 Mixture-of-Experts (MoE) architecture. By caching these dynamics at launch, the system avoids redundant synthetic forward passes during the interactive visualization play loop, enabling smooth animation of the "Atmosphere" view even when handling large token timelines.

This engine operates on top of real metadata extracted from `xai-dissect` JSON reports, which detail the 64-block, 8-expert structure. While it simulates router dynamics using synthetic weights, it maintains strict fidelity to the structural metadata provided in the source reports.

Sources: [README.md:12-16](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:38-42](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Architecture and Data Flow

The engine is designed to decouple expensive computation from the visualization rendering cycle. It precomputes per-token top-k selections, entropy, and confidence levels. This data is then consumed by the visual activity field, which can be accelerated by either CPU or CUDA backends.

### Caching Process Flow
The following diagram illustrates the sequence from report loading to the playback of cached frames.

```mermaid
flowchart TD
    A[load_report_bundle] --> B[build_frame_cache]
    B --> C{simulate_router_topk_batch}
    C --> D[RouterFrameCache Object]
    D --> E[Interactive Play Loop]
    E --> F[get_frame]
    F --> G[update_activity_field!]
```
Sources: [README.md:18-24](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:43-46](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Component Roles

| Component | Responsibility |
| :--- | :--- |
| `simulate_router_topk_batch` | Performs batched simulation of router logic (top-k, entropy, confidence) for a range of tokens. |
| `RouterFrameCache` | A data structure that stores the precomputed timeline for rapid access. |
| `build_frame_cache` | The initialization function that populates the `RouterFrameCache` for a specific number of tokens. |
| `get_frame` | Retrieves the specific state (block, token) from the cache to update the visual field. |

Sources: [README.md:47-53](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Technical Implementation

### Data Structures and Methods
The engine utilizes several specialized methods to reconstruct activity at any given point in the timeline:

*   **`topk_matrix_for_token`**: Generates an `n_blocks × top_k` Int32 matrix representing expert selections.
*   **`activity_matrix_for_token`**: Reconstructs the activity field for a specific token based on cached data.
*   **`simulate_router_frame`**: The non-visual API function used for individual frame simulation, functional even without an X display context.

Sources: [README.md:54-56](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:21-23](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

### Backend Integration
The caching engine supports dual backends. The `RouterFrameCache` precomputes the state at launch so that the play loop only needs to execute `update_activity_field!`.

```mermaid
sequenceDiagram
    participant App as Visualization App
    participant RFC as RouterFrameCache
    participant BE as Backend (CPU/CUDA)
    
    App->>RFC: build_frame_cache(n_tokens)
    activate RFC
    RFC->>RFC: simulate_router_topk_batch
    deactivate RFC
    
    loop Animation Loop
        App->>RFC: get_frame(cache, block, token_idx)
        RFC-->>App: Frame Data
        App->>BE: update_activity_field!(A, T)
        Note right of BE: (Decay -> Boost -> Clamp)
    end
```
Sources: [README.md:43-46](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:118-124](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Performance Optimization

### CUDA Acceleration
When a compatible NVIDIA GPU (such as Blackwell SM_120) is available, the engine utilizes `CUDA.jl` to accelerate the visual activity field via specific kernels:
*   `activity_decay_kernel!`
*   `topk_boost_kernel!`
*   `clamp_kernel!`

These kernels operate on `CuArray`s. The use of the `RouterFrameCache` is critical here, as it ensures the GPU is focused on visual updates rather than the simulation logic itself.

Sources: [README.md:38-42](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:76-80](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Soft Gating and Loading
To maintain a low overhead on headless systems or hosts without GPUs, CUDA kernels are loaded lazily. The system uses a soft probe to detect `CUDA.functional()` before dispatching to the `CUDABackend`.

Sources: [README.md:38-42](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:126-130](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Conclusion
The Router Frame Caching Engine is the bridge between static `xai-dissect` metadata and the interactive "Atmosphere" visualization. By precomputing complex router dynamics and providing a standardized caching interface, it ensures that the Grok-1 architecture's complexity is explorable in real-time without requiring high-end model inference hardware.

Sources: [README.md:8-11](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:65-70](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
