# Skeletal Animation and Skinning

The first native GLB/glTF CPU skin lane can deform a genuine authored rig from normalized four-influence weights and inverse bind matrices. The native Scene accepts successive immutable snapshots; there is no real-time GPU animation pipeline yet.

![Black Engine native CPU skin snapshots and Blender point comparison](https://github.com/kiacoder/black-engine/blob/main/docs/media/skin-deformation-comparison.png)

[Full technical contract and reproducible evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_05.md) covers hierarchy, palette math, mesh stream validation, inverse-transpose normals, tangible vertex-error measurement and explicit limits. The format-neutral deformation oracle is intended to validate future FBX and GPU implementations. [Previous transform-clip lane](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_04.md) | [Full asset pipeline](Black-Asset-Pipeline).

## Batch 6: FBX, GPU compute and live playback

![Native GPU skin preview](https://raw.githubusercontent.com/kiacoder/black-engine/main/docs/media/skin-live-gpu-comparison.png)

[Batch 6 technical evidence and launch commands](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_06.md). Actual RTX 4060 D3D12/Vulkan, CPU/GPU deformation comparisons, looping 11-joint character, and FBX rig. Diagnostic synchronous readback and reupload, no zero-copy claim.
