<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-cpu-backend mirrored_by=KAI (2026-09-16 refresh) -->

# CPU Backend Implementation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/backend.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/src/backend.jl)
- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)

</details>

# CPU Backend Implementation

The CPU Backend in XAIDissectViz.jl serves as the canonical and reference implementation for simulating the visual activity field of the Grok-1 Mixture-of-Experts (MoE) architecture. Its primary purpose is to process xai-dissect JSON reports and animate router dynamics—specifically routing, entropy, and expert selection—without requiring specialized hardware like NVIDIA GPUs.

This implementation ensures that the visualization suite remains functional on standard hardware, headless Linux servers (via `xvfb-run`), and within Continuous Integration (CI) environments where CUDA support is unavailable. While a `CUDABackend` exists for acceleration, the CPU path is the default fallback and is used to verify the mathematical accuracy of GPU-based kernels.

Sources: [README.md:12-16](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:30-31](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:21-22](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

## Architecture and Dispatch

The system utilizes Julia's multiple dispatch to choose between different hardware backends. The `CPUBackend` is a concrete type used to trigger specialized methods for activity field updates.

```mermaid
flowchart TD
    subgraph Dispatch_Layer
        A[update_activity_field!] --> B{Backend Type}
    end
    B -- CPUBackend --> C[Sequential CPU Logic]
    B -- CUDABackend --> D[Parallel GPU Kernels]
    C --> E[Final Activity Matrix]
    D --> E
```
The diagram above illustrates how the `update_activity_field!` function routes logic based on the selected backend.

Sources: [src/backend.jl:47-60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl), [README.md:43-46](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Key Data Structures
The CPU backend operates on several critical structures to maintain state during visualization:

| Structure | Description | Source |
| :--- | :--- | :--- |
| `CPUBackend` | A singleton type used for dispatching tasks to the host processor. | [src/backend.jl:47](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl) |
| `RouterFrameCache` | Precomputes per-token top-k, entropy, and confidence at launch to reduce real-time overhead. | [README.md:48-52](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md) |
| `Activity Matrix` | An `n_blocks × n_experts` matrix (typically `64 × 8`) representing synthetic neuron/expert activation levels. | [README.md:42-43](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:143-145](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md) |

## Activity Field Logic

The CPU implementation of `update_activity_field!` follows a three-step mathematical process to simulate the "atmosphere" or activity of the model's experts.

### 1. Decay Phase
The activity matrix is first reduced by a decay factor. This simulates the fading of expert activation over time (tokens). On the CPU, this is performed as a standard vectorized multiplication.
Sources: [src/backend.jl:48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl), [README.md:78](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### 2. Top-K Boosting
Using the precomputed `topk_matrix_for_token`, the backend identifies which experts were selected by the router for the current token. These specific experts receive a "boost" to their activity values.
Sources: [src/backend.jl:50-57](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl), [README.md:60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### 3. Clamping
Finally, the values are clamped (typically between 0.0 and 1.0) to ensure the visualization remains within valid color/intensity ranges.
Sources: [README.md:78](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:154](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

```mermaid
sequenceDiagram
    participant App as "Visualization Loop"
    participant Cache as "RouterFrameCache"
    participant CPU as "CPUBackend"
    
    App->>Cache: get_frame(block, token)
    Cache-->>App: Top-K Indices
    App->>CPU: update_activity_field!(CPUBackend(), matrix, indices)
    activate CPU
    Note over CPU: 1. Apply Decay (matrix * 0.9)
    Note over CPU: 2. Add Boost to Top-K Experts
    Note over CPU: 3. Clamp values [0, 1]
    CPU-->>App: Updated Matrix
    deactivate CPU
```
The sequence diagram shows the interaction between the play loop, the precomputed cache, and the CPU execution logic.

## Environment and Dependencies

The CPU backend is designed to run with minimal external system dependencies, though visual rendering requires an OpenGL context.

*   **Julia Version:** Requires Julia 1.12 for development (pinned in `Manifest.toml`); package compat is Julia 1.12 (`Project.toml`).
*   **Headless Operation:** On Linux servers without a monitor, `xvfb-run` is used to provide a virtual X display for `GLMakie` (the visualization engine) even when calculations are performed on the CPU.
*   **Testing:** The `Pkg.test()` suite runs on the CPU by default. CUDA tests are gracefully skipped if no GPU is detected or if `XAIVIZ_CUDA_AVAILABLE=false` is set in the environment.

Sources: [AGENTS.md:9-11](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [AGENTS.md:25-28](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:62-67](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [Project.toml:27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml)

## API Reference

The following functions constitute the core of the CPU-compatible public API for backend operations:

| Function | Purpose |
| :--- | :--- |
| `simulate_router_topk_batch` | Generates batched entropy and expert selection data for the cache. |
| `build_frame_cache` | Fills the `RouterFrameCache` for a specified number of tokens. |
| `topk_matrix_for_token` | Returns an `n_blocks × top_k` Int32 matrix of active experts. |
| `activity_matrix_for_token` | Reconstructs the activity state at a specific token index. |

Sources: [README.md:58-64](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [src/backend.jl:47-60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/src/backend.jl)

## Conclusion

The CPU Backend Implementation is the foundational execution path for `XAIDissectViz.jl`. By providing a mathematically identical reference to the accelerated GPU path, it ensures the Grok-1 MoE visualization is accessible, testable in standard CI environments, and reliable across various hardware configurations. Its architecture relies on precomputing expensive router dynamics into a cache, allowing the CPU to handle real-time animation of the activity field through simple decay and boost operations.

Sources: [README.md:42-45](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:158-160](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
