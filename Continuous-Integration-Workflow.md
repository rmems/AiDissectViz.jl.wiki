<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-ci-workflow mirrored_by=KAI (2026-09-16 refresh) -->

# Continuous Integration Workflow

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [format/Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/format/Manifest.toml)
</details>

# Continuous Integration Workflow

The Continuous Integration (CI) workflow for XAIDissectViz.jl is designed to automate the validation, testing, and formatting of the pure Julia codebase. It ensures that the visualization tool for Grok-1 Mixture-of-Experts (MoE) reports remains functional across different compute backends while maintaining strict adherence to the project's dependency pins and code quality standards. 

Sources: [AGENTS.md:5-7](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [README.md:5-9](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

The workflow primarily executes on GitHub Actions using a headless Linux environment. It handles complex dependencies such as GLMakie, which requires a virtual display context, and provides gated paths for both CPU-only environments and GPU-accelerated environments using CUDA.jl.

Sources: [AGENTS.md:21-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:61-63](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## CI Architecture and Environment

The test job picks its runner by event: `pull_request` runs (including forks) use GitHub-hosted `ubuntu-latest`, while push and manual-dispatch runs (which require write access) are routed to the project's `self-hosted` runner, so untrusted fork code never reaches the self-hosted machine. The separate `format.yml` workflow always runs on `ubuntu-latest`. CI is configured to use Julia version 1.12.6, as pinned in the project manifest. The environment is strictly "pure Julia," explicitly avoiding the installation of Node.js, Python, or Docker services.

Sources: [AGENTS.md:9-11](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [AGENTS.md:43-44](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:61](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### System Dependencies and Headless Execution
Because the project uses `GLMakie` for interactive visualizations, the CI environment must provide an OpenGL context even when running headlessly. This is achieved by installing `xvfb`, `libgl1`, and `mesa-utils`.

```mermaid
flowchart TD
    Start[CI Trigger] --> Deps[Install System Deps]
    Deps --> Xvfb[Install xvfb, libgl1, mesa-utils]
    Xvfb --> JuliaPkg[Julia Pkg Instantiate]
    JuliaPkg --> Precomp[Precompile with xvfb-run]
    Precomp --> RunTests[Execute Test Suite]
    RunTests --> Coverage[Upload to Codecov]
```
The diagram shows the sequential requirement for system-level graphics libraries before Julia precompilation can succeed for the visualization modules.

Sources: [AGENTS.md:21-28](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:65-68](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Workflow Stages

### 1. Initialization and Environment Setup
The workflow starts by instantiating the Julia project environment. It uses the `Project.toml` and `Manifest.toml` files to ensure reproducible builds. A specific separate environment located in the `/format` directory is used for code style checks.

Sources: [REVIEW.md:53-54](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [format/Manifest.toml:1-5](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/format/Manifest.toml)

### 2. Precompilation
Precompilation is a critical step due to the `GLMakie` dependency. It must be wrapped in `xvfb-run` to provide the necessary X display context for visual kernels.

Sources: [AGENTS.md:21-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [REVIEW.md:71-72](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### 3. Testing and Gating Logic
The test suite is designed to be hardware-aware. In the standard CI environment, GPU features are gated using environment variables to prevent failures on non-GPU runners.

| Gate Component | Mechanism | CI Behavior |
| :--- | :--- | :--- |
| `XAIVIZ_CUDA_AVAILABLE` | Environment Variable | Set to `false` to skip CUDA imports |
| `Base.find_package("CUDA")` | Soft Probe | Skips `@eval using CUDA` if package is missing |
| `CUDA.functional()` | Runtime Check | Gracefully skips GPU tests if no driver is found |

Sources: [REVIEW.md:61](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [REVIEW.md:143-149](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### 4. Code Quality and Static Analysis
The workflow integrates several third-party analysis tools to monitor PR health and code security.

Sources: [REVIEW.md:7-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

```mermaid
graph TD
    PR[Pull Request] --> Codacy[Codacy Static Analysis]
    PR --> Aikido[Aikido Security]
    PR --> Gitar[Gitar Approval]
    Codacy -- Flag --> Fail[Action Required]
    Aikido -- Pass --> CheckNext[Next Step]
    Gitar -- Approve --> Ready[Ready for Review]
```
Diagram showing the parallel execution of code quality and security scanners during the CI process.

## Key CI Commands

The following commands are executed during the remote CI process on GitHub Actions:

| Step | Command |
| :--- | :--- |
| **System Deps** | `sudo apt-get install -y xvfb libgl1 mesa-utils` |
| **Precompile** | `xvfb-run -a julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.precompile()'` |
| **Smoke Load** | `julia --project=. -e 'using XAIDissectViz; println("ok")'` |
| **Tests** | `XAIVIZ_CUDA_AVAILABLE=false julia --project=. -e 'using Pkg; Pkg.test(coverage=true)'` |
| **Formatting** | `julia --project=format -e 'using JuliaFormatter; exit(format(".") ? 0 : 1)'` |

Sources: [REVIEW.md:53-59](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md), [REVIEW.md:65-79](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Automated Code Coverage
After the test suite completes, the workflow uses the `julia-processcoverage` action. Results are uploaded to **Codecov** to track the percentage of the codebase exercised by tests. The coverage report specifically monitors the different execution paths for the `CPUBackend` and (where applicable) the `CUDABackend`.

Sources: [README.md:3](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:74-81](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## CI/CD Tooling
The repository standardizes three code-quality tools (RM-71 / #38, documented in `AGENTS.md`):

| Tool | Where it runs | What it checks |
| :--- | :--- | :--- |
| **Aqua.jl** | Inside `Pkg.test` (`test/runtests.jl` "Code Quality" testset) | `Aqua.test_all` with `ambiguities = true`, `piracies = false` (CUDA `@eval` augmentation is intentional), `stale_deps = false` (lazily loaded deps are not imported at module init) |
| **JuliaFormatter** | Dedicated `format.yml` workflow, separate `format/` project env | `.JuliaFormatter.toml` (default style, margin 92); workflow fails on any formatting diff |
| **Coverage.jl** | `ci.yml` via `Pkg.test(coverage=true)` | `lcov.info` generated by `julia-processcoverage`, uploaded to Codecov (`fail_ci_if_error: false`) |

Sources: [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [test/runtests.jl](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/test/runtests.jl)

## Conclusion
The XAIDissectViz.jl CI workflow ensures that the visualization engine remains robust by enforcing pinned dependencies and providing a virtualized graphics environment for automated testing. By employing multi-layered gating for CUDA features, it allows for a single unified test suite that can run on both standard CPU-based CI runners and specialized GPU development environments.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*

---

*Last updated: October 14, 2026 · Updated by: Wiki Keeper (Grok Bot) · Code reference: `af31e2a` (main)*
