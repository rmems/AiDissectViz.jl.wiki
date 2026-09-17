<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-topk-processing mirrored_by=KAI (2026-09-16 refresh) -->

# Batch Processing & Top-K Selection

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
- [format/Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/format/Manifest.toml)
</details>

# Batch Processing & Top-K Selection

Batch processing and Top-K selection are core components of the XAIDissectViz.jl visualization engine. They enable the efficient simulation and rendering of router dynamics for the Grok-1 Mixture-of-Experts (MoE) architecture. Instead of performing real-time inference, which would be computationally prohibitive for a visualization tool, the system utilizes a precomputed cache to store token-level routing decisions, including which experts were selected (Top-K) and the associated router confidence metrics.

The system is designed to handle the massive scale of the Grok-1 architecture, which features 64 blocks and 8 experts per block. By using batched processing, the visualization can maintain high frame rates even when animating complex activity fields across thousands of simulated tokens.

Sources: [README.md:1-24](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:46-55](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Router Frame Caching Architecture

The visualization relies on a `RouterFrameCache` to avoid redundant calculations during playback. This cache is populated during the initialization phase using batched simulation functions.

### Components and Data Flow

The data flow begins with the loading of real `xai-dissect` JSON reports, which provide the metadata structure for the Grok-1 model. The system then simulates router logits to determine Top-K selections for a sequence of tokens.

```mermaid
flowchart TD
    A[xai-dissect JSON Reports] --> B[load_report_bundle]
    B --> C[simulate_router_topk_batch]
    C --> D[RouterFrameCache]
    D --> E[get_frame]
    E --> F[update_activity_field!]
    F --> G[GLMakie Atmosphere View]
```
The diagram shows how report metadata is transformed into a precomputed cache that drives the interactive visual animation.
Sources: [README.md:46-55](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:65-73](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Key Data Structures

| Structure | Description | Source |
| :--- | :--- | :--- |
| `RouterFrameCache` | A timeline cache storing precomputed per-token top-k, entropy, and confidence data. | [README.md:52](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md) |
| `XAIReportBundle` | A container for the 5 mandatory JSON reports (routing, inventory, stats, SAAQ, experts). | [README.md:12-16](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md) |
| `CPUBackend` | The canonical reference implementation for processing activity fields. | [README.md:48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md) |
| `CUDABackend` | An optional backend for GPU-accelerated activity field updates. | [README.md:49](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md) |

## Top-K Selection Logic

The Top-K selection mechanism identifies which experts in a specific MoE block are activated for a given input token. In the context of Grok-1, this involves selecting a subset of the 8 available experts per block.

### Simulation and Extraction

The `simulate_router_topk_batch` function performs the heavy lifting by processing multiple tokens simultaneously. It generates an $n\_blocks \times top\_k$ matrix of type `Int32` for each token, representing the indices of the selected experts.

```mermaid
sequenceDiagram
    participant U as User/App
    participant S as simulate_router_topk_batch
    participant C as RouterFrameCache
    U->>S: Request batch simulation (n_tokens)
    activate S
    S->>S: Generate synthetic logits
    S->>S: Apply Top-K selection per block
    S->>S: Calculate Entropy & Confidence
    S-->>C: Store results in cache
    deactivate S
    U->>C: get_frame(block, token)
    C-->>U: Return cached state
```
The sequence demonstrates the batch simulation process where router selections are computed and cached for later retrieval by the atmosphere viewer.
Sources: [README.md:54-62](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:143-150](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Metrics and Visual Kernels

The Top-K selection is supplemented by secondary metrics that influence the visual representation:
*   **Entropy:** Measures the uncertainty of the router's distribution.
*   **Confidence:** Represents the strength of the top selection.
*   **Activity Decay:** Visual kernels like `activity_decay_kernel!` simulate the fading of expert activation over time.
*   **Top-K Boost:** The `topk_boost_kernel!` increases the visual intensity of currently selected experts.

Sources: [README.md:48-51](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:61-62](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Batch API Reference

The following functions form the public API for managing batch processing and selection within the visualization environment.

| Function | Input | Output | Description |
| :--- | :--- | :--- | :--- |
| `simulate_router_topk_batch` | `bundle`, `n_tokens` | Cached data | Performs batched simulation of router decisions. |
| `build_frame_cache` | `n_tokens` | `RouterFrameCache` | Initializes and fills the cache for a specific timeline length. |
| `topk_matrix_for_token` | `cache`, `token_idx` | `Matrix{Int32}` | Returns the $64 \times K$ matrix of selected expert indices. |
| `activity_matrix_for_token`| `cache`, `token_idx` | `Matrix{Float32}`| Reconstructs the activity field state for a specific token. |

Sources: [README.md:58-64](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## GPU Acceleration for Batched Data

When a `CUDABackend` is used, the system offloads the activity field updates to the GPU. This is particularly useful when visualizing large batches of tokens or high-resolution activity maps. The process involves moving the Top-K indices to a `CuArray` and executing specialized CUDA kernels to update the visual state.

```mermaid
graph TD
    subgraph GPU_Execution
        direction TB
        K1[activity_decay_kernel!] --> K2[topk_boost_kernel!]
        K2 --> K3[clamp_kernel!]
    end
    T_gpu[Top-K Matrix CuArray] --> K2
    A_gpu[Activity Field CuArray] --> K1
    K3 --> Result[Updated Activity Matrix]
```
GPU-accelerated update flow for the visual activity field.
Sources: [README.md:48-51](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:143-155](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Conclusion

Batch processing and Top-K selection ensure that XAIDissectViz.jl can provide a fluid, interactive experience while representing the complex routing logic of the Grok-1 architecture. By decoupling the simulation of router decisions from the real-time rendering loop via the `RouterFrameCache`, the system achieves high performance on both CPU and CUDA-enabled hardware.

Sources: [README.md:46-55](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:1-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
