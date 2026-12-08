---
title: "Texture Streaming on a Budget"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "rendering", "textures", "streaming", "wgpu", "memory"]
description: "Pulsar now decides how much of each texture to keep from what the camera actually reads. A budget sets the ceiling, a low-resolution GPU pass reports which mip each texture needs, and unused detail is given back. This is how it works, what the measurement costs, and where it still holds more than it should."
thumbnail: ./assets/textures-view.jpg
---

In an [earlier post](/2026-10-18-scenedb-asset-residency) we described how an imported image becomes a compressed texture with a full mip chain, cached on disk and bounded in RAM. That fixed what a texture costs. It did not decide **how much of it should be in video memory**.

The answer at the time was one number for everything. If the project's textures added up to more than the budget, every texture lost its largest mip level, the one in front of the camera along with the one behind a wall.

Now each texture is held according to what is being drawn.

![The Textures view of the Memory Explorer: resident and full sizes, the budget, and one row per texture with the levels it holds.](./assets/textures-view.jpg)

## 1. The budget is a ceiling

`Texture VRAM Budget` is a project setting, 3072 MB by default. It is compared with what the textures would take **in full**. Over 100 percent, every texture drops a level from the finest it is allowed to hold. Detail returns only when the total fits within 85 percent, so a project hovering at the limit changes once instead of flickering. A change to the setting applies to textures already on screen.

Everything below only lowers memory under that ceiling. Nothing raises it.

An old `texture_stream_pool_mb` setting was deleted along the way. It was documented as a video memory limit and bounded nothing.

## 2. Asking the GPU

To know which mip a texture needs, you ask the thing that samples it. The obvious way is to have the material shader write the level it read into a buffer. We built that and measured it.

A fragment shader that writes to a buffer has a side effect, so the GPU can no longer skip hidden pixels by depth before shading them. The cost lands on overdraw.

So the shading passes record nothing. A separate **feedback pass** draws the same geometry again at a quarter of the resolution on each axis, writes no colour, and notes the level each texture is read at, but only for surfaces that match the frame's depth. Which pixel of each 4x4 block it samples rotates from frame to frame.

GPU time in milliseconds on a synthetic 1080p benchmark, RTX 4090, from when the pass was built:

| Scene | No feedback | Written while shading | Separate pass |
|---|---|---|---|
| 12 layers of overdraw | 0.019 | 1.472 | 0.057 |
| 2.1 million tiny triangles | 0.556 | 0.578 | 1.112 |

The second row is the honest one. When triangles are about two pixels across, drawing them twice doubles the cost, and writing from the shader would have been nearly free. There is a setting to run the pass every Nth frame.

The buffer comes back to the CPU through a ring of three frames that never waits. If feedback stops arriving, because a viewport is hidden for instance, the timers stop with it. A hidden view does not slowly blur the scene.

## 3. From a request to memory

The rules for acting on a measurement are deliberately lopsided.

- **Grow at once**, to one level finer than was measured.
- **Shrink slowly**, only after 4 seconds without anyone asking for the finer level.
- **Trim no further than the floor**, a small version of the texture, 128 texels in the default setup. Late feedback shows blur, not holes.
- **Give back the unseen.** A texture some view once asked for and none has for 60 seconds can lose its video memory entirely, if there is pressure: textures at 75 percent of the budget, or the texture table 90 percent full. Looking at it again brings it back.

Trimming is a copy on the GPU. Growing uploads only the missing levels, under the same per-frame limit as any other upload. Materials never notice, because what they hold is a **handle**, not a position in the bound texture array. The handle stays the same while the texture is trimmed, grown, evicted and revived. If the table does fill up, the Problems panel names the images that were left out.

![Project Settings, Streaming, Texture Demand: the switch, the margin and the prediction settings.](./assets/texture-demand-settings.jpg)

## 4. Groups and presets

Not every texture deserves the same treatment. Textures fall into **color**, **normal** and **data** groups, and a plugin can register its own. A preset sets each group's largest side:

| Preset | Color | Normal | Data |
|---|---|---|---|
| Low | 1024 | 1024 | 512 |
| Medium | 2048 | 2048 | 1024 |
| High | 4096 | 4096 | 2048 |
| Ultra | no limit | no limit | no limit |

`Auto` picks Low, Medium or High from the graphics device. `Custom`, the default, lets you set the values yourself and otherwise follows the Streaming settings. Individual textures can be overridden in a JSON file in the project, though there is no editor for that file yet.

![Project Settings, Texture Quality: the preset in use and what each preset sets.](./assets/texture-quality.jpg)

## 5. Seeing it

A streaming system you cannot inspect is a rumour. The Memory Explorer's **Textures** view lists every GPU texture with the levels it holds, resident and full bytes, the level demanded and how long ago. A filter shows the ones holding more than anyone asked for. For the wider picture, the **VRAM Map** draws all video memory as boxes by owner, textures among everything else.

![The VRAM Map grouped by owner.](./assets/vram-map.jpg)

## 6. On a real level

We measured the Bistro test scene, 565 textures, 2064 MiB if every one were held in full. With a still camera it settled between **1.1 and 1.4 GB**.

That is a saving, and much less than the camera alone would justify. Two things hold the rest.

First, global illumination rays also read textures, and report them. That names many textures the camera cannot see, often at full detail. With global illumination off, the textures the camera named were holding only about 28 MiB.

Second, a texture that nothing has ever named is deliberately left alone. So turning those rays off did not empty the memory: it moved it from "asked for by a ray" to "never asked about".

The ray requests are also intermittent, so with nothing moving, about five textures a second were still growing and as many shrinking. This is the next thing to fix.

## 7. What is missing

- Streaming works in whole mip levels by default: one visible corner of a large texture costs the whole level. A **tiled** mode, holding 128-texel tiles in a shared pool, exists as an opt-in per group, and is the path for devices that cannot bind an array of textures. It is covered by GPU tests but has not been run on a full level in the editor. The Memory Explorer and the budget do not count it yet, and it makes texture reads more expensive.
- The budget is recalculated when textures are loaded or settings change, not when a level closes, so lost detail can be slow to return.
- The measurement ignores anisotropic filtering. The one level of margin only partly covers it.
- The figures above come from one scene and one graphics card.

The useful change is less any single number than that the question now has an answer. For every texture in video memory you can see how much is there and who asked for it, including when the answer is one we do not like.
