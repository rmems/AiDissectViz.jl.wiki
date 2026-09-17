<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-strict-loading mirrored_by=KAI (2026-09-16 refresh) -->

# Strict Data Loading Policy

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
- [format/Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/format/Manifest.toml)
</details>

# Strict Data Loading Policy

The Strict Data Loading Policy of XAIDissectViz.jl ensures that the visualization suite operates exclusively on legitimate metadata exported from the `xai-dissect` tool. This policy is fundamental to the project's goal of visualizing Grok-1 Mixture-of-Experts (MoE) architectures without handling, redistributing, or requiring proprietary model weights.

The policy mandates that the system only loads real JSON reports. It specifically prohibits the use of synthetic or in-memory fallback bundles for the primary visualization logic, ensuring that any visual representation is grounded in actual model report data.

Sources: [README.md:9-13](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:19-21](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Core Principles of Data Handling

The data loading architecture is built around three primary constraints:
1.  **Strict JSON Validation**: The loader expects a specific set of 5 JSON files. If any are missing, the system throws an error instead of falling back to default or generated data.
2.  **No Weight Redistribution**: The package does not load or vendor Grok-1 weights from disk. It visualizes structure, routing, and inventory metadata rather than performing model inference.
3.  **Separation of Metadata and Simulation**: While real report metadata defines the environment (blocks, experts, stats), the visual dynamics (activity fields) are simulated using synthetic inputs (`W` and `h`) to provide an animated experience without needing weight tensors.

Sources: [README.md:11-13](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:46-48](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [AGENTS.md:5-7](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md)

## Data Loading Architecture

The following diagram illustrates the workflow of the strict loader when interacting with external filesystem data.

```mermaid
flowchart TD
    Start[Init load_report_bundle] --> EnvCheck{Check Path}
    EnvCheck --> |Dir path| FileCheck{Check for 5 JSONs}
    EnvCheck --> |Run root| SubDirCheck[Navigate to exports/ckpt_label/]
    SubDirCheck --> FileCheck
    FileCheck --> |Missing Files| Err[Throw Error: Strict Policy Violation]
    FileCheck --> |All Present| Load[Parse JSON to XAIReportBundle]
    Load --> Success[Initialize Visualization]
```
The loader can point either at a directory containing the JSONs directly or a "run root" directory where it expects a specific subdirectory structure (`exports/<ckpt_label>/*.json`).
Sources: [README.md:19-25](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Mandatory Report Files
The `load_report_bundle` function requires exactly 5 expected files. These reports cover different aspects of the Grok-1 architecture.

| Report Type | Purpose |
| :--- | :--- |
| **Routing** | Contains metadata regarding expert selection and router dynamics. |
| **Inventory** | Details the structural components and parameter distribution. |
| **Stats** | Provides numerical metrics and performance indicators. |
| **SAAQ-Readiness** | Assesses the state of the model for specific analysis pipelines. |
| **Experts** | Metadata specific to individual expert blocks within the MoE. |

Sources: [README.md:9-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:11-12](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Component Roles and Boundaries

The project maintains a strict boundary between the visualization tool and the data source (`xai-dissect`).

### System Dependencies and Environment
The loading policy is supported by a specific Julia environment. The project is a pure Julia package with no external Docker or Python services allowed for data processing.

*   **Julia Version**: Package compatibility is **Julia 1.11** (`Project.toml`); the development Manifest pins **1.12.6** for consistent JSON3 parsing and Makie rendering behavior.
*   **Headless Context**: For environments without a display (CI/CD), precomputation and loading can occur, but visual GUI launch requires `xvfb-run`.

Sources: [AGENTS.md:5-11](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/AGENTS.md), [Manifest.toml:3-5](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml), [format/Manifest.toml:3-5](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/format/Manifest.toml)

### Data Flow for Visualization
Once the strict loading is complete, data flows into the `RouterFrameCache`.

```mermaid
sequenceDiagram
    participant FS as Filesystem (JSON)
    participant LB as load_report_bundle
    participant RFC as RouterFrameCache
    participant ATM as Atmosphere GUI

    FS->>LB: 5 JSON Files
    LB->>RFC: Metadata (Experts/Blocks)
    Note over RFC: simulate_router_topk_batch
    RFC->>ATM: Precomputed Timeline (top-k/entropy)
    ATM->>ATM: Update Activity Field (Visual Only)
```
Visual activity fields (`update_activity_field!`) use `CuArray`s for acceleration when available, but the source of the structural layout remains the strictly loaded JSON metadata.
Sources: [README.md:46-52](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:119-125](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Conclusion
The Strict Data Loading Policy serves as both a technical requirement for structural accuracy and a legal safeguard against the accidental distribution of proprietary model weights. By enforcing a "real-JSON-only" requirement, XAIDissectViz.jl ensures that its "Atmosphere" view is an accurate reflection of Grok-1 metadata produced by xai-dissect.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
