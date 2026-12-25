---
title: "Voxel terrain, part 5 of 6: 100,000 holes in the ground fit in 5.6 MB"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "voxels", "destruction", "terrain", "physics", "save-games", "signed-distance", "pulsar"]
description: "A level in which you had dug a lot took minutes to load, and changing one setting of the terrain threw all your digging away. A dug world is now the untouched world plus one list of digs, and the picture, the physics and the save file all read that list. It loads in seconds. The list stays in memory for ever, though, and small holes still vanish when you look at them from far away."
thumbnail: ./assets/thumb.jpg
---

*This is part 5 of 6 about the voxel terrain in Pulsar:*

1. [The grid and the rays](/2026-12-24-cracks-in-our-planet)
2. [Rain, rivers and caves](/2026-12-24-mountains-with-no-rivers)
3. [Levels of detail](/2026-12-24-half-a-voxel)
4. [Stripes in the meadows](/2026-12-24-every-meadow-had-contour-lines)
5. **This post:** digging
6. [What it all costs in a frame](/2026-12-24-terrain-in-a-frame)

You could dig in our terrain from early on, and it was fun. You could carve a tunnel through a mountain, blow a crater into a field and build a tower on what was left. Then you saved the level, opened it again, and waited.

We tried it with 100,000 digs. The level took more than 40 seconds to load, and in some cases several minutes. And there was something worse. If you went to the terrain's settings afterwards, and made the mountains a bit higher, or picked another seed to see what it looks like, your tunnels were gone. All of them. There was a line about it in the log.

Both had the same cause. We had never decided what a hole *is*.

## Four copies of a hole

When we looked for everything in the engine that knew about a dig, we found this:

- The **list of brush strokes** in the level file, as text. A stroke says "a ball of radius 1.5 m, here, removed".
- A **snapshot** of what the strokes had done to the blocks, so that they wouldn't have to be replayed when the level loads.
- **Records** that the graphics card used to rebuild a chunk that had been changed.
- The **changed chunks** themselves, kept in the memory of the graphics card, because it was faster to copy one back than to make it again.

Each one had been added to make something faster. Each had its own format, its own way to be wrong, and its own idea of when it was out of date. The snapshot held for one version of the terrain, so it carried a fingerprint of all of its settings. If the fingerprint didn't match, it was thrown away. That's a safe thing to do with a cache. But over time the snapshot had stopped being a cache. It was the only complete copy.

So we picked one and deleted the rest. The one we kept is the list.

A dug world is the untouched world, plus a list of what people did to it, in order. The untouched world costs nothing to store, because [it's a function](/2026-12-24-mountains-with-no-rivers). The list is what they changed. Everything else is made from these two, whenever somebody needs it, and may be forgotten at any time.

That's how Dreams on the PlayStation keeps its sculptures, as a list of brushes, and it's the opposite of Minecraft, which stores every chunk that you've been to. Neither is wrong. A list grows with what you do, and chunks grow with where you go. On a planet you go to a lot of places.

## 56 bytes

One entry looks like this:

| Bytes | What |
|---|---|
| 8 | kind, shape (ball or box), operation (remove, add, paint), material |
| 24 | the centre, in metres from the middle of the planet, three 64-bit numbers |
| 8 | radius |
| 8 | height, for a flat box |
| 4 | its place in the list |
| 4 | a checksum of the rest |

100,000 of them take 5.6 MB. They used to be text in the level file. Now they're in a file of their own beside the level, and that file is only ever added to. A save writes the digs since the last save and nothing else. If you dig for an hour and save every minute, each save costs a minute's digging.

What about undo, if the file only grows? An undo is an entry too, in a way. Each record carries its place in the list. If the list has 500 entries and the next record in the file says "I'm number 480", then the last twenty have been undone and this one follows number 479. So the file contains every state that the ground was ever in, one after the other. You can rewind it.

![Ten records in a row. The fourth to sixth are dashed because they were undone. The seventh says it is number 4, so the list goes back to there.](./assets/journal.svg)

This turned out to matter for a boring reason. There are two files now, the level and its edits, and something can happen between writing one and writing the other. The power goes out, or somebody restores yesterday's level from version control and forgets the other file. So the level doesn't only say "my edits are in that file". It says how many there were and gives a hash of them. An older level finds the exact list it was saved with inside a newer file, and it's as if the later digs had never happened.

And if the computer dies in the middle of a write, there's half a record at the end of the file. Its checksum doesn't match, so it's skipped, and the next save goes on after it.

We also changed what the list belongs to. It used to belong to the terrain with all its settings. Now it belongs to the *grid*: the form of the world, its radius and the size of a block. Those are what give a dig its place. The seed, the height of the mountains and the climate don't. If you make the mountains higher, your tunnel is still there, at the same spot, maybe deeper in the rock or hanging in the air. That may look silly. But it's your tunnel, and you can change the setting back.

If you change the radius, the old list is put aside, under a name that says which grid it's for. Go back to the old radius and it returns.

With 100,000 digs, our test level now loads in 2.2 seconds where it took more than 40, and saves in 0.13. The edits take about an eighth of the memory that they did. That's on a cloud machine, without a graphics card.

The change added 2,108 lines and removed 3,780. That's the part we're most pleased with.

## The list isn't enough

Of course you can't draw from a list. To know if one block is solid, you'd have to go through 100,000 balls and ask each of them.

Every ray, every footstep and every chunk needs that answer. So the list is digested in two ways.

**The latest 64 strokes stay as they are.** They're what you're doing right now. A new one costs almost nothing to add, the graphics card gets it as it is, and an undo takes it away again.

**The older ones are baked.** Sixteen at a time, they're worked into small bricks of 8 × 8 × 8 blocks. For each block, a brick says what all those strokes did to it.

It isn't obvious that this is possible without knowing the ground. A dig removes, a fill adds, and the order matters. If you dig, then fill, then dig in the same spot, do you have to remember all three? No, and the reason is nice. Whatever you do to a block, the result is one of four things: it's unchanged, it's air, it's solid with some material, or it has been painted. If you do something else afterwards, it's still one of those four. So one entry per block is enough for any history.

For smooth ground, where a sample holds a distance and not a yes or no, there's a version of the same idea that we like even more. Digging a ball takes the smaller of two distances. Building takes the larger. If you write a hundred of those down one after the other, you get something like this:

```
max(3, min(-2, max(5, min(1, min(4, x)))))
```

`x` is the untouched ground. However long the chain is, it always collapses to one line: `x`, but not less than *this* and not more than *that*. Two numbers. A lifetime of digging at one point is a lower limit and an upper limit on how solid it is.

```rust
pub fn apply(self, distance: i32, material: u32) -> (i32, u32) {
    let [least, most] = self.bounds();
    let distance = distance.max(least).min(most);
    let material = self.material().unwrap_or(material);
    (distance, if distance > 0 { material } else { 0 })
}
```

That means a baked brick doesn't contain any terrain. It contains what to do to terrain. So when you change the seed, the bricks stay valid as well. We used to throw those away together with the rest, and there was never a reason to.

How long should a stroke stay in the first group? We had that wrong at first. More recent strokes seemed better, because they're exact. But a stroke that hasn't been baked is a single ball, and a ball that is smaller than a cell doesn't show in that cell. So if you dug away a hill with a few hundred small strokes and then flew up, the hill was still there, and came back into its hole as you rose. Baked strokes don't have that problem, for a reason that we get to in a moment. So the first group is short now: 64, and out.

Very large strokes aren't baked. A ball with a radius of 20 m would touch some 65,000 bricks to say the same thing in each. Past a radius of 32 blocks a brush stays a brush, with an index to find it. It's baked only for the coarser levels, where the cells are larger and there are few of them.

How long does the digesting take? We ran it again for this post, with 1,000 long strokes of 100 balls each, spread over four by four kilometres. That's a hard case. The balls are up to 2.25 m in radius, and they touch 1.35 million bricks.

![Log-log line chart. 1,000 digs take 0.3 s, 3,000 take 0.32, 10,000 take 1.06, 30,000 take 3.2 and 100,000 take 12.3 seconds.](./assets/bake.svg)

Twelve seconds, and above we said 2.2. Those are different digs on different machines. Time follows how much ground you've touched, more or less in a straight line, and hardly how many entries there are. With long wide strokes like these you wait longer than with small separate holes, and we should do something about it. The bricks could be saved as a cache. A real one this time, which you may delete.

## Taking it back

Undo sounds easy. The last stroke is at the end of the list. Take it off, and you're done.

For the latest 64 that's right. They're still strokes, and one can be removed. But once a stroke has been worked into the bricks, it's gone as a thing of its own. Our two numbers per block don't say which stroke set them. That's what made them small.

The slow answer is to start again from the untouched world and apply everything but the last one. With 100,000 of them you'd wait for seconds, for each press of Ctrl+Z.

What we do is keep the old bricks. The store of bricks is split into parts, and when a part changes, the changed one is a copy and the old one stays as it was. For the last 128 batches of 16, we hold on to the parts that were replaced. An undo puts them back. So about 2,000 strokes can be taken back at once, and anything further than that builds the world again.

The same copies pay for something else. The world is built on a thread of its own, and while that happens, the renderer, the physics and your camera still read the previous one. Nobody waits for a lock, and nobody sees half a dig. When the new world is ready, they switch to it. That would be a silly way to do it if each dig copied the whole world. It copies the few bricks that changed and shares all the others with the old one.

There's one more case, and you meet it when two people edit together or when you load a level. The list that we *should* have and the list that we *do* have agree up to some point and then go different ways. The code doesn't care why. It finds the place where they part, undoes back to there, and goes on along the other one. Undo, redo, somebody else's dig that arrived before yours, all of them are this one case.

## What a hole looks like from far away

The ground is drawn at many levels of detail. What does a 1.5 m hole do in cells of 6 m?

For the terrain itself, we take one sample in the middle of the large cell. For holes this goes wrong. Imagine that a thousand people have dug away a hill, one shovel at a time. Each shovelful is smaller than a cell of a coarse level, so each one is ignored there. From far away the hill would still stand, and it would vanish when you come near.

So each coarser brick is made from the finer one below it, by asking what happened to the majority of its eight parts. If most of them were dug away, the big one is dug away.

:::gallery
![A cut through a hill with a rounded pit made of many small bites, with leftover bits inside, and a straight shaft at the side.](./assets/cut-0.png)
![The same cut in cells of 80 cm. The pit and the shaft are there, made of larger steps.](./assets/cut-3.png)
![In cells of 3.2 m. The pit is a few large steps and the shaft is broken into a piece.](./assets/cut-5.png)
![In cells of 6.4 m. The pit is one flat box and the shaft is gone.](./assets/cut-6.png)
:::

*A cut through a hill, 80 m wide, computed with the engine's code. Somebody has dug a pit with 6,000 small balls, and a shaft 4 m wide next to it. Light is what was ground before. The cells are 10 cm, 80 cm, 3.2 m and 6.4 m.*

The pit survives at every distance. It gets rougher and it doesn't go away, and that's what we wanted. You can also see what a majority does to thin things. The shaft is 4 m wide. In cells of 3.2 m it happens to win the vote in some places and not in others, and in cells of 6.4 m it's gone. By then a cell is at most a pixel or two on your screen. Still, if you dig a long narrow trench and fly up, it'll fall apart into dashes before it disappears. We've written about what [majority votes do to rare things](/2026-12-24-every-meadow-had-contour-lines) in another post. Here we've kept one, because the other way, picking one part at random, would scatter single holes over solid ground.

## A hole ten kilometres wide

What's the largest hole you can dig? We didn't want to have a limit, because somebody will find it.

A ball is a simple thing. A block is in it if its distance to the centre is less than the radius. On a computer, that sentence has a problem in it. If the ball has a radius of 10 km and a block is 10 cm, you compare two numbers around ten million, squared, and you need to be right in the last digit. The usual numbers on a graphics card have about seven digits. At the wall of the hole, whether a block is in or out would be more or less random, and it would be random in a different way on the processor. So your character would stand on blocks that you don't see.

You could compute everything in whole numbers with 64 bits. That's exact. A graphics card doesn't have those, so each multiplication becomes several, and you'd pay for that at each block.

So we do both. For each column of blocks, we first compute with ordinary numbers where the ball starts and ends, together with a limit on how wrong that can be. Nearly all blocks are far enough from both ends that it doesn't matter. For the few that aren't, we do the slow, exact sum. It costs almost nothing, since there are only ever a handful, and the answer is always right.

There's a test for it. It digs a ball 10 km in radius into a planet, stands on its floor, looks across, and compares each pixel with the processor's answer.

A crater of 1.5 km found a different bug. If you looked at its floor from the middle, some blocks far away were wrong: you saw the side of a block further back in place of the one in front. Before the rays walk, each pixel looks up which chunk it enters first, and the graphics card decides that by depth. Depth has few digits for things far away. With the camera very close to the ground, chunks up to 70 m behind each other had exactly the same depth, 1.5 km away. Which of them won was luck. If the one behind won, the ray started there and never looked at the one in front. The cure is an old trick: store the depth the other way round, with 1 near the camera and 0 at infinity. Floating point numbers are finest near zero, and that's then where the far things are. Now two chunks 100 m apart can still be told apart at 10 km.

Both of these were there before anybody had dug a hole that large. Digging is just a good way to find out what a renderer takes for granted. A generated landscape is polite. It has slopes, it has valleys, and it's mostly seen from above. Somebody with a shovel makes vertical walls, thin floors, rooms under mountains and pits with nothing in them for a kilometre.
## The frame after

You click, and a hole should be there. Not in a moment. In that frame.

The chunk around it has to be made again, and that takes the graphics card a little while, longer if the hole is large. There's a queue with other chunks in it. So there's a rule that small digs near you may jump the queue, even past the budget that each frame has for making chunks. And for everything that can't make it in time there's a second rule: the old chunk stays on the screen until the new one is ready.

It sounds too obvious to write down. Here's what we did before. When a large stroke touched many chunks at once, they were all marked as invalid, and an invalid chunk can't be drawn. The renderer then did the sensible thing for a chunk that isn't there: it drew the parent, which is coarser. If that one had been touched as well, it drew *its* parent. So you made a big crater, and for some seconds the land around you was made of flat polygons, hundreds of metres across.

An edited chunk isn't missing. It's old. For a few frames, an old picture of the ground is much better than a coarse one.

The rule has some awkward corners. If you dig into solid rock, the new hole reaches chunks that were never made, because there was nothing in them to see. Those are drawn as what they were, which is rock, until they have a surface. And if you build a mound, its inside becomes rock where there was air, and rock needs no chunk, so it could be drawn at once. But the surface around it isn't ready yet. You'd see bare rock with straight sides, and then the mound around it. So new rock waits for its skin.

Here are the frames, one 30 m ball taken out of a meadow on an RTX 3060:

:::gallery
![The last frame before the blast](./assets/blast-before.jpg)
![One frame later. The pit is there, and the grass still stands in the air over it](./assets/blast-1.jpg)
![Five frames later. The grass has gone, and light reaches the bottom](./assets/blast-5.jpg)
![A second later. The shade in the pit has settled](./assets/blast-60.jpg)
:::


Nowhere in them is the ground coarse, or missing. There is one thing we hadn't noticed before we took these pictures. The grass is planted by another part of the engine, which hears about the hole a moment later. So for a frame or more there's a round piece of meadow hanging over nothing.

## Counting the dirt

When you dig in a game, the game wants to know what you got. Ten stone, forty soil. So for each dig we count the blocks it changed and what they were made of.

This is the kind of code that nobody looks at, because it's a loop over a few blocks. We measured it.

![Bar chart on a log scale in microseconds. Adding the dig takes 8 to 14 microseconds at each size. Counting takes 2,670 for a radius of 0.5 m, 26,950 for 1.5 m, 12,550 for 5 m and 18,650 for 20 m.](./assets/yield.svg)

To dig a hole of 1.5 m takes 14 µs. To count it takes 27 ms, about two thousand times longer. That's one and a half frames, for a number that nobody may ever read. Counting is expensive because it has to know what every block *was*, and that means asking the terrain function about its material, with its slope and its climate and its caves.

Large digs are no slower than small ones. They're counted at a coarser level. A ball of 20 m is measured in cells of 1.6 m, and each stands for 4,096 blocks. You get 17.9 million blocks, and it's an estimate. For a crater nobody minds.

For the 1.5 m hole we could do the same, but there somebody might mind. If your game says a stone wall costs ten stones, you want ten and not nine. So this work is done on another thread, after the hole is there, and the game hears about it a moment later. Your shovel doesn't wait for the accountant.

## Smooth ground, one cell at a time

A world can have [a smooth surface](/2026-12-24-half-a-voxel) in place of blocks. The list of digs is the same. What changes is what a cell looks like when a ray gets to it.

:::compare
![A dug pit and a built ball on a green slope, all made of small square blocks.](./assets/blocks.jpg)
![The same pit and ball with round, continuous surfaces.](./assets/smooth.jpg)
:::

*The same two strokes, one that removes and one that adds, in a block world and in a smooth one.*

In a smooth world, every corner of a cell keeps its distance to the surface. Inside the cell you blend between the eight corners, and where the blend is zero, there's the ground.

![A square cell with a distance at each corner. Two lower corners are positive, two upper ones negative. A curve runs through the cell where the blended distance is zero, and a ray ends on it.](./assets/cell.svg)

Each distance fits into one byte with room to spare: seven bits for the distance, in steps of a 32nd of a cell, and one bit that says which of two materials it is. A group of 4 × 4 × 4 cells has 5 × 5 × 5 corners, and with those packed together it takes 32 words. That's twice what a block world needs for the materials of its blocks. On the other hand, a smooth world can do with cells of two pixels where a block world wants one, so it has fewer of them. It uses the same tree, and skips empty space in the same way.

The usual way to draw something like this is to turn it into triangles. Astroneer and No Man's Sky do. Then each change needs a new mesh, each level of detail needs its own, and wherever two levels meet, someone has to sew them together. We don't make triangles for drawing. The ray walks through the cells as it always has, and when it gets to one with a surface in it, it solves an equation. Along a straight line, the blend of eight corners is a polynomial of degree three. We find where it turns, split the line there, and look for the first piece on which it crosses zero.

[A paper from NVIDIA's researchers](https://jcgt.org/published/0011/03/06/) in 2022 compares ways to do this, and if you want to build it yourself, that's the one to read first.

There was one more thing to get right, and it has to do with light. To light a surface you need to know which way it faces. In a grid of distances that's simple: see how the distance changes to the right, to the front and upwards. But this only works if right, front and upwards are at right angles, and on our planet they aren't. Near a corner of the cube that the planet is made from, the cells lean. We'd taken them for square there. The wall of a freshly dug hole faced 17 degrees in the wrong direction on average, and 31 degrees at worst. There's a test now that digs a ball and asks each point of its wall whether it faces the middle. It's 5 degrees off on average today.

What does it cost? 29.2 ms for a frame in place of 27.3 on the ground, and 43.3 in place of 39.6 on a mountain slope, on an RTX 3060. So it's between 7 and 9%, for a whole frame. To be fair to blocks, the smooth world had the larger cells here.

## Eleven failures that only a real card found

We write most of this without a graphics card. A program called lavapipe pretends to be one, on the processor. It's slow, and it's patient with us.

Then we ran our 63 tests of the drawn ground on an RTX 3060, and eleven failed.

**Nine of them failed only in company.** Each one passed when it ran alone. In the full run, the ground never finished loading. One test in the middle compares the terrain on the processor with the terrain on the graphics card, bit by bit, and on our cloud machine that takes 22 minutes. It used all the shared worker threads for it, and the ground is made on those threads. The tests next to it stood in a world without terrain, waiting for it, until they ran out of time. In a game this would have been any other long job, like importing a big model while you play. Making the ground has threads of its own now.

**One was three to five centimetres.** In a smooth world, some rays went too deep. The search for the surface keeps two points: one that's still in the air and one that's already in the ground. Each step makes a guess in between and replaces one of the two. At the end, we returned the one in the ground.

```wgsl
s = mix(from_s, to_s, clamp(from_f / (from_f - to_f), 0.0, 1.0));
```

On the software card, both points close in. On the real one, the guess sometimes came out equal to the point it already had. A real card may round differently, for example when it does a multiplication and an addition in one step. If the guess is the same as the air side, the air side never moves, and the ground side stays where it started. And that's the one we returned. Now the best guess is returned, and not the end of an interval. Of 8,046 pixels, 42 were wrong before. Now it's 3, on the software card, and that's within the limit we'd set.

**One was a test that had moved.** It checks shadows under trees. Since then we'd replaced all the mountains, and the test was standing in a denser wood than before.

There was a twelfth, in the grass. Of 89,157 blades, 78 had moved when we made the same ground twice. By a tenth of a millimetre, or less. The height of a blade is packed into 16 bits, and the last digit of a position fell on the other side of a rounding step. The test now allows one such step.

## Standing on it

You can see the hole. Can you fall into it?

Our physics engine wants triangles, or boxes, or other simple shapes. The terrain has none of them. For a whole planet we couldn't make them either. But there are only so many things that can fall: your character, some crates, a car.

So physics asks. It goes to each body that's moving and says: what solid things are near here? The terrain answers with triangles for one brick of 16 × 16 × 16 blocks, made on the spot from the same data that everything else uses. In a block world, they're the faces between solid and air, with neighbours merged into large rectangles. In a smooth world, there's one point in each cell that the surface crosses, and the points are joined. The method is called surface nets. It cuts the corner of a curve a little, so your feet are off by up to 2 cm from what you see.

Why triangles for blocks, when a box is so much simpler? Because our planet is round and its cells aren't quite square. Near the corners of the grid they lean by up to 30 degrees. If you put straight boxes there, you get gaps between them, and small things fall through.

```mermaid
flowchart LR
  L["List of digs"] --> P["Any block:<br/>terrain + digs"]
  F["Terrain function"] --> P
  P --> D["Chunks to draw"]
  P --> S["Triangles near<br/>moving things"]
  P --> N["Ground for<br/>finding a path"]
  P --> G["Counts for<br/>the game"]
  L --> V["The save file"]
  L --> M["Other players"]
```

Two rules keep this safe. When you dig, the bricks around the hole answer "wait" for a few milliseconds, and until then the old ground holds. And nothing may move into a place whose ground hasn't been read yet. A body that would do that stops for a moment and waits. It's better to hang in the air for one frame than to fall through the world, and everybody who has written a game with streaming terrain knows which bug we mean.

The test for it is a good one. We take a world with 100,000 edits, drop 64 boxes on it, and see that they all come to rest. A box and a character stand on block ground and on smooth ground, and the character walks 15 m across the borders between bricks. Then we dig the ground away under a sleeping box. It has to wake up and fall.

Characters that find their own way ask a different question. They want to know where one could stand, over a large area, and whether there's room for a head. That's answered per column, straight from the terrain and the list. In a small test world, a character found its way around a fresh hole 84 ms after it was dug.

## Asking the ground

All of this made a lot of code ask "what's at this point?". That question had been slow for a while, and nobody had noticed, because nobody had asked it often.

| Default planet with trees and rocks, on a desktop with 32 threads | Before | After |
|---|---|---|
| The 684 blocks around a player | 5.5 to 5.6 ms | 0.19 to 0.25 ms |
| One block | 7.3 to 8.6 µs | 0.3 to 0.4 µs |
| A ray of 30 m, down and ahead | 0.22 to 0.25 ms | 7 to 9 µs |
| The height of the ground | 0.46 to 0.54 ms | 0.03 to 0.04 ms |
| A level ray of 100 m through a forest | 20.0 to 20.5 ms | 9.6 to 10.0 ms |

Twenty-five times faster for a player, and the reason is a bit embarrassing. Far trees are drawn as a sort of cover over the ground, and to know its colour you need the material of the ground below. For blocks at the finest level there is no such cover. The code found that out *after* it had computed the material. Each block of air around your player evaluated the slope and climate of a mountain and then threw the answer away.

The forest is still slow. Each new column of ground costs 5 to 8 µs to compute, and a level ray of 100 m crosses a lot of them.

## Playing together

A list of small records is also what you want to send to somebody else. When two people edit the same world, a dig is one small record. Each machine puts it into its own list and works out the hole for itself. Since the terrain function gives the same bits everywhere, they get the same hole. Nobody ever sends a chunk.

The order matters, because "dig, then fill" isn't "fill, then dig". So one machine decides the order, and an undo names the record that it takes out.

## How others do it

None of the parts are new, so here's who to look at.

**Minecraft** stores chunks, and so does Teardown for its objects. What you've changed is the data, and there's no list. It's simple, it can't disagree with itself, and it never gets slower however often you dig in the same spot. It costs space for each place you've been to, and it ties the save file to the generator: change the terrain, and there's a cliff where old chunks meet new ones.

**Dreams** keeps a list of brushes for each sculpture and works out the surface from it. It shows how far a list can go. Its brushes also blend softly into each other, which ours don't.

**Astroneer** and **Unreal's voxel plugins** make a mesh for each chunk, for the picture and for collisions. A mesh is easy to give to a physics engine, and it's quick to draw. It has to be made again for each dig, at each level of detail.

**Voxel Tools for Godot** can keep only the chunks that somebody has edited and ask the generator for the rest. That's a good middle way, and it's close to what our baked bricks are. The difference is that its chunks contain the finished ground and our bricks contain only what was done to it. That's why ours survive a change of the generator.

What we have is somewhere between Dreams and Voxel Tools. It suits a world that is very large, that comes out of a function, and whose settings somebody still wants to play with. For a world that you make once and never regenerate, storing the chunks would be less work.
## What is not done

- **The list is in memory for ever.** Every dig that anybody ever made is in there, even if ten later ones have covered it completely. 100,000 are fine. A server that runs for a year would have more. We could drop those that no longer change anything, and we haven't.
- Long wide strokes take seconds to digest when a level loads, as in the chart. Saved bricks would fix it.
- Narrow trenches break into dashes from far away.
- A ray from the physics engine hits the terrain only near something that moves, since that's where there are triangles. If you want to know what a bullet hits a kilometre away, ask the terrain and not the physics.
- Things that you cut loose stay in the air. If you saw through a pillar, its top hangs there.
- In a smooth world, where two materials meet, the border is ragged. One bit per corner isn't much.
- The numbers in this post come from three machines, and most of them say which. The load time hasn't been measured on a gaming PC, where it should be shorter.

*Next, part 6 of 6: [Terrain was 5 ms of a 48 ms frame](/2026-12-24-terrain-in-a-frame)*
