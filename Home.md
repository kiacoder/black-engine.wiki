# Kiacoder Graphics & Rendering Wiki

## 24–25 December 2026: audit and engineering lessons

100/179 scoped audit remedies verified at [f8fb86a](https://github.com/kiacoder/black-engine/commit/f8fb86afa3c197a488843c3e8e46faa9ade8b6d8); GPU 35 and Core 44 carry over. A real Windows F2 Scene Editor, native framebuffer verification, 26/26 NVDA labels and active high contrast were qualified, and Project Horizon replaced Alpine as the current public preview. Read the [detailed retrospective](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ENGINE_AUDIT_RETROSPECTIVE_2026-12-25.md) or [wiki summary](https://github.com/kiacoder/black-engine/wiki/Audit-Repair-Retrospective-2026-12-25).

## Native interchange lessons and reusable qualification (2026-12-22)

GLB, glTF, FBX, OBJ and MTL are complete at the owner-approved native importer milestone. Ten batches established the validated CPU reference, native GPU residency and ordinary Scene PBR shadow parity, .bchar v2 native glTF curves / FBX event-aware sampling, versioned storage, real Win32 bone-key/weight editability and a verified source-free package. Batch 10 passed 58/58 Windows archive entry checks, 18/18 native tests, 33/33 CPU cases on each OS, and both hosted CI workflows. Full-spec semantics, independent clean retail GUI and physical Linux graphics remain open.

[Engineering retrospective](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_ENGINEERING_LESSONS.md) | [Importer qualification playbook](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_IMPORTER_QUALIFICATION_PLAYBOOK.md) | [AI authoring transfer](https://github.com/kiacoder/black-engine/blob/main/docs/research/ASSET_IMPORT_AI_AUTHORING_TRANSFER_2026-12-22.md) | [Batch 10 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_10.md)

**Batch 6:** [Native FBX rig, GPU skinning and playback](Skeletal-Animation-and-Skinning), verified on RTX 4060 for D3D12/Vulkan with synchronous readback. Full renderer/editor qualification remains open.

**Batch 5:** [Skeletal Animation and Skinning](Skeletal-Animation-and-Skinning) adds native GLB/glTF CPU deformation verified against Blender; FBX skeletal, GPU, editor and morph support remain open.

**Project history:** [Development History](Development-History) | [Full 288-commit ledger](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ENGINE_COMMIT_LEDGER_2026-12-22.md).

**Batch 3:** [Expanded importer evidence and remaining full-coverage gates](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_03.md) adds sparse glTF, OBJ shading/object groups, FBX tangent/material and authored node motion, plus shared CPU JPEG. Full skeletal/morph/editable hierarchy/render/cook support remains open.

**Batch 2:** [Expanded static import and full-coverage checklist](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_02.md) covers multi-part GLB/glTF/FBX/OBJ, standalone MTL, multiple glTF buffers, normalized UVs, FBX local/embedded base PNG, and validated Windows native CPU Scene ownership. Full scene/animation/material/codec/render support remains open.

**Implemented Batch 1:** [Essential 3D interchange](https://github.com/kiacoder/black-engine/wiki/Essential-3D-Interchange) documents the tested Windows/Linux static CPU subset for GLB/glTF, FBX and OBJ/MTL; full visual/editor/runtime gates remain open.

**Asset interoperability:** [Black Asset Pipeline](https://github.com/kiacoder/black-engine/wiki/Black-Asset-Pipeline) links the 98 selected targets and cross-platform roadmap.

**Cinematics:** [Camera blocking and native capture](https://github.com/kiacoder/black-engine/wiki/Camera-Blocking-and-Native-Capture).

## Black Engine research checkpoint

[AI Creator](AI-Creator-Research) · [Unreal 5.9 lessons](Unreal-59-Research-Playbook). Start with verified evidence and the proposed benchmarks; the AI Creator is not shipped.

An independent technical reference for building and studying graphics systems: from the equations behind a pixel through real-time renderer architecture, asset production, and reproducible experiments. Black Engine is a worked example, not the boundary of the subject.

## Learn by building

Start with [Learn computers and graphics](https://github.com/kiacoder/black-engine/wiki/Learn) for fifteen hands-on lessons and a capstone. You can run them without Black Engine.

Follow the [graphics workshop](https://github.com/kiacoder/black-engine/wiki/Graphics-Workshop) for a guided sequence and a capstone that generates two reference images.

## Deeper reference

- **Math and visibility:** [Coordinate spaces](https://github.com/kiacoder/black-engine/wiki/Coordinate-Spaces) and [Depth buffers](https://github.com/kiacoder/black-engine/wiki/Depth-Buffers).
- **From bytes to frame:** [Memory layout](https://github.com/kiacoder/black-engine/wiki/Memory-Layout-for-Graphics), [GPU synchronization and frame graphs](https://github.com/kiacoder/black-engine/wiki/GPU-Synchronization-and-Frame-Graphs), and [Material import](https://github.com/kiacoder/black-engine/wiki/Material-Import-Checklist).
- **Light and motion:** [Monte Carlo light transport](https://github.com/kiacoder/black-engine/wiki/Monte-Carlo-Light-Transport) and [Temporal debugging](https://github.com/kiacoder/black-engine/wiki/Temporal-Debugging-Playbook).
- **Find what broke:** [Rendering bug triage](https://github.com/kiacoder/black-engine/wiki/Rendering-Bug-Triage) pairs visible symptoms with small test scenes.

## Start with a question

| If you want to understand… | Start here |
|---|---|
| How triangles become pixels | [Image formation](https://github.com/kiacoder/black-engine/wiki/Image-Formation), [GPU architecture](https://github.com/kiacoder/black-engine/wiki/GPU-Architecture) |
| How engines draw complex scenes | [Geometry and visibility](https://github.com/kiacoder/black-engine/wiki/Geometry-and-Visibility), [Terrain and procedural worlds](https://github.com/kiacoder/black-engine/wiki/Terrain-and-Procedural-Worlds) |
| Why surfaces, light and weather look the way they do | [PBR materials](https://github.com/kiacoder/black-engine/wiki/Materials-and-Lighting), [Shadows](https://github.com/kiacoder/black-engine/wiki/Shadows-and-Visibility), [GI](https://github.com/kiacoder/black-engine/wiki/Global-Illumination), [Ray tracing](https://github.com/kiacoder/black-engine/wiki/Ray-Tracing-and-Acceleration), [Textures](https://github.com/kiacoder/black-engine/wiki/Textures-and-Sampling), [Atmosphere](https://github.com/kiacoder/black-engine/wiki/Atmosphere-and-Volumes) |
| Why images ghost, shimmer, clip or look washed out | [Temporal reconstruction](https://github.com/kiacoder/black-engine/wiki/Temporal-Reconstruction), [Color and HDR](https://github.com/kiacoder/black-engine/wiki/Color-and-HDR) |
| How the same principles apply to art and video | [2D and vector rendering](https://github.com/kiacoder/black-engine/wiki/2D-and-Vector-Rendering), [Animation and assets](https://github.com/kiacoder/black-engine/wiki/Animation-and-Asset-Pipelines) |
| How to prove a change is better | [Validation and benchmarks](https://github.com/kiacoder/black-engine/wiki/Validation-and-Benchmarks), [Research record template](https://github.com/kiacoder/black-engine/wiki/Research-Record-Template) |

## Research library

Read the [source-by-source research guides](https://github.com/kiacoder/black-engine/wiki/Research-Library) or use the [repository research atlas](https://github.com/kiacoder/black-engine/wiki/Repository-Research-Atlas) to trace an idea from a paper to a public implementation or a dated test. The [public document inventory](https://github.com/kiacoder/black-engine/wiki/Public-Document-Inventory) indexes the original material.

## Kiacoder's work

- [Research and inventions register](https://github.com/kiacoder/black-engine/wiki/Research-and-Inventions): own designs, experiments, evidence class and open questions.
- [Original research index](https://github.com/kiacoder/black-engine/wiki/Original-Research-Index): existing notes by topic, including negative findings and proposal tracks.
- [Black Engine case studies](https://github.com/kiacoder/black-engine/wiki/Black-Engine-Case-Studies): measured examples with boundaries, not product claims.
- [Primary sources](https://github.com/kiacoder/black-engine/wiki/Primary-Sources) and [glossary](https://github.com/kiacoder/black-engine/wiki/Glossary).

## How to read and contribute

Reference articles explain general concepts and point to specifications, original papers and author presentations. Project findings report what was actually tested. A prototype, an accepted bounded milestone and a proposal are labeled separately. Measurements should include hardware, workload and a matching baseline; never substitute a screenshot for evidence it cannot provide.

This edition adds source-guided research, original experiment traces, and a public document inventory. Coverage of other topics varies by article. See [Contributing](https://github.com/kiacoder/black-engine/blob/main/.github/CONTRIBUTING.md) to report an error or propose an article. Third-party sources retain their terms; the wiki links to them rather than rehosting papers or slides.

**Batch 4:** [Native GLB/glTF transform motion](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_04.md) samples LINEAR, STEP and CUBICSPLINE CPU poses. Editable rigs, skinning, morphs, visual/cook acceptance remain open.

**Batch 7:** [GPU-resident animation, state graph, root translation, morph and crowd qualification](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_07.md). Direct native flat preview, portable CPU fallback and actual proof; full Scene/PBR, editable animation, full file-format and physical Linux GPU qualification remain open.

**Batch 8:** [Scene GPU PBR animation and format fidelity](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_08.md). [Batch 9 production acceptance](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_09_PLAN.md) is qualified for the bounded runtime profile below; broader acceptance remains open; no universal format conformance claim.

## Batch 9 asset runtime qualification (2026-12-22)

Native cooked .bchar static/animated assets, BSX v3 eight-influence storage, native Win32 character inspector, per-actor GPU residency lifecycle and licensed interchange corpus now have scoped acceptance evidence. The 11-asset offline Windows package passed 46/46 entry checks on RTX 4060 Vulkan/Direct3D 12 CPU/GPU paths; the identical cooked assets passed Linux CPU playback. Full format conformance, arbitrary source curves, full rig/mesh authoring, advanced animated render modes, clean-machine packaging and physical Linux graphics remain open. BAP-F001/F002/F003 are not marked fully complete. See [Batch 9 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_09.md).

## Batch 10: asset production qualification (2026-12-22)

Cooked .bchar v2 preserves supported native glTF curves exactly (v1 reader compatibility); FBX adds authored event/STEP boundary sampling and mixed rigid/skinned geometry. Core UV1 and shared OBJ/MTL material UV transforms expanded; native inspector now supports additive existing-bone TRS keys, numeric normalized vertex weights, clip transitions and persistent undo/redo. Static CRT, independent Fox GLB, dense 32-actor Scene PBR tests and source-independent offline archive verification were added. Windows and Linux CPU/headless suites are green; full specification coverage, rig/topology/paint-brush authoring, diverse clean retail GUI and physical Linux GPU remain unqualified. See [Batch 10 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_10.md).

## Essential native import milestone: COMPLETE (2026-12-22)

Owner marked the five essential extensions complete for their **verified native importer/runtime profile** after Batch 10. BAP-F001, F002 and F003 are closed at this milestone (three grouped roadmap entries, five unique file extensions); not a certification of every vendor extension or production-ready engine as a whole.

| Extension | Native scope | Milestone |
| --- | --- | --- |
| `.glb` | Binary glTF static meshes, materials, rig/morph animation and native curves | Complete |
| `.gltf` | JSON glTF and supported dependencies, same declared native rig/material profile | Complete |
| `.fbx` | Supported native binary/ASCII rigid and skeletal assets, textures, morphs, event-aware cooked animation | Complete |
| `.obj` | Native polygon mesh, UV/normal/tangent and material partitions | Complete |
| `.mtl` | Native supported material definitions, image maps, shared planar UV transforms | Complete |

Evidence: [Batch 10](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_10.md), 58/58 fresh-package checks, 18/18 native tests, 33/33 CPU on each OS, 13 cooked assets, [Windows CI](https://github.com/kiacoder/black-engine/actions/runs/51086097327) and [Linux CI](https://github.com/kiacoder/black-engine/actions/runs/51086097533) both green on `65197e3`. Windows native Vulkan/D3D12 ordinary PBR CPU/GPU; Linux portable CPU/headless. Full-format conformance, unsupported advanced material/FBX/OBJ semantics, clean retail GUI and physical Linux GPU remain separately tracked. BAP-F095 and F098 are broader material coverage tasks and stay open; the supported MTL/glTF material importer itself is included in this completed milestone.

Read the complete wiki mirrors: [Native Interchange Engineering Lessons](Native-Interchange-Engineering-Lessons) | [Importer Qualification Playbook](Importer-Qualification-Playbook) | [Asset Import and AI Authoring Transfer](Asset-Import-and-AI-Authoring-Transfer).

## Scene interchange geometry cache Batch 1 (2026-12-22)

BAP-F004 OpenUSD (.usd/.usda/.usdc/.usdz) has a working explicit pinned SDK bridge, F005 Blender (.blend) a trusted-local pinned Blender GLB-to-native cook bridge, and F006 Alembic (.abc) a working optional native C++ Ogawa SDK importer including changing topology. Shared .bgcache exact authored sample/previous-sample hold runtime, source-free Windows and Linux CPU packages; actual native Windows Vulkan and D3D12 ordinary PBR captures. Windows 18/18 fresh-package entry checks and Linux 5/5 passed locally. Full-format, Linux host Blender, native Linux graphical and production isolation/large streaming gates remain open; the three roadmap rows stay unchecked. [Technical evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_SCENE_INTERCHANGE_BATCH_01.md).

[Scene interchange and geometry cache](Scene-Interchange-and-Geometry-Cache).

## Scene interchange Batch 2 (2026-12-22)

Expanded confined USD composition/layer-only USDZ, packed PBR and mixed rigid/skinned Blender scenes, concave Alembic face partitions and sequential cook, stable-slot cache interpolation. 36/36 selected engine regressions each OS, 26/26 Windows and 7/7 Linux CPU fresh-package checks; native Windows Vulkan/D3D12 raster proof. All three production rows remain open. [Detailed results](https://github.com/kiacoder/black-engine/wiki/Scene-Interchange-Batch-2) | [Production acceptance matrix](https://github.com/kiacoder/black-engine/wiki/Scene-Interchange-Production-Gates).

## Scene interchange Batch 3 (2026-12-22)

Batch 3 verifies bounded USD PBR maps, textured USDZ, eager payload and offset clocks, public and untouched Blender source assets and independent native material oracle. 36/36 selected engine regressions each OS; 39/39 Windows and 10/10 Linux CPU source-free package checks. USD vs independent glTF 11 of 614400 different pixels, peak one RGB intensity. All format production rows remain open. [Detailed results](https://github.com/kiacoder/black-engine/wiki/Scene-Interchange-Batch-3).

## Scene interchange Batch 4 (2026-12-22)

Batch 4 verified the real Blender 5.2.2 host on Windows and WSL Linux, explicitly opted-in Zstd compressed source files, bounded evaluated Mirror/Array/Triangulate chains and independent rig palettes. All three new GLB/native assets byte-identical across OS; max Blender/native geometry error 0.36 micrometres. 36/36 native, 16/16 portable and 28 real host checks per OS; 57/57 Windows and 15/15 Linux CPU fresh package checks. F005 remains open for broader semantics, hostile source isolation, editor/reimport and physical Linux GPU. [Detailed Batch 4 results](https://github.com/kiacoder/black-engine/wiki/Scene-Interchange-Batch-4).

**Compatibility target:** [Blender 5.3.0](https://www.blender.org/releases/5-3/) (released Nov 10, 2026) and newer 5.2 LTS maintenance builds must be independently qualified on Windows and Linux; only 5.2.2 is currently verified.

## Blender 5.3 stable qualification (2026-12-22)

Blender 5.3.0 stable and 5.2.2 LTS are qualified for the declared mesh/PBR/armature/evaluated modifier route on Windows and WSL. 32/32 actual source-to-host matrix cases each platform, 24 accepted + 8 precise downgrade refusals; earlier 5.2 source works unchanged on 5.3. All eight real 5.3 fixtures have identical GLB/BCHAR payloads across OS; 57/57 Windows and 15/15 CPU Linux package checks pass. Other source semantics and security/reimport remain open. [Full compatibility matrix](https://github.com/kiacoder/black-engine/wiki/Scene-Interchange-Blender-53).

## Scene interchange Batch 5 (2026-12-22)

Batch 5 verifies native animated inherited Alembic visibility/property clocks, explicit v2 mixed zero-part visibility frames, single-frame bounded disk streaming with validated ranges, and genuine 5.3 DCC archive data. On a 64 MiB archive peak process memory fell about 89.6% Windows/82.4% Linux with exact replay hashes. 73/73 Windows and 23/23 Linux CPU fresh-package checks; real native GPU visible/empty/reappearance matched independently staged floor-only reference. Blender exporter hidden-frame timing discrepancy is documented explicitly. All production rows remain open. [Detailed Batch 5 evidence](https://github.com/kiacoder/black-engine/wiki/Scene-Interchange-Batch-5).

## Scene interchange Batch 6 (2026-12-22)

Batch 6 adds bounded worker launch/cancellation, strict Linux isolation for self-contained USD and native Alembic, explicitly refused unsupported strict routes, upgraded Pillow 13.0.0, libjpeg-turbo 3.2.2 and Alembic 1.8.13, malformed-file and exact cooked replay verification. Blender 5.2.2/5.3.0 remains verified in trusted authoring mode; actual strict Blender background startup is not qualified. The Windows worker is not an OS filesystem/network sandbox. All three production rows stay open for security/platform, semantic coverage, reimport and final release gates. [Batch 6 evidence](Scene-Interchange-Batch-6).

## Scene interchange Batch 7 (2026-12-23)

Batch 7 adds the editor-facing scene asset registry with stable UUID, content-addressed cooked revisions, source/dependency/tool provenance, stale detection, bounded transactional reimport and rollback, cooperative cancellation and revision-bound character overlay namespaces. Twelve unit checks and seven real workflow scenarios per Windows/WSL passed, including strict-positive WSL USDZ/Alembic and intentional Windows strict refusals. Native Vulkan/D3D12 editor handoff restored all three original images per API bit-for-bit after source removal. All three format production rows remain open for final qualification, broader semantics, host security, complete GUI and physical Linux graphics. [Batch 7 evidence](Scene-Interchange-Batch-7).

## Scene interchange Batch 8 (2026-12-23)

Batch 8 final planned qualification verifies an independently authored Blender DCC workload (36 parts, 33,152 triangles) through all six source extensions, three repeat cooks per OS, exact cross-platform asset hashes, exact 36 per-authored-path USD mesh/material payloads, strict WSL closed USDZ/native ABC, and 19-asset fresh packages (86/86 Windows, 28/28 WSL Linux CPU). Six public USD cases include four intentional unsupported refusals; two genuine upstream Alembic HDF5 archives refuse. Bounded trusted workflows are qualified, but all three production rows remain open because broader semantics, full host isolation, GUI, p99/physical Linux GPU and exact-revision hosted gates remain. [Qualification report](Scene-Interchange-Batch-8).

## Scene interchange Batch 9 (2026-12-23)

Batch 9 adds explicit USD Skel classicLinear animation baking through pinned 26.11 SDK into native source-free geometry caches. Genuine RiggedSimple (50 authored poses) and RiggedFigure (2 authored, 31 resampled poses) pass independent position/normal oracles on Windows and WSL including strict Linux with exact cooked hashes; two-root local composition, source-free registry rollback and actual native Vulkan/D3D12 render verified. Default unsupported rig refusal remains. This is a baked animation lane, not native editable USD joints or arbitrary UsdSkel. Full production rows stay open. [Qualification report](Scene-Interchange-Batch-9).

## Scene interchange Batch 10 (2026-12-23)

Batch 10 implements explicit native editable OpenUSD classicLinear rigs through the pinned SDK into GLB joint hierarchy/TRS/4-8 influence skinning and native .bchar. Genuine public rigs, Z-up centimeters, eight influences and independent palettes pass native deformation oracles on Windows and WSL bounded/strict; Vulkan/D3D12 GPU skinning and Win32 bone/weight editing, save/reopen, registry reimport/rollback pass. Native blended-affine normal policy differs from SDK-weighted normals; physical Linux GPU, broad source semantics, strict Windows and full editor/release qualification remain open. Blender/Alembic scope is unchanged; BAP-F004/F005/F006 remain unchecked. [Batch 10 evidence](Scene-Interchange-Batch-10).

## Scene interchange Batch 11 (2026-12-23)

Batch 11 closes the bounded editable USD source-normal convention gap with weighted individual joint inverse transposes in C++ CPU, Vulkan/D3D12 compute and resident PBR, serialized in backward-compatible .bchar v3; ordinary assets still write v2. Native dense/sparse UsdSkel blend shapes and animated weights are retained, independently checked against the actual USD SDK across six cases and 214 time evaluations per Windows/WSL route. 36/36 selected CPU regressions each OS; 12 native render runs and both Win32 inspector paths pass. Full source semantics, strict Windows, physical Linux graphics and release gates remain open; Blender/Alembic scope unchanged. BAP-F004/F005/F006 remain unchecked. [Batch 11 evidence](Scene-Interchange-Batch-11).

## Scene interchange Batch 12 (2026-12-23)

Batch 12 qualifies mapped USD mesh-local palettes, reordered sparse animation joints with rest fallback, corrective inbetween native morph tracks, and actual USD binary16 scale interpolation in .bchar v4 (v1-v3 readers remain compatible). Real 20-joint/19-mesh-joint/4-animated-joint and six-morph test; 239 time evaluations per Windows/WSL route, 36/36 selected CPU regressions each OS and 12 real native render runs plus both Win32 inspector proofs. Source logical shape editing, broader USD/Blender/Alembic semantics and platform/security/release gates remain open. BAP-F004/F005/F006 remain unchecked. [Batch 12 evidence](Scene-Interchange-Batch-12).

## Scene interchange Batch 13 (2026-12-23)

Batch 13 qualifies native OpenUSD morph-only assets without a synthetic source skeleton, and mixed skeletal, morph and rigid animation in one cooked scene. Canonical independently sampled translation, orientation and scale tracks retain parent-child hierarchy; dense, sparse and corrective in-between morphs use the native runtime. Three independent routes evaluated 435 source/runtime sample times, Windows and WSL CPU suites passed 36/36 each, and 18 physical Windows GPU/CPU render runs plus four actual inspector edit/reset/undo proofs passed. All F004-F006 production gates remain open; no full specification or physical Linux GPU claim. [Batch 13 evidence](Scene-Interchange-Batch-13).

## Blender Lab and community MCP dual benchmark (2026-12-23)

A complete 1,766-cue English caption review of Unreal Sensei's 70-minute tutorial identified the separate official Blender Lab MCP; local Blender 5.2/5.3 add-ons are the Siddharth Ahuja community implementation. The prior audit remains valid for community source only. The new dual benchmark freezes both source implementations, evaluates identical isolated scene fixtures through actual MCP calls, records editability, latency, numeric/render parity, errors and capability limits, and separates transport tests from AI art quality. The creator roadmap now explicitly prioritizes reference selection, segmented asset manifests, graybox, editable modular geometry, local catalog reuse, typed material variants, scoped repair, native runtime proof and opt-in external generation. No new production readiness claim. [Detailed source review and protocol](Blender-MCP-Dual-Benchmark).

## Measured MCP and Marso benchmark results (2026-12-23)

The controlled Windows benchmark ran four real MCP sessions using identical Blender scripts and reverse order; all exported the same GLB bytes, identical independent editable geometry/animation data, and zero pairwise render pixel differences. Query medians approximately 51-54 ms on both. Official Lab provided 26 negotiated tools and community 13; different scope, not capability ranking. Marso source inventory 34 skills; four reviewed local helpers tested without external provider access, including an observed nonfinite-box validation gap. Production and AI visual generation claims remain unqualified. [Measured report](Blender-MCP-Dual-Benchmark).

## Sensei environment workflow source audit (2026-12-23)

[Research and native Creator acceptance backlog](Sensei-Environment-Workflow): pinned source inventory, scoped scene edits, object-level comparison, geometry/material and kit gates, review convergence, safe worker design and cross-platform playable-environment qualification. Source research only; no external generation was executed and no importer production gate is closed by this work.

## Scene interchange Batch 14 (2026-12-23)

Batch 14 preserves original named USD logical morph drivers and nonzero primary/in-between knots in GLB metadata and backward-readable .bchar v5. Native Win32 inspector edits one logical scalar, resolves the correct signed adjacent knot coefficients, leaves other drivers unchanged, and verifies exact edit/clear/Undo pixel restoration on Vulkan and Direct3D 12. Three Windows/WSL routes passed 63 independent edit comparisons (maximum error 4.68428e-7), 435 original animation samples and registry checks; four native GPU editor runs passed. Older v2/v4 assets reopened; ordinary glTF/FBX direct morph edits unchanged. This supersedes the logical-overlay gap in Batch 13; cross-node/partition synchronization, source curve reauthoring, mapped baked/native parity, broader format semantics, strict Windows, physical Linux hardware GPU and clean release gates remain open. BAP-F004/F005/F006 remain unchecked. [Batch 14 evidence](Scene-Interchange-Batch-14).

## Scene interchange Batch 15 (2026-12-23)

Batch 15 extends the explicit baked USD route to reordered sparse joint mappings, dense/sparse morph targets, signed corrective inbetweens, morph-only and mixed animated scenes. Shared SDK shape validation and original authored knot-event timing preserve parity. Windows trusted and WSL strict each pass 91 baked samples across five independent fixtures, 5 explicit-time snapshots, 5 source-free caches and all five byte-identical cross-platform cache hashes; maximum native/baked position difference 2.93031e-06 m. Four physical Windows GPU cache-render runs yield 12 distinct temporal checkpoints. This closes bounded mapped baked/native parity, not full production qualification. Cross-partition synchronized editor changes, broader source semantics, strict Windows, physical Linux graphics and release gates remain open. BAP-F004/F005/F006 remain unchecked. [Batch 15 evidence](Scene-Interchange-Batch-15).

## Scene interchange Batch 16 (2026-12-23)

Batch 16 retains one native GLB node/mesh and logical weights channel per actual USD morph source mesh across multiple material primitives, not one override per subset. Source path groups preserve separate materials, skin/rigid binding and independent same-name drivers. Windows and strict WSL each pass 55 native pose checks, 14 signed edits, 31 baked/native checks and 212 shared source seam vertices with zero printed positional gaps; both cases have byte-identical GLB/character/cache packages across platforms. Four actual Vulkan/D3D12 resident GPU edit/reset/Undo proofs pass with visible changes in all three material colors. This closes bounded partition synchronization, not full production readiness. General transform/shader/composition, source authoring, host security, physical Linux GPU and release gates remain open. BAP-F004/F005/F006 remain unchecked. [Batch 16 evidence](Scene-Interchange-Batch-16).

## Scene interchange Batch 17 (2026-12-23)

Batch 17 preserves bounded USD rigid/morph animated xform stacks through native exact operation chains: animated paired pivots, vector/axis TRS, orient inverses, all six Euler orders and multi-turn rotation subdivision, static affine shear and reset hierarchy inheritance. Windows and strict WSL each pass 1664 independent source/native matrix comparisons, 104 native pose checks, 14 logical edits and 32 baked/native samples, with max matrix scalar error 9.2194e-07; both GLB/character/cache outputs byte-identical. Eight physical Windows Vulkan/D3D12 readback and resident editor runs pass, max CPU/GPU component difference 1.19209e-07; six prior fixtures per OS preserve exact artifact hashes. Animated skinned ancestry and nonrepresentable animated matrix/inverse scale remain outside the bounded native lane, and full production gates stay open. BAP-F004/F005/F006 remain unchecked. [Batch 17 evidence](Scene-Interchange-Batch-17).

## Scene interchange Batch 18 (2026-12-23)

Batch 18 qualifies animated USD skeleton-root ancestry and nonidentity geometry bind in the bounded classicLinear native lane: skeleton world moves once, reset and shared carrier preserve independent palettes, mapped sparse/eight-weight rig animation, constant-influence mesh, linked material morphs and rigid siblings. Windows and strict WSL each pass 7540 source/native joint/world matrix comparisons, 298 native pose samples, 21 logical edits, 142 baked/native checks and 194880 exact cache-to-baked-GLB triangle corners. All three native GLB/character outputs match across OSes; two baked cache hashes differ but exhaustive decoded max position difference is 2.63418e-09 m with exact topology/materials. Twelve real Vulkan/D3D12 GPU runs pass with maximum CPU/GPU component difference 2.38419e-07. This closes bounded moving skeletal ancestry, not full production readiness. Inherited binding, face-varying normals, DQS, source semantics, strict Windows, physical Linux GPU and release gates remain open. BAP-F004/F005/F006 remain unchecked. [Batch 18 evidence](Scene-Interchange-Batch-18).

## Scene interchange Batch 19 (2026-12-23)

Batch 19 qualifies inherited USD classicLinear skeleton/animation relationships and authored face-varying normals, including indexed normal primvars, shared-point hard edges, sparse mapped palettes, nonidentity skin bind, signed logical morph changes, and reversed winding. Across Windows and strict WSL, 112 native pose samples, 24 edits, 114,240 native triangle corners, 64 baked samples and 53,760 exact decoded cache/GLB corners pass; 48 transactional rejection cases. Eight actual native Vulkan/D3D12 runs pass (max CPU/GPU component error 2.38419e-07). Direct and inherited binding GLBs match; native cross-platform bytes match. This closes the bounded relationship and hard-normal gate, not universal format support; broader skin/animation inheritance, DQS, independent corpus, strict Windows, physical Linux GPU and release gates remain. BAP-F004/F005/F006 remain unchecked. [Batch 19 evidence](Scene-Interchange-Batch-19).

## Scene interchange Batch 20 (2026-12-23)

Batch 20 qualifies inherited USD classicLinear joint palettes, indices, weights, affine geometry binds and skinning method, including split providers, shared constant influence rows, local overrides, preserved hard-edge normals and mapped eight-weight rigs. Windows and strict WSL pass 40 inherited owner checks, 1528 authored point influence rows, 112 native pose samples, 24 edits, 116,688 native triangle corners, 64 baked samples and 54,912 exact decoded cache/GLB corners. 80 transactional rejection cases and eight actual Vulkan/D3D12 runs pass (max CPU/GPU difference 2.38419e-07); direct-to-inherited registry reimport retains cooked hash and overlay but records distinct source revisions, failed reimport retains active, rollback plays source-free. This closes the bounded skin attribute gate, not universal format support; indexed influences, DQS, additional source semantics, strict Windows, physical Linux GPU and release gates remain. BAP-F004/F005/F006 remain unchecked. [Batch 20 evidence](Scene-Interchange-Batch-20).

## Scene interchange Batch 21 (2026-12-23)

Batch 21 qualifies indexed USD classicLinear joint-index/weight row primvars and inherited morph-only animation, including independent inherited tables, shared constant influences, mixed indexed/unindexed streams, nearest override and independent logical morph controls. Windows and strict WSL pass 28 indexed attribute accesses, 3718 authored row indices, 12 morph-only animation target checks, 246 native pose samples, 108 edits, 241,848 native corners, 150 baked samples and 102,744 exact decoded cache/GLB corners. 116 transactional rejection cases and sixteen actual Vulkan/D3D12 runs pass (max CPU/GPU difference 2.38419e-07). Direct/expanded-to-indexed/inherited registry reimport retains cooked hash/overlay while recording distinct source revisions; invalid index reimport and source-free rollback pass. This closes the bounded indexed influence/morph-only gate, not universal format support; DQS, additional source semantics, strict Windows, physical Linux GPU and release gates remain. BAP-F004/F005/F006 remain unchecked. [Batch 21 evidence](Scene-Interchange-Batch-21).

## Scene interchange Batch 22 (2026-12-23)

Batch 22 qualifies native rigid DQS (CPU, actual Vulkan/D3D12 GPU plus resident PBR) and explicit positive-affine SDK DQS baked caches, with per-mesh policy and version-6 cooked assets; prior LBS bytes preserved. Deterministic heaviest-joint hemisphere sign masks resolve near-180-degree GPU precision ambiguity. Across Windows and strict WSL 102 native poses, 12 signed edits, 8,208 native corners and 6,048 exact cache/GLB corners pass; 24 malformed inputs reject. Six native and four baked GPU rendering runs pass; max CPU/GPU component error 2.68221e-07. Cross-platform numeric equivalence verified rather than byte identity. Native nonrigid DQS and broader production gates still open; use explicit SDK bake for nonrigid DQS. [Batch 22 evidence](Scene-Interchange-Batch-22).


## Scene interchange Batch 23 (2026-12-23)

Bounded static USD texture-coordinate graphs and material-specific UV charts are implemented and qualified: up to eight chained transforms and eight named charts across partitions, one effective chart/transform per native material part, positive-axis-aligned normal-map scale/translation. 24 real four-container imports across Windows/WSL, 18 malformed refusals, 24 tangent checks, 10 legacy regression passes, 12 native Vulkan/D3D12 renders with six graph/control pairs and six cross-backend pairs all pixel-identical; maximum UV error 2.9496e-8. Strict WSL self-contained USDZ qualified; arbitrary shader networks, animated/per-map UVs, physical Linux GPU and final full-format production gates remain open. See [Batch 23 report](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_SCENE_INTERCHANGE_BATCH_23.md) and [proof](https://github.com/kiacoder/black-engine/blob/main/docs/media/scene-interchange-batch23-results.json).


## Scene interchange Batch 24 (2026-12-23)

Blender 5.2.2 and 5.3.0 trusted-authoring bridge now converts bounded named relative shape-key animation into native editable .bchar, standalone or mixed with skeletal animation. 68 actual Windows/WSL host checks, exact cross-host native asset bytes, maximum source geometry error 1.491e-7 m, 8 actual native Vulkan/D3D12 runs with 5.96046e-8 CPU/GPU error and exact morph undo pixels. Legacy Blender checks passed. Static/absolute/masked/muted/nonlinear shapes, drivers/NLA, tangent-space normal maps and hostile input remain refused. [Detailed Batch 24 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_SCENE_INTERCHANGE_BATCH_24.md).

## Scene interchange Batch 25 (2026-12-23)

Pinned native Ogawa Alembic SDK now expands bounded archive-local acyclic mesh/hierarchy instances with use-site transforms, inherited visibility, distinct part/face-set paths and reflected winding. Actual Windows MSVC + strict WSL native cook, independent exact decoded-cache oracle, identical 1,635-byte cache, old malformed corpus unchanged, 2 source-free Vulkan/D3D12 streams with exact paired frame hashes. Missing/cyclic/expanding targets refuse. Not hardware instancing or general nontriangle schema support. [Detailed Batch 25 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_SCENE_INTERCHANGE_BATCH_25.md). BAP-F004/F005/F006 remain open pending final release gates.

## Scene interchange Batch 26 (2026-12-23)

Corrected a full Windows renderer link regression by making the renderer own its DQS deformation library dependency. The full Windows CI-equivalent build and 40/40 smoke tests, full Ubuntu WSL CPU build and 42/42 tests, static-CRT audit, 13 source-free headless assets and package/corpus checks pass locally. Strict Linux worker monitoring now continues after stdout/stderr close until process exit; pre-fix regression reproduced, 9/9 isolation tests on each Ubuntu/Kali WSL, actual pinned USD supervisor and Alembic visibility tests passed. Windows strict mode still refuses; periodic staged-output cap is not a disk quota. Exact new hosted CI and broader production gates remain open. [Detailed Batch 26 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_SCENE_INTERCHANGE_BATCH_26.md).

## Scene interchange Batch 27 (2026-12-23)

Fresh, manifest-verified ZIP release candidates cover 30 native cooked assets, retaining the 19-asset prior corpus and adding 11 recent DQS, indexed morph, material-UV, Blender shape-key and Alembic instance assets. Every asset is tested by the corrected inventory-driven verifier; same-stem cache/character launchers now have unique names. 131/131 Windows checks (including real Vulkan and D3D12 playback) and 44/44 Ubuntu WSL CPU checks pass. Both .bchar and .bgcache corruption are refused; 27/30 cross-platform cooked hashes match, with the three prior DQS numeric-equivalent but nonidentical outputs retained explicitly. Packages are source-free, not a clean independent physical hardware deployment. Full production gates remain open for strict Windows/Blender source isolation, breadth of unsupported source semantics, physical Linux graphics, independent clean-machine/performance qualification and upcoming exact-revision hosted CI. [Detailed Batch 27 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_SCENE_INTERCHANGE_BATCH_27.md).

## Scene interchange Batches 28–29 (2026-12-23)

Real native cache and character latency profiling adds bounded 100–2000 iteration modes, 30 warmup frames, measured CPU stage/pose/render/deform wall times and serial-matched renderer GPU Frame-scope p50/p99/max. Fixed missed GPU samples by draining every completed timestamp, requiring exact sample coverage; separates retained static playback from explicitly forced restaging. 31/31 Windows and 11/11 WSL functional qualification, 20 total 180-frame Windows native Vulkan/D3D12 timing runs with complete 3,600 GPU observations, plus 4 post-hardening native 100-frame checks and 42/42 matching prior capture images. Warehouse Blender resident GPU skin CPU-wall p50 0.779 ms Vulkan / 0.572 ms D3D12 versus CPU skin 10.592 / 10.556 ms. G-05 gains bounded real timing evidence, not displayed FPS, peak process memory or broad target budgets. Batch 26–27 exact hosted CI all green; BAP-F004/F005/F006 remain open for broader semantics, real isolation, independent clean machine and physical Linux graphics. [Batch 28](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_SCENE_INTERCHANGE_BATCH_28.md) | [Batch 29](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_SCENE_INTERCHANGE_BATCH_29.md).
