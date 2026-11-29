# AiDissectViz.jl

![A wall of crystalline expert tiles and a sweeping translucent activation heatmap](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/XAIDissect_Viz.jl?branch=main)

**Grok-1 MoE Atmosphere** — interactive visualization of xai-dissect reports for the 64-block, 8-expert Grok-1 Mixture-of-Experts architecture.

| | |
|--|--|
| **Version** | 0.1.0 |
| **Original overview revision** | `44d781f` (2026-10-23, #50) |
| **License** | MIT OR Apache-2.0 (`LICENSE`, `LICENSE-MIT`, `LICENSE-APACHE`; `license` field in `Project.toml`) |
| **Julia package** | `XAIDissectViz` |
| **Julia** | Package compat starts at 1.13. Development and CI use 1.13.2. |
| **Repo** | https://github.com/rmems/XAIDissect_Viz.jl |
| **Live wiki** | https://github.com/rmems/XAIDissect_Viz.jl/wiki |
| **Cubic AI Wiki** | https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl |

## License

Dual-licensed MIT OR Apache-2.0 at your option, added in [#50](https://github.com/rmems/XAIDissect_Viz.jl/pull/50) (`44d781f`): `LICENSE` holds the dual-license notice, with full texts in `LICENSE-MIT` and `LICENSE-APACHE`, and `Project.toml` now carries `license = "MIT OR Apache-2.0"` and lists Raul Cardenas Montoya as author. The project never vendors model weights, CUDA binaries, or other proprietary artifacts.

## Attribution

- **Maintained by:** KAI (2026-09-16 refresh)
- **Primary outline source:** Cubic AI Wiki — mirrored into this GitHub wiki
- **Package source of truth:** https://github.com/rmems/XAIDissect_Viz.jl @ `b9edd6c`

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Introduction](Introduction) | Cubic `page-intro` |
| [Quick Start Guide](Quick-Start-Guide) | Cubic `page-quick-start` |
| [Project Scope & Limitations](Project-Scope-and-Limitations) | Cubic `page-scope` |
| [System Architecture Overview](System-Architecture-Overview) | Cubic `page-arch-overview` |
| [Backend Selection: CPU vs CUDA](Backend-Selection-CPU-vs-CUDA) | Cubic `page-cpu-cuda` |
| [Interactive Atmosphere Viewer](Interactive-Atmosphere-Viewer) | Cubic `page-atmosphere` |
| [Router Dynamics Simulation](Router-Dynamics-Simulation) | Cubic `page-router-dynamics` |
| [Router Frame Caching Engine](Router-Frame-Caching-Engine) | Cubic `page-frame-cache` |
| [XAI-Dissect Report Loader](XAI-Dissect-Report-Loader) | Cubic `page-report-loader` |
| [JSON Report Schema](JSON-Report-Schema) | Cubic `page-json-schema` |

## All pages

- [Introduction](Introduction)
- [Quick Start Guide](Quick-Start-Guide)
- [Project Scope & Limitations](Project-Scope-and-Limitations)
- [System Architecture Overview](System-Architecture-Overview)
- [Backend Selection: CPU vs CUDA](Backend-Selection-CPU-vs-CUDA)
- [Interactive Atmosphere Viewer](Interactive-Atmosphere-Viewer)
- [Router Dynamics Simulation](Router-Dynamics-Simulation)
- [Router Frame Caching Engine](Router-Frame-Caching-Engine)
- [XAI-Dissect Report Loader](XAI-Dissect-Report-Loader)
- [JSON Report Schema](JSON-Report-Schema)
- [Strict Data Loading Policy](Strict-Data-Loading-Policy)
- [GLMakie Visualization Canvas](GLMakie-Visualization-Canvas)
- [Interactive GUI Controls](Interactive-GUI-Controls)
- [Rendering Risk & Readiness Heatmaps](Rendering-Risk-and-Readiness-Heatmaps)
- [CPU Backend Implementation](CPU-Backend-Implementation)
- [CUDA Backend Implementation](CUDA-Backend-Implementation)
- [GPU Visual Kernels](GPU-Visual-Kernels)
- [Batch Processing & Top-K Selection](Batch-Processing-and-Top-K-Selection)
- [Grok-1 Architecture Mapping](Grok-1-Architecture-Mapping)
- [Synthetic Logit Generation](Synthetic-Logit-Generation)
- [Environment and Dependency Setup](Environment-and-Dependency-Setup)
- [Headless Server Configuration](Headless-Server-Configuration)
- [Testing and Gating Strategy](Testing-and-Gating-Strategy)
- [Continuous Integration Workflow](Continuous-Integration-Workflow)
- [Cursor Cloud Development Guide](Cursor-Cloud-Development-Guide)
- [Customizing Visuals and Metrics](Customizing-Visuals-and-Metrics)
- [Benchmarking the Engines](Benchmarking-the-Engines)

## Quick start

```julia
using XAIDissectViz
ENV["XAI_DISSECT_REPORTS"] = "/path/to/exports"
bundle = load_report_bundle(ENV["XAI_DISSECT_REPORTS"])
backend = cuda_available() ? CUDABackend() : CPUBackend()
launch_atmosphere(bundle; backend = backend)
```

## Sources

- Package: https://github.com/rmems/XAIDissect_Viz.jl @ `b9edd6c`
- Cubic AI Wiki: https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl

---

*Last updated: 2026-09-16*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/XAIDissect_Viz.jl) · package tip `b9edd6c` (main @ 0.1.0)*

## Refresh references

- Wiki updates by Codex (OpenAI).
- [Source revision checked](https://github.com/rmems/AiDissectViz.jl/tree/e9637608e8601b078f3b218a5ed7b1e5cd3d8237).
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/XAIDissect_Viz.jl?branch=main) under the former repository name.
