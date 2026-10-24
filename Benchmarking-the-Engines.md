<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-benchmarking mirrored_by=KAI (2026-09-16 refresh) -->

# Benchmarking the Engines

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [examples/bench_cuda_atmosphere.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/examples/bench_cuda_atmosphere.jl)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
</details>

# Benchmarking the Engines

## Introduction
Benchmarking the Engines refers to the performance evaluation and verification suite for the Grok-1 Mixture-of-Experts (MoE) atmosphere visualization. The primary goal is to measure the speedup and accuracy of the `CUDABackend` compared to the reference `CPUBackend` implementation when simulating router activity fields.

The benchmarking system ensures that the synthetic router dynamics—specifically the activity field updates involving decay, top-k boosting, and clamping—are consistent across different hardware architectures. This is critical for maintaining visual fidelity in the interactive atmosphere map while utilizing GPU acceleration when available.

Sources: [README.md:47-51](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [examples/bench_cuda_atmosphere.jl:1-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/examples/bench_cuda_atmosphere.jl)

## Execution Environment and Dependencies
The benchmarking engine operates within a pure Julia environment, specifically targeting Julia 1.12 (dev pin 1.12.6; package compat 1.12). It leverages specialized libraries for numerical computation and GPU acceleration.

### Core Dependencies
| Dependency | Purpose |
| :--- | :--- |
| `CUDA.jl` | Provides the interface for NVIDIA GPU acceleration and kernel execution. |
| `LinearAlgebra` | Used for fundamental mathematical operations. |
| `Random` | Generates synthetic data (weights and hidden states) for simulation. |
| `XAIDissectViz` | The core package containing the backend dispatch logic. |

Sources: [Project.toml:7-18](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml), [AGENTS.md:8-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

### Hardware Targeting
The engine is specifically validated for NVIDIA Blackwell architecture (`SM 12.0` / `sm_120`), such as RTX 50-series GPUs. Validation scripts check for `CUDA.functional()` and verify compute capability before proceeding with GPU benchmarks.

Sources: [REVIEW.md:92-105](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Benchmarking Architecture
The benchmarking flow compares the `CPUBackend` (reference) against the `CUDABackend` (accelerated). The process involves a "soft probe" to detect hardware availability followed by an execution loop.

### Benchmarking Workflow
The following diagram illustrates the logical flow of the benchmarking script:

```mermaid
flowchart TD
    Start[Start Benchmark] --> Probe[CUDA Soft Probe]
    Probe -->|Available| GPU_Path[Initialize CUDABackend]
    Probe -->|Unavailable| CPU_Only[Execute CPU-only Mode]
    
    GPU_Path --> Warmup[Warmup Kernels]
    Warmup --> Sync[CUDA.synchronize]
    Sync --> RunCPU[Measure CPU Time]
    RunCPU --> RunGPU[Measure GPU Time]
    RunGPU --> Verify[Verify Numerical Parity]
    Verify --> Report[Output Speedup Stats]
    
    CPU_Only --> RunCPU_Single[Measure CPU Performance]
    RunCPU_Single --> Report
```
The workflow involves a hardware detection phase, a warmup phase to eliminate JIT compilation overhead, and a verification phase to ensure the GPU results match the CPU reference within a defined tolerance.

Sources: [REVIEW.md:162-170](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [examples/bench_cuda_atmosphere.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/examples/bench_cuda_atmosphere.jl)

## Key Functions and Kernels
The benchmarking focuses on the `update_activity_field!` function, which acts as a dispatch wrapper for specific computational kernels.

### Activity Field Kernels
*   **`activity_decay_kernel!`**: Handles the temporal reduction of expert activity levels.
*   **`topk_boost_kernel!`**: Increases activity for experts selected by the router.
*   **`clamp_kernel!`**: Ensures activity values remain within valid visual bounds.

### Simulation Interface
The benchmark utilizes the `RouterFrameCache` to avoid redundant computations during the performance test. By precomputing per-token entropy and confidence via `simulate_router_topk_batch`, the benchmark isolates the performance of the activity field update itself.

Sources: [README.md:65-72](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:78-83](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Verification and Parity
A critical component of the engine is numerical verification. The benchmark script asserts that the maximum difference between CPU and CUDA results remains below a strict threshold.

```julia
# Verification logic from REVIEW.md
max_diff = maximum(abs.(Array(A_gpu) .- A_cpu))
println("CPU vs CUDA max diff: ", max_diff)
@assert max_diff < 1e-5 "CPU/CUDA mismatch: $max_diff"
```
Sources: [REVIEW.md:148-152](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [examples/bench_cuda_atmosphere.jl:60-65](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/examples/bench_cuda_atmosphere.jl)

## Performance Metrics
The system measures performance in terms of execution time per frame and total speedup.

| Metric | Description | Source File |
| :--- | :--- | :--- |
| `warmup` | Initial execution to compile kernels. | `bench_cuda_atmosphere.jl` |
| `atol` | Absolute tolerance for numerical parity (1e-5). | `README.md:88` |
| `FPS` | Frames Per Second achieved during GUI integration. | `README.md:104` |

Sources: [README.md:85-90](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:148-155](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Summary
Benchmarking the Engines provides a robust framework for validating the performance of the Grok-1 MoE visualization. By utilizing a dual-backend architecture and strict numerical verification, the project ensures that GPU acceleration provides significant performance gains (particularly for the Blackwell SM_120 architecture) without sacrificing the accuracy of the reference CPU implementation.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
