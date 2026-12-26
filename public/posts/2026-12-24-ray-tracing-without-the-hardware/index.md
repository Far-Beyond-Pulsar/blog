---
title: "Testing ray tracing without the hardware"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "ray-tracing", "vulkan", "lavapipe", "testing", "path-tracing", "pulsar"]
description: "We had a fix for ray-traced characters, a test for it that had never run on anything, and no graphics card at hand. So we made the processor trace the rays. The driver crashed twice before it answered. Here's what a software driver can prove about ray tracing, and what it can't."
thumbnail: ./assets/thumb.jpg
---

We'd fixed a bug where [a character with several materials was drawn in only one of them](/2026-12-24-counted-materials). The picture on the screen was right. But our engine also keeps a second version of the scene, the one that rays travel through, for reflections, shadows and bounced light. The same mistake was in there, and we'd fixed it there too. We thought.

We had a test for that half. It draws a person with a red upper body and blue legs, by tracing rays, and checks which colour is where. It began like this:

```rust
let Some(gpu) = device().filter(|(device, _)| device.features().contains(rays)) else {
    eprintln!("no ray queries: skipped");
    return;
};
```

If the machine can't trace rays, the test says so and leaves, and the test runner paints it green. On our cloud machines, which have no graphics card, that's what it had done every time. It had never once run to the end, on anything. And we'd just had [a lesson](/2026-12-24-counted-materials) about tests that are green for the wrong reason.

The obvious way out is a machine with a card that can trace rays. But a test you can only run on one special machine is a test you run seldom. So we wanted to know how far you get without one.

## A driver without a card

Our cloud machines draw with lavapipe, a part of Mesa. It's a complete Vulkan driver that does everything on the processor. Many of our picture tests run on it.

It also says that it can do ray queries. Our engine doesn't believe it:

```rust
/// Software Vulkan (lavapipe / llvmpipe, and CPU adapters in general)
/// reports `EXPERIMENTAL_RAY_QUERY`, but its shader compiler crashes building
/// ray-query pipelines and the device is lost
pub fn usable_adapter_features(adapter: &wgpu::Adapter) -> wgpu::Features {
    let mut features = adapter.features();
    if !ray_queries_usable(&adapter.get_info()) {
        features.remove(wgpu::Features::EXPERIMENTAL_RAY_QUERY);
    }
    features
}
```

We'd written that some time ago, after an earlier version of our bounced light took the driver down. It's a good rule for the engine. Somebody who starts the editor on such a machine should get a picture, not a crash.

But it's a rule about our whole renderer. It says that somewhere in there is a pipeline that this driver can't build. It doesn't say which one, and our test needed very little of it. So we switched the check off by hand, on our own copy, and ran the test.

It crashed.

We gave it more memory and ran it again. It crashed again.

## Which part of it crashes?

A driver that dies doesn't leave a message, so we cut the frame into pieces to see which one it dies in. It wasn't the tracing. Rays were being traced and hitting things. It was one step of our bounced light: the pass that works out how bright a surface is at the point where a ray hits it. That's one of our largest shaders. The driver's compiler goes down on it, and we don't know why.

We didn't need bounced light. We needed a ray to hit a trouser leg and tell us that it's blue.

We have something else that does this. Next to the real-time renderer there's a reference path tracer. It's slow and simple on purpose, it's what we compare the fast one with, and it reads the same ray-traced scene. That's the point here: whatever the scene says about the person's legs, both get the same answer. With bounced light off and the path tracer on, there was nothing left in the frame that the driver couldn't build.

![The ray-traced scene feeds two readers: the real-time light, which crashes the software driver, and the reference path tracer, which runs. The bug was in the scene, so either reader shows it](./assets/path.svg)

64 frames of 256 by 256 pixels, on a processor. It passed:

| | Red pixels | Blue pixels |
|---|---|---|
| Above the waist | 3,218 | 0 |
| Below the waist | 0 | 2,301 |

## Now make it fail

A test that passes the first time it ever runs hasn't told you much. Perhaps it would pass with anything.

So we put the bug back. One number, the slot of every part forced to zero again, and nothing else touched. The person came out red from head to toe and the test failed.

![The person as rays see them, before the fix and after it. Reference path tracer on a software driver, bounced light off](./assets/ray-traced.png)

(The slanted edge across the belly isn't a mistake. The body is made of few and large triangles, and the test gives each to the upper or the lower half as a whole, by the height of its middle.)

From the first try to that failure it took about half an hour, crashes included, and no graphics card.

## What you can prove like this

This is how we'd sort our checks after a few weeks of working like this. It's our experience with our engine, not a rule.

| Question | On a software driver |
|---|---|
| Does a ray meet the right thing, with the right material? | Yes, if the pipeline builds at all |
| Is the colour, shape or count in a picture right? | Yes |
| Is a draw missing, doubled or in the wrong order? | Yes |
| What does the frame cost? | No. It can be wrong by [hundreds of times](/2026-12-24-one-million-particles) |
| Does a texture filter exactly like on a card? | No |
| Does the whole renderer run with ray tracing on? | No, for us it crashes |
| Does it work on real cards? | No. Eleven of 63 terrain tests that passed in software failed on an RTX 3060 |

The last line is the one to keep in mind. A software driver is one more driver. It has its own bugs and its own way of rounding, and it's more patient than any card. If something's wrong there, it's nearly always your mistake. If it's right there, it's right on one driver.

But for "did we wire this up correctly", it's plenty, and that's most of what goes wrong.

## What is not done

- The test has still only run on the software driver, with the check switched off by hand. On a card with ray queries it runs as it is. We haven't seen that yet.
- It isn't automatic. On our cloud machines the test still says "skipped". The clean way would be to ask for ray queries only where the test needs them, and keep the engine's rule for everybody else.
- We don't know what the driver's compiler dislikes about that one shader. We haven't cut it down to something we could report to Mesa.
- Reflections, ray-traced shadows and bounced light on a character with several materials read the same scene, but we haven't looked at them on a card with this in mind.
