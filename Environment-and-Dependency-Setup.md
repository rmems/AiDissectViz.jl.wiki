<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-env-setup mirrored_by=KAI (2026-09-16 refresh) -->

# Environment and Dependency Setup

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [format/Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/format/Manifest.toml)
</details>

# Environment and Dependency Setup

The XAIDissectViz.jl environment is a pure Julia 1.12 development context designed for visualizing xai-dissect JSON reports. The project architecture explicitly excludes Node.js, Python, or Docker services, relying entirely on the Julia ecosystem for data processing and interactive visualization. Sources: [AGENTS.md:7-9](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [README.md:9-11](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

The setup supports two primary execution paths: a canonical CPU path for general development and a CUDA-accelerated path for GPU-intensive router simulations and visual kernel operations. The environment is managed through standard Julia `Project.toml` and pinned `Manifest.toml` files to ensure reproducible builds across local and CI environments. Sources: [README.md:14-15](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:120-123](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Runtime Requirements

The project specifies strict versioning for the Julia runtime and system-level graphics dependencies.

### Julia Versioning
The environment requires Julia version **1.12**. The specific pinned version in the project manifest is `1.12.6`. In cloud environments (such as Cursor Cloud), the runtime is typically located at `/opt/julia-install/julia-1.12.6/bin/julia` and symlinked to `/usr/local/bin/julia`. Sources: [AGENTS.md:11-13](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [Manifest.toml:3](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml), [format/Manifest.toml:3](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/format/Manifest.toml)

> [!NOTE]
> **Compatibility vs. pinned runtime.** The *package* declares `julia = "1.12"` compatibility in `Project.toml` (raised from 1.11 in [#50](https://github.com/rmems/XAIDissect_Viz.jl/pull/50), `44d781f`), so Julia 1.11 can no longer resolve it. The *development* Manifest pins Julia **1.12.6** as the reproducible dev/runtime image, and CI (`ci.yml`) runs `version: '1.12'`. Do not confuse the two: "Julia 1.12.6 required" describes the dev environment, not the package's supported Julia range.

### System Dependencies
For visualization and precomputation, particularly in headless Linux environments, the following system-level libraries are required:
*   `xvfb`: To provide a virtual X display context for GLMakie.
*   `libgl1`: OpenGL support.
*   `mesa-utils`: Graphics utilities.
Sources: [AGENTS.md:27-29](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:85-86](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Dependency Management

The project uses the standard Julia Package Manager (`Pkg`) for managing its dependency graph. Dependencies are categorized into core visualization libraries, data processing tools, and GPU acceleration modules.

### Core Dependencies
| Dependency | Version | Purpose |
| :--- | :--- | :--- |
| `GLMakie` | `0.13.10` | Primary interactive OpenGL-based plotting engine. |
| `Makie` | `0.24.10` | Data visualization ecosystem backbone. |
| `Graphs` | `1.14.0` | Management of MoE block and expert structures. |
| `JSON3` | `1.14.3` | High-performance parsing of xai-dissect reports. |
| `CUDA` | `6.1.0` | Optional GPU acceleration for SM_120 (Blackwell) architectures. |

Sources: [Project.toml:7-27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml), [Manifest.toml:985-1002](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml), [README.md:103-107](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Dependency Flow Diagram

The following diagram illustrates the flow from package instantiation to the active visualization state.

```mermaid
flowchart TD
    Start([Start Setup]) --> PkgInst[Pkg.instantiate]
    PkgInst --> EnvCheck{Check Display?}
    
    EnvCheck -- Headless --o Xvfb[xvfb-run -a]
    EnvCheck -- Standard --o StdPre[Pkg.precompile]
    
    Xvfb --> StdPre
    StdPre --> LoadViz[using XAIDissectViz]
    
    LoadViz --> BackendCheck{CUDA Functional?}
    BackendCheck -- Yes --> CUDAB[CUDABackend]
    BackendCheck -- No --> CPUB[CPUBackend]
    
    CUDAB --> Launch([Launch Atmosphere])
    CPUB --> Launch
```
The setup process prioritizes precompilation under an X context to ensure `GLMakie` is ready for interactive use. Sources: [AGENTS.md:19-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:55-75](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Environment Configuration

Configuration is primarily handled through environment variables and the Julia project system.

### Environment Variables
*   `XAI_DISSECT_REPORTS`: Specifies the path to the xai-dissect JSON report bundle. The system expects a directory containing 5 specific files. Sources: [README.md:21-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)
*   `XAIVIZ_CUDA_AVAILABLE`: Used to gate CUDA testing and loading. Setting this to `false` prevents the `CUDA.jl` package from being imported, which is useful for CPU-only CI environments. Sources: [REVIEW.md:92-94](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [REVIEW.md:139-142](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Initialization Commands
Standard initialization follows a specific sequence in the shell:

```bash
# Initialize the project environment and install dependencies
julia --project=. -e 'using Pkg; Pkg.instantiate()'

# Precompile GLMakie with a virtual display context
xvfb-run -a julia --project=. -e 'using Pkg; Pkg.precompile()'
```
Sources: [AGENTS.md:33-36](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:66-71](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## GPU and CUDA Support

The environment supports NVIDIA Blackwell architecture (`SM 12.0 / sm_120`). CUDA support is implemented as a "soft probe" to ensure the package remains functional on non-GPU systems.

### CUDA Verification Sequence
```mermaid
sequenceDiagram
    participant Julia as Julia Runtime
    participant Pkg as Package Manager
    participant CUDA as CUDA.jl
    participant Driver as NVIDIA Driver

    Julia->>Pkg: soft_probe(CUDA)
    Pkg-->>Julia: CUDA Package Present
    Julia->>CUDA: functional()
    CUDA->>Driver: Query Device Capability
    Driver-->>CUDA: SM 12.0 Detected
    CUDA-->>Julia: CUDABackend Available
```
The test suite gates CUDA paths using three layers: the `XAIVIZ_CUDA_AVAILABLE` environment variable, a soft package probe via `Base.find_package("CUDA")`, and a runtime check via `CUDA.functional()`. Sources: [REVIEW.md:137-148](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [README.md:65-68](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Testing Environment

The environment provides two modes for testing: local development and headless CI.

### Test Execution
*   **Standard Test**: `julia --project=. -e 'using Pkg; Pkg.test()'`
*   **Headless Test**: Uses `xvfb-run` to satisfy OpenGL requirements for visual kernels.
*   **Coverage**: `Pkg.test(coverage=true)` is used for CI workflows to generate reports for Codecov.
Sources: [AGENTS.md:37](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:73-77](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [REVIEW.md:92-98](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Summary
The XAIDissectViz.jl environment is a strictly versioned Julia 1.12 ecosystem. It leverages `GLMakie` for visualization, requiring an X display context (or `xvfb` emulation) for precompilation and GUI execution. The architecture supports optional CUDA acceleration, specifically targeting NVIDIA Blackwell SM_120 hardware, while maintaining a default CPU fallback for accessibility and CI stability. Sources: [AGENTS.md:40-43](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [README.md:51-54](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:105-110](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
