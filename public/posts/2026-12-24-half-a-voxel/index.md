---
title: "Voxel terrain, part 3 of 6: Every level change moved the ground by half a voxel"
date: "2026-12-21"
author: ["Tuafo"]
tags: ["rust", "voxels", "level-of-detail", "terrain", "rendering", "gpu-memory", "planets", "pulsar"]
description: "Voxel terrain needs coarse blocks far away and fine ones near you, and every time one replaces the other the ground jumps. We had about 3,400 lines of rules to hide it. A finished chunk was quietly cutting short every fade around it. One rule and one memory budget do the job now in about 1,300 lines. It uses more video memory than before, and in block worlds the ground still jumps."
thumbnail: ./assets/thumb.jpg
---

*This is part 3 of 6 about the voxel terrain in Pulsar:*

1. [The grid and the rays](/2026-12-24-cracks-in-our-planet)
2. [Rain, rivers and caves](/2026-12-24-mountains-with-no-rivers)
3. **This post:** levels of detail
4. [Stripes in the meadows](/2026-12-24-every-meadow-had-contour-lines)
5. [Digging](/2026-12-24-100000-holes)
6. [What it all costs in a frame](/2026-12-24-terrain-in-a-frame)

Nine fades were running. We know it was nine because we wrote a test for it: one coarse chunk of terrain fades out while the eight finer ones that replace it fade in. Over a quarter of a second, the ground dissolves from one to the other, and you're not supposed to notice.

Then one of the eight got a message from the graphics card. It said how high the ground in that chunk was, which is a thing we ask for whenever we make a chunk, and the answer comes a frame or two later. Our code saw that something about the chunk had changed. A change in a chunk that's fading meant, to that code, that the fade was out of date. So it ended the fade. And because the nine of them have to add up to a whole piece of ground, it ended all nine.

Every new chunk gets that message. So nearly every fade in the engine was cut off after a frame or two. You'd fly over a hill, and it would tick and crawl in front of you.

This post is about that bug, and about what we found when we went to fix it, which was that we had far too many clever ideas in the same file.

## Why there are levels at all

Our blocks are 10 cm wide. From where you stand to the horizon there are more of them than you could ever store, and most would be smaller than a pixel. So the ground further away is made of larger blocks.

Every piece of terrain, a *chunk*, is 64 × 64 × 64 cells. At level 0 a cell is 10 cm and the chunk is 6.4 m. At level 1 a cell is 20 cm, and so on. Each level doubles the size. At level 10 a cell is about a hundred metres and a chunk is 6.5 km. When you look at the planet from space, you see cells of several kilometres. They are the same data structure and the same code as the ones between your feet.

![One view, coloured by the level each piece of ground is drawn at. Blue in the corner is the finest here, and each new colour has cells twice as wide. Colours repeat after a while. Computed on the CPU with the rule described below, at one pixel per cell.](./assets/levels.jpg)

The nice thing about a grid like this is that a coarse chunk covers exactly the same ground as the ones below it. Looking from above, four finer chunks sit in one coarse one. So the terrain is a tree. To draw a frame you pick a *cut* through the tree: every piece of ground is drawn once, at one level, and never at two. If you cut too high you see big blocks. If you cut too low you run out of memory.

Here's one view with three different cuts.

:::gallery
![A green valley with a stream, in fine detail.](./assets/one-pixel.jpg)
![The same valley with visible small steps along ridges and ragged edges between materials.](./assets/four-pixels.jpg)
![The same valley made of large obvious blocks. The stream is gone.](./assets/sixteen-pixels.jpg)
:::

*The largest cell allowed on screen: one pixel, four pixels, sixteen pixels. In the last one the river has fallen between the samples.*

Going from the first to the second saves about fifteen in sixteen cells. That's how strong a lever this is, and why people are tempted to pull it.

## Half a voxel

When a coarse chunk replaces four fine ones, the shape should be the same. It can't be.

A block is solid or it isn't. The real ground, the height that our noise and our rain worked out, passes somewhere through the middle of a cell, and we have to round it to a whole cell. At 20 cm cells the ground is rounded to 20 cm. At 40 cm it's rounded to 40 cm. Round the same number in two different ways, and the results differ.

By how much? We took places all over the planet, computed the ground at each level and at the next one, rounded both, and measured the distance. Then we did the same without rounding, with a surface that passes *between* the samples in the way smooth terrain does.

| How far the ground moves when a level changes, in cells of the finer level | Blocks, average | Blocks, worst 5% | Smooth, average | Smooth, worst 5% |
|---|---|---|---|---|
| Earth, 0.2 m cells | 0.52 | 1.00 | 0.02 | 0.05 |
| Earth, 0.8 m cells | 0.48 | 1.00 | 0.03 | 0.10 |
| Earth, 3.2 m cells | 0.46 | 1.00 | 0.04 | 0.12 |
| Moon, 0.2 m cells | 0.54 | 1.00 | 0.02 | 0.05 |

Half a cell, wherever you look. It doesn't get better at any level and it has nothing to do with our terrain. It's what rounding does. If you have two rulers, one with marks twice as far apart, the nearest mark on each will be half a small step apart on average.

![Two cuts through a slope. On the left, blocks of 20 cm and 40 cm cells give two different staircases with filled gaps between them. On the right, the smooth surfaces of both cell sizes lie on top of each other.](./assets/shift.svg)

*A real slope of the default planet, 3.2 m long. The yellow is ground that appears or disappears when you walk closer.*

Now think about what this does on a screen. We pick levels so that a cell is about a pixel. Half a cell is half a pixel, which doesn't sound like much. But a whole chunk moves at the same moment, and it's thousands of pixels large. The edge of every block shifts and the light on it changes. Your eyes are extremely good at noticing when a large area does something all at once. They're made for finding the tiger.

So you need two things. You need the jump to be small, which is about picking the right level at the right time. And you need to hide the rest, which is the fade.

## The fade that never finished

Hiding it is simple in principle. For a quarter of a second you draw both levels, and each pixel picks one of them by a random number. At the start nearly all pixels pick the old one. At the end nearly all pick the new one. The random numbers change each frame, and the filter that smooths our image over time blends it into something soft.

```rust
let elapsed = now.wrapping_sub((f >> 2) as u64) & START_MASK;
let q = (elapsed * 1024 / FADE_TICKS).min(1024) as i32;
if (r < q) == (f & 1 != 0) {
    1            // this side shows
} else if f & 2 != 0 {
    0            // look at the finer level instead
} else {
    2            // look at the coarser one
}
```

`r` is the pixel's random number and `q` is how far the fade has got. The important property is that both sides use the *same* `r`. If the coarse side says "not here", the fine side is sure to say "here". Get this wrong and you see holes, or pixels that are drawn twice.

You also have to think about two chunks that change one after the other. A fine chunk is fading in, you turn around, and it wants to fade out again before it's done. We don't fade a fade. If the plan changes its mind about a switch that's still going on, we end it on the spot and start the new one. That's a pop, and it's rare.

And that rule is where the bug was. The code for "the plan changed its mind" went through a list of chunks that had been touched since the last frame. A chunk is touched when it's added, when it's removed, or when its data changes. The message from the graphics card that says "this chunk's ground lies between these two heights" is a change of data. It makes the box around the chunk tighter, so that rays start closer to the ground. It has nothing to do with whether the chunk should be on the screen.

The fix is one condition. A touched chunk ends its fade only if it has *lost* its data:

```rust
.filter(|k| self.fades.contains_key(k) && chunk_of(*k).is_none())
```

While we were in there we found two more. The fade was counted in frames, sixteen of them. That's a quarter of a second at 60 frames per second. At 30 it's half a second. At 144 it's a tenth, and at that point it's hardly a fade. It now runs on a clock that the shader reads, so it takes the same time for everybody, but never fewer than four frames, because a fade in two frames is a pop with extra steps.

The other one was that a chunk on its way out could be thrown out of memory before it had finished leaving. It was no longer wanted, after all.

Here's how it looked in numbers. We flew the same path twice on a software renderer and measured, for every frame, how much of the picture's light changed because of level switches.

| Share of the picture's light that changes in one frame | Before, average | Before, worst | After, average | After, worst |
|---|---|---|---|---|
| Level flight | 0.004% | 0.023% | 0.005% | 0.026% |
| Descent | 0.029% | 0.374% | 0.026% | 0.311% |

That was a disappointment. We had found the reason for most of the popping, we were sure of it, and the worst moment of a descent got better by a sixth. Level flight didn't get better at all. The fades now worked, and there was something else that made the ground jump. Whatever it was, it did it in large pieces.

This is what such a jump looks like today, with everything in this post in place. Two frames in a row from a slow descent, and what differs between them:

:::gallery
![One frame, 100 m above a meadow](./assets/pop-a.jpg)
![The next frame. There are five more bushes, in a row at the top left](./assets/pop-b.jpg)
![The difference between the two, eight times brighter](./assets/pop-diff.jpg)
:::


The ground has faded so softly that it's black in the difference. The bushes haven't. They exist only in the finer level, and they arrive all at once.

## The rules that fought each other

The other thing was the code that picks the level.

It had been improved many times, and each improvement had a good reason. Here's what it knew about when we read it from top to bottom:

- **How large the cells look.** Refine a chunk when its cells cover more than so many pixels. That's the one you'd start with.
- **What the camera sees.** Chunks out of view may be coarser. Good idea, since you might turn around, but you don't need them sharp.
- **What the rays met.** Every ray that hit the ground reported which chunk it had hit. If no ray had met a chunk for some frames, it was allowed to stay coarse, because it was probably behind a hill.
- **How fast you're moving.** If the picture is sweeping past, blur hides detail, so cells could be larger.
- **Whether you're inside the ground.** A chunk that is all rock doesn't need cells. Unless there's a cave in it. Then it was *buried*, and got generated only if the camera was in it or a ray had found it.
- **What the ground is probably like.** Before a chunk is made, you don't know which heights it covers. So its children were estimated from the parent, and corrected later.
- **When to look again.** Checking the whole tree each time was too slow. So each piece worked out how far you'd have to move before its answer could change, and was put in a queue for when that happened. There were three queues: one for metres travelled, one for changes of speed, and one for how much you'd turned your head.

That last item deserves a moment. It's lovely work. Every piece of ground carries a proof that nothing needs doing until you have moved so many metres or turned by so many degrees. There was a test that flew over a planet and checked that this lazy planner drew exactly what an honest one would.

The trouble is that all of these multiply. A chunk could be out of view, unseen by rays, near a cave and estimated, and each of those gave it a different allowance. There were four settings for pool sizes and about eight more for the rest. If you wanted to know why some hill was coarse, you couldn't tell by looking at the screen. You had to know its history.

And one of them had a flaw that no tuning could fix. Think about the rays. A chunk behind a ridge has never been hit, so it's coarse. You walk up to the ridge. In the frame in which your eyes come over the top, all of the ground behind it is visible, and all of it is coarse. *Now* the rays hit it. The report travels from the graphics card to the processor, the planner notices, the chunks are requested, they're generated, they fade in. That takes a good part of a second, at exactly the moment when you're looking at something new.

![Two drawings of an eye climbing a ridge. In the first, the ground behind the ridge is drawn as large blocks because no ray has met it. In the second, the eye is over the top and sees the large blocks.](./assets/ridge.svg)

The rays told us what you had seen. We needed to know what you were about to see. Every ridge on the planet had this, and it was there because we'd been smart about saving memory.

## One rule

So we threw it out and wrote down the rule we'd want if we were starting today:

> A piece of ground is refined when its cells cover more than one pixel, measured from the point of it that is nearest to you.

There are four small additions to that, and each one is a number and not a mechanism.

**It coarsens later than it refines.** If a chunk were refined at exactly one pixel and coarsened at exactly one pixel, it would flip back and forth when you stand at the border and breathe. So it goes back only when its cells would cover less than 0.8.

**It looks a moment ahead.** The nearest point is measured from where you are *or* from where you'll be shortly at your current speed, whichever is nearer. Chunks take time to make, and this starts them early.

**Out of view, cells may be twice as large.** One level coarser, a quarter of the chunks. When you turn your head, you see something decent at once and the rest in a moment.

**Below the horizon, nothing is refined.** On a planet, the planet is in the way.

That's all. What hides behind a ridge is now as fine as what's in front of it. It costs memory, and in return the first look over a hill is the finished picture.

![Line chart with a logarithmic distance axis. Cell size on screen falls as you move away, then doubles at each level change. Coming closer it stays between 0.5 and 1 pixel, going away between 0.4 and 0.8.](./assets/saw.svg)

There's another small rule that comes from the half voxel. When the ground lies close to the boundary between two chunks stacked on top of each other, the coarse version of it may round into the upper one and the fine version into the lower one. If the two switch at different moments, there's a time when neither draws the ground. So all chunks over the same square of ground change together. If one's children aren't ready, all of them wait.

And as long as they wait, the old ones are drawn. Nothing is ever missing. It's coarser than you'd like for a moment, but it's there. We kept this from the old design, because it was the best thing in it.

What about the three queues with their proofs? We deleted them, and each plan now walks the whole tree. On a settled view of the ground that's 11,700 pieces and takes 1.6 ms, on a thread of its own, while the frame goes on without waiting. In the largest case we have, a flight over an Earth with everything generated, it's 90,000 pieces and 25 ms. Then the answer is a frame or two late, and it was computed for a place a little ahead of you anyway. All that machinery had been built to avoid a cost that we could simply pay.

## One budget

What if it doesn't fit? One pixel per cell on a mountainside at 4K is a lot of cells.

The old answer was four pools with a size each, and a policy for each pool when it filled up. The chunks that had been out of use longest went first. If that wasn't enough, new ones weren't made. So when memory got tight, whatever was asked for last was missing its detail, and that tends to be the ground right in front of you.

Now there's one setting, *Voxel Memory*, and one number, which we call the scale. The scale is multiplied into the rule. At 1, a cell may cover one pixel. At 1.3, it may cover 1.3 pixels, everywhere, for every planet in the scene.

In each plan we count how many chunks the rule would like at every possible scale. The counting is cheap, because we're walking the tree anyway: each piece says how large its cells are and how many chunks its children need, and we add that to one of 128 buckets, eight to a doubling. Then we read the buckets from the top until the memory is full, and that's the scale.

```mermaid
flowchart LR
  A["Walk the tree:<br/>how many pixels<br/>does each cell cover?"] --> B["Count the chunks<br/>wanted at each size"]
  B --> C{"Do they<br/>all fit?"}
  C -- yes --> D["Scale 1:<br/>one pixel a cell"]
  C -- no --> E["The smallest scale<br/>that fits"]
  D --> F["Ask for<br/>what's missing"]
  E --> F
```

The whole picture gets a little coarser instead of one part getting much coarser. If you're 20% over the budget, cells cover something like 1.1 pixels and you won't see it.

The scale goes up at once, because running out of memory isn't an option. It comes down slowly, by 2% a plan. If it came down at once, the new detail would fill the memory, the scale would go up, the detail would go away, and you'd have built an oscillator. The old planner had one of those already: ground at the edge of a hill that rays met in one frame and missed in the next. It had been patched with one more rule.

With the default budget of 2 GB you may never see it move. We flew over the example planet for 40 seconds, 40 m above the ground at 300 m/s, and the scale stayed at exactly 1 the whole time. What was short on that flight was time. At most moments some 11,000 chunks were waiting to be made, and up to a tenth of the ground was drawn coarser than the rule wanted.

## A chunk speaks for its children

One rule that looks at the size of cells on the screen sounds complete. There's a hole in it.

The rule says when to split a chunk into finer ones. But most of space has no chunk at all. High up there's only air, and deep down there's only rock, and we don't want to store either. So for each box of space we first ask if a surface could go through it. If not, it's marked as air or as rock, and it costs nothing.

Now, who's asked? The coarse box. And it answers with what *it* can see. It has cells of 6 m, say. A cave that's 4 m wide isn't in it. As far as this box knows, it's solid rock. It's marked as rock, and it's done, and nobody will ever split it, because there's nothing in it to split. You walk up to the entrance of the cave and there's a wall.

So a box may not answer for itself. It has to answer for everything that could be in it at any finer level. There are three cases where that's different:

- **Rounding.** The ground in a coarse box may round down into the box below. So the range of heights in which a surface might be is made wider, by two cells on each side. Sometimes a chunk is made for a box in which there turns out to be nothing. That's fine. It's thrown away, but the box is still split when you come closer.
- **Caves.** If a finer level has found a cave under a box, the box remembers. It's drawn as rock, and it's split like ground.
- **Things you've dug.** A shovelful is too small for most levels. Each brick of edits marks all the boxes above it, up to the largest.

You may ask how a finer level can find a cave if nobody has split the box yet. It works because all boxes over one square of ground are split together. The ground above the cave gets finer as you come closer, as it always does. When it does, the finer version looks at the whole column below it, finds the cave, and tells the box.

How does a box know the range of its heights before it has been made? From its parent. When a chunk is made, the graphics card writes down the lowest and highest ground in each quarter of it, separately, and that's the estimate for its four children. A single range for the whole chunk would be simpler, but in the mountains it would span the whole valley. Each child would think that it might contain anything between the river and the peak, and we'd make a tower of empty chunks.

## Making them in time

The planner says what it wants, and something has to make it. That happens on the graphics card, in the same frame that draws the picture, and it must not be noticed.

So it has a budget: 3 ms in a 60th of a second. We measure what a chunk costs on the card that you have, and stop when the next one wouldn't fit. If there's time left at the end of a frame, it may take up to three times that much.

And here's a mistake that's easy to make. Three milliseconds *per frame* sounds right until somebody has a screen with 165 Hz. Then a frame has 6 ms in total, and half of it goes into making ground. They'd get a slower picture *because* they had a faster screen. So the budget is now per time, and on such a screen a frame gets a bit more than a third of it. The ground arrives at the same speed for everybody.

What's made first? What you have dug, because you're looking at it. Then what the planner asked for, nearest first. All the chunks over one square of ground are made together, since they can only be shown together.

The most expensive part of a chunk is the shape of the land: the mountains, the rain, the slope. It's the same for all chunks that are stacked on one square. So it's computed once for a square and kept, for as long as somebody asks for it, and a second chunk there is much cheaper than the first.

## Throwing them away

Chunks that nobody needs any more stay for 300 frames, five seconds or less. If you look back over your shoulder, the ground is still there. If memory is short, it's 32 frames.

The memory itself starts small and doubles when it's full. Doubling means that everything is copied into a buffer of twice the size, on the card. The tricky part isn't the copy. A list on the card holds the free places, and the processor finds out how many are left by asking, and the answer arrives a few frames late. If it comes from before the doubling, it's wrong in a nasty way: it says that there are hardly any places left when you've just made thousands. So answers from before a doubling are ignored.

And then there's a question that sounds silly. When is the ground *finished*? Our tests need to know, because they take pictures. So does the editor, because it stops drawing when nothing happens. "Nothing left to make" isn't enough. The camera may have moved since the plan was made. The scale may still be creeping back. A fade may be running. Something you've dug may be on its way. It's finished when all of that is over, for exactly this camera. If you forget one of them, you get a test picture that's different from time to time, and you'll suspect everything else first.
## The fade we planned to delete

With the new rule in place, we had a theory. A cell is at most a pixel now. When a level changes, the ground moves by half a cell, so by half a pixel at most. The filter that smooths our edges mixes that much motion away in every frame, and nobody can see it. The fade costs memory, because two levels exist at the same time. It costs code. And we'd just been bitten by it. So, away with it.

We're glad we measured first. In a flight, the worst jump between two frames was:

![Bar chart. Without the fade 0.059 percent, with it 0.008 percent.](./assets/fade.svg)

Seven times larger without it. Half a pixel is little, but a chunk is many pixels, and they all change in the same direction in the same frame. A filter that hides noise doesn't hide something that marches in step.

So it stayed, with its clock, and with a test that says how long it must last.

## Why not let it slide?

If you've worked with terrain made of triangles, you'll have been waiting for this question. Why fade at all? When a triangle mesh changes its level of detail, you can *move* it. The points that will disappear slide slowly to where the coarse mesh would have them, and by the time you swap the meshes, they're the same. It's called geomorphing, and it's lovely. Nothing pops and nothing is drawn twice.

With blocks, nothing can slide. A block is there or it isn't. Between a staircase with steps of 20 cm and one with steps of 40 cm, there's no staircase that's halfway. You could move whole blocks up and down by a few centimetres, but then they'd no longer be in the grid, and everything in our renderer depends on the grid: how rays walk, how digging works, how shadows start.

You could also make the two staircases more alike in the first place. The coarse one could be chosen so that as few pixels as possible change, and not by rounding the height. It wouldn't help much. However you choose, a step of 40 cm can't follow two steps of 20.

There's a third way, and it's the one that films use: draw many samples for each pixel and average them. Then a coarse staircase and a fine one look the same from far enough away, since both blur into the same slope. With one sample per pixel and a filter that collects them over time, we get part of that. It works while things stand still, and a change of level is the moment when they don't. The filter has just learned the old picture. It needs some frames to learn the new one, and a fade is a way to give it those frames.

So the fade is what's left for blocks. It isn't a trick to hide a mistake. It's the only thing between two pictures that are both right.
## Smooth ground does it better

You can see from the first table that most of this trouble belongs to blocks. If the ground is drawn as a smooth surface, going from one level to the next moves it by 2 to 4 hundredths of a cell and not by half a cell.

We've added that. A planet has a setting, *Surface*, which is either Blocks or Smooth. It's the same grid, the same levels, the same caves and rivers, and the same edits. What changes is the meaning of a sample. In a block world, a cell is solid or empty. In a smooth world, each corner of a cell stores how far it is from the surface, with a sign: positive in the ground, negative in the air. The surface is where the blend between corners is zero.

:::compare
![A dug pit and a built ball on a green slope, all made of small square blocks.](./assets/blocks.jpg)
![The same pit and ball with round, continuous surfaces.](./assets/smooth.jpg)
:::

A distance rounds much better than a yes or no. Yes or no has two values, so the error is half a cell. A distance in steps of a 32nd of a cell is off by a 64th at most, and then the error that's left is that a coarse grid can't follow a small bump.

Because it's so much calmer, a smooth world gets by with cells of two pixels where a block world needs one. It has no edges to show. That's a quarter of the cells for a picture that moves less.

It isn't cheaper to draw, though. In a block world, a ray that reaches a solid cell is done. In a smooth world, it has to solve for the point where the blend between eight corners crosses zero, and that's a cubic equation along the ray. If it misses, it goes on to the next cell.

| Whole frame, RTX 3060, 1920 × 1080 | Blocks | Smooth |
|---|---|---|
| Standing on the default planet | 27.3 ms | 29.2 ms |
| On a mountain slope | 39.6 ms | 43.3 ms |

It also shows every mistake. In a block world, if two neighbouring columns differ by a centimetre too much, that gets rounded away and nobody will ever know. On a smooth surface it's a dent with a shadow in it. We had to go back through the terrain function and give several numbers more bits, because a share kept in eight bits, multiplied by a few hundred metres of mountain, makes a staircase of its own. There's a test now that walks along the ground and looks for steps.

## What we got

About 3,400 lines of rules became about 1,300.

| RTX 3060, 1920 × 1080 | Old | New |
|---|---|---|
| Earth, standing on the ground, whole frame | 32.2 ms | 27.2 ms |
| Moon, standing on the ground | 25.1 ms | 24.1 ms |
| Moon, on a slope | 34.3 ms | 33.3 ms |
| Earth, flying at 300 m/s, median frame | 35.6 ms | 36.2 ms |
| The same flight, median of the worst error on screen | 11.4 px | 5.4 px |

Please don't read the first row as a victory of the new rule. This table compares the old terrain with several changes at once, and they include [the new grid](/2026-12-24-cracks-in-our-planet) and [the new way to keep edits](/2026-12-24-100000-holes). Other work on the renderer went in between, too. The last two rows are the ones that belong to this post. For the same time per frame, the coarsest thing on the screen in a fast flight is half as coarse.

In the middle of a flight at 300 m/s you still see cells of five pixels somewhere. The generator can't make chunks as fast as the rule wants them, and then the parents stay on screen longer. Going slower helps.

And there's the bill. The new terrain uses 0.3 to 0.9 GB more video memory when you stand still. Part of that is honest: the old one let cells cover two pixels, and even so it left between 9 and 14% of the ground coarser than it had been told to. If you don't do the work, you do save memory. But if you have a card with 8 GB and a game that wants textures as well, you'd notice. The limit is 2 GB by default and you can lower it, and then the scale does its thing.

## Would you have found it?

We've thought about why the fade bug lived so long. There were tests for fades. They checked that every pixel shows exactly one level at each moment, with hundreds of random switches, and they all passed, because that was true. A fade that ends early is a perfectly valid fade. We had never written down that it should *last*.

It's also hard to see. If something is broken in one place, you go and look. If it's a bit wrong everywhere and all the time, you get used to it. You think that's what terrain looks like.

What found it in the end was a review in which we read the whole terrain plugin from the first file to the last, without a particular bug in mind, and wrote down each thing that surprised us. There were seven, and this was one of them.

## How others do it

Choosing detail by pixels is what Nanite made popular for triangles, and it's the right idea for cells as well. The older way, with rings of fixed size around the camera, is simpler and still very common in terrain, and it works well when everybody has the same field of view and the same screen.

Distant Horizons, the mod that gives Minecraft its far landscape, crossfades between levels with a dither just as we do. Aokana, a paper from 2025 about voxel worlds drawn on the graphics card, also keeps chunks at several levels and streams them in as you move. No Man's Sky and Astroneer turn their voxels into triangles, and then each border between two levels has to be stitched. We don't have to do that, for reasons that are in the post about the grid.

## What is not done

- **Blocks still jump.** The fade hides half a cell of movement. It doesn't remove it. If you look for it on a clean slope in low sun, you'll find it.
- The table of jumps in a descent is from before the new rule. We have the number for a flight with the new rule and not for a descent, so we can't show you the whole way from start to end in one table.
- Very fast flights show cells of several pixels. Looking further ahead would help and would cost memory.
- The slowest frames of that 300 m/s flight can't be trusted. Other programs were being compiled on the same computer. So we've left them out.
- The scale is the same for all planets in a scene. A small moon far away gives up as much detail as the ground you stand on.
- Something you dig is drawn coarser with distance by a vote: a large cell is empty if most of it is. A shaft four metres wide is gone when cells are 6.4 m.
- In a smooth world, the border between two materials is still ragged where the cells are large.

*Next, part 4 of 6: [Every meadow had contour lines on it](/2026-12-24-every-meadow-had-contour-lines)*
