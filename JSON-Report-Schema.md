<!-- Cubic wiki source=rmems/XAIDissect_Viz.jl pageRef=page-json-schema mirrored_by=KAI (2026-09-16 refresh) -->

# JSON Report Schema

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/README.md)
- [AGENTS.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/AGENTS.md)
- [Project.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Project.toml)
- [REVIEW.md](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/REVIEW.md)
- [format/Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/format/Manifest.toml)
- [Manifest.toml](https://github.com/rmems/XAIDissect_Viz.jl/blob/b9edd6cf28130407ab0df831ba345a672811a6bb/Manifest.toml)
</details>

# JSON Report Schema

The JSON Report Schema defines the structure of data exported by the `xai-dissect` tool for visualization within `XAIDissectViz.jl`. These reports provide a detailed snapshot of the Grok-1 Mixture-of-Experts (MoE) architecture, focusing on the 64-block and 8-expert configuration. The reports serve as the primary input for the "Atmosphere" interactive map, allowing developers to explore model metadata without requiring the original model weights or running active inference.

Sources: [README.md:9-14](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:25-27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Bundle Architecture

A valid report consists of a "bundle" of five specific JSON files. The `load_report_bundle` function acts as a strict validator, requiring all five files to be present in the specified directory or checkpoint path. If any expected file is missing, the system will error rather than falling back to synthetic data.

Sources: [README.md:11-13](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:21-23](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

### Bundle Components and Flow

The following diagram illustrates the relationship between the `xai-dissect` exporter and the `XAIDissectViz.jl` loader.

```mermaid
flowchart TD
    subgraph XAI_Dissect[xai-dissect tool]
        A[Grok-1 Checkpoint] --> B[Extract Structure]
        B --> C[Emit JSON Reports]
    end

    subgraph Bundle[Report Bundle]
        C1[Routing.json]
        C2[Inventory.json]
        C3[Stats.json]
        C4[SAAQ-readiness.json]
        C5[Experts.json]
    end

    subgraph Viz[XAIDissectViz.jl]
        D[load_report_bundle]
        E[launch_atmosphere]
        F[RouterFrameCache]
    end

    C --> C1 & C2 & C3 & C4 & C5
    C1 & C2 & C3 & C4 & C5 --> D
    D --> E
    E --> F
```
The diagram shows how model metadata flows from a raw checkpoint through JSON reports into the interactive visualization environment.
Sources: [README.md:10-13](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:25-27](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:73-75](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

## Data Categories

The reports are categorized into five primary metadata domains that describe the MoE architecture:

| Report Type | Description | Key Metrics Included |
|:---|:---|:---|
| **Routing** | Data regarding the top-k expert selection and token routing. | Entropy, Confidence, Top-K indices. |
| **Inventory** | Structural layout of the 64 blocks and 8 experts. | Block IDs, Expert IDs, layer counts. |
| **Stats** | General performance and distribution statistics. | Min/Max/Mean activations, usage frequency. |
| **SAAQ-readiness** | Per-block risk/readiness assessment. | `risk_score`, `readiness`, `status` (`"critical"`/`"ok"`), rendered as the risk strip. |
| **Experts** | Metadata specific to individual expert neurons. | Weights metadata (labels only, no values). |

Sources: [README.md:10-10](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:72-76](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:120-125](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## In-Memory Representation

Once loaded, the JSON data is processed into several Julia structures to facilitate real-time animation and visualization.

### Router Metadata and Simulation
Because original weights are never loaded, `XAIDissectViz.jl` uses the report metadata to simulate router dynamics. The `RouterFrameCache` is used to precompute timeline data for interactive playback.

*   **simulate_router_topk_batch**: A function that generates entropy and confidence metrics based on report metadata.
*   **RouterFrameCache**: A structure used to store precomputed (block, token) states.
*   **update_activity_field!**: A core function (supporting both `CPUBackend` and `CUDABackend`) that applies decay, boost, and clamp operations to the activity field based on routing metadata.

Sources: [README.md:46-51](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:77-80](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:162-178](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

### Activity Field Logic

The visual representation of the report data follows a specific sequence of updates to simulate "activity" in the model blocks.

```mermaid
flowchart TD
    Start[Token Received] --> Decay[Activity Decay]
    Decay --> Boost[Top-K Expert Boost]
    Boost --> Clamp[Clamp Intensity 0.0-1.0]
    Clamp --> Render[Update Visualization]
```
The activity field updates are driven by real report metadata (Top-K selections) combined with synthetic activation levels (`W` and `h`).
Sources: [README.md:14-16](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:52-54](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [REVIEW.md:170-175](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/REVIEW.md)

## Implementation Constraints

The schema and its handling are governed by strict technical requirements defined in the project configuration:

*   **Serialization**: Uses `JSON3.jl` (version 1.14.3) for high-performance parsing of the report files.
*   **Data Structures**: Information is often represented as `n_blocks × n_experts` matrices (e.g., 64x8 for Grok-1).
*   **Validation**: The `XAIReportBundle` type ensures that the `XAI_DISSECT_REPORTS` environment variable points to a valid set of files.

Sources: [README.md:18-24](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [Project.toml:11](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Project.toml), [Manifest.toml:264-270](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/Manifest.toml)

## Conclusion
The JSON Report Schema serves as the decoupling layer between the heavy Grok-1 model and the lightweight `XAIDissectViz.jl` visualizer. By standardizing routing, inventory, and stats metadata into five mandatory JSON files, the system enables detailed architectural exploration and simulation of Mixture-of-Experts dynamics without compromising proprietary model weights.

Sources: [README.md:10-15](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md), [README.md:70-75](https://github.com/rmems/XAIDissect_Viz.jl/blob/main/README.md)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for v0.1.0 (main @ `b9edd6c`)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*
