# Learn computers and graphics

Use these as practical lessons, in order or independently. Each tutorial starts with a small experiment, gives an expected result, and ends with a change you can try. Neither Black Engine nor a GPU is needed for the fourteen offline code lessons or the capstone. Python examples use the standard library only.

| Lesson | Time | You will be able to… |
|---|---:|---|
| [Computer fundamentals](https://github.com/kiacoder/black-engine/wiki/Tutorial-Computer-Fundamentals) | 15–25 min | Explain bits, file bytes, memory, processes, and the difference between CPU and GPU work |
| [Your first rasterizer](https://github.com/kiacoder/black-engine/wiki/Tutorial-First-Rasterizer) | 25–45 min | Draw a triangle to a pixel buffer you wrote yourself |
| [Blend pixels in linear light](https://github.com/kiacoder/black-engine/wiki/Tutorial-Linear-Light) | 15–25 min | Predict a visible compositing difference and test it |
| [Measure a frame-time budget](https://github.com/kiacoder/black-engine/wiki/Tutorial-Frame-Timing) | 15–25 min | Read median and tail latency without confusing a benchmark with FPS |
| [Capture your first real GPU frame](https://github.com/kiacoder/black-engine/wiki/Tutorial-GPU-Frame-Capture) | 30–45 min | Follow one pixel or draw from data to shader to final output |

## Four follow-up labs

| Lab | Time | You will be able to… |
|---|---:|---|
| [Shared-edge rasterizer](https://github.com/kiacoder/black-engine/wiki/Lab-Shared-Edge-Rasterizer) | 20–30 min | Prove two triangles cover a quad without cracks or double hits |
| [Depth precision](https://github.com/kiacoder/black-engine/wiki/Lab-Depth-Precision) | 20–30 min | Measure conventional and reversed floating-point depth precision |
| [Importance sampling](https://github.com/kiacoder/black-engine/wiki/Lab-Importance-Sampling) | 20–30 min | Estimate the same integral with less noise |
| [Texture row stride](https://github.com/kiacoder/black-engine/wiki/Lab-Texture-Row-Stride) | 15–25 min | Decode a padded pixel buffer and spot bad stride |

### Research into practice

- [Reproduce a virtual texture seam](https://github.com/kiacoder/black-engine/wiki/Lab-Virtual-Texture-Seam): see how an atlas can sample the wrong physical neighbor and how border texels fix it. Python, 15–25 min.
- [Explore the research library](https://github.com/kiacoder/black-engine/wiki/Research-Library): follow Lumen, GigaVoxels DP, virtual textures and PSSR through primary sources and project experiments.

## Graphics workshop: five additional labs

| Lab | You will be able to… |
|---|---|
| [Perspective-correct UVs](https://github.com/kiacoder/black-engine/wiki/Lab-Perspective-Correct-UVs) | Predict the difference between affine and perspective-correct interpolation |
| [Alpha-aware mipmaps](https://github.com/kiacoder/black-engine/wiki/Lab-Alpha-Aware-Mipmaps) | Keep fully transparent texels out of visible color |
| [Fog transmittance](https://github.com/kiacoder/black-engine/wiki/Lab-Fog-Transmittance) | Check that splitting a homogeneous slab preserves the result |
| [History rejection](https://github.com/kiacoder/black-engine/wiki/Lab-History-Rejection) | Keep valid motion history and reject a disocclusion |
| [Pass dependency graph](https://github.com/kiacoder/black-engine/wiki/Lab-Pass-Dependency-Graph) | Schedule passes and reject a dependency cycle |

The [guided graphics workshop](https://github.com/kiacoder/black-engine/wiki/Graphics-Workshop) puts these into an order and ends with a [rendered fog-wall capstone](https://github.com/kiacoder/black-engine/wiki/Workshop-Capstone-Fog-Wall).

## After the tutorials

Build a small offline demo with a fixed camera, one opaque object, one light and a reproducible timeline. Write down what you expect before rendering. Add one feature at a time: depth, texturing, material response, then shadows or motion. Save one accepted capture for each step. If a change makes it worse, keep the evidence and explain why.

Jump to the matching [reference articles](https://github.com/kiacoder/black-engine/wiki/Home) when you need definitions, limitations, or sources. For a systems starting point, pair the fundamentals lesson with [Memory layout](https://github.com/kiacoder/black-engine/wiki/Memory-Layout-for-Graphics).

## Native interchange lessons and reusable qualification (2026-12-22)

Learn the validated end-to-end importer ladder: source/semantic contract, analytic fixture and independent export, CPU reference, GPU capture, editor edit/undo, cooked runtime and fresh package. Reuse the playbook for practical exercises.

[Engineering retrospective](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_ENGINEERING_LESSONS.md) | [Importer qualification playbook](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_IMPORTER_QUALIFICATION_PLAYBOOK.md) | [AI authoring transfer](https://github.com/kiacoder/black-engine/blob/main/docs/research/ASSET_IMPORT_AI_AUTHORING_TRANSFER_2026-12-22.md) | [Batch 10 evidence](https://github.com/kiacoder/black-engine/blob/main/docs/BLACK_ASSET_INTERCHANGE_BATCH_10.md)
