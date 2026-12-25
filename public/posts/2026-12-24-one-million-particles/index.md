---
title: "461 milliseconds on one GPU, 0.59 on another"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "wgpu", "wgsl", "particles", "profiling", "performance", "texture-streaming", "pulsar"]
description: "One pass in our particle renderer took almost half a second per frame, and it was doing work for nothing. We fixed it and the time went to 0.7 ms. Then we measured the same fix on a real graphics card. It saves half a millisecond there. The bug was real both times. The number wasn't."
thumbnail: ./assets/thumb.jpg
---

A million particles, on a machine without a graphics card. We hadn't expected it to be quick. All the drawing there is done by lavapipe, a driver that plays graphics card on the processor, and a million of anything is a lot for a processor.

But when we looked at where the time went, one line stood out. It was a pass called "Feedback: Particle Textures", with 461 milliseconds per frame.

The particles in that scene had no textures.

## What the pass is for

Our textures are streamed. A big image sits on the disk in several sizes, and only the sizes that somebody can see are in the card's memory. To know which ones those are, we ask the picture. Now and then the scene is drawn a second time, very small, and into nothing. No colour comes out of it. The shader looks up its textures as usual, and each lookup leaves a note that says "this image was read, at this size". Later we read the notes and load what's missing.

Particles can have images too, so they have a pass of their own that does this. This was its whole shader:

```wgsl
@fragment
fn fs_feedback(in: VOut) {
    let s = sprites[in.sprite];
    let texel = picture(s, in.at);
    // Keeps the read: its note is what this pass is for.
    if texel.a < 0.0 { discard; }
}
```

It looks up the particle's picture and does nothing with it. That's right, because the lookup is the point.

Many particles don't have an image from the project, though. Our example smoke, sparks and fire use soft shapes that are built into the engine. Those are always in memory, nobody streams them, and looking them up leaves no note. So for each of those particles, this pass worked out where its six corners are, cut it into pixels, looked up a built-in shape, and threw the result away. A million times, to find out nothing.

![Our four example effects at four moments: fire, smoke, sparks and an explosion. All of them use the built-in shapes. Drawn in software](./assets/effects.png)

It wasn't a mistake in any one line. The normal drawing of the particles has a sorted list of everything in view, and it can draw that list with one command. The feedback pass needed something to draw, the list was there, and so it drew the list.

## A second, shorter list

Before the particles are drawn, a compute shader goes over all of them. It decides which are in view and writes down what's needed to draw them. At that moment it holds each particle in its hand, and it knows whether it has an image. So it can write a second list while it's there:

```wgsl
if s.texture != NO_TEXTURE {
    textured[atomicAdd(&seen.textured_count, 1u)] = slot;
}
```

The length of that list goes to the card as the size of the feedback's draw. No image, no entry. If the list is empty, the draw has zero instances, and the card has nothing to do. The processor never needs to know how many there were.

The list isn't sorted. Particles that are drawn for the eye have to go from back to front, because they're see-through. Notes about textures don't care about order.

![All particles in view go into a sorted list for drawing. Only those with an image of their own go into a second, unsorted list for the texture feedback. Before, the feedback drew the first list](./assets/lists.svg)

It comes with a test. It makes 40 particles with an image, 25 with a built-in shape and 10 whose image is still loading, and reads the two draw commands back from the card. Drawn: 65. Noted: 40. The ten that are still loading are in neither, because you can't draw them yet.

461 milliseconds became 0.7. We were quite pleased with ourselves.

## And on a graphics card?

We could have written this post at that point. "Six hundred times faster" is a good headline, and each of the two numbers in it was measured.

But we also wanted to know what a million particles cost on a PC with an RTX 3060, so we measured the version without the fix there as well. This is the pass alone, on that card, at 1920 by 1080:

| A million particles, RTX 3060 | Before | After |
|---|---|---|
| Feedback pass | 0.59 ms | 0.03 ms |

And this is everything the particles do in a frame:

![Bar chart of GPU milliseconds before and after. Four effects 0.51 and 0.52. 250,000 particles 1.72 and 1.57. A million particles 5.66 and 5.17. Camera inside smoke 4.99 and 5.07.](./assets/frames.svg)

Half a millisecond of 5.66, or 9%. With a quarter of a million particles it's 0.15 ms. In the two scenes that look like a game, it's nothing, and one of them came out slightly slower, which is noise.

On the software driver this pass was a catastrophe. On the card, nobody would have noticed it.

## Why so far apart

This part is our reading of it. We haven't taken the driver apart.

A real card does the front half of drawing in special hardware. It takes corners, puts them together to triangles, and finds the pixels. A million little sprites are six million corners, and a card like this eats those. The picture was tiny and went into nothing, so there was hardly anything to do afterwards.

On the processor there's no such hardware. Every corner is a few hundred instructions like any others, on a handful of cores.

So the software driver isn't a slow graphics card. If it were, everything would be slower by the same factor, and we could divide. It's a different machine, with other things that are cheap and other things that are dear. For this pass the two are 780 times apart. For another it could be 50. You can't work out one from the other, and you can't even trust the order. The pass that's the worst here may be the ninth there.

What it did tell us correctly was that a million particles were being drawn for no reason. The fix is right on both machines, it's a dozen lines of shader, and a pass that costs 0.59 ms for nothing is still a pass that costs 0.59 ms for nothing. We'd make it again.

We just wouldn't make it first. On the card, the scene that hurts is the last one, with the camera inside the smoke. Almost all its time goes into drawing big soft sprites on top of each other. That's where we went next. The empty corners of a sprite no longer pay for light or blending, and on a laptop with an RTX Spark the smoke went from 2.80 to 2.45 ms. It's only 12%, and it's 12% of something you can feel.

So we look at the software driver for what is being drawn, and at the card for what it costs. A number from the first can go into a bug report. It can't go into a headline.

## What is not done

- With thousands of textured particles, the pass still draws all of them, though ten thousand sparks with the same image say much the same thing. A few of them would probably do.
- The smoke is still the slowest thing for its size.
- We only know the software driver's time for the whole pass. We never looked at which part of it takes the 461 ms.
- Particles don't throw shadows yet, and they only bounce off simple shapes.
