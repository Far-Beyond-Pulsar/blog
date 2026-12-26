---
title: "Voxel terrain, part 1 of 6: We deleted every patch that hid the cracks in our planet"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "rendering", "voxels", "terrain", "ray-tracing", "floating-point", "planets", "pulsar"]
description: "Our voxel planet is drawn in chunks, and every chunk had a small coordinate frame of its own. Two frames never quite agreed about the side they shared, so we had written eight separate mechanisms to hide the slits. One commit replaced them with a single grid measured from your eye, and took out twice as many lines as it put in. A driver still loses blocks of pixels now and then, and we don't know why."
thumbnail: ./assets/thumb.jpg
---

*This is part 1 of 6 about the voxel terrain in Pulsar:*

1. **This post:** the grid and the rays
2. [Rain, rivers and caves](/2026-12-24-mountains-with-no-rivers)
3. [Levels of detail](/2026-12-24-half-a-voxel)
4. [Stripes in the meadows](/2026-12-24-every-meadow-had-contour-lines)
5. [Digging](/2026-12-24-100000-holes)
6. [What it all costs in a frame](/2026-12-24-terrain-in-a-frame)

There's a kind of code that only exists because of other code. You know it when you see it. It has a comment that explains a situation nobody would think of, with a place name in it. Ours had these: "the Moon pole's box faces", "the Moon's far side", "the plane through the Moon pole's eye". Each of them was a place where we had looked at our planet, seen a pixel that was wrong, and found out why.

The pixels were cracks. A planet is too big to be one thing, so ours is made of chunks, and where two chunks met there was, once in a while, a ray that went between them. It fell through the ground. What it drew then depended on what was behind: a dark dot, a slab of rock the size of a house, or the sky on the other side of the world.

We'd fixed each one. Then we deleted all of the fixes in one commit. It took out 2,791 lines and put in 1,242. The ground stayed closed, and this time there's a reason for it.

This post is about how you draw ground that's made of ten-centimetre blocks and is as big as the Earth, how the cracks got in, and what it took so that there's nothing left to patch.

## How many blocks is that?

The smallest block in our terrain is 10 cm wide. You can pick another size for your world, from a centimetre up, but 10 cm is what we test with. It's small enough that a step in the ground is a step and not a wall, and that a hole you dig looks like a hole.

The planet that comes with the engine has the radius of the Earth, 6,371 km. Nobody needs that. A game takes place on a few square kilometres of it. But if the ground works at that size, there's no edge of the map to hide, you can go up until you see the curve, and land somewhere else.

![Along one side of a cube face there are 99,614,720 blocks. The surface of the planet is 6 times 10 to the 16 columns of blocks](./assets/numbers.svg)

So nothing about it can be stored. The ground is a *function*. Give it a column and it gives you a height, always the same one, and a few more things like what the ground is made of. [How that function comes to have rivers in it](/2026-12-24-mountains-with-no-rivers) is the next post. What you see at any moment is a few thousand small pieces of the function's answer, made on the graphics card a moment before you need them and thrown away when you've gone.

You also can't treat this as an ordinary mesh. A mesh is good at saying "here's a big flat triangle". Our ground has a step every ten centimetres, it has caves, and any block can be dug out at any time. Turned into triangles, one 6.4 m chunk of rough ground is ten thousand of them or more, and they'd be out of date after one swing of a pickaxe. So we don't make triangles of the ground. We keep the blocks, and send rays through them.

## Six squares that pretend to be a ball

Blocks want a grid, and grids don't fit on balls.

You can't wrap a square sheet of paper around an orange. Latitude and longitude do it by letting the squares shrink to nothing at the poles. We use the other old trick: put the ball inside a cube, draw a square grid on each of the six sides, and push everything outwards until it's round.

![Our default planet, drawn from the engine's own terrain function. The orange lines are the edges of the six faces, and each small square is a sixteenth of a face wide, about 620 km. Three faces meet at a corner, and there the squares lean.](./assets/globe.jpg)

There's a choice in how you draw the grid on the cube. If you make the squares equal on the cube's flat sides, the pushed-out ones are very unequal: in the corners of a face, a cell covers only 19% of the area of one in the middle. If you make the *angles* equal instead, as seen from the planet's centre, the smallest cell still has 71% of the largest one's area. That's the grid we use. It costs a tangent in the formula, and it pays that back in every place where we'd like to think that a block is a block.

What you can't get rid of is the lean. In the middle of a face, cells are square. Walk towards a corner and they turn into diamonds.

![One face of the cube, coloured by how far a cell's corner is from a right angle. White is square, the darkest blue is 30° off.](./assets/skew.jpg)

Computed over a whole face, half of the cells lean by less than 6°, nine in ten by less than 19°, and right at the corners it's 30°. Three faces meet there, so three angles have to add up to a full turn, and 120° each is all you can do.

If you play a game on this planet you'll most likely never notice. You'd have to build a house at one of eight points, and find that its walls don't stand at right angles. But a renderer mustn't forget it, and ours did once: it assumed that cells are square when it worked out how the ground is tilted, and in smooth terrain near a cube corner the light was off by 17° on average. Now it's 5°.

The other nice property of equal angles is what happens at the orange lines. The cells on both sides of an edge have the same width there, so they meet one to one. A ray that walks over the edge of a face goes on in exactly one cell of the next.

And up is up. Layers of blocks are spheres around the centre, so level ground is level everywhere, and a lake is flat all the way around.

## A chunk is a tree of small masks

We cut the grid into chunks of 64 × 64 × 64 blocks. Every chunk that the surface runs through is made on the graphics card and kept there as a small tree.

The tree has three layers, and they all look the same. The chunk is split into 4 × 4 × 4 parts, so there are 64 of them. Whether each part has anything in it is one bit, and 64 bits fit into one number. Each part that isn't empty is split in 4 × 4 × 4 again, with a mask of its own. Each of those that isn't empty is split a third time, and now the parts are single blocks.

![A chunk of 64 cubed cells is split in 4 by 4 by 4 parts of 16 cells, each of those in 4 by 4 by 4 parts of 4 cells, and each of those in 4 by 4 by 4 single cells. Each step is one 64-bit mask](./assets/tree.svg)

Parts that are empty aren't stored, and neither are parts that are full. That raises a question: if some of the 64 are missing, where's the one I want? The answer is our favourite line in the whole renderer. The stored children lie one after another in memory. So the position of child number 37 is the number of stored children *before* it, and that's the number of ones in the mask below bit 37. Graphics cards count ones in a single instruction.

```wgsl
let index = first_leaf + rank64(node.xy & ~node.zw, l);
```

`node.xy` is the mask of children that have something in them, `node.zw` of those that are full. No pointers, no table, and a lookup is two masks and a count.

We took a patch of our own ground, 102 m × 102 m on a hillside of the default planet, and counted. It takes 375 chunks. As plain bits, one for each block, that's 12 MB. As masks it's 671 KB, eighteen times less, and most of it is the leaves right at the surface. Materials and slopes come on top of that.

None of this is ours. Laine and Karras showed in 2010 that you can trace rays through a tree of voxels fast enough to be useful. GigaVoxels, a year earlier, had shown how to stream one from far more data than fits. The fanout of 64, with one mask a node, we first saw written up by the person who posts as dubiousconst282, whose guide to sparse 64-trees is the best place to begin if you want to try it. HashDAG, Aokana and the talks about Teardown's renderer are where we looked when we got stuck.

## What the tree is for

Memory is the smaller half of it. The larger half is what a ray does with empty space.

A ray through a grid of blocks is a simple thing. It's in one block. It works out which side it leaves by, goes to the block beyond, and looks if that's solid. If not, again. But the blocks are 10 cm wide, and a ray that skims a hillside may pass a thousand of them, all of which are air.

With the tree it looks at the largest part first. If the whole 64-block chunk is empty here, it crosses that in one step. If not, but this sixteenth is empty, it crosses 16 blocks at once. Only next to the ground does it go block by block.

![The hillside, 102 m of our default planet at 10 cm a block, from 1.7 m over the ground. Drawn by a small program on the CPU from the engine's terrain function, with flat colours.](./assets/scene.jpg)

The same view, coloured by how many steps each ray takes:

:::compare
![Steps when every block is visited: red is 1,200 and more](./assets/steps-cells.jpg)
![Steps through the tree: red is 96 and more](./assets/steps-tree.jpg)
:::

![Block by block 1178 steps, through the tree 54 steps](./assets/steps.svg)

Twenty-two times fewer. The picture says where the rest goes: into the ridge. A ray that passes just above a hilltop runs along the surface for a long time, close enough that no part it enters is empty, and never hits anything. The worst one here takes 792 steps. We have the same view built into the engine as a debug mode, and it shows the same bright line on every ridge, on every planet. If you ever wonder why voxel renderers like fog, there's one reason.

:::compare
![A snowy slope as the engine draws it](./assets/trace-lit.jpg)
![The same view, coloured by what each ray cost. Dark red is cheap, yellow is expensive](./assets/trace-heat.jpg)
:::


*The engine's own debug view, on an RTX 3060. The slopes are cheap. The money goes into the ridges, where rays only just miss.*

## Then we put the chunks next to each other

A chunk is a nice clean thing. The ray comes in with a position between 0 and 64 on each axis, and it's all small numbers from there. The interesting question is how it gets from the world into the chunk.

The first problem is an old one. Positions on an Earth are large. The number format that graphics cards use, a 32-bit float, keeps about seven digits. If you measure from the planet's centre, you're 6,371,000 m away, and the next number a float can hold is half a metre further on. Your 10 cm blocks don't exist.

The usual cure is to measure from the camera, or from something near it. So each of our chunks had a frame of its own. The CPU, which has 64-bit numbers, worked out where the chunk's middle is and which way its three axes point, and gave the card that. A ray was turned into the chunk's own coordinates, walked through it, and if it came out on the far side, was turned into the next chunk's coordinates.

Look at what that means. Chunk A and chunk B share a side. Chunk A computes where that side is, from A's middle and A's axes. Chunk B computes it from B's middle and B's axes. The two answers ought to be equal. And there are two reasons why they aren't.

One is rounding. Every multiplication on a float loses the last digit, and A and B multiply different numbers.

The other is that the planet is round. A chunk's frame is straight: three axes, equal steps. The chunk it describes is a bit of a shell, and its sides aren't quite parallel. For a chunk 6.4 m wide, that's nothing. But [chunks come in levels](/2026-12-24-half-a-voxel). Far away, or from orbit, a block is 400 m wide, and a chunk is 26 km across. The bend is real by then.

We computed how far two frames put their shared corner apart, for every level of the default planet, near the corner of a face where it's worst.

![The gap doubles with each level, from 0.00002 blocks at level 0 to 3 blocks at level 17](./assets/gap.svg)

At level 0 it's two micrometres. At level 12 it's 37 metres, or a tenth of a pixel, since blocks of that level are drawn when they're about a pixel wide.

A tenth of a pixel doesn't sound like much. But a crack isn't something you see because it's wide. A pixel's ray is a line without any width. If there's a slit of a tenth of a pixel between two chunks, then about one in ten of the rays along that seam goes through it. The colour of that pixel isn't a tenth wrong. It's entirely wrong.

![What that looks like, in a small program that places the chunks of our grid the way we used to: each in a flat frame of its own, in 32-bit numbers. Level 16, from space. Every red pixel is a ray that went between two chunks. There are 1,729 of them in 960 × 540.](./assets/holes16.jpg)


:::gallery
![Level 8, blocks of 26 m: 4 rays fall through](./assets/holes8.jpg)
![Level 12, blocks of 410 m: 107 rays fall through](./assets/holes12.jpg)
![Level 14, blocks of 1.6 km: 365 rays fall through](./assets/holes14.jpg)
:::

| level | block | rays that fall through, of 518,400 |
|---|---|---|
| 8 | 26 m | 4 |
| 10 | 102 m | 25 |
| 12 | 410 m | 107 |
| 14 | 1.6 km | 365 |
| 16 | 6.6 km | 1,729 |

*Computed by the same program, for a view in which a block is about a pixel wide.*

Four pixels in half a million. That's the nasty kind. You don't see it in a screenshot. You see it as a flicker, somewhere, when you move.

## The patches

Here's what we did about it over time. Each of these made sense on the day.

1. **A second way to walk, for high levels.** From level 13 on an Earth, where a chunk's flat frame strays more than a twentieth of a block from the sphere, rays used the grid's true cells and no frame at all. That part was good, and it'll be back in this story.
2. **Two copies of every walk.** The exact cells cost more registers, and the walk is the most expensive loop we have. So shaders for near hits were generated from the same source with the exact part left out, in a version each for near and far.
3. **Boxes that reach a bit further.** The boxes that start the rays were grown by a 64th of a block, so that they overlap instead of leaving a gap. We had looked along the side between two chunks of different height, from exactly within its plane, and had seen the far side of the Moon.
4. **And further still** for the exact levels, by how far the true cells reach out of the flat box.
5. **A rule for rays that miss the chunk they were given.** If a ray starts at a box but, in that box's own frame, never enters it, pass it on to the one beside.
6. **A rule for which side a ray came from.** When a ray steps from A into B, B is told to trust A about when that happened, in place of its own computation. Otherwise a ray nearly parallel to the side was in *neither* chunk for a moment and went on under the ground.
7. **An anchor.** Rays that don't start at the eye, for bounced light for example, had to be put into some chunk's frame first. Near the eye there was one special chunk for it.
8. **A search for a frame.** Away from the eye, there was a loop that looked for a drawn chunk close enough for its frame to be trusted, up to six levels finer.

Read number 6 again. "B is told to trust A." That's the whole illness in one line. Two parties each compute the same thing, get different answers, and we write diplomacy.

And it doesn't end. Every new user of rays (shadows, bounced light, picking with the mouse, a second planet in the sky) walked through the same chunks, and each found its own way to fall between two of them. Each patch was tested, and each had a comment that explained it, with the name of the place where it was found.

## One grid, measured from your eye

What does it take, then, for A and B to agree? They must not compute the same thing twice. They must compute *one* thing.

The sides of our chunks aren't arbitrary. They're sides of the planet's grid, and the grid is simple. Along each of a face's two directions, blocks lie between planes that all go through the planet's centre, at equal angles. Upwards, they lie between spheres. That's all there is. So a side has a name, and the name is a whole number: plane number 48,113,664. It's the same number for the chunk on its left and the chunk on its right. It's the same number for a chunk of a coarser level, whose sides are some of the same planes.

All that's left is to turn a whole number into "how far along my ray is that?" in 32-bit floats without going through the planet's centre in metres.

The trick is where you count from. You don't ask where plane 48,113,664 is. You ask how many planes it is from *you*. The CPU knows where your eye is in 64-bit numbers: in block 48,113,600, say, and 0.37 of the way through it. It gives the card both, as a whole number and a fraction. The card subtracts whole numbers, which is exact, and gets 64. Then it takes off 0.37, and that's 63.63 planes away. It's a small number, so a float holds it well.

![The eye sits in cell E at a fraction of it. A side n cells away is at the angle n minus the fraction times the angle of one cell. Both chunks beside it use the same whole number, so they get the same bits](./assets/frame.svg)

From there it's school geometry. A plane through the planet's centre is a straight line when you look along it, and a ray's distance from it grows evenly as you walk. So the place where the ray meets the plane is one division:

```wgsl
let side = grid_sincos((vec2<f32>(select(lo.xy, hi.xy, on) - ray.cell.xy) - ray.frac.xy) * angle_of_a_cell);
// Its distance past the side's plane, at its origin and by t.
let f0 = ray.px * side.c - ray.py * side.s;
let f1 = ray.dx * side.c - ray.dy * side.s;
let across = -f0 / f1;
```

For the spheres, it's a quadratic equation, also from school. (One needs care: the obvious formula subtracts two huge numbers. There's a second way to write the same root that doesn't.)

Three things follow from this, and they're the point of the whole post.

**Two chunks that share a side compute one number for it, bit for bit.** It isn't that they agree closely. They run the same instructions on the same inputs, so there is one answer. Whatever `t` comes out, A's part of the ray ends there and B's begins there. There's nothing in between, so nothing can fall through.

**The error is a share of the distance.** The side's angle from the eye has about seven good digits, so a side 100 m away is misplaced by a few hundredths of a millimetre, and one 1,000 km away by some tens of centimetres. That sounds bad until you ask how wide a pixel is there: about a kilometre. It's always about one three-thousandth of a pixel, on a planet of any size.

**There's one walk.** Nothing in it depends on the level, so it goes from the block at your feet to the whole planet seen from space, for spheres and for flat worlds, for pixels, shadows and bounced light.

All eight patches went. There's no second way to walk, since the first is now the exact one, and no doubled shaders. The row that says where a ray starts was 64 bytes and is 32.

## It must also know where it is

There's one more place where a ray could get lost: not between the two numbers, but between the two blocks.

You leave a chunk at time `t`. Which chunk are you in now? You could compute your position at `t` and look it up. But `t` is rounded, so your position is a hair to one side of the plane or the other. If it's the wrong side, you look up the chunk you've just left. You leave it again, at the same `t`. That's an endless loop, or with bad luck, a step past the ground.

So the walk doesn't ask where it is. It asks *which side it left by*:

```wgsl
// When a ray in a box leaves it, by which axis, and on its high side.
struct GridExit {
    t: f32,
    axis: u32,
    up: bool,
}
```

If you leave through the high side on the first axis, then your new block's number on that axis is one more. That's a whole number plus one, and it doesn't matter where `t` got rounded to. A ray is in one box or the next at every moment, and never between two.

The same goes for the edge of a face. Step over the last block on one face, and there's a small table that says which face you're on and which of its edges you came in by. Since the grid is equal-angled, block number 5,000 on this side is block number 5,000 on the other, or the same counted from the far end.

This is worth remembering if you ever write such a thing yourself. *Whether* something happened should be decided by whole numbers. Floats may say *when*.

## Inside a chunk we cheat a little

A block's true sides are planes that lean together towards the centre. If we computed each of a million blocks' sides that way, we'd have sines and cosines at every step.

Inside a chunk we don't. We compute where the ray comes in and where it goes out, both exactly on the grid, and pretend it goes straight between the two. In the chunk's coordinates, 0 to 64, it's then the simple walk from before.

The true path bends a bit, because the coordinates are curved. How much?

$$\text{bend} = \frac{64^2 \cdot c}{8R}$$

in blocks, where *c* is the block's size and *R* the planet's radius. For 10 cm blocks it's a hundred-thousandth of a block. At level 12 it's about a thirtieth. At the coarsest level, where chunks span 840 km, it's a whole block. So chunks like that are walked in a few straight pieces, each of which begins and ends on the grid.

Isn't that the old error again? It isn't, and the difference is where the error *is*. The old frames were wrong at the sides of a chunk, which is where another chunk has an opinion. This one is zero at the sides and largest in the middle, where nobody else is looking. A block in the middle of a chunk is drawn a fiftieth of a pixel from where it should be. Nobody can fall through that.

If you take one thing from this post, take that one. You can't get rid of the error. But you can choose where to put it.

## How do you know it's closed?

You can't prove it by looking. We've looked at this planet for a long time, and it always seemed fine until it didn't.

What helps is that there's a second opinion. The terrain isn't only drawn. Things stand on it, and bullets hit it, and for that there's a version of the ground on the CPU. It answers the same questions from the same function, in 64-bit numbers, and it finds a ray's hit by visiting every single block on the way. It's far too slow to draw with. It's perfect as a referee.

So the tests draw a picture on the graphics card, and then ask the CPU about its pixels, one by one: which block did this ray hit? They do it for flat ground, for the edges of the cube's faces, for cave systems 600 m down, for cliffs, for a planet with a hollow core and a crater 3 km wide, for 18,000 dug blocks, and for flat worlds. In a block world, the answer must be the same block.

In smooth worlds, where the ground runs between the grid's corners, we allow a little. That's where the last real mistake was hiding. On an RTX 3060, 42 of 8,046 pixels hit three to five centimetres too deep. It had nothing to do with the grid. Inside a single block, a small search closes in on the surface from both sides, and it returned the side that was in the ground. On our test machine the two sides had always ended up together. This card combines a multiplication and an addition into one step and rounds once, not twice, and there one side stayed where it was. After the fix it's 3 of 8,046.

We'd have never seen that in a picture. Three centimetres deeper in a hill is still a hill.

## What about neighbours of different sizes?

People who draw terrain with triangles will have been waiting for this. Next to a chunk of 10 cm blocks there may be one with 20 cm blocks. Their surfaces don't have the same height at the border. In a mesh, that's a hole, and there's a large literature about closing it: skirts, stitches, morphing vertices, transition cells.

We have the difference in height too. What we don't have is the hole. A chunk's ground isn't a thin sheet that ends at the border. It's solid. Where the coarse side stands higher than the fine one, the ray meets the side of a block, as it does at any other step in the ground. It's a step of a few centimetres, in a colour that fits, in a place where the blocks are about as large as a pixel.

You *can* see it when it moves, that is, at the moment when a chunk switches from one level to the next. We'll get to that in [the post about levels of detail](/2026-12-24-half-a-voxel).

And since a coarse chunk's sides are planes of the same grid, with the same names, everything above holds between levels as well.

## Boxes first

There's one more part to this. A ray that starts at your eye and walks to a hill 5 km away has to cross all the air in between. Even with whole empty chunks crossed in one step, that adds up.

The graphics card has a much better tool for "what's roughly in this direction". It draws triangles. So before any ray is traced, we draw every visible chunk as a plain box, twelve triangles, and for each pixel the card notes which box was closest. It takes 0.04 to 0.09 ms for all of them. The pixel's ray then starts at that box and not at your eye.

It's an idea that has been around for as long as people trace voxels on cards. What we'd like to show is one detail that turned out to matter more than we'd have guessed.

Chunks are cubes. Ground is mostly slopes. If a slope runs diagonally through the chunk, then a box around it is half air, and a ray that looks along the slope enters that box through its lid, passes over the ground, leaves on the other side and has to go to the next chunk, and the next. The pixel was told to start in the wrong place.

So when a chunk is generated, we also fit a plane to its ground, with least squares, and lift it until it's over every block. The box gets a tilted lid.

:::compare
![Flat lids: orange pixels start in a chunk that doesn't hold the ground they hit](./assets/lid-flat.jpg)
![Tilted lids: green pixels start in the right chunk](./assets/lid-tilted.jpg)
:::

| | flat lid | tilted lid |
|---|---|---|
| rays that start in the right chunk | 22% | 86% |
| air left to cross after the box, mean | 12.6 m | 0.8 m |

*Computed on the CPU for the view above, 102 m of hillside.*

The boxes, by the way, are the one thing that still has a flat frame of its own. They may, because nobody trusts them. A box only says where to begin looking. It's a bit larger than its chunk on all sides, so it covers it, and the walk works out the rest from the grid. That's a healthier relationship.

## The ground behind the grass

Rays for the ground are traced after the meshes have been drawn: trees, houses, grass, rocks. So we already know how far away the nearest mesh is, at every pixel. For a long time the terrain didn't ask. It traced its ray to the ground, and then the two were compared, and in a meadow the ground lost nearly everywhere, because there was a blade of grass in front of it.

Now a ray stops when it's past what's already there.

![Rays 2.44 to 1.76, shadows 3.66 to 2.89, all of the terrain pass 8.7 to 7.2](./assets/behind.svg)

The same view without grass costs what it did before. It's a gain that grows with how much stands in your level, which is the kind you want.

## The driver that loses blocks

All of this was about cracks that were our fault. Here's something that isn't, as far as we can tell, and that we haven't solved.

When you fly down to the planet on an RTX 3060 with Vulkan, then in about every second flight there's a frame with holes in it. They look nothing like cracks. They're neat little rectangles, 8 × 8 pixels and 4 × 8, scattered over the ground, and there's sky in them. In the next frame they're gone.

(There's no picture of it here. It lasts for one frame, we didn't keep one, and the PC has a newer driver now. We haven't flown enough with that one to say whether the blocks are gone.)

Blocks of 8 × 8 are a size that hardware likes, and shaders like ours also run in groups of 8 × 8. So we thought of our own shader first. It's innocent, or at least it has an alibi. It runs for every pixel and finds ground at every pixel; we counted. It writes the colour, the normal and the depth. Then you look at those pictures, and in the lost blocks there's still what was there before: the clear colour. It was written, and it isn't there.

What we tried:

- The validation layers, with the strict checks for synchronisation on. They have nothing to say.
- More barriers between the passes. No change.
- A fence between submissions. No change.
- Recording everything in a single command buffer. No change.
- Turning off our own caching of recorded commands. No change.
- Direct3D 12, on the same card with the same shaders. It never happens.

And two things that do help. If the CPU waits until the graphics card has finished the last frame before it records the terrain, it's gone. That costs 44% of the frame time, so it's a diagnosis and not a cure. And it's gone if we don't clear those pictures at the start of the frame. When the terrain covers the whole screen that's fine, since every pixel is written anyway, and otherwise it isn't.

It also needs new ground to be generated in the same frame. So a still camera never shows it: whenever you stop to look, it stops too.

We've reported it to NVIDIA, as bug 6939141. There's [a thread on their forum](https://forums.developer.nvidia.com/t/382912) from somebody else with what looks like the same thing. The driver was 616.64. If you see small square holes in your compute-written G-buffer, on Vulkan, only while you're streaming, you aren't alone.

(We've been through [another one of these](/2026-12-10-river-black-screen), and the lesson from that time was to doubt ourselves for longer than feels reasonable. We have. We still might be wrong.)

There's a scar from an earlier case in the code. When the terrain writes its result, it could let the hardware's depth test decide whether a mesh is in front. On this same driver, that test once read garbage while a copy of the same depth, made a moment earlier, was fine. We got black grass for whole runs. Now the shader makes that decision once, by itself, and writes without a test. It's one decision instead of two. You'll have noticed that it's the same medicine as for the chunks.

## What it costs

| | time in a frame |
|---|---|
| boxes that seed the rays | 0.04 to 0.09 ms |
| rays from the eye | 3.06 ms |
| sun shadows and sky light on the ground | 1.72 ms |

*RTX 3060, 1920 × 1080, on a mountain slope. We measured it before the new grid and before shadow rays were shared with the rest of the engine, so take it as the order of things.*

What did the new grid do to the time? Honestly, we can't tell you about this commit alone. It went in as the last of six steps, and we timed the whole. Standing on the ground of the Earth, a full frame went from 32.2 to 27.2 ms, on the Moon from 25.1 to 24.1. A good part of the Earth's gain came from other changes in the same build. What we can say is that the exact walk didn't make the whole slower. That had been the worry, and it's why there were two copies of the walk.

In a later build the whole terrain pass, with shadows and materials, was [5 ms of a 48 ms frame](/2026-12-24-terrain-in-a-frame) in an example level. There, the ground isn't the problem any more. The light is.

## Was it worth it?

The planet looks the same. If you'd been playing the day before and again the day after, you'd have seen no difference, apart from a flicker that isn't there. Nobody will thank us for it.

But think of the next one. The next kind of ray, the next shape of world, the next person who has to read that code. There used to be eight things to know, and forgetting one gave you a dot on the far side of the Moon. Now there's one, and it's in a file of its own, 359 lines long, that anybody can read in one go.

The odd part is that we'd had most of it. The exact walk existed, as patch number 1. It was used for the far levels only, and we thought of it as the one that costs registers. We'd built the cure, filed it under special cases, and gone on treating the disease. If you've got a pile of patches somewhere, it may be worth a look whether one of them is the answer to all the others.

## What is not done

- **The lost blocks** on NVIDIA's Vulkan driver. Direct3D 12 is fine.
- **Boxes behind meshes** are still drawn, and each of their pixels reads the depth once to find out. Testing whole boxes against the meshes first would save it. At under a tenth of a millisecond for all boxes, it isn't urgent.
- **The first chunk in a new place** computes its columns from nothing. It could begin with what the coarser chunk above it already knows.
- **The coarsest levels** are walked in straight pieces, and how many pieces was chosen by calculation. We've compared drawn pixels with exact rays on the CPU on the ground, at face edges, in caves and on planes. We've looked at the planet from space, but only looked.
- **New timings** on one machine, with nothing else running. The numbers above come from different builds.

*Next, part 2 of 6: [Our hills had 5.3 dead-end pits per square kilometre and no rivers](/2026-12-24-mountains-with-no-rivers)*
