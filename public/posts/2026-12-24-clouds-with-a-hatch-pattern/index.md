---
title: "From 20 kilometres up, our clouds looked knitted"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["wgsl", "rendering", "clouds", "noise", "aliasing", "sky", "pulsar"]
description: "Seen from orbit, the tops of our clouds had a weave on them, like cloth. We blamed our block-shaped clouds first, and that scene had none. The cause was a small box of noise that repeated every 800 metres. A larger box, turned at an angle, costs about 9 MB and no time. We haven't confirmed that it's the only pattern up there."
thumbnail: ./assets/thumb.jpg
---

You can fly up in our engine until the ground becomes a planet. [The clouds come along](/2026-11-25-the-sky-is-a-system): the ones you stood under are the ones you look down on.

We did that, stopped at twenty kilometres and took a picture, because the cloud tops were hatched. Close to the ground there was nothing wrong. From up there it looked as if someone had knitted them.

![Our renderer, before on the left and after on the right. Look for the regular weave in the lit part](./assets/tops.jpg)

It's faint in a still picture. When the camera moves it's all you see, because the weave stands still in the world and the eye is very good at that sort of thing.

## The wrong suspect

We've had a stripes problem before, in the terrain. That's another post, and a longer one. Anything regular in a picture of a voxel world makes you think of voxels, and there's a style of cloud in our engine that's made of blocks. So the first guess was that the blocks were showing through.

It took one look at the level to end that. Its atmosphere had no block clouds in it.

## Eight blobs in a box

A cloud, in a renderer like ours, is a function. You give it a point, and it says how much cloud is there. It's built from several layers of noise, from the weather over a continent down to the wisps at an edge. (Much of this goes back to [Andrew Schneider's work on Horizon Zero Dawn](https://www.guerrilla-games.com/read/the-real-time-volumetric-cloudscapes-of-horizon-zero-dawn), and it's how most games do it.)

Working out noise at every step of every ray would be far too slow, so you work it out once, put it in a small 3D texture, and read from that. The texture has an end. After the end it starts again, so it's made in such a way that the right side fits to the left.

Our wisps came from a texture of 32 × 32 × 32. The widest blobs in it were 16 texels wide. So there were two along each side, and eight in the whole box. In the sky, that box was 800 metres. Then it came again, and again, over the whole planet.

If you stand under a cloud, you see one or two of those boxes, from below, in perspective, moving. You'd never notice. From twenty kilometres you see thousands of them at once. One repeat is a few dozen pixels, and they all lie in neat rows, because the box is lined up with the axes of the world.

![The noise in a level slice, ten kilometres wide. On the left, the box as it was: two blobs along each side, repeated. On the right, as it is now. Computed for this post with the same recipe as the shader](./assets/wisps.jpg)

It doesn't look repeated if you look at one box. It has no sharp seam and no line you could point at. The rows are what you see.

There's a way to make that visible that doesn't rely on your eyes. Take the picture apart into waves, and draw a dot for each wave, further from the middle the finer it is. Something irregular gives a cloud of faint dots. Something that repeats has all its energy in a few of them:

![The same two slices as frequencies. Before, everything sits on a grid of points. After, it's spread out. The strongest point is 3.6 times weaker](./assets/spectrum.jpg)

The left one is what cloth looks like, too.

## The fix

Two changes. The box is four times as wide on each side, so the widest blobs sit eight to a side and there are 512 in it. And it's turned.

```wgsl
// The wisps' volume spans this many detail scales, so its repeat holds
// 8^3 of the widest wisps, and is turned from the layer: seen from above, a
// volume of few cells lying along it shows as a weave over the cloud tops.
const CLOUD_DETAIL_TILE: f32 = 4.0;
const CLOUD_DETAIL_TURN: mat3x3<f32> = CLOUD_MESO_TURN_B;
```

Turning it is worth more than it seems. A level cut through a box that lies straight hits the same pattern in every copy, at the same height. If the box stands at an angle, each copy gets cut somewhere else. It still repeats, every 3.2 kilometres along *its* axes. It takes a long way before the same slice comes back at the height of the cloud tops.

![What the old box does to clouds seen from above. A drawing made for this post with the noise above, stronger than in the renderer so you can see it](./assets/sim-before.jpg)

![The same clouds with the new one](./assets/sim-after.jpg)

The texture went from 32³ to 128³ texels, so it takes around 9 MB more video memory with its smaller versions. A reading of it costs the same as before, because the number of texels for each kilometre didn't change. We didn't see a difference in the timing: at 1080p on a laptop with an RTX Spark, clouds add about 0.59 ms to a frame from the ground and 0.37 from orbit.

The test we added isn't about how it looks. Two shaders and one line of Rust each know the size of this box, and if one of them changes, clouds get a different size without anybody saying a word. So a test reads the constants out of the shader and compares.

## Why we hadn't seen it

There's a note in the shader, a bit further up. The *big* noise in our clouds, for the weather, is turned already, by two different angles, with a comment on why. So we knew exactly what a row of boxes looks like from above. We'd left the wisps straight, because wisps are what you see from close by.

They were, until we flew up. The scale at which you look at a thing isn't a property of the thing.

## What is not done

- **We haven't confirmed it on the level where it was seen.** We made the before and after above at the same height, on another machine. We first saw it on a different machine with DirectX 12 and an upscaler, and that might have had a part in it.
- **It still repeats.** Every 3.2 kilometres, at an angle. Someone will fly higher.
- **The same question for the other layers.** The billows come from a box as well, of a different size. We looked, and saw nothing. We didn't put it through the frequency picture on the real renderer.
