# Skeletal Animation and Skinning

The first native GLB/glTF CPU skin lane can deform a genuine authored rig from normalized four-influence weights and inverse bind matrices. The native Scene accepts successive immutable snapshots; this was the initial Batch 5 CPU path.

![Black Engine native CPU skin snapshots and Blender point comparison](https://github.com/kiacoder/black-engine/blob/main/docs/media/skin-deformation-comparison.png)

[Full technical contract and reproducible evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_05.md) covers hierarchy, palette math, mesh stream validation, inverse-transpose normals, tangible vertex-error measurement and explicit limits. The format-neutral deformation oracle is intended to validate future FBX and GPU implementations. [Previous transform-clip lane](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_04.md) | [Full asset pipeline](Black-Asset-Pipeline).

## Batch 6: FBX, GPU compute and live playback

![Native GPU skin preview](https://raw.githubusercontent.com/kiacoder/black-engine/main/docs/media/skin-live-gpu-comparison.png)

[Batch 6 technical evidence and launch commands](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_06.md). Actual RTX 4060 D3D12/Vulkan, CPU/GPU deformation comparisons, looping 11-joint character, and FBX rig. Diagnostic synchronous readback and reupload, no zero-copy claim.

## Batch 7: resident GPU playback, animation state graph and morphs

![Native CPU/GPU animation evidence](https://raw.githubusercontent.com/kiacoder/black-engine/main/docs/media/animation-batch7-native-proof.png)

[Technical evidence, limits and launch instructions](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_07.md). Native D3D12/Vulkan compute-to-vertex skinning and morph rendering, CPU fallback, local TRS crossfades, root translation extraction and actual 32-character previews. All 24 matched CPU/GPU silhouettes have 100% foreground overlap. 24/24 portable tests on Windows and Linux each; four physical GPU test cases, 26 preview runs and eight native scale cases. Full Scene/PBR/editor/cooked game and physical Linux GPU remain open.

## Batch 8: Native Scene PBR animation and format fidelity

![Native Scene PBR CPU/GPU comparison](https://raw.githubusercontent.com/kiacoder/black-engine/main/docs/media/animation-batch8-pbr-proof.png)

[Technical evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_08.md) | [Batch 9 acceptance plan](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_09_PLAN.md). Eight-weight skin/morph compute feeds real native Scene PBR lighting and shadow streams on hardware D3D12/Vulkan. FBX textured rigs and standalone/combined blendshape, glTF mesh quantization subset, OBJ normal map and mirrored tangents. 58 portable tests, 11 native tests, 20 imported render proofs; 18/30 screenshot pairs bit-identical. Advanced render modes, editor/cook and physical Linux GPU remain open.

## Batch 9 asset runtime qualification (2026-12-22)

Native cooked .bchar static/animated assets, BSX v3 eight-influence storage, native Win32 character inspector, per-actor GPU residency lifecycle and licensed interchange corpus now have scoped acceptance evidence. The 11-asset offline Windows package passed 46/46 entry checks on RTX 4060 Vulkan/Direct3D 12 CPU/GPU paths; the identical cooked assets passed Linux CPU playback. Full format conformance, arbitrary source curves, full rig/mesh authoring, advanced animated render modes, clean-machine packaging and physical Linux graphics remain open. BAP-F001/F002/F003 are not marked fully complete. See [Batch 9 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_09.md).

## Batch 10: asset production qualification (2026-12-22)

Cooked .bchar v2 preserves supported native glTF curves exactly (v1 reader compatibility); FBX adds authored event/STEP boundary sampling and mixed rigid/skinned geometry. Core UV1 and shared OBJ/MTL material UV transforms expanded; native inspector now supports additive existing-bone TRS keys, numeric normalized vertex weights, clip transitions and persistent undo/redo. Static CRT, independent Fox GLB, dense 32-actor Scene PBR tests and source-independent offline archive verification were added. Windows and Linux CPU/headless suites are green; full specification coverage, rig/topology/paint-brush authoring, diverse clean retail GUI and physical Linux GPU remain unqualified. See [Batch 10 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_10.md).
