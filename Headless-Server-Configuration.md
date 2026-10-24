<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-headless-config mirrored_by=KAI (2026-09-16 refresh) -->

# Headless Server Configuration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
</details>

# Headless Server Configuration

Headless Server Configuration in the XAIDissectViz.jl project refers to the environment setup and execution strategies required to run, test, and precompile the package on Linux systems without a physical monitor. Because the project utilizes GLMakie for interactive 3D visualizations, it requires an X display context even when no user interface is being actively viewed by a human.

The configuration ensures that the pure Julia codebase—which visualizes xai-dissect JSON reports for the Grok-1 MoE architecture—can maintain CI/CD pipelines and development workflows in remote environments. It distinguishes between visual components like `launch_atmosphere()` and non-visual APIs like `simulate_router_frame` to optimize resource usage on headless hosts.
Sources: [AGENTS.md:5-7](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [README.md:9-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Environment Architecture

The headless architecture relies on a virtual framebuffer (`xvfb`) to satisfy the OpenGL and X11 requirements of GLMakie. While non-visual APIs can run directly on the CPU without additional wrappers, any task involving precompilation or GUI launching must be proxied through a virtual display.

### Component Interaction Flow

The following diagram illustrates how Julia interacts with the system dependencies to establish a headless environment:

```mermaid
flowchart TD
    subgraph Host_System[Headless Linux Host]
        Xvfb[xvfb-run Virtual Framebuffer]
        GL[libgl1 / Mesa-utils]
    end

    subgraph Julia_Runtime[Julia 1.12.6]
        Pkg[Pkg.instantiate / Pkg.precompile]
        XAIViz[XAIDissectViz.jl]
    end

    Xvfb -->|Provides X Display| Pkg
    GL -->|OpenGL Context| Xvfb
    Pkg -->|Precompiles| XAIViz
    XAIViz -->|Smoke Load| CPU[Direct CPU Execution]
```

This setup allows the package to perform "Smoke Loads" and test executions where visual output is not strictly required but the underlying graphical libraries must still initialize.
Sources: [AGENTS.md:21-27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:46-51](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## System Dependencies and Runtime

Specific system-level libraries are required to support the headless execution of GLMakie and CUDA-based simulations.

| Dependency | Purpose | Requirement Level |
| :--- | :--- | :--- |
| `xvfb` | Virtual X server for headless display context | Required for Precompile/GUI |
| `libgl1` | OpenGL vendor-neutral dispatch library | Required for Graphics |
| `mesa-utils` | Mesa GL utilities for software rendering | Required for Headless GL |
| `Julia 1.12.6` | Pinned dev runtime version in `Manifest.toml` (package compat Julia 1.12) | Mandatory |
| `NVIDIA Drivers` | Required for Blackwell SM_120 acceleration | Optional (Fallback to CPU) |

Sources: [AGENTS.md:9-11, 29-31](), [Manifest.toml:4](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml)

## Execution Workflows

Headless workflows are categorized by whether they require a display context.

### Virtual Display Operations
Precompilation and the interactive GUI demo require `xvfb-run` to avoid initialization errors.

```bash
# Precompilation on headless Linux
xvfb-run -a julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.precompile()'

# Running a GUI demo headlessly
xvfb-run -a julia --project=. examples/grok_atmosphere_cuda_demo.jl
```
Sources: [AGENTS.md:21-27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:97-98](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Direct CPU Operations
Once precompiled, the package can perform report loading and router simulation without a virtual display.

```bash
# Headless smoke load (no display required)
julia --project=. -e 'using XAIDissectViz; println("ok")'

# Full test suite (CPU only)
julia --project=. -e 'using Pkg; Pkg.test()'
```
Sources: [AGENTS.md:27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:53-56](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## CUDA and GPU Gating logic

In headless server environments, GPU availability may vary. The system uses a three-layer gating mechanism to ensure stability whether a Blackwell-architecture GPU is present or not.

```mermaid
sequenceDiagram
    participant Env as Environment Variable
    participant Probe as Soft Probe (CUDA.jl)
    participant HW as Hardware / Driver
    
    Env->>Probe: XAIVIZ_CUDA_AVAILABLE=false
    Note over Probe: Return false immediately
    
    Env->>Probe: XAIVIZ_CUDA_AVAILABLE=true (or unset)
    Probe->>HW: Base.find_package("CUDA")
    alt CUDA not installed
        Probe-->>Env: Return false
    else CUDA installed
        Probe->>HW: CUDA.functional()
        HW-->>Probe: Success (Driver + GPU detected)
        Probe-->>Env: Return true
    end
```

On CI servers (like GitHub Actions), the environment variable `XAIVIZ_CUDA_AVAILABLE=false` is used to ensure zero CUDA overhead and prevent attempts to load GPU-specific kernels.
Sources: [REVIEW.md:121-135](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [README.md:53-55](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Summary of Configuration Commands

The following table summarizes the commands used to maintain the headless server environment.

| Task | Bash Command | Context |
| :--- | :--- | :--- |
| Install Dependencies | `julia --project=. -e 'using Pkg; Pkg.instantiate()'` | Standard Shell |
| Headless Precompile | `xvfb-run -a julia --project=. -e 'using Pkg; Pkg.precompile()'` | Virtual Display |
| Test Execution | `julia --project=. -e 'using Pkg; Pkg.test()'` | CPU Headless |
| Formatting Check | `julia --project=format -e 'using JuliaFormatter; exit(format(".") ? 0 : 1)'` | Separate Env |

Sources: [AGENTS.md:33-40](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:50-60](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

Headless configuration is essential for the `XAIDissectViz.jl` project to bridge the gap between heavy 3D visualization requirements and standard automated server environments. By combining `xvfb-run` with tiered CUDA gating, the project maintains high performance on GPU-equipped workstations while remaining fully functional for CPU-only validation.
Sources: [AGENTS.md:57-61](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [README.md:46-48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
