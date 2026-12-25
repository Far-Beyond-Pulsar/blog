---
title: "Voxel terrain, part 6 of 6: Terrain was 5 ms of a 48 ms frame"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "voxels", "performance", "ray-tracing", "global-illumination", "shadows", "terrain", "pulsar"]
description: "We wanted to make our terrain faster, so we split a frame and found that drawing the ground was a tenth of it. The rest was light: shadows, bounced light, cleaning up the noise, and all of that asks the ground where its rays end. Here's what each part costs, four faults that we found in the light, and some measurements that we had to throw away. It's still not fast enough."
thumbnail: ./assets/thumb.jpg
---

*This is part 6 of 6 about the voxel terrain in Pulsar:*

1. [The grid and the rays](/2026-12-24-cracks-in-our-planet)
2. [Rain, rivers and caves](/2026-12-24-mountains-with-no-rivers)
3. [Levels of detail](/2026-12-24-half-a-voxel)
4. [Stripes in the meadows](/2026-12-24-every-meadow-had-contour-lines)
5. [Digging](/2026-12-24-100000-holes)
6. **This post:** what it all costs in a frame

We had a list of ideas for making the terrain faster. One of our examples, a meadow and a forest made of 10 cm blocks, ran at about 20 frames per second on an RTX 3060, and that isn't good enough.

Then we did what we should have done before writing a list, and split the frame.

![Bar chart. Direct light 19.9 ms, bounced light and its cache 12.0, cleaning up noise 6.2, terrain 5.0, plants 1.7, everything else 4.1.](./assets/split.svg)

The terrain takes 5 ms of 48. If we'd made everything on our list work, and it had made the ground free, the frame would have gone from 48 ms to 43.

So this post isn't about the clever tricks for drawing ground. There are some in [the post about the grid](/2026-12-24-cracks-in-our-planet), and they work. It's about where the time went, and about what we found when we followed it.

## How to split a frame

This sounds trivial, and it isn't quite, so here's how we do it.

A graphics card can write down the time at the start and at the end of a piece of work. You ask for it, and a few frames later you get to read it. We do that around each pass, several dozen of them in a frame, and add up those that belong together.

There are three ways to fool yourself with this.

The first is to look at one frame. A single frame can take twice as long as the one before it, because of something that has nothing to do with you. So each number here is the middle one of a few hundred frames.

The second is to wait for the card after each frame, which makes measuring easier. But a game doesn't wait. It hands over the next frame while the card still works on this one. If you wait, the card gets to rest, and its clocks go down, and everything looks slower than it is. So we let it run as it does in a game.

The third is to believe that the parts add up to the whole. A card can work on two things at once, if they don't depend on each other. Then both are timed, and the sum is more than the frame. That's one reason why the numbers in the chart add up to 48.9 and the frame took 47.8. The other is that the middle of a sum isn't the sum of the middles.

## The same picture, five weeks in a row

We have a set of test scenes that are drawn again and again, compared with stored pictures, and timed. The meadow is one of them. Because the numbers are stored next to the pictures, we can look up what the same view took at each point.

![Bar chart of frame times. 25 November 22.2 ms, 1 December 25.9, 6 December 41.1, 16 December 51.4, 20 December 47.8, 22 December before a fix 38.9 and after it 30.4.](./assets/history.svg)

The frame took more than twice as long on 16 December as it did on 25 November. We were replacing the whole of the direct light, and wrote about it in [Every light, one path](/2026-12-18-every-light-one-path). The new light is better, it's the same for all kinds of objects, and it can have thousands of lamps. It isn't free.

"The new light is slower" is a feeling, and it doesn't tell you what to do. A time for each part does. Look at the last two rows for a moment. We'll get to that cube.

## What the terrain itself does in 5 ms

Drawing the ground has these steps. First, a rough pass finds, for each pixel, the chunk that its ray enters first. Then the ray walks through that chunk, and the ones behind it, until it hits something. Then the hit gets a material, a normal and a texture. And beside this, new chunks are made for the places that you're moving towards.

The walk is the most expensive one. On a mountain slope, in October, it took 3.06 ms at 1080p, and the terrain's own shadows took another 1.72. We've since measured the drawing in different places:

| View, RTX 3060, 1920 × 1080 | Drawing the terrain |
|---|---|
| The meadow, 20 December | 5.0 ms |
| Walking height on a planet, plain colours | 3.9 ms |
| The same, with textures | 5.0 ms |
| Several other views, 22 December | 3 to 5 ms |
| A steep slope on the Moon | 11 ms |

*The rows come from different days, so compare them loosely. We measured the textures again later, one right after the other, and they cost 0.16 to 0.37 ms and not the 1.1 that you'd read from this table.*

The slope on the Moon is the bad case. When you look along a steep slope, the rays graze it. They pass just over the ground, block after block, and at each one they have to ask if they hit it. If you colour each pixel by how many steps its ray took, you get a dark picture with bright outlines: ridges, the edges of trees, the horizon.

:::compare
![A meadow at the edge of a wood](./assets/steps-lit.jpg)
![Coloured by the steps of each ray. Red is few, yellow is many. Grey is grass, which is drawn in another way](./assets/steps-heat.jpg)
:::


*The debug view of our block game, on an RTX 3060. The block in the corner is what the player holds.*

One thing helped here that sounds too simple. Grass is drawn before the ground. So when the ground's turn comes, there's already something in front of it for many pixels, and we know how far away that is. If a ray gets past that distance, it can stop, since nobody will see what it finds. In high grass, drawing went from 2.44 to 1.76 ms, and the shadows that the terrain still drew for itself in October from 3.66 to 2.89. On bare ground nothing changed, and that's right.

We could go on with this. But it's a tenth of the frame.

## Everybody else's rays

So who else needs the ground? Everyone does.

If you want to know how much light bounces from the meadow into the shade of a tree, you send out rays and look at what they hit. If you want to know whether the sun reaches a leaf, you send a ray to the sun. A reflection is a ray. The path tracer that we check our pictures with is nothing but rays.

For meshes, a modern graphics card can do that in hardware. You give it triangles, it builds a tree, and you ask it. Our terrain has no triangles. We could have made some for this, and we'd have been back at everything that we wanted to avoid: a second copy of the ground that's always a bit out of date.

So the terrain answers for itself. Any part of the renderer can hand over a list of rays, thousands at once, and each kind of thing in the scene takes its turn: the meshes answer with the hardware if there is any, and the terrain answers with the same walk that it uses for the camera. The nearest hit wins. The one who asked doesn't know who answered. That also means that light on voxel ground works on a card without any ray tracing hardware.

Here's what it costs for one frame of bounced light, in isolation, near the ground:

| RTX 3060 | Rays | Time |
|---|---|---|
| Where does each ray start, and in which chunk? | 174,080 | 0.19 ms |
| Walk until it hits | 174,080 | 1.14 ms |
| What colour is the ground there? | 174,080 | 0.10 ms |
| Is that place in the sun? | 45,466 | 0.15 ms |

That's 130 million rays in a second, for the first two rows. It isn't a lot compared with what the hardware does with triangles. It's enough for one frame's worth of bounced light.

The first two rows are one job. Why are they two passes? Because of registers. A graphics card has a limited number of them, and it reserves as many as the greediest part of a program needs, for all of it. To place a ray on a planet you need a lot of numbers with a lot of digits. To walk, you need few. In one program, the walk pays for the placing, all the time. Split in two, it was 0.06 ms faster. For the shorter rays to the sun, it was the other way round: writing the start to memory and reading it back cost more than it saved. So there they're together.

You only find out by trying both.

## 1.33 or 1.61?

In isolation, the first two rows take 1.33 ms. In the real frame, in the meadow, the same number of rays took 1.61 to 1.64.

Where do 0.3 ms go? We had several ideas, and all of them were reasonable:

- *The parts of a frame overlap.* A card can start the next job before the last one is done, and in the frame we lose that. But then the loss would show in the whole frame and not in the time of this pass, which runs alone between two barriers.
- *The caches are cold.* Something else has run just before and thrown our data out. So we walked the same rays a second time, right after the first. If it had been the caches, the second would have been faster. It took 1.64 to 1.75, against 1.65 to 1.68 for the first.
- *It matters if we're before or after the drawing.* 1.327 ms before, 1.327 after.

What was left is boring. The test stands on bare ground. The meadow has trees. A ray between branches walks further, past more things, than one over a field. There was nothing to fix. We'd compared two different scenes and been surprised that they were different.

We're telling you because each of these took an experiment of its own, and because the first idea, the lost overlap, was the one that sounded most likely. It wasn't it.

## A world without ground

A list of rays needs an answer in the same frame. What if the terrain can't give one?

That happens more often than you'd think. The level has just been opened, and no chunk is there yet. Or the chunks are there, and the program that walks the rays is still being translated by the driver. The ground can be on the screen for seconds before the rays can see it.

At first, the terrain then answered with nothing. No hit. And "no hit" has a meaning: the ray went out into the sky. Our bounced light remembers what it has learned, over many frames, because that's how it gets rid of noise. So during those seconds it learned about a planet without a planet. Light came from below. And when the terrain finally answered, it took a while to forget.

Now a list of rays has a third kind of answer: *I can't say yet*. Whoever keeps a memory then keeps the one that it has, and waits.

There was a funny one that followed from this. The editor doesn't draw frames when nothing changes, to save power. The world had loaded, the picture stood still, nothing changed, so the editor stopped drawing. Meanwhile the driver finished the program for the rays, and nobody was there to hear it. The light stayed wrong until you moved the mouse. So the terrain now asks for another frame for as long as something of its own is still on the way.

## Where a ray starts

You'd think that the hard part is where a ray ends. Almost all of our trouble was where it starts.

A ray to the sun starts on the ground. It mustn't hit the ground that it starts on. So one moves the start a little away from the surface. How far? In a world with 10 cm blocks near you and blocks of many metres near the horizon, "a little" is a different length everywhere. And a position on a planet has only so many digits. A few million metres from the middle, a 32-bit number moves in steps of 40 cm.

For a long time, a ray that began *inside* a block was allowed to leave it, if it wasn't deeper than half a block. That was generous on purpose, so that rounding couldn't trap a ray in the ground. It worked well, until we put a crate on it. The crate's bottom is in the ground by a hair. The point next to it, where it should be darkest, is inside a block by a bit. The ray was let out, straight past the thing that should have stopped it. So crates and lamp posts seemed to float: the thin dark line where they meet the ground was missing.

Now there's one length, and the terrain doesn't choose it. Whoever sends the ray says how exactly it knows its start, and only within that may a ray leave the ground. More than that, and it's really inside, and it's dark.

There's one block that lets rays through. A leaf is thin, and some of the light that hits its back comes out at the front. So a ray that asks about the light behind a leaf starts at the far side of it. Otherwise each leaf would be in its own shadow.

We have a test that counts how many rays from flat ground report that they've started in the dark. In December it was 37 of 802. Now it's none.
## The terrain used to have shadows of its own

For a long time, the terrain did its own shadows. It sent a ray to the sun for a quarter of the pixels, a few rays to the sky, and one for each lamp nearby, and it had its own filter to get the noise out. That filter was good. It took 1.15 ms and the rays took 3.4.

All of that is gone.

It wasn't slow, and it wasn't wrong. It was *another one*. The meshes had their shadows, the terrain had its, and wherever a crate stood on the ground, two systems had to agree about one edge. Each lamp had to be known to both. Each fix had to be made twice. Now the renderer decides which rays it needs, and the terrain answers them. How that came about is in [Every light, one path](/2026-12-18-every-light-one-path), so we won't repeat it.

It cost us time per frame, as you've seen. What we got is that a lamp post casts its shadow over blocks, and a tree of blocks casts its shadow over the lamp post, without either knowing about the other.

:::compare
![Voxel meadow with street lamps and crates, drawn in real time with direct light only.](./assets/lamps.jpg)
![The same view from the path tracer. Nearly the same, with small dark steps in the ground.](./assets/lamps-ref.jpg)
:::

*Direct light only: the sun, eight lamps, and crates on voxel ground. Drawn in real time, and by our path tracer. On average, the brightness is within 3%.*

If you compare them closely, you'll see that the path tracer has small dark marks in the ground, in rows. Those are the shadows of single steps, 10 cm high. They're real, and we leave them out on purpose, because from further away they turn into stripes. That's [another post](/2026-12-24-every-meadow-had-contour-lines).

## The shade that was 3 to 8% too bright

Here's one where the fast way was wrong and we took a while to see why.

A ray of bounced light hits the ground somewhere, and we need to know if the sun shines there. Walking to the sun costs a walk. But we also keep *shadow pages*: maps of what the sun sees, in many levels of detail, that other parts need anyway. Looking something up in a map is much cheaper than walking. And a ray of bounced light is wide. It stands for a patch of a metre or more. It doesn't need a sharp answer.

It cut the cost from 0.41 ms to less than 0.09. It also made the shade in the forest 3 to 8% brighter.

We tried other filters. We tried other levels. It stayed too bright with each of them. At that point we admitted that we didn't understand it, went back to walking, and left it there. We think that was the right thing to do. "It's faster, and it's only 5%" is how a renderer gets to be 30% wrong.

Later we came back with a test instead of an idea. It takes a forest, and 2,573 places on its ground, and asks both ways for each of them. And then it asks what's different about those where the answers differ.

The map was fine. For more than 99.8% of its texels, what it had stored was exactly what a walk finds. The mistake was in *reading* it. If you've written shadow maps, you know this one. A surface must not cast a shadow on itself, and a map has limited precision. So when you read it, you allow some slack: if what blocks the sun is less than one texel above you, it's probably you, and you count as lit.

![Two sketches of a point on the ground with a leaf close above it. Reading the page alone, everything within one texel is forgiven and the leaf is missed. Walking the first two texels finds the leaf.](./assets/bias.svg)

With small texels, that's harmless. For our wide rays, a texel is as wide as the ray, a metre or so. And what's within a metre above the ground in a forest? All the low leaves. Each of them was forgiven.

![Bar chart. Walking to the sun 0.607. Reading a fine page 0.75. Reading a coarse page 0.89. Walking two texels and then reading 0.600.](./assets/lit.svg)

The coarser the page, the more is forgiven, and the brighter the forest.

So now a ray walks its first two texels, where the page can't be trusted, and reads the page for everything above. That costs 0.14 to 0.15 ms for 45,466 rays, where walking all the way costs 0.60. It gets 0.600 where the walk gets 0.607, and 59 of the 2,573 places still differ.

Two texels of walking aren't much. Most of what makes a walk slow is the long way through open air, and that's the part that the map is good at.

## The cube that nobody could see

Now for the last two rows of the chart with the dates, where one cube made the difference.

The meadow has a sun and no lamps. Yet in the frame's timings there were passes that choose lamps, send rays to lamps and clean up the noise from lamps. By one count they took 11.7 ms. They should have found that there was nothing to do, and left.

The renderer was right, though. There was a lamp.

The example lets you hold a block in your hand, like that famous game does. There are several to choose from, and each has a small cube in front of the camera. To switch between them, all of the cubes were always there, and the ones you weren't holding were made smaller. To zero. One of them is glowstone.

An object with a size of zero isn't drawn. It also isn't *gone*. It has a material, the material shines, so it's a light, and the renderer dutifully set up everything that it needs for scenes with lamps. For each pixel. For a lamp the size of nothing.

| RTX 3060, 1920 × 1080 | With the hidden cubes | Without |
|---|---|---|
| The meadow | 38.95, 38.83 ms | 30.57, 30.18 ms |
| Another view | 35.21, 35.49 ms | 28.40, 28.43 ms |
| From behind the player | 40.84 ms | 31.02 ms |
| The meadow, glowstone in hand | 41.44 ms | 40.93 ms |

*Two numbers are two runs, taken in turns.*

Seven to ten milliseconds, for a change of 65 lines in an example. Nothing that we'd planned for the terrain would have brought half as much.

Look at the last row as well. When you do hold the glowstone, you pay the full price: 10 ms, for one lamp. That's the real problem, and the change doesn't touch it. Going from no lamp to one lamp shouldn't cost as much as going from one to a thousand.

We thought about making the engine skip lights that are very small. We didn't do it. How small? Any number we'd pick would be wrong for somebody's firefly.

## The same ground for the eye and for the light

When a pixel hits the ground, we work out a lot about that place: the material, a slightly different shade for each block, wet and dry patches, the texture, the bumps, how dark the corners are. When a ray of light hits the ground, what does it need?

For a mirror, it's everything. If you look at the meadow in a polished surface, it had better be the same meadow. We used to have two pieces of code for this, a rich one for the eye and a simple one for the rays. Now it's one function, and both call it. There's a test that sends rays along the same lines as the pixels and compares what comes back. Of 4,649 places, none differs in anything.

For bounced light, it's almost nothing. Each of those rays stands for a patch as large as a table, or a house. Blocks, bumps and corners are far below that. It needs the average colour and how much light the material gives off or lets through. So whoever sends the rays says which of the two they want. For 174,080 rays the full answer takes 0.18 ms and the simple one 0.10.

That's not a large difference, and we thought we could get rid of even the 0.10. When a ray hits, the walk already knows the block. Why not write down the colour right there, and save the extra pass? It took 0.14 ms *more* than doing both one after the other. It's registers again. The code for colours needs a few, and then the walk has to carry them along for each step, on each ray, although they're only used once at the end.

## What sharing costs

We should be fair about the price of all this. Before the lists of rays, the terrain had its own code for bounced light, made for nothing else. It sat in the middle of the terrain's drawing and took everything it needed from there.

| Bounced light on the terrain, RTX 3060, 1920 × 1080 | Own code | First shared version | Now |
|---|---|---|---|
| The meadow | 2.31 to 2.36 ms | 2.87 ms | 2.73 to 2.77 ms |
| Standing on Earth | 1.35 to 1.39 ms | 2.46 ms | 2.38 to 2.43 ms |
| Standing on the Moon | 1.10 to 1.22 ms | 2.54 ms | 2.34 to 2.41 ms |

*These are from November. The frame has changed a lot since.*

On a planet, the shared way takes a millisecond more. Some of that buys something: a ray now gets a proper colour and normal where it hits, and a real shadow, where the old code took shortcuts for both. Some of it is just the price of an interface. A list has to be written, and it has to be complete before the next one reads it.

Why did we do it anyway? Because the old code answered one question from one asker. Reflections, lamps and the path tracer would each have needed their own. We'd have been faster at one thing, and we wouldn't have had the others.
## A path tracer finds what you can't see

You've seen a picture from our path tracer now. It's slow, it's simple, and it doesn't take any of the shortcuts, so we use it to check the others. For the meadow, its picture and ours both looked good. So here's one that shows only where they differ.

![Where the real-time picture is darker than the path tracer (blue) and where it's brighter (red). The leaves are blue. The red marks on the ground are the step shadows that we leave out on purpose. Sky is grey.](./assets/difference.png)

The ground is white. Taken together, it's right to within 1%. And the forest is blue. The leaves had 0.76 of the light that they should have.

If you look at the real-time picture alone, you'd say it's a forest, and forests are dark.

The cause was in the levels of detail, and [the post about the meadows](/2026-12-24-every-meadow-had-contour-lines) has the story. In short: from far away, ground is lit by its slope and not by the sides of its blocks. A leaf has no slope. After a change to how detail is chosen, leaves were treated as ground, and got a direction that meant nothing.

How do you find that? The colours helped. If a leaf were in the shadow of something, or if some light were missing that should come through it, red, green and blue would be off by different amounts, since a leaf lets more green through. In three tree crowns we looked at leaves in full sun, and all three colours were off by the *same* factor. In one crown it was 0.68, in another 0.65 and in the third 0.87. Something that dims all colours alike and is different from tree to tree is an angle.

> [!NOTE]
> The picture above is from before the fix. The fix is in, but we haven't run this comparison again. We also found out that some of these test pictures were drawn with a little haze over the ground, and the path tracer doesn't draw haze. So part of what we'd put down to the terrain's light was fog. The next run will have both without.

There's a rule in this that we'd like to keep. The error was introduced by a change that had nothing to do with light, and all of its tests passed. The one test that would have failed is the one that compares with the path tracer, and it had to be run by hand, on a real card. Now there's a limit in it: if a picture gets too far from the path tracer, it fails, also when it's exactly like yesterday's.

## Things that are only wrong while you move

All of these tests stand still. A player doesn't.

If you fly fast over the terrain, it switches levels of detail all the time, and each switch takes a quarter of a second. During that time, both versions of the ground are there. Some pixels show the old one and some the new one, in a pattern that changes each frame, and it blends.

We saw small dark specks along each of those switches. Here's why. A pixel shows the *coarse* ground, and it sends a ray to the sun. The ray has a pattern of its own, and by chance it draws the *fine* ground. The fine ground is a few centimetres higher at that spot. So the ray starts under the ground, hits it at once, and reports that it's dark here.

```wgsl
let side = stream_side(org, r, within, bare);
```

Now, when a ray says that it starts on a surface, and it isn't on the surface of the version that it drew, it takes the other one. The specks are gone.

What isn't gone are patches of colour. When you walk or fly at 20 m/s, parts of the shade turn slightly orange or slightly blue, for a moment. If you stand still, they fade. We measured how uneven the shade is: 0.09 when it has settled, and 0.13 to 0.16 while moving.


It's the bounced light. It's collected over many frames, for places in the world, and when you move, many places are new and have only a few rays to go on. A few rays is noise, and since each is spread over a large area, it's a patch and not a speck. We know how others hide it. We haven't done it yet.

## Making the ground costs less than drawing it

A chunk is made on the graphics card, from the terrain function and the list of what you've dug. In a fast flight it's about 15.5 µs for each. Most of that goes into the shape of the land. So that nobody notices, there's a budget of 3 ms in a 60th of a second, and what doesn't fit waits for the next frame.

It's enough for 200 chunks in a frame. A view of the ground at 1280 × 720 has 28,000 to 30,000 of them, and from the first to the last it takes 1.7 to 2.6 seconds, nearest first.

What felt slow was something else. When you opened a level in the editor, you'd look at an empty world for a long time.

![Stacked bars. Before: 15.8 s until the renderer exists, 15.2 s building the drawing programs, 15.2 s waiting for and building the others and making the first chunk. After: 15.5, 2.7 and 6.4.](./assets/load.svg)

Almost none of it was terrain. It's shaders. Our terrain function is a long program, and before a graphics card can run a program, the driver has to translate it. The longest one took 12.4 seconds. There were 17 for making the ground, and they were translated one after the other, on one thread. Now they're done next to each other, and so a group takes about as long as its longest member. The second time you open the level, the driver remembers, and it's a tenth of a second.

The first bar is still the same: 15 seconds until there's a renderer at all. That's the editor's own start, and not part of this post, but it's the largest one now.

## Numbers that we threw away

We've given you a lot of numbers. Here are some that we believed for a while.

**The denoiser was slower on textured ground.** We'd just given the ground textures, and the filter that cleans up noise took longer. There was even a theory. A texture has bumps, the filter looks at the direction of the surface, and with bumps it would see edges everywhere. It was a good theory, and it led to a real improvement in quality. But the time didn't repeat. We were working on that PC over the internet, and streaming a screen runs on the same graphics card. Its time varied by more than a millisecond on the same ground.

**Textures cost 1 ms.** For the same reason. It's 0.16 to 0.37.

**A frame took 49 to 62 ms.** We were training a model on the same card.

**Speckles went from 1.5 to 2.4 after an update.** We ran it again, both ways, three times. 0.29, 0.64, 0. And 0.29, 0.29, 0.64.

**A flight over the old and the new terrain.** The mountain had moved, so we'd timed two different mountains.

**A test that failed every other time.** One of our scenes takes a picture after everything has loaded, and compares it with a stored one. It failed in about half the runs, by a hair. Its picture was taken a fixed number of frames after loading was done. Loading takes a bit longer or shorter each time, so it was a different frame each time, with different noise. Now it's always frame number 6,000, however long the loading took.

**And one that was always too noisy.** That was the same scene, on a computer where another window covered it. If a window can't be seen, Windows doesn't hand out anything to draw into, and nothing is drawn. We counted those frames too. "Frame 6,000" had about 1,200 real ones behind it, and the noise had not had time to go away.

None of these are stupid. They're what you get if you measure once, on a computer that also does other things. We do three things now. We take turns, old, new, old, new, so that whatever else is going on hits both. We look at the median of many frames, or at the fastest tenth if the card is shared. And we write down the spread. If the spread is larger than the difference, there's no difference.

## A second computer

So far this was one card. We also looked at a laptop, a Windows machine with an NVIDIA N1X chip, in the editor, in a window of 2093 × 1217 that's drawn at 1570 × 913 and scaled up. Don't compare these with the numbers above, since everything's different.

A frame of a planet took 28 ms there. The terrain took 3. Bounced light took 8.8, more than the filter for noise, the sun's shadow and the upscaling together, and most of that was rays walking through the ground. If you count drawing the ground and answering everybody's rays about it, the terrain is about 13 ms of 28.

"Terrain is 5 ms" is right if you ask what it costs to *see* the ground. The ground also costs something each time that a ray of light needs to know where it is. If we make that walk faster, all of them get faster. So the list of ideas for the terrain isn't useless. It was just written for the wrong rays.

## How others do it

**Teardown** has no triangles either and walks through blocks for everything, its light included. It keeps the whole world in one coarse grid for shadows, which works because its levels are small enough. We have a planet, so our pages exist only where someone looks.

**Lumen** in Unreal answers most of its rays with something simpler than what you see: distance fields, and a cache of what surfaces look like from outside. The idea with the shadow pages is a relative of that. A wide ray gets a coarse answer.

**Minecraft with ray tracing** turns its blocks into triangles and gives them to the hardware. With blocks of a metre, that works well. With blocks of 10 cm, up to the horizon, it's a lot of triangles.

**Brickmaps and 64-trees**, of the kind that people write about on their blogs, are the closest to what we have. Most of those posts are about how fast the first ray is. We'd love to read more about the second.

## What is not done

- **30 ms isn't good enough** on an RTX 3060. We want 60 frames per second, so we're at half of it, and most of what's missing is light.
- One lamp costs about 10 ms in a scene that had none.
- Orange and blue patches in the shade while you move.
- The leaves haven't been compared again since they were fixed.
- Rays on the planets cost more than they did with the old, separate code for bounced light, about a millisecond. We know what each part takes. We don't know a way to get it back.
- If a scene has hundreds of separate voxel objects, each ray asks each of them. They need a tree of their own.
- Shaders still take up to 12 seconds to translate the first time.
- Most of these timings were taken while the PC was also streaming its screen, and that uses the same card. We'll time the meadow again, alone, and correct this post if it changes.

*This was the last part. The first one is [We deleted every patch that hid the cracks in our planet](/2026-12-24-cracks-in-our-planet).*
