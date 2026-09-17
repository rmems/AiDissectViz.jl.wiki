<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-synthetic-logits mirrored_by=KAI (2026-09-16 refresh) -->

# Synthetic Logit Generation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)

</details>

# Synthetic Logit Generation

Synthetic Logit Generation is a core mechanism in the XAIDissectViz.jl package used to simulate Mixture-of-Experts (MoE) router dynamics without requiring access to actual model weights or proprietary artifacts. This system enables interactive visualization of the Grok-1 architecture (64 blocks, 8 experts) by generating a synthetic activity field—comprising simulated router weights ($W$) and hidden states ($h$)—on top of real metadata extracted from `xai-dissect` JSON reports.

Sources: [README.md:10-15](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:27-31](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Simulation Architecture

The system operates by simulating router dynamics rather than performing actual model inference. It leverages pre-extracted metadata to maintain structural accuracy while using synthetic inputs to drive visual animations.

### Component Overview

| Component | Description |
| :--- | :--- |
| **Activity Field** | A `n_blocks × n_experts` matrix representing simulated expert activation levels. |
| **Router Simulation** | Logic that generates synthetic logits to determine top-k expert selection per token. |
| **RouterFrameCache** | A caching mechanism that stores precomputed top-k, entropy, and confidence stats for a batch of tokens. |
| **Backend Dispatch** | Supports both `CPUBackend` (canonical) and `CUDABackend` (accelerated) for simulation steps. |

Sources: [README.md:38-45](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:52-59](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Data Flow for Synthetic Visualization

The following diagram illustrates how synthetic data is combined with real report metadata to produce the interactive atmosphere view.

```mermaid
flowchart TD
    subgraph Input_Layer [Report Loading]
        A[JSON Reports] --> B[load_report_bundle]
        B --> C[Real Metadata]
    end

    subgraph Simulation_Layer [Synthetic Generation]
        C --> D[build_frame_cache]
        D --> E[simulate_router_topk_batch]
        E --> F[RouterFrameCache]
    end

    subgraph Runtime_Layer [Visualization Play Loop]
        F --> G[get_frame]
        G --> H[update_activity_field!]
        H --> I[GLMakie Atmosphere View]
    end
    
    style Simulation_Layer fill:#f9f,stroke:#333,stroke-width:2px
```

Sources: [README.md:12-16](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:41-45](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:57-61](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Logic and Implementation

### Router Dynamics
The simulation generates synthetic logits which are then processed to find the top-k experts. This is facilitated by the `simulate_router_topk_batch` function, which calculates entropy and confidence for a timeline of tokens. The result is a reconstructed activity matrix for every token in the sequence.

Key Functions:
- `simulate_router_topk_batch`: Computes batched top-k/entropy/confidence.
- `topk_matrix_for_token`: Returns a `n_blocks × top_k` matrix of expert indices.
- `activity_matrix_for_token`: Reconstructs the activity field for a specific token.

Sources: [README.md:53-61](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:125-135](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Activity Field Evolution
The activity field is updated through a "decay-boost-clamp" cycle. This ensures the visualization remains dynamic as the "play loop" ticks through tokens.

1.  **Decay**: Gradual reduction of previous activity values.
2.  **Boost**: Increasing activity for experts selected by the synthetic router (top-k).
3.  **Clamp**: Ensuring values stay within visualizable bounds.

This logic is implemented in `update_activity_field!`, which dispatches to specific kernels depending on the hardware backend.

```mermaid
sequenceDiagram
    participant P as Play Loop
    participant C as RouterFrameCache
    participant B as Backend (CPU/CUDA)
    
    P->>C: get_frame(cache, block, token_idx)
    C-->>P: Top-K Indices
    P->>B: update_activity_field!(activity_field, top_k)
    activate B
    Note over B: activity_decay_kernel!
    Note over B: topk_boost_kernel!
    Note over B: clamp_kernel!
    B-->>P: Updated Field
    deactivate B
```

Sources: [README.md:40-44](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:52-54](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## GPU Acceleration

While the CPU path is the reference implementation, CUDA kernels are used to accelerate the visual activity field updates. These kernels operate on `CuArray` structures when a `CUDABackend` is active.

### CUDA Kernels
- `activity_decay_kernel!`: Handles temporal fading of expert highlights.
- `topk_boost_kernel!`: Highlights the specific experts selected in the current frame.
- `clamp_kernel!`: Validates the range of the activity field.

Sources: [README.md:40-43](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:25-27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

### Target Hardware and Performance
The system is designed to support modern NVIDIA architectures, including Blackwell (`sm_120`). Performance is verified through a benchmark script (`examples/bench_cuda_atmosphere.jl`) that compares CPU and CUDA outputs to ensure a match within `atol=1e-5`.

Sources: [README.md:70-74](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:95-105](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Summary
Synthetic Logit Generation allows XAIDissectViz.jl to provide a high-fidelity interactive experience of the Grok-1 architecture's routing dynamics. By combining real structural metadata with simulated activity and accelerated kernels, the system visualizes MoE behavior (such as expert selection and router entropy) without violating the project's constraint of never loading or distributing proprietary model weights.

Sources: [README.md:10-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:83-91](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
