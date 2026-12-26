---
title: "The lamps weren't noisy. They were leaking"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "wgsl", "rendering", "denoising", "restir", "path-tracing", "testing", "pulsar"]
description: "After we rewrote our lighting, lamp light looked worse, and we were sure it was noise. A path tracer said otherwise: with 1,000 lamps, the dark parts of the city were 4.8 times too bright. The denoiser had been carrying light past the edge of every lamp, one step a frame. The fix cost nothing on the GPU, and lamps now flicker 17% more while you move."
thumbnail: ./assets/thumb.jpg
---

We rewrote how our renderer lights things. [Every light goes down one path now](/2026-12-18-every-light-one-path): sun, lamps, a glowing sign. It's a better design than what we had, and the picture had got worse. So we reviewed all of it, and found 4 critical and 18 serious problems.

This post is about the first of them. It shows how to tell noise from a wrong answer, why a filter that feeds itself can leak, and why a test that compares with a stored picture didn't notice.

## The theory

Lamps looked bad. In a street at night, the ground around a lamp wasn't clean. We knew why, or thought so.

The renderer doesn't light a pixel with every lamp. In a city with 1,000 of them that would never finish. For each pixel it picks a few, more often those that matter, and scales what it gets so that it's right *on average*. A single frame of that is speckled, so a denoiser cleans it up: it averages a pixel with its own past, and with its neighbours.

We had just fixed a bug in that denoiser, and from reading the code we believed that, as a side effect, it no longer averaged lamps with the neighbours. So lamps look worse, and the part that smooths lamps has just been switched off. It's a theory that explains everything, and it's very hard to look any further once you have one of those: lamp light is noisy, because the spatial filter is off.

Then we measured it.

## The judge

For questions like this we have a path tracer. It follows light the slow way, with no shortcuts and no neighbours, for as long as it takes, and what comes out is right. [We've used it to check indirect light before.](/2026-12-05-global-illumination-against-a-path-tracer) The error of a picture is then how far its pixels are from that one, relative to how bright they should be. 0 is perfect.

The scene is a city two kilometres wide, at night, with 1,000 street lights. On the renderer as it was, the error was 1.41.

That isn't noise. An error of 1.41 means that pixels are off by more than their own brightness, on average. It's hard to get there by being speckled around the right value. It's easy if there's light where there shouldn't be any. The dark parts of the city were 4.8 times too bright.

Here is the city, as our test suite had stored it, next to the path tracer's.

:::compare
![Our renderer before the fix](./assets/city-before.jpg)
![The path tracer](./assets/city-reference.jpg)
:::

You could stare at that for a while and find nothing worse than a certain softness. Now the same two pictures, six times brighter.

:::compare
![Before the fix, six times brighter](./assets/city-before-bright.jpg)
![The path tracer, six times brighter](./assets/city-reference-bright.jpg)
:::

Look at the middle and the lower right. Walls glow that no lamp can reach. The pools have a halo, and light has crept along the sides of the houses. It's a leak. It had been there in plain sight, and we'd looked at it and seen noise.

## Why light would creep

A denoiser that averages with the neighbours has to know when to stop. If it averages across the edge of a wall, the wall smears into the street. So it looks at depth and at the direction of the surface: if those differ, that neighbour is a different thing, leave it out.

A lamp has an edge too, where its range ends, or where the cone of a spotlight does. And that edge isn't in the depth, or in the surface. The street is one flat street. Half of it is lit. Nothing in what the denoiser was given says that there's a line across it.

So the filter carries a bit of light over the line. A few pixels, less and less. That's a blur, you accept a little of that, and it would've been all, if not for the past.

Our denoiser did this in each frame:

1. Take the last frame's result, and mix in the new samples.
2. Filter that with the neighbours.
3. Show it, and *keep it*, as the last frame's result for the next one.

So the filter that we thought was off ran in every frame, and step 3 is the leak. In the first frame light gets a few pixels over the edge. In the second frame, those pixels are part of the past, so they're lit, as far as anyone knows. The filter takes *their* light a few pixels further. After a hundred frames the light has walked a long way from its lamp, and it never stops walking.

![Two versions of the denoiser. Before, the blurred output of the neighbour filter became the next frame's history, so light moved one filter width further each frame. Now the history is taken before the filter](./assets/feedback.svg)

There was something that made it worse. How far the filter reaches depends on how far away the light was stopped. If a lamp's ray hit something close by, the light there has detail, so blur less. A spot that gets no light at all has no such distance. It was stored as "very far", and so the unlit places had the widest filter of all. They reached furthest for light, exactly where there ought to be none.

## A model on the desk

We didn't want to be wrong twice. So before touching the renderer we wrote the denoiser again, in 80 lines of Python: a flat street, one round pool of light with a radius of 14 pixels, the same steps, the same constants. Then it's cheap to ask "what if".

:::gallery
![The lamp's real light](./assets/sim-truth.png)
![160 frames, the filtered picture fed back](./assets/sim-feedback.png)
![160 frames, not fed back](./assets/sim-no-feedback.png)
:::

These come from that model, run again for this post. No graphics card is involved. The middle one is our lamp. The total amount of light is nearly right, 5% too much. It's just no longer where it should be.

![Line chart of brightness against distance from the middle of the pool. The true pool drops from 1 to 0 at 14 pixels. With the filter's result fed back, light falls slowly from 0.65 in the middle to 0.05 at 27 pixels. Without, it falls from 1 to 0 between 10 and 18 pixels](./assets/leak-profile.svg)

The model also let us bury some theories quickly.

**"The filter's smallest radius is too small."** This was the first fix we tried, since a short filter looked like the obvious reason for noise. With a larger one the light went on creeping.

**"One recent change did it."** The error had gone from 0.93 to 1.41 in a few days, and we had a suspect. We ran without it, and it wasn't the reason.

**"It's the cap on how long the past may be."** A shorter memory should forget wrong light sooner. It didn't help either.

What helped was to not feed the filtered picture back.

## The fix

The past is now what comes out of step 1. The filter runs after it, for the picture, and then its result is thrown away. Light can still get over an edge by the width of one filter, once. It can't walk.

That isn't free of thought, because the feedback was there for a reason. A filter that builds on its own work gets smoother with each frame, and for *indirect* light, which has bounced off a wall or two, that's right. Indirect light has no edges of its own. When we took the feedback away from it, one test scene got 31% noisier. So now each kind of light says what it wants, and indirect light still asks for the old way:

```rust
/// This signal's light has no edges of its own: its filtered
/// outputs are the history.
.with_filtered_history()
```

None of this is a discovery. NVIDIA's ReBLUR keeps the blurred result as history, SVGF feeds back only its first and narrowest pass, and there are reasons for both in their papers. We had taken a scheme that's good for bounced light and used it on lamps.

Two smaller leaks had the same shape, light carried over an edge that nobody had told the filter about. Highlights were blurred by the width of the highlight, though our samples already contained that width. And between traced pixels, highlights were filled in with a plain average of 3 × 3 blocks. Both are gone.

| Error against the path tracer, RTX 3060, 1280×720 | Before | After |
|---|---:|---:|
| 1,000 lamps | 1.406 | 0.156 |
| 10,000 lamps | 0.330 | 0.110 |
| 50,000 lamps | 0.242 | 0.123 |
| Lamps and sun | 0.072 | 0.037 |

![Bars before and after for 1,000, 10,000, 50,000 lamps and for lamps with sun](./assets/error.svg)

It's worst with the fewest lamps, which looked odd until we thought about it. With 50,000 of them there's hardly a dark place left for light to leak into.

:::compare
![Before the fix, six times brighter](./assets/city-1.jpg)
![After the fix, six times brighter](./assets/city-2.jpg)
:::

## A constant 1 that settled at 0.985

While writing tests for this, we gave the denoiser the easiest input there is. Every sample is 1, forever. It should say 1. It said 0.985.

The past is stored in half-precision numbers to save memory, and the graphics card, when it converts a number to half precision, cuts off the rest. It always rounds down. You lose a tiny bit. Then the next frame reads that, mixes, stores, and loses a tiny bit more. With a memory of 32 frames it comes to rest 1.5% too dark.

Every stored picture that's reused has this. The cure is to round fairly: up as often as down. Bounced light had already been doing so, and lamps hadn't.

## What got worse

Lamps flicker more when you move. At street level with 10,000 lamps it's 17% more, and highlights are grainier. We'd been hiding noise under a blur, and the blur is gone.

| Moving camera, RTX 3060 | Error before | Error after | Flicker before | Flicker after |
|---|---:|---:|---:|---:|
| 1,000 lamps, flying | 0.602 | 0.338 | 0.103 | 0.080 |
| 1,000 lamps, right after a cut | 1.127 | 0.131 | 0.0031 | 0.0025 |
| 10,000 lamps, in the street | 0.070 | 0.041 | 0.0138 | **0.0161** |
| 10,000 lamps, smooth floor | 0.089 | 0.061 | 0.0290 | **0.0338** |

It also takes 9.4 MB more memory, because there are two pictures to keep now. GPU time didn't move.

This is how it looks while the camera flies, at its worst:

![A street at night with a moving camera. Left: with more fixes to the denoiser than this post describes. Middle: before those. Right: the path tracer. There is a way to go.](./assets/moving.jpg)

We put that in so that you don't get the wrong idea from the other pictures. Standing still is solved, more or less. Moving isn't.

## The stored picture leaked too

Something bothered us afterwards. We have a [test suite that catches changes in the picture](/2026-12-08-how-we-catch-rendering-regressions), and it has exactly this scene. Why hadn't it told us?

Because it compares with a stored picture, and the stored picture was taken with the leak in it. In its file you can read that the error against the path tracer was 0.934, and the test's job was to complain if that number *changed*. The number was terrible, and it was stable.

When the leak was fixed the test went red. It said the lamp scenes were broken, since they looked nothing like the stored ones.

The fix is one line per scene. Those that have a path-traced twin now carry an upper limit as well as an expected value:

```toml
[[case.metric]]
type = "path_traced"
reference = "lights_many_path_traced_1k"
max = { mre = 0.2 }
```

"Same as yesterday" is a good question. It can't be the only one.

## Three more that weren't what they looked like

A surprising part of the other findings looked like one fault and were another.

**A scene that was too bright.** One quality setting showed the sun 1.55 times as bright as the others did. It looked like an exposure problem. The sun was being added twice. A flag saying "the sun is drawn separately" was written to the graphics card directly, and the block of memory it lives in was written through a queue, which is carried out later. So the block landed on top of the flag, and reset it. Both writes are right. Their order isn't the order in which you read them in the code.

**Everything a bit soft.** Shadows, reflections and bounced light were smeared by about 2.4 pixels as soon as our upscaler was on, even with the camera standing still. An upscaler shakes the camera by a fraction of a pixel in each frame, so that it sees something new each time. The denoiser looked up where a pixel had been in the last frame and included that shake. So it read the past from between the pixels, frame after frame, and each reading blurs a little. The same story as the lamps: a tiny spread, and a loop.

**A slow frame.** One of our example worlds spent 7 to 10 ms of each frame on lamps, in full daylight, with no lamp in it. The player can hold a glowing block. The example made all of the blocks at the start and hid the ones that weren't in your hand by scaling them to zero. To the renderer, a lamp of size zero is still a lamp.

## What is not done

- Highlights on a smooth floor break into blocky holes when the camera moves. They did before, too.
- On a long flight over the city the error still climbs from 0.12 to 0.37.
- A way to tell the filter where a lamp's edge is. We know the lamp. We could just say so, and then it could filter right up to it.
- More noise gets through in motion than we'd like. We're working on that.
