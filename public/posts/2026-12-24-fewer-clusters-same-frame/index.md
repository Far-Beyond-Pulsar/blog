---
title: "We drew up to 94% fewer clusters and the frame took just as long"
date: "2026-12-28"
author: ["Tuafo"]
tags: ["rust", "wgsl", "rendering", "virtual-geometry", "culling", "performance", "profiling", "pulsar"]
description: "Our virtual geometry decided what to draw with bounds three to six times too large. Tight ones removed up to 94% of the clusters, and the frame came out between 5% faster and 5% slower. The old version had been hiding its waste by quietly drawing crowded places coarser. Once we'd found that, culling and drawing got 1.2 to 7 times faster. A two-second hitch went away and we still don't know why."
thumbnail: ./assets/thumb.jpg
---

We had found that our virtual geometry tested its clusters with bounds many times too large. So we gave them bounds that fit, and showed on the CPU that nothing visible went missing. On the graphics card it did what it promised. Depending on the view, it drew 41 to 94% fewer clusters.

And the frame took just as long. In the best view it was 5% faster. In the worst it was 5% slower.

This post is about where 94% of the work went.

## Clusters, very briefly

We've written about [our virtual geometry](/2026-10-22-virtual-geometry) at length, so here is only what you need.

A detailed mesh is cut into *clusters* of at most 128 triangles. Neighbouring clusters are put in a group, the group's triangles are simplified to about half, and the result is cut into clusters again. Do that until there's nearly nothing left and you have the whole mesh at every level of detail, in pieces. Each frame the GPU picks, for every part of every mesh, the coarsest piece whose error is smaller than a pixel. It's the idea behind [Nanite](https://advances.realtimerendering.com/s2021/Karis_Nanite_SIGGRAPH_Advances_2021_final.pdf), which made it famous.

Then it throws out what you can't see. A cluster off the screen is dropped. So is one that's behind something, and that is checked against a small pyramid made from the depth of the last frame. What survives is drawn by one of two rasterizers: the card's own, which likes large triangles, or a compute shader of ours, which is quicker when triangles are about a pixel in size.

![Four of the seven test views, 1920×1080. The statues are the Lucy, Thai statue and dragon scans from the Stanford 3D Scanning Repository](./assets/views.jpg)

Every one of those decisions asks the same thing: where is this cluster? And the answer is never the cluster. It's a sphere or a box around it, because those are cheap to test.

## Whose sphere is it?

We went to look at what that sphere is in our code, and it wasn't the cluster's.

Clusters of a group have to change level together. If one piece of a statue's shoulder goes to the coarse version and the piece beside it doesn't, their edges no longer match and there's a crack between them. The way to be sure they agree is to give them the same numbers. So every cluster in the group carries the *group's* sphere, and the test "is the error under a pixel at this distance" comes out the same for all of them. That's right, and it's how it should be.

The file format had one sphere for each cluster. So that same sphere was then used to ask whether the cluster is on the screen, whether it's hidden, and how large its triangles are.

![A lump of 174,720 triangles in 2,048 clusters. The coloured patch is one group of 16. The orange circle is the sphere all of them were tested with, and the blue box is what one of them takes up. Made with a small script for this post, not a capture of the engine](./assets/bounds.jpg)

A group is around sixteen clusters. On our meshes its sphere had 3 to 6 times the radius of the cluster. That's like looking for your keys by checking whether the city they're in is dark.

Here it is in the engine, in a courtyard with trees and statues:

:::compare
![The spheres that clusters were tested with. Each one belongs to a whole group](./assets/bounds-sphere.jpg)
![The same clusters, each with the box around itself](./assets/bounds-box.jpg)
:::


*About thirty clusters out of several hundred thousand, the same ones in both, each in its own colour. Both shapes are drawn over one frozen view. The scene has flat colours because this view has no light in it, and the outlines stop where there's only sky behind them.*

Slide over the tall tree on the right. The blue box is a piece of its trunk. The blue circle is what stood for it.

The large sphere goes wrong in three places.

A cluster well outside the screen counts as on it, because the sphere pokes in. Not terrible, that's only the rim.

A cluster behind a wall counts as visible, because its sphere sticks out above the wall. This one is bad. The more crowded a place is, the more is hidden in it, and the more of that you fail to notice.

And the choice between rasterizers goes wrong. We guessed how large the triangles were from how large the sphere was on screen. With a sphere five times too large, everything looked like it had large triangles, so nearly everything went to the hardware. In the CPU tests the compute path, which we wrote for exactly those tiny triangles, got *no clusters at all*. (Nanite sends around 96% there, by its authors' numbers.) We'd written a rasterizer, tested it, tuned it, and then never called it.

> [!NOTE]
> Two facts were stored as one because they had the same shape. "The sphere that decides the level" and "the space this takes up" are both a centre and a radius. Nothing in the types tells you they aren't the same thing.

We tried it on the CPU first, with a copy of the cut and a slow, exact test of what's really visible:

![Bars. Crowd of statues: 9,700 with the group's sphere, 7,725 with own box, 3,509 truly visible. Rock field: 34,720, 10,601, 876](./assets/cpu.svg)

20% fewer in an open crowd, 69% fewer among rocks, and not one visible cluster lost. There's still a big gap to the green bar, and we'll come back to it. But for a change to a few numbers in a file, that's a lot.

## Tight bounds need a tight pyramid

Before we could use the boxes we had to fix something that had been wrong for as long as the pyramid existed.

The depth pyramid is a stack of images. The first is the depth of the frame, and each one after it is half the size and keeps the *farthest* of four depths. To ask whether a box is hidden, you pick the level where the box covers about two texels and compare. If the box is behind the farthest thing there, it's behind everything.

1080 rows halve to 540, to 270, to 135. Then 135 doesn't halve. It becomes 67.

![Rows of a depth pyramid. When 135 rows become 67, the last row of the level below is read by nobody](./assets/pyramid.svg)

So the lowest strip of the screen was in none of the coarser levels. Something that you could see there might be compared with depths from beside it, and be called hidden when it wasn't.

Nobody ever saw that, and the reason is a bit embarrassing. The spheres were so loose that they reached well past the strip and hit something visible anyway. One bug had been covering for the other. With boxes that end on the last pixel, it would've started eating the bottom of the picture.

The fix is short:

```wgsl
fn reduce(dst_coord: vec2<u32>) -> vec2<f32> {
    let last = params.src_size - 1u;
    let begin = min(dst_coord * 2u, last);
    let end = select(min(begin + 1u, last), last, dst_coord + 1u == params.dst_size);
```

The last texel of an axis takes everything that's left. The test for it goes through seven sizes, odd ones and one-texel-wide ones, and compares every level with the definition. The virtual geometry code turned out to have its own copy of this shader with the same mistake in it, so that copy is gone.

## The first timing

So: boxes in the file, one place in the shaders that knows how to test them, a corrected pyramid, a rule for the rasterizer that looks at how long triangle edges are. 45 test programs green on a software driver. That's when we timed it on a PC with an RTX 3060.

| RTX 3060, eight views, generated stand-in models | Change |
|---|---:|
| Clusters drawn | −41% to −94% |
| Drawing them | faster in six of eight |
| Deciding what to draw | about 0.45 ms slower in most |
| The whole frame | from 5% faster to 5% slower |

(The real scans took too long to prepare on that machine, so we made lighter models with a script. They matter for the size of the numbers, and we'll get to the real ones.)

A whole frame time can't explain itself. So we measured what we should've measured in the first place: each pass on its own, and the counters of the culling shader.

## What we thought

**"The box costs more than the sphere."** It does. A sphere against the edge of the screen is one dot product and a comparison. A box is three more. And the box is in a second table, so there's another read. But you can count how many tests there are and what each one costs, and it doesn't come to 0.45 ms.

**"Some views have nothing to gain."** Also true, and it doesn't explain the ones that drew 90% less.

**"It's testing more clusters."** This was in the counters, and it made no sense at all. The new version tested up to *twice as many* clusters as the old one. Same camera, same scene, same rule for picking the level of detail. How do you test more clusters by culling better?

## The valve

There's a part of our virtual geometry that we'd left out of this story, because we'd left it out of our heads as well.

Leaves don't simplify. You can halve the triangles of a statue many times and it's still a statue. If you do it with a tree you get a tree with holes. So a forest far away can end up with an enormous number of tiny triangles stacked behind the same pixel, and all of them get drawn. To stop that from taking the whole frame there's a safety valve. The screen is divided into tiles of 16 by 16 pixels, and for each tile we estimate how many triangles were drawn for each pixel. When a tile goes over the limit, that tile is allowed more error, up to 32 times more, until the count comes down.

It's a controller, like a thermostat. And it was looking at the number of triangles that got *through culling*.

Now go back to the old version. It fails to notice that most of the clusters in a crowded place are hidden. So it draws them. The valve sees an awful lot of triangles in that tile, and turns up the error. The place gets drawn with coarser pieces, there are fewer of them, and the frame time comes down.

![The old version draws hidden clusters, so the valve makes the tile coarser. The new one draws only what shows, so the valve relaxes and finer detail comes back](./assets/valve.svg)

That's what we'd been measuring against. The old version wasn't doing the same job in the same time. It was wasting work on hidden pieces and then paying for the waste out of the picture. When we stopped wasting, the valve handed the savings straight back as detail.

It's a good thing for it to do. But as a measurement it's useless, because a thermostat will hold the same temperature whether you've insulated the house or not. You have to look at the gas bill.

So now we time everything twice: once as it ships, and once with the valve off, so that both versions draw the same thing. With it off, the old version showed what it had been costing. We'll get to the table.

Looking back, one number in the very first run could've told us. The old version drew between 45,000 and 60,000 clusters in *every* view, whether it was a single statue or a forest. Nothing natural is that constant. Something was holding it there.

## Four things that were slow anyway

The valve explained the extra tests. It didn't mean that they had to cost 0.45 ms, so we went on.

**One test for sixteen.** Hidden things come in bunches. If a group of clusters is behind a wall then so is each of them, and we were asking about each of them. The tree we walk to find clusters now has a box at every node, around everything below that child, so a hidden group is one question.

It didn't work the first time, because of *how* the tree was built. A branch could hold pieces of different levels of detail, and a coarse piece of a statue is large. So the box around "everything below here" was large as well, and boxes that large are never hidden. Each level has its own subtree now. The node grew from 96 to 192 bytes, which costs memory and reading time, and it's still a good trade when one question replaces sixteen.

**Asking once.** Culling runs twice in a frame. The first pass uses the depth of the last frame, draws what's visible by that measure, and puts the rest aside. The second tests what was put aside against the depth that has just been drawn, for things that came into view. The first pass was reading the box of every cluster that had been hidden a frame ago, testing it, finding it hidden, and putting it aside to be tested again. It now puts it aside without asking.

**Which rasterizer.** We'd set the limit at 16 pixels: a cluster whose longest triangle edge is shorter than that goes to compute. That was a guess. We tried 0, 2, 4, 8, 16 and 32 in seven views, and 4 won. Drawing alone got 13 to 41% faster from changing that one number.

**What the second pass looks at.** This one had been there from the first version. The second pass is supposed to test against everything drawn so far. It was testing against everything that *the hardware* had drawn. That was fine for as long as the hardware drew everything. When most clusters moved to the compute rasterizer, the second pass was looking at a nearly empty picture, and in an empty picture nothing is hidden. The better we made the choice of rasterizer, the more the second pass drew.

## The real scene

For the real models we used a laptop with an RTX Spark: a museum with statues, a temple, and a forest around it. 5.3 billion triangles, if you counted each copy. The old version and the new one took turns, six runs each as it ships and three each with the valve off.

![Bars in milliseconds before and after. Thai statue 17.9 to 2.4, dragon 16.6 to 5.3, courtyard 18.6 to 9.6, Lucy 19.8 to 10.4, forest 21.7 to 12.7, canopy 17.5 to 12.4, overview 15.5 to 12.8](./assets/laptop.svg)

![Log bars in milliseconds before and after. Dragon 271.6 to 11.3, Lucy 68.2 to 23.6, canopy 68 to 37.5, courtyard 63.4 to 25.1, Thai statue 62.8 to 5.9, overview 58.9 to 39.8, forest 35.6 to 19.4](./assets/valve-off.svg)

| View | Clusters drawn | Culling and drawing | Factor |
|---|---:|---:|---:|
| Thai statue | −92% | 17.9 to 2.4 ms | 7.5 |
| Green dragon | −77% | 16.6 to 5.3 ms | 3.1 |
| Courtyard | −58% | 18.6 to 9.6 ms | 1.9 |
| Lucy | −57% | 19.8 to 10.4 ms | 1.9 |
| Forest | −49% | 21.7 to 12.7 ms | 1.7 |
| Tree canopy | −36% | 17.5 to 12.4 ms | 1.4 |
| Overview | −22% | 15.5 to 12.8 ms | 1.2 |

Every run of the new version was faster than every run of the old one, in all seven views and both ways. The whole frame, which also has lighting and all the rest in it, got 3 to 38% shorter.

You can see the reason for the spread in the names. Where statues stand behind statues, a great deal is hidden and the boxes find it. From above, looking down on everything, nearly nothing is hidden, and there isn't much to win.

The Thai statue is the best one because of what's standing next to it. In that view something green and very close to the camera fills the right third of the screen, and everything behind it is now known to be behind it.

Here is where the time went in one of the views:

![Stacked bars. Before: deciding 3.0, drawing 15.6, shading 0.5. After: deciding 4.0, drawing 5.5, shading 0.6](./assets/passes.svg)

Deciding costs *more* than it did. That's still so in five of the seven views, by up to a millisecond in the first pass and around 0.4 in the second. It's work that has moved from the expensive place to the cheap one. And this is what we saw in the first timing on the RTX 3060, too, except that with light models there was nothing expensive on the other side to save.

The counters say the same. In the courtyard, the old version found 11,000 hidden clusters. The new one finds 259,000. The old one gave 43,000 clusters to the compute rasterizer, out of 638,000. Now it's 206,000 out of 268,000.

![Stacked bars of clusters in thousands by rasterizer. Courtyard before: hardware 594, compute 43. After: 63 and 206. Forest before: 639 and 22, after 130 and 208. Overview before 508 and 44, after 110 and 320](./assets/tiers.svg)

## Is it the same picture?

Not quite, and it shouldn't be.

![The tree canopy before](./assets/canopy-before.jpg)

![And after. Follow a branch near the top right corner](./assets/canopy-after.jpg)

In the canopy view 8.7% of the pixels differ by more than 16 steps out of 255, and in the statue view 0.5%. We went through them looking for holes and found none. What differs is the level of detail, because the valve doesn't have to hold back as much.

It goes both ways, though. Even with the valve off the two versions don't match in every tree, because our memory for geometry is 512 MB and it was full on both sides. What gets loaded depends on what was asked for, and the two ask differently. Some of the near leaves are finer now, and a few trees at the right of the overview are coarser.

![The difference between the two, three times brighter. It's all in the branches, where detail changed. A hole would show as a solid patch](./assets/canopy-diff.jpg)

## It was Vulkan all along

One of the things we wanted to know was whether it works with DirectX 12. There's a setting for that, an environment variable that says which backend to use. We'd set it, and the pictures were fine.

They were Vulkan pictures. Our test program ignored the variable and picked a backend itself.

With the real DirectX 12, things were mostly good. In the statue view 0.15% of the pixels are off by more than 16 steps. Two of our tests fail there, by 122 pixels and by 5, and they fail in the same way on the version before all this.

But one compiler refused the culling shader outright: `error X3511: forced to unroll loop`. It's Microsoft's old one, FXC. We don't use it on Windows, but some people end up with it. The loop it couldn't take was new, and it was three lines long:

```wgsl
for (var axis = 0u; axis < 2u; axis++) {
    lo[axis] = min(lo[axis], …);
```

You can't write to a vector by index in a loop and expect FXC to be fine with it. Now both axes are done at once, without a loop, which is shorter as well. There's a comment above it so that nobody makes it nice again.

![DirectX 12 on the left, Vulkan on the right, this time really](./assets/backends.jpg)

## Deleting the third way

There used to be a third rasterizer, for places where very many tiny triangles overlap. It sorted them into tiles and peeled off the nearest. We built it because the original plan said that such places would need it.

In all the measurements we ever took, it never beat the plain compute rasterizer. It was off by default, but it still had its own settings, its own debug views and its own tests, and every change to the format had to be made in it too. It's gone, and that is most of the 9,700 lines by which the engine got shorter with this change.

## The two seconds

There's one thing in the measurements that we don't understand.

In the *old* version, every now and then, one frame spent two seconds in the first culling pass. Not twenty milliseconds. It happened 22 times in the timed frames as shipped, and 25 times with the valve off. In the new version it never happened.

We'd love to write that we fixed it. But the queue which that shader works from is the same in both versions. It's a queue where a slot can be handed out before it's been filled in, and whoever gets it waits in a loop until the data arrives. If the GPU decides not to run the one who's supposed to fill it, that's a long wait, and there's a limit on that loop which happens to come out at around two seconds. So that's our suspect. All that the new version does is to have fewer things in the queue.

A bug that goes away without being found hasn't been fixed.

## What we'd do differently

We time one pass at a time now, from the start, and take the counters with them. "The frame got 2% faster" was true, and it held no information whatsoever. The pass times and three counters would have shown us the valve straight away.

And before measuring anything that has a controller in it, we switch the controller off. We have quite a few of those: the valve here, the budget of [texture streaming](/2026-12-08-texture-streaming-on-a-budget), the resolution that follows the frame time. Each of them exists to make different amounts of work take the same time, and that's exactly what you don't want while you're measuring work.

## What is not done

- **There's a lot of room left.** Look at the last bar in the first chart. In the rock field we keep twelve times more than what you can see. A box is a rough shape for a leaf, or for anything thin and slanted.
- **Culling costs more than before** in five of the seven views.
- **The two-second frames** aren't explained.
- **It hasn't been tried in the editor yet**, only in the test program and the test suites.
- **Every mesh has to be prepared again**, once, because the file changed. That's slow. Our builder takes about 100 times as long as [meshoptimizer's](https://github.com/zeux/meshoptimizer), nearly all of it spent on proving how large the error of each level is. A first improvement is in: scanned statues now take 15 to 40% less time. Trees take about 15% more.
- **Shadows** still come from a simplified stand-in, not from these clusters.
- **No numbers with the real scans on the RTX 3060.** The ones above are from a laptop with a different kind of chip.
