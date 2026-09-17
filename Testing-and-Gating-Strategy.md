<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-testing mirrored_by=KAI (2026-09-16 refresh) -->

# Testing and Gating Strategy

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
- [format/Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/format/Manifest.toml)
</details>

# Testing and Gating Strategy

XAIDissectViz.jl employs a multi-layered testing and gating strategy designed to ensure compatibility across diverse environments, ranging from headless CI runners to high-performance GPU workstations. The strategy focuses on validating the visualization of Grok-1 Mixture-of-Experts (MoE) architecture reports while strictly separating model weights from simulation logic.

The core of the strategy involves environmental gating to manage hardware dependencies, specifically for CUDA acceleration and OpenGL rendering requirements for GLMakie. This allows the package to maintain a "pure Julia" profile without external service dependencies while providing optimized performance on supported hardware.

Sources: [AGENTS.md:3-8](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [README.md:10-18](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Test Execution and Automation

Testing is primarily conducted via the standard Julia package manager. The project supports various execution modes including local development, headless CI, and targeted GPU validation.

### Core Testing Workflow
Tests are designed to run headlessly on CPU by default. A specialized environment variable, `XAI_DISSECT_REPORTS`, is used to gate tests that require real JSON report bundles. If this variable is unset, the system is designed to skip those specific tests gracefully or use hand-built minimal bundles for benchmarking.

```mermaid
flowchart TD
    Start[Start Test Command] --> EnvCheck{Check Env Vars}
    EnvCheck --> |XAI_DISSECT_REPORTS set| FullTest[Load Real Report Bundles]
    EnvCheck --> |XAI_DISSECT_REPORTS unset| SmokeTest[Run Smoke Load/Synthetic Tests]
    FullTest --> GPUGate{CUDA Available?}
    SmokeTest --> GPUGate
    GPUGate --> |Yes| CUDAPath[Execute CUDA Kernels]
    GPUGate --> |No| CPUPath[Execute CPU Fallbacks]
    CUDAPath --> Finish[Collect Results/Coverage]
    CPUPath --> Finish
```
The diagram shows the decision logic used during test execution to determine which hardware paths and data assets are utilized.
Sources: [AGENTS.md:20-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:120-130](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [README.md:100-110](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Key Validation Commands

| Task | Bash Command | Purpose |
| :--- | :--- | :--- |
| Standard Test | `julia --project=. -e 'using Pkg; Pkg.test()'` | Runs full test suite (CPU by default). |
| Coverage Test | `julia --project=. -e 'using Pkg; Pkg.test(coverage=true)'` | Generates coverage data for Codecov. |
| Formatting | `julia --project=format -e 'using JuliaFormatter; exit(format(".") ? 0 : 1)'` | Ensures code style compliance. |
| Precompilation | `xvfb-run -a julia --project=. -e 'using Pkg; Pkg.precompile()'` | Handles OpenGL context requirements on headless Linux. |

Sources: [REVIEW.md:65-80](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [AGENTS.md:27-32](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

## Multi-Layered CUDA Gating

The project implements a three-tier gating mechanism to manage NVIDIA Blackwell (SM 12.0) and other GPU architectures. This ensures that the `CUDA.jl` dependency does not cause overhead or failures in non-GPU environments.

### Gating Mechanisms

1.  **Environment Variable Gate:** `XAIVIZ_CUDA_AVAILABLE=false` forces `cuda_available()` to return false immediately, preventing any attempt to import `CUDA.jl`.
2.  **Soft Probe Gate:** Uses `Base.find_package("CUDA")` to check for the package existence before attempting an `@eval using CUDA`.
3.  **Runtime Functional Gate:** Executes `CUDA.functional()` to verify the presence of working drivers and hardware.

Sources: [REVIEW.md:165-180](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### CUDA Validation Logic
For environments where GPUs are present, targeted kernels are validated against CPU reference implementations.

```mermaid
sequenceDiagram
    participant TestRunner
    participant Backend as "backend.jl"
    participant CUDA as "CUDA.jl"
    TestRunner->>Backend: update_activity_field!()
    Backend->>Backend: check cuda_available()
    alt CUDA functional
        Backend->>CUDA: Launch CUDA Kernels
        CUDA-->>Backend: Result (CuArray)
    else CPU Fallback
        Backend->>Backend: Execute CPU Reference
    end
    Backend-->>TestRunner: Return Result
    Note over TestRunner, Backend: Compare Results (atol=1e-5)
```
The sequence diagram illustrates how the system dispatches tasks between CPU and GPU backends while maintaining numerical consistency.
Sources: [REVIEW.md:140-160](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [README.md:55-65](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## CI/CD and Remote Gating

The GitHub Actions workflow enforces specific environmental constraints to simulate a production-ready headless environment.

*   **Platform:** `ubuntu-latest` with Julia 1.12.
*   **System Dependencies:** Installation of `xvfb`, `libgl1`, and `mesa-utils` is required for GLMakie precompilation.
*   **Gating:** `XAIVIZ_CUDA_AVAILABLE` is explicitly set to `false` in CI to ensure zero CUDA overhead.
*   **Smoke Load:** A specific "headless smoke load" step confirms that `XAIDissectViz` can be imported and initialized without an X display.

Sources: [REVIEW.md:84-100](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [AGENTS.md:34-38](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

## Code Analysis Gating

In addition to functional tests, the project utilizes static analysis and PR gating tools to maintain code quality:
*   **Codacy:** Performs static code analysis. Gating failures occur if "Boundaries and Constraints" are missing or if stale test commands (e.g., `include("test/runtests.jl")`) are used instead of `Pkg.test()`.
*   **Aikido Security:** Automated security scanning.
*   **JuliaFormatter:** Gated via the `format/` sub-project to ensure consistent syntax across the repository.

Sources: [REVIEW.md:12-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [format/Manifest.toml:48-55](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/format/Manifest.toml)

## CI/CD Tooling

The repo standardizes three code-quality tools (documented in `AGENTS.md`, RM-71 / #38):

*   **Aqua.jl** — runs inside the test suite (`test/runtests.jl`, `"Code Quality"` testset) as `Aqua.test_all(XAIDissectViz; ambiguities = true, piracies = false, stale_deps = false)`. Ambiguity detection is on; piracy checks are off (the CUDA `@eval` augmentation is intentional, not piracy); stale-dep checks are off because `CUDA`, `GLMakie`, `GraphMakie`, `Graphs`, `Observables`, and `Makie` are loaded lazily via `@eval using` in guarded branches rather than imported at module init.
*   **JuliaFormatter** — style enforcement via `.JuliaFormatter.toml` (default style, margin 92). `format.yml` runs `JuliaFormatter.format(".")` in a separate `format/` project environment (avoiding dependency conflicts) and fails the workflow on any formatting diff.
*   **Coverage.jl** — CI runs `Pkg.test(coverage=true)`; the `julia-processcoverage` action produces `lcov.info`, uploaded to Codecov (`fail_ci_if_error: false`).

Sources: [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [test/runtests.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/test/runtests.jl), [format.yml](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/.github/workflows/format.yml)

## Summary of Constraints
The gating strategy strictly adheres to a "No-Model-Weights" policy. Tests are prohibited from loading or redistributing Grok-1 weights, and all simulations (Router dynamics) use synthetic input on top of real report metadata.

Sources: [README.md:12-20](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:40-45](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
