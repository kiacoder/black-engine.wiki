# Graphics workshop: from numbers to pixels

Build up one mental model: represent a pixel, decide what is visible, shade it in the right space, and decide what to reuse between frames. Start with any track. None of the code labs below requires an engine, packages, or a graphics card. They use Python 3 and print observable results before asking you to generalize.

## 1. Represent data correctly

- [Computer fundamentals](https://github.com/kiacoder/black-engine/wiki/Tutorial-Computer-Fundamentals): identify bits, bytes, memory and work.
- [Texture row stride](https://github.com/kiacoder/black-engine/wiki/Lab-Texture-Row-Stride): recover a pixel from padded rows.
- [Linear-light blending](https://github.com/kiacoder/black-engine/wiki/Tutorial-Linear-Light): compare averaging encoded values with averaging light.
- [Alpha-aware mipmaps](https://github.com/kiacoder/black-engine/wiki/Lab-Alpha-Aware-Mipmaps): keep invisible texels from contaminating the silhouette.

**Checkpoint:** Explain in one sentence each what the row stride, transfer function and alpha channel represent. Then predict the color of a mip sample next to a transparent texel.

## 2. Make geometry visible

- [First rasterizer](https://github.com/kiacoder/black-engine/wiki/Tutorial-First-Rasterizer) and [Shared-edge rasterizer](https://github.com/kiacoder/black-engine/wiki/Lab-Shared-Edge-Rasterizer): cover a triangle, then prevent gaps and double hits.
- [Perspective-correct UVs](https://github.com/kiacoder/black-engine/wiki/Lab-Perspective-Correct-UVs): predict why a tilted checkerboard is not evenly spaced in screen coordinates.
- [Depth precision](https://github.com/kiacoder/black-engine/wiki/Lab-Depth-Precision): estimate the cost of moving the near plane.

**Checkpoint:** Explain why a shared-edge failure, a depth conflict and a UV interpolation error look different. Show one intentionally broken and one fixed result.

## 3. Add light, motion and work order

- [Fog transmittance](https://github.com/kiacoder/black-engine/wiki/Lab-Fog-Transmittance): split an optical interval without changing the result.
- [History rejection](https://github.com/kiacoder/black-engine/wiki/Lab-History-Rejection): separate a useful sample from a ghost.
- [Pass dependency graph](https://github.com/kiacoder/black-engine/wiki/Lab-Pass-Dependency-Graph): turn a pass specification into a legal execution order.
- [Frame timing](https://github.com/kiacoder/black-engine/wiki/Tutorial-Frame-Timing): report tail latency as well as a typical frame.

**Checkpoint:** Choose a render defect, state which buffer first contains it, and propose the cheapest deterministic test to falsify your explanation.

## Capstone

Render a tiny [fog-wall scene](https://github.com/kiacoder/black-engine/wiki/Workshop-Capstone-Fog-Wall) in Python. Its pixel assertions distinguish visible surface selection, fog integration, and display encoding. Add one intentionally broken variant and compare it to known sample values before judging the screenshot.

Use the [complete lesson index](https://github.com/kiacoder/black-engine/wiki/Learn) for additional labs, and the [research library](https://github.com/kiacoder/black-engine/wiki/Research-Library) to trace these ideas into real techniques.
