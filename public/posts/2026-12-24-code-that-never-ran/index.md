---
title: "Code that never ran made our shader 2.6 times slower"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["wgsl", "gpu", "performance", "shaders", "rendering", "profiling", "pulsar"]
description: "We added cloth and lacquer to our materials. Scenes with neither got slower: one lighting pass went from 0.35 to 0.92 ms and the picture didn't change by a pixel. Hiding the new code behind a branch won back half. A second shader without it got us to 0.48, and we never reached the 0.345 we were aiming for."
thumbnail: ./assets/thumb.jpg
---

We compared two versions of the engine on a laptop with an RTX Spark, before and after a round of lighting work. The pictures were nearly the same. That was the good news, and the point of the exercise.

The city with 1,000 lamps took 6.1 ms a frame before and 7.3 after.

With a time for each pass you can see where that goes, and it's all in one place. The pass is called "Direct: temporal". It takes the lamps that a pixel picked in the last frame, and decides whether they're still a good pick in this one. It had gone from 0.347 to 0.916 ms. Nothing about it had changed. Or so we thought.

## Two wrong ideas

The first: the shader had started to prepare the surface once more than it needed to, a second copy of the same work. We made a version that does it once. It won back 18% of what we'd lost with the lamps, and 7% in another scene.

The second: our highlights can be stretched, as on brushed metal, and that's some extra arithmetic for every lamp. We took it out. Nothing.

Both could be tried without building anything. Our shaders can be read from disk when the engine starts, so a variant is a file you copy over another one. We'd recommend that to anyone. A build of the engine for each guess, and we'd have guessed twice and gone to bed.

The third variant took out the cloth and the lacquer.

## Cloth and lacquer

*Sheen* is the soft glow at the edge of cloth. *Clear coat* is a thin layer of lacquer over something else, like car paint. Our materials had both for a while, but they were added at the very end, once per pixel, and that was wrong in ways you could see. Two lamps over a lacquered floor made one highlight, somewhere between them. So they'd just been moved to where they belong: into the function that says how a surface reflects light, which runs for every lamp a pixel looks at.

No surface in that city has either. It's concrete and lamps. The code even asked, for each: if there's no coat, skip this part.

Without that code the pass took 0.343 ms. All of the lost time had come back, and it had been spent on code that was never executed.

## How code that doesn't run costs time

A graphics card doesn't run a shader for one pixel. It runs it for a bundle of 32 at once, and has thousands of those in flight. What each of them needs to remember lives in registers, and how many a shader needs is decided when it is compiled. It's decided by its worst moment.

The new terms sit in the innermost loop. For their sake, everything that belongs to the lamp and the surface has to be kept while they'd be computed, along with what they need themselves. The card has to have that room ready whether or not you go there. If a shader needs more registers, fewer bundles fit at the same time. And if fewer fit, the card has less to do while one of them is waiting for memory. This pass waits for memory a lot.

That's our explanation, and it's the usual one. We didn't look at the compiled code to prove it. What we have is the timings.

So it isn't the branch that costs. It's the code on the other side of it, being there.

## Behind a branch isn't gone

If it's about being there, then put it somewhere else. We moved both layers out of the lobe function into a block of their own, which is only entered by a surface that has one. The base is computed first, then finished with, then the layers if there are any. Nothing overlaps.

0.648 ms. Better than 0.90, and still far from 0.345.

![Bars: before the layers 0.347 ms, with layers 0.90, layers deleted 0.343, layers behind a branch 0.648, a separate shader without layers 0.48](./assets/variants.svg)

The only thing that takes a piece of code out of a shader is to have a shader that doesn't contain it.

## Two shaders

The screen is cut into tiles anyway. A small step looks at each tile and asks whether any surface in it has a coat or a sheen. Tiles without go to a version of the pass that has never heard of them, and the rest go to the full one. In the city, that's no tile at all.

| ms, laptop | Before | With layers | Two shaders | Target |
|---|---:|---:|---:|---:|
| 1,000 lamps | 0.347 | 0.90 | 0.454 and 0.509 | 0.345 |
| Lamps and sun | 0.427 | 1.167 | 0.553 and 0.569 | 0.427 |
| Large indoor level | 0.714 | 0.818 | 0.776 and 0.769 | 0.714 |

We missed the target in all three. The likely reason is other work that went into the same pass in those days, the one that keeps moving lights from lagging behind. We haven't proven that, and we've stopped at this point.

Be careful with claims about this kind of change, ours included. We could say that lamp-heavy scenes became up to 0.7 ms faster. They did, compared with the version right before the fix. Compared with the one from before all this, lamps are still a little slower.

## A scene that can't tell

All of the variants gave the same picture, to the last digit of the error. That sounds reassuring, and it's worth nothing. The scenes have no cloth and no lacquer. A version that drew lacquer pink would have passed.

So the three scenes that found the slowdown couldn't tell us whether the fix was right. For that there's another test, two lamps over a lacquered floor, which has to show two highlights.

## Why we keep both numbers

There's a temptation to file this under "shaders are weird" and move on. We've written down two rules from it.

A new feature of a material is measured in a scene that doesn't use it. Everybody measures the scene with the lacquer. That one is expected to cost something, and nobody is surprised. The bill nobody asked for arrives in all the other scenes.

And a pass is compared with its own past, by name. The whole frame had grown by 20%, which we would have put down to all the new features together. "Direct: temporal, 2.6 times" isn't something you put down to anything.

## What is not done

- The last 0.13 ms.
- A look at the compiled shader, to see the registers instead of guessing at them.
- An alarm. Our test suite writes down how long each pass takes, but only as information. It wouldn't have failed on this.
