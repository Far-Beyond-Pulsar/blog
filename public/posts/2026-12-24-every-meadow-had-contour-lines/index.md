---
title: "Voxel terrain, part 4 of 6: Every meadow had contour lines on it"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rendering", "voxels", "terrain", "aliasing", "moire", "textures", "materials", "shaders", "pulsar"]
description: "For two weeks every gentle slope in our engine looked like a hiking map. The ground was fine. A hill made of 10 cm steps, seen through a grid of pixels, makes stripes whenever one part of the picture takes a step for a wall. We've removed that mistake from the light, the shadows, the colour and the textures. Then it came back on one laptop, for two reasons that had nothing to do with the first."
thumbnail: ./assets/thumb.jpg
---

*This is part 4 of 6 about the voxel terrain in Pulsar:*

1. [The grid and the rays](/2026-12-24-cracks-in-our-planet)
2. [Rain, rivers and caves](/2026-12-24-mountains-with-no-rivers)
3. [Levels of detail](/2026-12-24-half-a-voxel)
4. **This post:** stripes in the meadows
5. [Digging](/2026-12-24-100000-holes)
6. [What it all costs in a frame](/2026-12-24-terrain-in-a-frame)

For two weeks, every gentle slope in our engine had lines on it. Thin, dark, evenly spaced lines that ran around each hill at a constant height. On the meadows it looked like somebody had printed a hiking map on the grass. In our code there's a comment that calls them "sound waves". The floors of the craters on the Moon had rings, one inside the other.

![A slope of the default planet with every block lit by its own faces, the way we did it then. Made again for this post by a small program on the CPU, one sample per pixel and no filter over time, so it's a bit worse than it was in the engine.](./assets/stripes.jpg)

There's nothing wrong with the ground in this picture. The heights are right, the blocks are right, the light is right. If you walked up to any place in it and looked closely, you'd see small steps, 10 cm high, lit from one side. And that's what they are.

This post is about why something that's right in every detail can look so wrong, and about all the places we found where the same mistake had been made again. There were more than we expected. It's the light, then the shadows, then the colours, then the textures.

> [!NOTE]
> These pictures are hard to show honestly. If your browser makes one of them smaller, it adds stripes of its own, or removes some of ours. Click on them to see them at their own size.

## Two grids

You've seen this effect on television, when someone wears a shirt with thin stripes. It's called moiré. You get it when you look at one regular pattern through another one.

![Left, two sets of evenly spaced vertical lines overlap and wide dark bands appear where they do. Right, a zigzag graph. The number of visible stripes per pixel falls to zero each time the number of steps per pixel is a whole number.](./assets/moire.svg)

Our two patterns are the hill and the screen. The hill is a staircase. Its steps are 10 cm high, and on a slope of five degrees there's a step about every 1.1 metres. The screen is a grid of pixels, and each pixel looks at one point on the hill.

Near you, a step covers many pixels and you see it as a step. That's what blocks are supposed to look like. Far away, there may be two steps in a single pixel, or three. In between is the trouble. If there's a bit *less* than one step for each pixel, then each pixel lands on nearly the same part of a step as the one next to it, but not quite. One lands on the flat top. The next one lands a bit closer to the edge. Ten pixels later they land on the riser, which is dark, and then on the top again. You see one wide dark stripe for ten steps of the hill.

The graph on the right says this in general. When the number of steps per pixel is close to a whole number, the stripes you see are wide and slow, and they have nothing to do with the size of the real steps. That's why the rings in the far valley are so much bigger than those in front. No single one of them is a real edge.

It's natural to answer: so take more samples. Average many points per pixel and the stripes go away. That's true, and our engine does it over time. Each frame looks at slightly different points and a filter blends them. It helps a lot. But it only averages what's there, and if half of the points are lit and half are nearly black, a pixel needs very many of them before two neighbours agree. When you move, it doesn't get the time.

So we'd better not make the contrast in the first place.

## The riser is not a wall

Here's the mistake in one sentence. The hill is a slope, we've built it from steps because our world is made of blocks, and then we lit the steps as if somebody had carved them.

A flat top faces the sky. A riser faces sideways. If the sun stands behind the hill, every riser is in shadow, and in addition it throws a small shadow on the step below. All of that is correct for a staircase. For a meadow it's nonsense. The meadow has one direction it faces, which is the slope.

We know the slope. The terrain function that made the hill gives us the height, and we keep the direction of the ground in each little group of blocks. So for a block that belongs to the natural ground, we can light it by the slope it stands for. We called the share of this *step softness*. At 0, each face is lit as it is. At 1, all faces of the hill are lit as the smooth hill would be.

:::gallery
![The slope with strong dark contour lines everywhere.](./assets/soft-0.jpg)
![The same slope, brighter, with fainter lines.](./assets/soft-75.jpg)
![The same slope without lines, showing its real folds.](./assets/soft-100.jpg)
:::

*Step softness at 0, at 0.75 and at 1. The ground is the same in all three. In the last one you can see what the hill looks like, with its long folds, which the lines had covered completely.*

We measured the contrast from one pixel to the next in the front part of those pictures. That's the standard deviation of the brightness in small squares, divided by its average.

![Bar chart. Lit by its own faces 0.88, three quarters by the slope 0.33, by the slope alone 0.02.](./assets/contrast.svg)

We had set the softness to 0 ourselves, so that the world looked more like blocks. Up close it does. From further away you get stripes. It's 0.75 now for worlds that don't say otherwise, and it's a slider in the terrain's settings. Edges and corners are darkened separately, so near blocks still look like blocks.

A quarter of the light still comes from the faces, and you can see in the middle picture what that does with only one sample per pixel. In the engine the filter over time takes care of most of it.

That's the light. The shadows need the same treatment. A ray that goes from a step to the sun may meet the next step, a few centimetres away, and then the step is dark. So the ray is told that it starts on a natural slope, and it walks through that slope's own steps without stopping. A tree or a wall still stops it.

### Which steps are natural?

If you soften everything, a field of boulders loses its shape and its shadows. A boulder is made of the same blocks, but its faces *are* its shape. It isn't standing in for a smooth slope.

So the rule needs to know who made a block. If its column of ground is as the terrain function left it, there's a slope to be lit by. If somebody dug there, or it's a rock, a tree trunk or a house, it's lit by its own faces.

Lamps are an exception to the exception. The sun is far away and its light comes in at the same angle everywhere, so passing the steps is safe. A lamp that stands on the ground is half a metre away. If its rays may pass through a few steps, they also pass through whatever stands next to the lamp, and sometimes through the lamp. So a lamp's rays meet the real steps. Close to a lamp you see each step throw its shadow, and there it looks right.

## The stripes came back

Two months later the lines were back. Fewer of them, and in patches. In the foreground there were dark risers in squares that lined up with our chunks. On hills in the middle there were stripes, and far mountains looked like zebras.

This time it wasn't the light. Rays that were allowed to pass their own steps didn't always know that they had started on one.

Think about where a ray starts. We've hit the hill at some point, we move that point a tiny bit away from the surface, and from there we go to the sun. To know whether the start is on natural ground, we look up which block it belongs to. In the middle of a face that's easy. But at the corner between a flat top and the riser above it, there are two faces, less than a rounding error apart.

![A staircase cut from the side. At the inner corner where a flat top meets the next riser, a small circle marks a start point. One arrow goes up from the top face and out to the sun. Another starts from the riser's face and runs into the step.](./assets/crease.svg)

The start can also land in the empty cell in front of the step. Then the lookup said "there's no block here", the ray lost its permission, and the step next to it blocked the sun. Whether that happened depended on the last bits of the position. Along a line at constant height, the last bits are nearly the same for a long way. So the error had the shape of a contour line.

There are two parts to the fix. A start that's a bit inside a block leaves by the face that's nearest and has air on the other side, and not by whichever axis was looked at first. And a start that's in the empty cell looks at the blocks around it for one that has a slope. It only does so where a slope is stored, so walls and boulders keep their sharp contact shadows.

## Except for lamps

We said that a lamp's rays have to meet the real steps. You may have asked yourself by now if a ray should just ignore all the small steps, always. We tried that as well. It works for the sun, and it fails for a lamp.

Put a lamp on the ground. Its light comes in flat, almost along the surface. A single block next to it really does throw a long shadow, and you'd be surprised if it didn't. If the ray to the lamp skips the first few steps, it can skip up to a dozen cells, and then it may jump over the thing that stands beside the lamp. It can even jump over the lamp.

So a ray to the sun passes the steps of its own slope, and a ray to a lamp doesn't. The reason isn't that lamps are special. The sun is so far away that its light falls on the whole hill in the same way, so the steps make a pattern, and a pattern is what we want to be rid of. The shadow of one step beside one lamp isn't a pattern. It's just a shadow.

At a distance, when a block is smaller than a pixel, both kinds pass the steps, because then you couldn't see a single one anyway.
## A checkerboard in the shade

Real ground isn't one colour, so each block gets a slightly different shade from a hash of its position. In the sun it's lovely. In the shade, or on a cloudy day, the same meadow read as a checkerboard.

In the sun the light changes from place to place anyway, and your eyes accept a bit of noise on top. In the shade the light is the same everywhere. The only thing left that differs from block to block *is* the hash. It has exactly one value for each square, and the squares are in rows, and your visual system finds rows.

The fix is to give a block only half of its own shade. The other half comes from the clump it's in, about 40 cm wide. Now neighbours are mostly alike, there are larger lighter and darker patches, and the rows are gone. It's the difference between static and moss.

:::compare
![One random shade for each block](./assets/checker-hash.jpg)
![As it is now, with half of the shade taken from the clump](./assets/checker-clump.jpg)
:::


*The same ground under a closed sky, enlarged twice and two stops brighter in both. For the left picture we turned the clumps down to nothing in the ground's settings.*

When the blocks are a pixel or smaller, there's another trick. The material of a pixel is taken from a point that moves around a little, up to a few blocks away, in each frame. If a slope is seven parts grass and three parts rock, then over a few frames the pixel becomes seven parts grass and three parts rock. If you always take the same point you get either grass or rock, and when you move it flickers between them.

## The ground that changed colour when you walked back

Now a larger version of the same problem. Far away, one of our cells covers many blocks, as we described in [the post about levels](/2026-12-24-half-a-voxel). What is a big cell made of, if the small ones are made of different things?

A vote seems fair. The most common material wins. We did that, and it's wrong in an interesting way.

Imagine the Moon, where one block in ten is a light speck of rock thrown out by some crater. Sixteen blocks vote for the colour of a larger piece. On average there are 1.6 specks among them. They never win. So the large piece is grey, and the one next to it is grey, and at that distance the Moon has no specks at all. It's darker than it was up close, and the border where it changes runs through your picture at the distance where one level ends and the next begins. When you walk, it walks with you.

A majority vote is a machine that makes the common thing more common. You can work out how strongly.

![Line chart of a material's share before and after merging. The majority vote gives an S curve: 10 percent becomes 0, 30 percent becomes 5, 50 stays 50, 70 becomes 95. Picking one block at random gives a straight diagonal line.](./assets/vote.svg)

And each level votes on what the last one decided, so after two or three levels, almost everything is the most common material.

What you want is for one tenth of the large pieces to be light, if a tenth of the small ones are. So don't hold an election. Pick one at random. Each block has a number from a hash, and the block with the smallest number decides for all sixteen:

```wgsl
let key = pick | 1u;
if votes == 0u || key < votes { return vec2<u32>(column_material, key); }
return vec2<u32>(top, votes);
```

A single large cell is now less "right" than before. It may be light although fifteen of its sixteen blocks are dark. But the hillside as a whole has the right mixture, and at a distance the hillside is what you see. This is the same idea as in the light: don't ask what's true for each piece, ask what the whole adds up to.

There was a second colour error with a similar cause. On steep hillsides with forest, there were vertical brown streaks through the treetops from far away. Each group of blocks also stores what's *under* its surface, soil or rock, for the risers. It was read from the first column of the group, and on a steep slope the first column might be the one furthest up the hill, whose blocks at that height are deep in the soil. So risers got the colour of earth. It's now read from the column that sticks out most.

## Slopes that were too short

This one is about a formula that's almost right, which is the worst kind.

Where does grass end and rock begin? On our planets it's decided by how steep the ground is. So for each block we need the steepness. We look a little to the left and right, and a little to the front and back, and get two differences in height. How steep is it, then?

We took the larger of the two. It's quick, and for a slope that faces north or east it's exact. But if a slope faces north-east, half of the climb goes into each direction, and the larger one is only 71% of the truth. So a hill that's equally steep all around was *steep* on four sides and *not so steep* on the corners in between.

On the Moon you could see it well. There, small light rocks lie on slopes below some steepness and not above it. A crater is round, so the line where they end should be a circle. It was a square with straight edges, lined up with our grid.

The right formula is from school: square both, add them, take the root. It has a catch for us. A root usually isn't a whole number, and our terrain has to give the same answer on the processor and on every graphics card, bit for bit. You can compute a root in whole numbers, though, exactly, with a few steps of adding and comparing. So we do that now, and craters are round.

If you ever see a straight line in something that ought to be round, look for a place where somebody took a maximum instead of a length.

## How many blocks need a colour of their own?

Storing a material for each block sounds natural. It's also a lot of memory for very little. Most blocks near the surface are just what you'd expect: grass on top, soil at the side. So a group of 4 × 4 × 4 blocks stores two materials, one for what's exposed to the sky and one for what's below, and that's enough for a hillside.

It isn't enough for the Moon with its specks, or for a wood with leaves and bark and moss. For those, a group may have a page with one byte for each block. Only blocks near you get this, and only in groups where the simple answer would be wrong for at least one of them.

How many that is depends on where you are, more than we'd have guessed:

![Bar chart of pages used. A meadow 1,300, the Moon 18,000, inside a wood 29,000, a snowy mountain 81,000.](./assets/pages.svg)

A meadow needs 5 MB, and a mountain where snow and rock mix needs 330. So the memory for this starts small and grows when it's needed, and there's a limit at 1 GB. If it runs out, the groups fall back to their two materials, and you get a hillside that's a bit plainer than it should be.

And beyond a certain distance, no block has its own. That's where picking one block by its hash comes in, and why it matters so much that it gets the mixture right.

How do you know if two materials are enough for a group? You can't tell from a picture. So there's a tool that goes to different places, looks at the ground from 1.7 m and from 6 m, then digs a pit and looks at its walls, and for each pixel asks the processor what block that really is. Of 906,000 pixels, none had the wrong material. It also splits the answer by what decided the material, so if something breaks, you know where to look.
## Real textures

All of this was with plain colours. The blocks had a colour and some noise, and up close it looked like what it was. So we gave the ground textures: photographs of real grass, mud, sand, gravel and rock.

They come from [Poly Haven](https://polyhaven.com), where people scan the world and give it away under CC0, which means you can do whatever you want with it. The licence doesn't ask for credit. We'd like to give it anyway. The thirteen sets we use were made by Charlotte Baglioni, Rob Tuytel, Dario Barresi, Dimitrios Savva, Rico Cilliers, Amal Kumar, James Ray Cock, Jenelle van Heerden and Greg Zaal. The engine doesn't contain them. When you ask for them, the editor downloads 151 MB from Poly Haven, checks each file against a known hash, and puts them into your project.

There are three things about how we use them that are worth explaining.

**The texture has no colour, on average.** A texture's average is stored in its smallest version, the last mip, which is a single pixel. We divide every texel by it. What's left is a pattern whose mean is 1. We multiply that with the material's own colour. So the ground has the same average colour with or without the texture, and this matters more than you'd think. A ray that bounces off the ground doesn't read the texture. Grass that stands on it takes its colour from it. Hills far away show no texture at all. They'd all disagree with the ground at your feet if the texture brought its own brightness.

**Materials meet by height.** Where sand meets gravel, you could fade from one picture to the other, and then in the middle you'd have transparent stones. Our textures carry a height for each texel. At a border we add the height to the share, and whichever is higher shows. The sand fills the gaps first, then the stones get covered.

```wgsl
let ha = a + 1.0 - w;
let hb = b + w;
let floor_height = max(ha, hb) - HEIGHT_BLEND;
let wa = max(ha - floor_height, 0.0);
let wb = max(hb - floor_height, 0.0);
return wb / (wa + wb);
```

**There's one list of materials.** There used to be fifteen fixed ones, known by name in the shaders. Now a world has a table with room for 128, and each entry says what its top looks like, what its sides look like, how large the texture is, and who decides the colour. The textures themselves are ordinary materials of the engine, the ones you'd put on a chair. The terrain only points at them.

What does it cost? Between 0.16 and 0.37 ms per frame on an RTX 3060 at 1920 × 1080, standing 1.7 m above the ground.

:::compare
![Plain colours](./assets/textures-off.jpg)
![With textures](./assets/textures-on.jpg)
:::


*Eye height on the default planet, RTX 3060. From 20 m up you'd have to look twice to tell which is which.*

## How sharp should a texture be?

When you put a photograph on the ground, the graphics card has to decide which size of it to read. Far away it should be a small one, or you get noise. Normally you don't think about it. The card looks at two neighbouring pixels, sees how far apart they are in the texture, and picks the size from that.

With blocks, this goes wrong at every edge. One pixel is on the top of a block, and the pixel next to it is on the side of the block behind, two metres further away. In the texture they're nowhere near each other. The card concludes that you must be looking from very far, and reads the smallest version. You get a thin line of flat colour around each block: another grid.

So we don't ask the neighbour. We know how far the ray has gone and how large the texture lies on the ground, and from these two we work out how many pixels one tile covers. That gives the size, and it can't jump at an edge, because it doesn't know that there's an edge.

There's another reader of that number. A game has more textures than fit into memory, and so the engine keeps the large versions only of those that somebody is close to. A mesh tells it which size it would like to have. The terrain does the same, for each of its materials, with the same number that it reads with. So a gravel texture gets sharp when you walk over gravel, and its large version leaves again when you've left the beach.

The texture is laid out in whole blocks, along the block's own grid. It runs on from one block to the next, and across the levels of detail, so the pattern doesn't move when a chunk gets finer. It has to be like this. A pattern that slides when you come closer is the first thing that anybody notices.
## The grid you only see from the air

Then you take off.


:::gallery
![A brown plain with a regular pattern of dots in rows that runs to the horizon.](./assets/tiles-plain.png)
![The same plain with an irregular grain and no rows.](./assets/tiles-scatter.png)
![The same plain, grainy in front and even in the distance.](./assets/tiles-fade.png)
:::

*Cracked mud from Poly Haven, 3.2 m a tile, seen from 28 m up. As it comes, with each patch taking a different part of the texture, and with the fade as well. Computed on the CPU with the shader's formulas.*

A texture is a square that repeats. Each square has a dark spot somewhere, and from above you see the dark spots, in rows, to the horizon. It's the shirt on television again. The pattern is the texture and the period is the tile.

Two things help. The first is to break the rows. The ground is divided into irregular patches, about half a tile wide, and each patch shows a different part of the texture, sometimes mirrored. The better-known methods read the texture three times and blend, so that you can't find the borders between patches. We don't blend. The borders run along the edges of blocks, and in a world of blocks nobody notices an edge along a block. So it costs a few integer operations and not one extra texture read. For bricks you have to switch it off.

The second is to stop. When a whole tile covers fewer than 56 pixels, the texture starts to fade to its mean, and at 14 pixels it's gone:

```wgsl
let detail = smoothstep(REPEATS_PX, 4.0 * REPEATS_PX, tile_px);
relief = mix(vec3<f32>(1.0), relief, detail);
```

Isn't that what mipmaps do? Not quite. A mipmap makes sure that you don't see details smaller than a pixel. When the tile is 20 pixels wide, the mip that fits has 20 texels, and it still has the dark spot. The spot is a perfectly good detail at that size. There are only far too many copies of it. What varies at that distance should be the land: wet and dry patches, clumps, the edge of a field. Those come from the terrain and don't repeat.

It's eleven lines of shader.

## Scans that aren't ground

A photograph of the ground knows things about the day on which it was taken. A scan knows how the scanner was held.

One of the snow textures leaned. If you averaged all its normals, which say what direction each texel faces, you'd expect straight up. This one pointed twelve degrees to the side. As long as the texture lay in one direction, a level field of snow was lit as a gentle slope. When we added the patches that turn and mirror it, each patch leaned in a direction of its own. We now measure the average slope of each scan when it's installed, and subtract it from every texel.

Steep bumps were a problem as well. A scan of grass has blades in it, and blades have sides that are nearly vertical. On a flat block, that gives black grain. We ease the slopes until nine tenths of the texels are within 20 degrees.

And there was a dark patch that you saw only the first time you opened a level, for a few seconds. When a texture isn't loaded yet, reading it gives white. For a colour, white is harmless. For a normal, white means (1, 1, 1), and that's a surface that leans by 55 degrees. For roughness and metalness, it means the ground is made of metal. So for a moment, the parts of the ground that were still loading were lit as steep metal slopes. A texture that isn't there now says nothing: no normal, no metal.

## The leaves that were a quarter too dark

A last one, because it comes from the cure for the first.

The rule that lights natural ground by its slope has a second use. When a cell is coarser than it should be, because its finer version is still being made, it's lit by its slope as well. Otherwise you'd see big steps for a moment. The question "is it still being made?" was answered with "are its cells larger than one pixel?".

Then we gave the terrain a memory budget. When memory is tight, all cells may be a bit larger than a pixel, for as long as it takes. So the answer to the question was "yes" everywhere and for ever, and more things were lit by their slope. Among them were the leaves of far trees. A leaf has no slope. The code used what it had, which was a direction that has nothing to do with the leaf.

It's hard to see. The trees were a bit dark, and trees *are* dark. Another part of our work compares the engine's picture with one from a path tracer, which is slow and right, and there the leaves had 0.77 of the light they should have, while the ground had 1.02.

:::compare
![Direct sunlight in the engine, before the fix](./assets/leaves-engine.jpg)
![The same view from the path tracer](./assets/leaves-reference.jpg)
:::

*Only the light that comes straight from the sun, with no sky light, on an RTX 3060. Slide it over the large crown in the middle.*

They're lit by their own faces now, like boulders. We've measured again since: 0.98 for the leaves, and 1.03 for the ground. That was on another machine, and a second fix had gone in between, for shadows that were too large under far forests. So not all of the gain is the leaves' own.

## The bands that only one computer had

Then we put the engine on a laptop with Windows, under DirectX 12, and the lines were back. They were dark and wide, on sunlit ground, and they followed the hill at constant height. Under Vulkan, on the same laptop, the ground at our feet was clean.

![The default planet on an ARM laptop with an RTX Spark, under DirectX 12. The black bands are shadow, and there's nothing there to cast it.](./assets/bands-dx12.jpg)

This one is about a thing we do to keep big numbers precise. A planet is too large for the graphics card's numbers, so positions are kept as two of them, a rough one and a small correction. To find where something is relative to your eye, you subtract the rough parts first, and then add the corrections. The order matters. If you add in any other order, the correction is lost in the rounding.

On paper, `(a - b) + (c - d)` and `(a + c) - (b + d)` are the same, and a compiler that thinks in terms of real numbers may turn one into the other. The compiler for DirectX does. The ground moves by a few centimetres, and shadow rays start on the wrong side of it.

There's a quick way to find out if a compiler does this to you: forbid it. It has a switch for strict rules, so we built the same editor with it and stood in the same place.

![The same editor and the same place, with the shaders compiled under strict rules. The ground in front of us is clean. The hills behind it aren't.](./assets/bands-strict.jpg)

We didn't keep the switch, because it's for every shader in the engine. On that laptop it cost about 2 ms of a 22 ms frame. What we want is to say "leave this one sum alone".

We first tried to do that by multiplying in a value that the compiler can't predict. Another compiler showed us that this can be undone: it takes the factor out of the sum and is free again. The second version sends the number through an integer operation. No rule of arithmetic with fractions lets you move that around, and the bands are gone on the laptop with it.

## The bands behind those bands

Look at the hills in the second picture again. The strict rules hadn't touched them. And when we looked at the far hills under Vulkan, they had the stripes too. So there had been two bugs, and the loud one had been covering for the quiet one.

This time it was the camera. The rays for the pixels were made from a matrix, and the matrix had the eye's position in it, as a single ordinary number. Far from the middle of the level, that number is rounded, by about a tenth of a millimetre for every kilometre. That's nothing. But to get a pixel's direction, we asked the matrix for a point 20 cm in front of the eye, and drew a line from the eye through it. An error of a tenth of a millimetre at 20 cm is a very small turn of the ray. At 500 m, it's centimetres.

So each pixel wrote down a depth that lay a bit in front of the ground or a bit behind it. When its shadow ray started from there, it didn't find the step that it was standing on, and took it for something in the way.

The fix is to leave the position out. The matrix now only knows how the camera is turned, which is all that a direction needs.

![The same place on the same laptop, with both fixes in.](./assets/bands-gone.jpg)

If you work with large worlds, it's worth checking for this one. You don't need a planet. It takes a few kilometres and something that compares two positions exactly, and shadows do that all day.

## How others do it

Most games with blocks have large blocks, and that changes everything. In Minecraft, a block is a metre. You're meant to see each one, so it should be lit by its own faces, and it is. What Minecraft does soften is the light *across* a face, from corner to corner, and that's enough at that size. Our trouble starts when a block is so small that a hill has hundreds of them and none of them matters.

For blocks that are smaller than a pixel, there's research that asks the question properly: if one pixel contains many surfaces that face in different ways, what does the whole of it look like? [Voxel-based Representations for Improved Filtered Appearance](https://diglib.eg.org/handle/10.2312/hpg20231132) from 2023 is a good place to start. We use much less than that. For a hillside of grass, the slope is a good enough answer.

With normal maps, it's an old question. If you average the bumps of a rough surface, you get a smooth one, and it starts to shine in the distance. The known answers put the lost bumps back in as roughness.

And the bug with the start of the shadow rays has relatives everywhere. In a scene made of triangles it's called the shadow terminator: a smooth-looking ball made of flat triangles gets dark facets where the light grazes it, because the light uses the smooth direction and the shadow uses the flat triangle. That's exactly what our hill did. The lighting believed in a slope and the shadows believed in stairs.
## What we'd do from the start

Every one of these was the same question in other clothes. A block, a sample, a texel or a triangle stands for something larger than itself. When you compute anything from it, are you asking about the block, or about the thing it stands for?

It also explains why we fixed the same thing so many times. Each fix was right for the part that it was in. The light learned to use the slope, and the shadows didn't know about it. The shadows learned, and the lamps didn't want it. The colours learned to pick at random, and then the layer under the surface still took the first one it found. If we'd asked the question once, for the whole of the ground, and written down the answer, this post would be a lot shorter. It would also have told us what to do with a leaf, a boulder and a wall that somebody has built, before each of them turned up as a bug.

So here's our answer, written down. The light on a meadow, the shadow on it, its colour from far away and the bumps on its surface should all come from the meadow. A block that somebody placed by hand is only itself, and there everything should come from the block.

## What is not done

- At a softness of 0.75, faint lines are still there if you look for them on a slope in low sun, more so when you move.
- When a ray in a reflection hits the ground, it sees the average colour of the texture. A puddle shows you a meadow of plain colour.
- Only the grass that's painted onto the ground knows all 128 materials. Plants placed by the foliage system can tell the first 32 apart.
- There's no ice texture, because nothing in our terrain makes ice yet.
- The patches that break up the texture have hard borders. In a smooth world, which doesn't have blocks to hide them, you can find them if you know they're there.

*Next, part 5 of 6: [100,000 holes in the ground fit in 5.6 MB](/2026-12-24-100000-holes)*
