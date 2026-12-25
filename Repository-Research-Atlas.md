# Repository research atlas

## December 2026 audit lesson

The December audit retired verified duplicate generated shader representations without removing features, kept provenance and exact path/object budget checks, and reconciled current docs with dated history. Distinguish current tree size, historical pack size and measured transfer. [Retrospective](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ENGINE_AUDIT_RETROSPECTIVE_2026-12-25.md).

**AI and production workflows:** [AI Creator](AI-Creator-Research) · [Unreal 5.9](Unreal-59-Research-Playbook).

Black Engine's public repository contains literature notes, design proposals, source code and dated evidence. Read them in that order when investigating how a feature evolved. Start with [current public status](https://github.com/kiacoder/black-engine/blob/main/docs/CURRENT_STATUS.md) for the checked-in scope; a historical milestone title alone cannot tell you what is qualified today.

| Track | Start at these public records | What not to infer |
|---|---|---|
| Geometry and scene submission | [Virtual geometry literature](https://github.com/kiacoder/black-engine/blob/main/research/01-geometry-virtualization-sota.md), [Black-Mesh source trace](https://github.com/kiacoder/black-engine/wiki/Black-Mesh-Research-Trace), [RHI compute contract](https://github.com/kiacoder/black-engine/blob/main/research/black-mesh-rhi-compute-contract-proposal.md) | A geometry atlas is not a proof of out-of-core streaming. |
| Light and shadows | [Horizon evidence trace](https://github.com/kiacoder/black-engine/wiki/Black-Horizon-Research-Trace), [dynamic GI literature](https://github.com/kiacoder/black-engine/blob/main/research/02-dynamic-gi-sota.md), [shadows and terrain](https://github.com/kiacoder/black-engine/blob/main/research/09-shadows-terrain.md) | Cached shadow visibility does not provide indirect lighting. |
| Radiance research | [DDGI reading](https://github.com/kiacoder/black-engine/blob/main/research/15-ddgi-culling.md), [radiance intervals and sparse probes](https://github.com/kiacoder/black-engine/blob/main/research/28-radiance-transport-deep-dive-2026-12-01.md) | A CPU reference or cited paper is not a native implementation. |
| Memory and reconstruction | [Memory and upscaler review](https://github.com/kiacoder/black-engine/blob/main/research/03-memory-and-upscaling-sota.md), [Virtual textures](https://github.com/kiacoder/black-engine/wiki/Virtual-Texturing-Research-Guide), [PSSR](https://github.com/kiacoder/black-engine/wiki/PSSR-Research-Guide) | Lower sampling cost does not prove lower residency churn or lower end-to-end latency. |
| 2D and creators | [Vector and sprite pipeline](https://github.com/kiacoder/black-engine/blob/main/research/29-2d-vector-rendering-and-sprite-pipeline-2026-12-01.md), [timeline design](https://github.com/kiacoder/black-engine/wiki/Cinematic-Time-and-Reproducible-Export), [procedural asset design](https://github.com/kiacoder/black-engine/wiki/Procedural-Asset-Validation) | Proposals and interchange examples do not imply a shipping editor. |
| Simulation, physics and audio | [Physics survey](https://github.com/kiacoder/black-engine/blob/main/research/05-physics.md), [characters](https://github.com/kiacoder/black-engine/blob/main/research/06-characters.md), [audio and VFX](https://github.com/kiacoder/black-engine/blob/main/research/10-audio-vfx.md) | Surveys compare open questions; they establish no feature parity. |
| Platforms and validation | [Platform planning](https://github.com/kiacoder/black-engine/blob/main/research/26-platform-production-research-2026-12-01.md), [acceptance design](https://github.com/kiacoder/black-engine/blob/main/research/27-acceptance-and-documentation-design-2026-12-01.md), [benchmark methods](https://github.com/kiacoder/black-engine/wiki/Validation-and-Benchmarks) | A fallback or design candidate is not verified on every vendor or browser. |

## Look up dates and coverage

- [Public document inventory](https://github.com/kiacoder/black-engine/wiki/Public-Document-Inventory) indexes tracked research, documentation and design Markdown as of this Wiki edition, including historical records. A link indicates discovery, not validation of everything in that document.
- [Original research index](https://github.com/kiacoder/black-engine/wiki/Original-Research-Index) is the shorter editorial map. [Coverage ledger](https://github.com/kiacoder/black-engine/blob/main/research/RESEARCH_COVERAGE_2026-12-01.md) reports work recorded at its own date.
- [Advances archive notes](https://github.com/kiacoder/black-engine/blob/main/research/17-advances-archive-catalog.md) describe the 2006–2026 course inventory and acknowledge gaps from changing archive formats. A metadata record is not a read transcript; an empty extraction is not an empty year.

## Reader’s evidence checklist

1. **Literature:** Record edition and page or section. Keep authors' benchmarks separate from ours.
2. **Design:** State the problem, assumptions, alternatives, and what would make the preferred approach fail.
3. **Source:** Use the public tree or a pinned commit. Separate a code path from its active configuration.
4. **Validation:** Record hardware, driver, build, input, assertions and limitations. A proposed follow-up remains proposed until it runs.

Start with the [implementation evidence guide](https://github.com/kiacoder/black-engine/wiki/Implementation-Evidence-Guide) to compare dated research with code and fresh test results.

## Native interchange lessons and reusable qualification (2026-12-22)

Read retrospective for source contracts, chronology, negative tests and methods; playbook for next format; AI transfer for research-to-implementation benchmark design.

[Engineering retrospective](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_ENGINEERING_LESSONS.md) | [Importer qualification playbook](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_IMPORTER_QUALIFICATION_PLAYBOOK.md) | [AI authoring transfer](https://github.com/kiacoder/black-engine/blob/main/docs/research/ASSET_IMPORT_AI_AUTHORING_TRANSFER_2026-12-22.md) | [Batch 10 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_10.md)

## Blender Lab and community MCP dual benchmark (2026-12-23)

A complete 1,766-cue English caption review of Unreal Sensei's 70-minute tutorial identified the separate official Blender Lab MCP; local Blender 5.2/5.3 add-ons are the Siddharth Ahuja community implementation. The prior audit remains valid for community source only. The new dual benchmark freezes both source implementations, evaluates identical isolated scene fixtures through actual MCP calls, records editability, latency, numeric/render parity, errors and capability limits, and separates transport tests from AI art quality. The creator roadmap now explicitly prioritizes reference selection, segmented asset manifests, graybox, editable modular geometry, local catalog reuse, typed material variants, scoped repair, native runtime proof and opt-in external generation. No new production readiness claim. [Detailed source review and protocol](Blender-MCP-Dual-Benchmark).

## Measured MCP and Marso benchmark results (2026-12-23)

The controlled Windows benchmark ran four real MCP sessions using identical Blender scripts and reverse order; all exported the same GLB bytes, identical independent editable geometry/animation data, and zero pairwise render pixel differences. Query medians approximately 51-54 ms on both. Official Lab provided 26 negotiated tools and community 13; different scope, not capability ranking. Marso source inventory 34 skills; four reviewed local helpers tested without external provider access, including an observed nonfinite-box validation gap. Production and AI visual generation claims remain unqualified. [Measured report](Blender-MCP-Dual-Benchmark).
