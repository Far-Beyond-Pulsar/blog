---
title: "How We Tell If a Rendering Change Broke Something"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "helio", "rendering", "testing", "regression", "global-illumination", "ci"]
description: "A renderer that accumulates noisy samples over many frames never draws the same picture twice, so comparing screenshots pixel by pixel does not work. This is the regression suite we built for Pulsar: fixed scenes, tolerances measured from the renderer's own noise, a real fault it found, and why it is not in CI yet."
thumbnail: ./assets/gate-cases.png
---

A unit test can say that a function returns 4. It cannot say that the shadows are still right. Rendering faults tend to be a little too much light on the ground, a few sparkling pixels in a tree crown, or a glow that appears one run in three. Someone notices weeks later and nobody knows which change did it.

We found one of ours that way: glowing discs a few metres across on the ground of a voxel planet, caught by a manual screenshot at the last step of a piece of work. That was the push to build something better. A fault should show on the day it is introduced.

![Six reference images: two views of a voxel forest, a voxel planet seen from the editor, meadows on an Earth-sized planet, the surface of a Moon-sized one, and a mesh forest in front of city blocks.](./assets/gate-cases.png)

## 1. A fixed set of cases

The tool is `render_regress`. The cases do not live in it. Each plugin that renders something ships its own `regression/cases.toml`, and the tool finds them by walking the plugins folder. Today the global illumination and voxel plugins have nine cases between them.

A case names an executable, its environment, the frames it writes and what to measure. Here is a shortened one:

```toml
[[case]]
name = "voxel_flight_moon"
guards = "A Moon-scale planet without air: the sun and GI with no sky light."
exe = "voxel_flight"
package = "helio-voxel-examples"
env = { HELIO_VOXEL_FLIGHT_PRESET = "moon", HELIO_VOXEL_FLIGHT_HOLD_FRAMES = "4500", HELIO_VOXEL_FLIGHT_BURST = "16" }

[[case.metric]]
type = "image"
id = "lit"
frames = "chunks_ground_*.png"
```

The `guards` field says which fault the case exists to catch, so a failure arrives with a first guess attached. Six cases run by default, and the pictures above are their stored references. One goes through the same path as the editor's viewport, so a mistake in the editor's own wiring is caught too.

## 2. Making a run repeatable

Before anything can be compared, two runs of one build have to render nearly the same thing. Every case steps time by a fixed 1/60 of a second, holds or steps its clock by the frame, and captures after a set number of frames.

That number has to be earned. The two planet flights first held for 1,500 frames. On one build the Earth view then settled into one of two slightly different states, from run to run. At 4,500 frames the runs agree. We still do not know what changes between those two points. The suite's rule is that a case like this gets more frames, never a looser tolerance.

## 3. Comparing noisy images

Pulsar's global illumination is stochastic and accumulates over time, so a pixel-exact comparison would always fail. Instead, each case averages a burst of frames, shrinks the average to at most 320 pixels wide, and compares that with the stored reference. Shrinking blurs away most of the remaining noise.

| Measure | What it catches |
|---|---|
| `mad` | mean absolute difference over the whole image |
| `lum_ratio` | the picture as a whole getting brighter or darker |
| `tile_max` | the worst 16x16 tile: a local fault that a whole-image mean would hide |
| speckle pixels | clusters that flash bright for a single frame |
| log numbers | statistics from the renderer, such as how many radiance cache cells are new each frame |

GPU times are reported too, but never fail a run. They describe one machine.

## 4. Tolerances come from the renderer

Picking thresholds by eye ends with someone widening them until the test passes. Here the build being recorded sets them. **Blessing** a case runs it at least three times, stores the mean image, and takes as the noise of each value the largest difference between one run and the others. The tolerance is three times that noise, with a small floor.

Each tolerance is written next to its reference, with the individual runs, in a text file in the plugin's repository. A change that moves the picture on purpose is blessed again, and the reviewer reads the diff of those numbers along with the new images.

## 5. A path tracer as the second opinion

A stored reference only says "same as before". If it was wrong before, it stays wrong. For the indoor cathedral we also keep an image from our reference path tracer, summed over 4,800 frames, and measure the real-time result against it.

![The cathedral's indirect light three ways: the reference path tracer, the default global illumination quality, and the cheaper probes-only tier.](./assets/cathedral.png)

Left to right: the path tracer, the default quality, and the probes-only tier. At the default quality the average light is 1.025 times the path tracer's. The probes tier reads 0.856, and you can see that it loses detail around the altar.

These two cases are not part of the default run. Their results move with how busy the machine is, most likely because part of GI's probe schedule depends on when data comes back from the GPU. A test that fails for no reason teaches people to ignore it, so they run only by name.

## 6. It found a fault while we were building it

While the suite was being built, its editor case found the glowing discs again, after we believed they were fixed. Of 35 runs on an unchanged build, 14 showed them.

![The editor planet view: the lit image on the left and indirect light alone on the right, from a clean run.](./assets/editor-planet.png)

It also exposed a hole in our own method. The first blessing included a run with a faint disc. That widened the tolerance so far (0.106 for the worst tile) that a later run with ten discs passed at 0.049. Blessing now sets aside any run the others disagree with and takes another. If the runs keep disagreeing, it fails. The same case's tolerance dropped to 0.012.

The discs turned out to be a precision mismatch: GI computed a sample's weight from full-precision values and later reused it against compressed ones, and at grazing angles those differ enormously. After the fix, 32 runs in a row passed with no disc.

We also put an earlier, related bug back on purpose: the editor case's indirect light came out 2.82 times as bright as the reference, against an allowed 1 ± 0.002.

## 7. We want this in CI

Today the suite is run by hand. A rendering change builds it, runs it, and pastes the generated `report.md` into the pull request:

```text
just render-regress-build
just render-regress run --lock <gpu lock script> --who <name>
```

We would much rather a machine did this on every rendering pull request. It already has a meaningful exit code and a report made for review. What stands in the way is this.

- **It needs a GPU.** Our hosted CI runners have none and fall back to a CPU Vulkan driver. The other tests that render full frames are already excluded there, because they take minutes each and most crash inside the driver.
- **References belong to one machine.** Ours were recorded on an RTX 3060. Another GPU or driver needs its own references, and the tolerances say nothing across machines. A CI runner would have to be a fixed machine.
- **It wants the machine to itself.** The outdoor GI case can fail simply because a build is running beside it. We do not yet know exactly why.
- **It takes time.** The six default cases are about 12 minutes of rendering on that card, before counting the build.
- **Only Windows has been tried.** Linux and macOS support is written but has never run.

CI also does not run our ordinary tests yet while the engine's version is below 1.0, so this is a goal and not a scheduled one. The first useful step would be a dedicated machine with a known GPU that does nothing else, and fixing the timing dependence so a red result always means something.

Even then, six scenes are not every scene, and the suite says that a view changed, not whether the change is better. A person still has to look.
