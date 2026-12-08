# Black-Horizon: from atmosphere math to scene evidence

This is a guide to Kiacoder's public, dated findings. Atmosphere, surface materials, shadow visibility and indirect lighting describe different signals. A convincing sky is not evidence that it illuminates a room correctly. [Horizon One research map](https://github.com/kiacoder/black-engine/blob/main/research/21-black-horizon-v1-lighting-foundations.md) · [Project Horizon findings](https://github.com/kiacoder/black-engine/blob/main/docs/PROJECT_HORIZON_FINDINGS.md).

## Start with independent checks

| Signal | Example reference | What the reference proves |
|---|---|---|
| Atmospheric transmittance | [H3 milestone](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_HORIZON_H3.md), [CPU atmosphere source](https://github.com/kiacoder/black-engine/blob/main/engine/black_horizon_atmosphere.cpp) | CPU integration and a bounded native lookup-texture comparison. |
| Aerial perspective or fog | [Sampled depth milestone](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_HORIZON_H3_6B_SAMPLED_DEPTH.md), [aerial perspective shader](https://github.com/kiacoder/black-engine/blob/main/engine/shaders/black_horizon_atmosphere_aerial.frag) | Depth-aware work has an inspectable implementation; match the scene depth convention before comparing. |
| Persistent shadow residency | [Physical shadow atlas](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ENGINE_BEP028_PHYSICAL_SHADOW_ATLAS.md), [clipmap milestone](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ENGINE_BEP030_MULTILEVEL_SHADOW_CLIPMAPS.md) | Dated cache and page-management design/qualification, not universal motion performance. |
| Indirect radiance | [GI visibility prototype record](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_HORIZON_GI005_VISIBILITY.md), [radiance research](https://github.com/kiacoder/black-engine/blob/main/research/28-radiance-transport-deep-dive-2026-12-01.md) | The implementation record and literature/experiment designs have different evidence levels. |

At H3.1–H3.4, the project recorded a 256×64 RGBA16F transmittance LUT and an observed maximum CPU/GPU discrepancy of **0.000477672** for that milestone reference. The separate multiple-scattering approximation used a 32×32 lookup and independent CPU probes. Those numbers do not certify every weather condition or shader variant.

## Learn as much from negative results

The [empirical findings](https://github.com/kiacoder/black-engine/blob/main/research/22-project-horizon-empirical-findings.md) show that finer shadow culling dropped many submitted triangles but substantially increased draws in one close scene. A bounded envelope took a more modest submission reduction while preserving the tested displayed comparison. This illustrates why triangle count alone can pick the wrong design. The same record describes authored hemisphere diffuse and analytic specular as approximations: do not present them as physical sky IBL or indirect scene lighting.

**Suggested scene:** Put an occluder across a camera-space fog volume, give the sky and one wall contrasting colors, and move only the camera. Then hold the camera still and change only the sun. Log changed pages separately from native GPU timing and compare depth, transmittance and final linear HDR buffers. See [Atmosphere and volumes](https://github.com/kiacoder/black-engine/wiki/Atmosphere-and-Volumes), [Shadows and visibility](https://github.com/kiacoder/black-engine/wiki/Shadows-and-Visibility) and [Rendering bug triage](https://github.com/kiacoder/black-engine/wiki/Rendering-Bug-Triage).

See [shadow atlas evidence](https://github.com/kiacoder/black-engine/wiki/Shadow-Atlas-Evidence), [GI publication](https://github.com/kiacoder/black-engine/wiki/GI-Publication-and-Fences), and [temporal resolve evidence](https://github.com/kiacoder/black-engine/wiki/Temporal-Resolve-Evidence) for separate component proofs.
