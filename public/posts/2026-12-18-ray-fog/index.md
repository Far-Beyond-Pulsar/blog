---
title: "A fog that only adds light"
date: "2026-12-18"
author: ["tristanpoland"]
tags: ["rust", "helio", "pulsar", "rendering", "volumetrics", "fog", "shadows", "wgsl"]
description: "Ray fog in Helio: shafts and lamp beams in a medium that never dims what is behind it. How it marches, gets a shadow in mid-air, shapes a lamp's beam and stays off the frame when disabled."
thumbnail: ./assets/thumb.jpg
---

On the evening of 11 December we wanted one picture: standing under the trees in our [forest level](/2026-12-10-four-million-trees), looking up, with the sun coming through the leaves in shafts. We wrote a new fog pass for it that day.

It is off by default. The pictures below are of a probe scene: a ground plane, a canopy of flat green plates with gaps between them, a sun, and for some cases a spot light.

Here is the probe with the setting off and on.

:::compare
![Ray fog off: black sky, the edges of the plates, hard square shadows on the ground](./assets/canopy-off.png)
![Ray fog on: a dim haze that thickens toward the horizon, with faint slanted shafts under the plates](./assets/canopy-on.png)
:::

The shafts are there, slanting down to the left under the gaps, and they are faint. These two, and the other large captures here, were made on 11 December at 1720x720 on Windows' software adapter.

## Why a second fog

Helio already had a volumetric fog, the usual froxel grid in the line of Wronski's 2014 talk and Hillaire's 2015 one. It has extinction, as real fog does, so any density thick enough to show a shaft also dims the whole scene behind it. At its standard tier it works on a 96 by 54 grid, about 29 by 23 pixels a cell at the resolutions we use, which smears anything the size of the gap between two leaves. Cost wasn't the complaint. At a canopy station in the forest the froxel fog took 0.19 ms plus 0.03 for its composite.

What we wanted was a medium you only see where light crosses it. It scatters light toward the camera and does nothing else: no extinction, no ambient term, no sky term. That is physically wrong, on purpose. A shaft can then be as strong as you like without the far trees going grey, because the output is the scene colour plus something.

So for each pixel the pass sums, along the view ray from the eye to the first surface,

```
S = sum over steps of  density(x) * phase(angle) * light(x) * visible(x) * dt
out = scene + soft_cap(S)
```

`phase` is Henyey-Greenstein, leaning forward so shafts brighten as you look toward the sun. `visible` is where the whole effect lives. If it is always 1 you get an even veil.

![A view ray passing through lit gaps and leaf shadows: lit samples add light, shadowed ones add nothing](./assets/march.svg)

## Getting a shadow in mid-air

A surface asks whether the sun reaches it. A fog needs the same answer at sixteen points floating along every ray, and the answer has to be fine enough to keep the gaps between leaves.

Reading the code before writing any turned up a surprise. Helio's sun defaults to ray traced shadows, and in that mode the shadow allocator builds no shadow maps for it at all unless some pass demands them. The maps hold trees when something asks: mesh trees in the two nearest cascades (out to 80 m), stored plants in every sun cascade. So ray fog demands the maps whenever its setting is on and reads them, one comparison per step.

The alternative was a ray query per step, using the same function the sun's surface shadows use. It costs far more per sample, and it would have been wrong for the forest, because stored plants are not in the ray acceleration structure. A ray from mid-air would sail through most of the trees.

## The passes

![Noise, resolve, march, temporal and composite](./assets/passes.svg)

Everything sits in one render graph node, placed after the froxel fog's composite. Surfaces drawn after it, such as glass, get no fog in front of them.

The march runs on a grid a quarter of the frame on each side, 860 by 360 for a 3440x1440 frame. Each pixel takes 16 steps with a jitter that changes every frame. A surface has a depth to reproject last frame's result by and a fog has none, so the march also writes the distance at which its light was gathered, weighted by brightness, and the temporal pass reprojects that point. It then clips the history to the spread of the 3x3 neighbourhood and takes a tenth of the new frame. A camera cut, a resize or a moved world origin throws the history away.

The composite upsamples with depth in mind, so fog does not bleed across a silhouette, and adds. That is the whole of it.

With the setting off, the node adds nothing to the graph. There is a regression case that renders one frame from a graph built without the feature and one with the feature present but off, and demands they be identical to the pixel. They are.

This debug view is the added light on its own.

![The scattered light alone: slanted dark columns under each plate, a burnt-out band along the horizon](./assets/canopy-scatter.png)

The columns are easy to see here. The band along the horizon is where rays are longest and the air is thickest, because the probe's global fog fades with height.

Looking straight up toward the sun is where it reads best. With the fog off there is next to nothing to see, a few plate edges on black. (This one uses a thinner fog, density 0.03 instead of 0.1.)

:::compare
![Looking up at the sun with ray fog off: nearly black, a few plate edges](./assets/lookup-off.png)
![The same view with ray fog on: shafts radiating from the middle of the frame between the plates](./assets/lookup-on.png)
:::

## Lamps and smoke

Beyond the global kind there is a volume: a box or an ellipsoid, rotated and scaled with its object, holding its own fog. Point and spot lights that reach it draw beams in it.

A lamp's light falls off with the square of the distance, so almost all of a beam comes from the short stretch of ray that passes close to it. Sixteen even steps mostly miss that stretch. We use equiangular sampling (Kulla and Fajardo, 2012): spread the samples evenly by the angle they subtend at the light, which crowds them where the light is.

![Even steps against equiangular steps past a lamp](./assets/equiangular.svg)

:::compare
![A spot light on the ground plane with ray fog off](./assets/beam-off.png)
![The same spot inside a ray fog volume: a clean cone from the lamp to its pool of light](./assets/beam-on.png)
:::

The cone's edge, its pool and the volume's fade all line up, with no visible stepping in the body of the beam. The beam also draws over the sky and the floor without darkening either, which is the point of the thing.

The wispy mode multiplies the density by a tiling noise, a 64 voxel cube filled once by a compute shader so we ship no texture. A second lookup bends the shapes and a third adds finer detail.

:::gallery
![The beam broken into smoke shapes with darker gaps](./assets/wispy-on.png)
![The wispy volume's scattered light alone, almost entirely clipped to white](./assets/wispy-scatter.png)
:::

The second picture is worth a look. On its own, the light added by the wispy beam is mostly past white in the debug view, and the gaps only show in the final image where it has been through tone mapping.

The settings are few: on or off, the grid resolution, steps, a maximum distance, whether local lights take part, how fast the history follows, and a flutter value that dims the sun's shafts with a slow noise to stand in for moving leaves. The probe holds flutter at zero so that frames repeat.

![A fog volume selected, with its shape, size, lights and density in the inspector](./assets/volume-inspector.png)

![The Ray Fog settings page: on or off, resolution, steps, distance, local lights, flutter and response](./assets/settings.png)

## Keeping it from burning

A fog that only adds can only make a picture brighter, and looking into the sun through a forward scattering medium is where it would burn out. So the sum goes through a soft knee before it is added.

![The soft cap curve](./assets/soft-cap.svg)

The cap is a quarter of what a white surface would get from the same lights, so it follows the sun's intensity and never reads exposure.

The loops are all bounded by constants: 64 volumes a frame, 8 volumes a pixel, 8 lamps a volume, 32 steps and 64 shadow taps a pixel. A shader whose loop length the data decides is how you get the driver to reset the GPU. A pixel that runs out of taps drops the samples and counts them. A pixel crossing more than eight volumes takes the first eight in row order, which are not necessarily the nearest.

## What it costs

On the probe at 3440x1440 on an RTX 4090, three runs each, on the build of 11 December, the pass itself is about 0.27 ms for global fog, 0.15 ms with one volume and a spot, and 0.17 to 0.18 ms wispy. The plan had guessed 0.2 to 0.35 for the global case.

## Tests

Six regression cases cover it, each blessed from three identical runs: off is identical, zero density adds exactly zero, the canopy shafts, the spot beam, the wisps, and the canopy baseline underneath them. No non-finite pixels in the cases that count them. They see [the same things our other render cases see](/2026-12-08-how-we-catch-rendering-regressions), which is whether a picture changed.
