---
title: "The smoke was in front of the window and the window was drawn over it"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["wgsl", "rendering", "volumetrics", "fog", "transparency", "architecture", "pulsar"]
description: "Clouds, fog, smoke and light shafts each painted themselves over the frame, always in the same order. So fog swallowed the sea, and glass appeared through smoke that stood in front of it. One pass now sorts them by distance at each pixel. It costs 0.06 ms with fog and 0.20 with smoke. A layer still has only one distance, so a window in the middle of the smoke gets all of it or none."
thumbnail: ./assets/thumb.jpg
---

Put a pane of green glass in a level. Put a few puffs of smoke in front of it. In our engine you got this:

![A green pane, and smoke that is nearer to the camera than the pane](./assets/glass-before.jpg)

The glass isn't in front. It stands behind the smoke. It was just drawn later.

And here's a foggy morning by the sea:

![There's an ocean in this picture](./assets/sea-before.jpg)

There's an ocean in that one. The two faults have the same cause.

## Everybody paints

For solid things, a renderer keeps a depth for each pixel. Whoever is nearest wins, and it doesn't matter who's drawn first. It's one of the oldest ideas in graphics and it's why nobody thinks about order any more.

It doesn't work for things you can see through. Smoke doesn't replace what's behind it. It takes some of that light away and adds some of its own. If there's smoke in front of a cloud in front of a hill, you have to do the cloud first and then the smoke. Do it the other way round and you've got a cloud in front of smoke.

We have several systems that draw such things. Clouds belong to the sky. Fog fills a level, or boxes in it. Smoke comes from [a small gas solver](/2026-12-21-neural-fluids). [Light shafts](/2026-12-18-ray-fog) have a pass to themselves. Each of them was written well enough on its own, and each of them ended by painting its result over the whole frame.

So the order in which they'd been *listed* was the order they appeared in. First clouds, then fog, then smoke, then shafts. If the fog was in front of the smoke in the world, too bad.

And glass comes after all of that, since glass wants to show what's behind it. By then the smoke has become part of the picture. The glass takes the picture and tints it green.

![Before, each medium painted over the frame in a fixed order. Now each hands in a layer with its distance and one pass sorts them](./assets/order.svg)

## Everybody hands in a layer

Nobody paints any more. Each of them hands in what it knows about a pixel: how much light it adds, how much of the light behind it gets through, and how far away it is. Then one pass takes them all, sorts them, and does the painting.

Fog is a bit different. It has no distance, since it's everywhere. It was already kept in a grid in front of the camera, 12 pixels to a cell and many cells deep, that says for each depth how much fog there is up to there. So fog goes *between* the layers. Up to the smoke, this much. From the smoke to the hill, that much.

That's all of it, in the comment at the top of the shader, where S is light added, T is light let through, g is the grid and k counts the layers from near to far:

```text
L = sum_k T_1..T_k-1 [ S_g(z_k-1, z_k) + T_g(z_k) S_k ]
  + T_1..T_n [ S_g(z_n, z_s) + T_g(z_s) L_surface ]
```

It does up to four layers for a pixel, which is all we have. The pass doesn't know what a cloud is. It has a list, and any plugin can put something in it.

## The missing sea

The sea wasn't a question of order. Water doesn't write a depth in our renderer, because you can see into it. So when the fog asked "how far is the nearest thing here?", the answer over the sea was: nothing, all the way to the horizon. And that much fog is a grey wall.

Now whoever draws something without a depth says where it is, separately. Water does. So does a [portal](/2026-09-18-folding-space), which had the same trouble, as the fog in front of it isn't the fog behind it.

![The same place. The fog lies on the water now](./assets/sea-after.jpg)

## Soft smoke

Then for the glass. Glass is drawn later, at its own depth, so it needs to know what's in front of *it*, not in front of the hill. The fog grid has exactly that sort of answer. So we wrote the layers back into the grid, and glass could look up everything in one place.

And it worked, and it looked like this:

:::compare
![Smoke from the grid](./assets/soft.jpg)
![Smoke for each pixel](./assets/sharp.jpg)
:::

The order was right. But the grid has cells of twelve pixels, which is fine for fog, because fog has no edges. Smoke has. Inside the outline of the pane you saw it through a bathroom window. We'd traded one fault for a prettier one.

The cure was already there. The pass that does the sorting knows the exact answer for each pixel, because it's just worked it out. It can keep it: how much light the layers add in front, how much they let through, and where the first and the last of them are. That's 12 bytes for each pixel.

Then glass asks, and there are three cases. Behind all the layers? Take what was kept. In front of all of them? Then only the fog matters. Between two? Then it's back to the grid:

```wgsl
let layers = textureLoad(reach, p, 0).xy;
if layers.y <= 0.0 || (distance >= layers.x && distance < layers.y) {
    return textureSampleLevel(grid, grid_sampler, vec3<f32>(uv, w), 0.0);
}
```

Nearly every pane of glass in nearly every level is in one of the first two.

## The bill

We'd said beforehand that one pass must not cost more than the separate ones did. Here it is on a laptop with an RTX Spark, at 1920 × 1080, adding one thing after another:

| GPU ms | Clouds | and fog | and smoke | and glass |
|---|---:|---:|---:|---:|
| Sorting and painting | 0.00 | 0.06 | 0.20 | 0.20 |
| Working out the fog | 0.00 | 0.34 | 0.35 | 0.34 |
| Working out the smoke | 0.00 | 0.00 | 0.53 | 0.53 |
| Working out the clouds | 0.33 | 0.33 | 0.33 | 0.33 |

![Stacked bars. Clouds only 0.33. With fog 0.33, 0.34 and 0.06. With smoke 0.33, 0.35, 0.53 and 0.20. With glass the same](./assets/bill.svg)

With clouds alone it's zero, and that's a real zero. If there's nothing to sort, the pass isn't in the frame. Glass adds nothing that we can measure.

We haven't timed the old passes on the same machine, so we can't tell you if it got faster. Three full-screen passes went, with their three images the size of the screen. It would be odd if it hadn't.

Something else came with it. The lines that went were mostly copies. One of the systems, neural fog, had started life as the parent of the smoke solver, and the two marched through their boxes with code that differed in about nine lines. We removed that one completely. Levels that used it load with smoke in its place.

## A test that moved

One of the tests that came with this checks that the sun doesn't glare on water in the shade of a wall. It takes one picture, and compares the shaded part with the sunny part next to it. On software it was fine. On a real card it failed.

It wasn't the shadow. The sea has waves, and a wave had moved the glare a bit to the left between one run and the next, out of the part the test looked at. Now the waves stand still for the test, and it compares the same spot with and without the wall. Behind it, 0.42 of the light is left. Beside it, 0.95.

## What is not done

- **One distance for each layer.** A pane of glass in the middle of a cloud of smoke gets all the smoke or none of it. The smoke knows how it's spread along the ray, and squeezes that into one number.
- **Fog inside a thick cloud** is in front of it or behind it, for the same reason.
- **Between two layers it's still soft**, with twelve pixels to a cell. The same goes for particles, which always ask the grid.
- **Beyond the reach of the grid**, 4 kilometres when there's no fog to set it, glass sees no layers.
- **We haven't compared it with the truth.** Our [path tracer](/2026-12-05-global-illumination-against-a-path-tracer) can't see fog or smoke yet. It goes through them as if they weren't there. We have a plan for that, and until then "right" means that it's in the right order and looks right to us.
