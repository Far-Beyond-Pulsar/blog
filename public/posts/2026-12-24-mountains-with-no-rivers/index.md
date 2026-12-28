---
title: "Voxel terrain, part 2 of 6: Our hills had 5.3 dead-end pits per square kilometre and no rivers"
date: "2026-12-20"
author: ["Tuafo"]
tags: ["rust", "terrain", "erosion", "procedural-generation", "voxels", "climate", "caves", "planets", "pulsar"]
description: "We made mountains by adding noise to noise, and water had nowhere to go on them. Now each tile of the planet is worn by twenty steps of rain, in a window of its own, and comes out the same whatever its neighbours are doing. It finds real valleys and real rivers. It also leaves closed basins a few kilometres wide that we did not put there, and it knows nothing about lakes."
thumbnail: ./assets/thumb.jpg
---

*This is part 2 of 6 about the voxel terrain in Pulsar:*

1. [The grid and the rays](/2026-12-24-cracks-in-our-planet)
2. **This post:** rain, rivers and caves
3. [Levels of detail](/2026-12-24-half-a-voxel)
4. [Stripes in the meadows](/2026-12-24-every-meadow-had-contour-lines)
5. [Digging](/2026-12-24-100000-holes)
6. [What it all costs in a frame](/2026-12-24-terrain-in-a-frame)

Here is a 32 km square of our default planet, from straight above, as we used to make it. Next to it is the same square as it is made now.

:::compare
![A shaded map of rounded brown and white highlands with scattered orange patches of all sizes and faint, short blue lines.](./assets/mount-noise.jpg)
![The same area, now cut by thousands of branching valleys. Blue streams join into rivers that leave the picture, and two orange patches remain.](./assets/mount-worn.jpg)
:::

Both have the same mountains in the same places. Brown is higher than green, white is highest, and blue is where water gathers. Orange is ground that would be under water, because it is lower than everything around it and rain that falls there can't get out.

On the left, the mountains look like something you could sleep on. They are big soft lumps with smaller soft lumps on them. A drop of rain that lands on the slope runs down for a few hundred metres and stops in a hole. There are holes everywhere. The blue lines are short because no water travels far enough to become a river.

On the right the water leaves. Gullies run into valleys, and those run into bigger valleys. You could stand anywhere in that picture and know which way to walk to reach the sea, except inside the two orange patches, and we will come back to those.

This post is about how to get from the left picture to the right one, on a planet the size of Earth, when you can only afford to compute the few kilometres the player is looking at.

## What noise can't know

Procedural terrain usually starts with noise. You take a smooth random function, give it a wavelength of a few hundred kilometres, and call that continents. You add another with half the wavelength and half the height, and another, and you go on until the bumps are as small as your shoes. Each layer can be clever. Ours had ridges that stay sharp, warps that bend the ranges, masks that keep mountains off the plains, and an erosion trick that carves fine gullies along the slope. We had about fifty of those octaves and we liked them.

The good thing about noise is that every point stands alone. You can ask for the height at one place on the planet, and the answer needs nothing but the coordinates and the seed. That is why everybody uses it for big worlds. There is no map to store and no order to respect.

It is also the problem. A river is a fact about a whole region. Whether there's water at your feet depends on every hill upstream, for hundreds of kilometres. A function that only looks at one point can't know about them, so it can't put a river there, and it can't put a valley there for the river to run in. No number of octaves will fix that.

We wanted to see how bad it was, so before we changed the engine we wrote a prototype that takes 32 km squares of our real height function and lets water run on them. It measures three things. A *closed pit* is a sample that is lower than all eight of its neighbours. The other two are about how steep the ground is.

| 32 km squares, prototype on the CPU | Hills, noise | Hills, worn | Mountains, noise | Mountains, worn |
|---|---|---|---|---|
| Closed pits per km² | 5.3 | 0 | 3.2 | 0 |
| Median slope | 7° | 11° | 16° | 21° |
| The steepest tenth starts at | 15° | 39° | 28° | 39° |

More than five dead ends per square kilometre. If you walk for a kilometre along the hills, you pass several places where a puddle would sit for ever. Real hills have almost none, because water fills a hole with mud or cuts a way out of it, and it has had a long time to do so.

The slopes tell the other half. In the noise, half of the mountains are flatter than 16°, and only a tenth is steeper than 28°. These are mountains in the sense that they are high. The worn ones have a tenth of their ground steeper than 39°, which is close to where loose rock stops staying put. That is what makes them read as mountains when you look up at them.

![The prototype that made us change it. Left: the height function as it was. Right: the same large shape, worn by rain. Below each view is its 32 km square from above.](./assets/prototype.jpg)

The zeros in that table are a bit unfair, by the way. The prototype fills its pits as part of the job, so of course there are none. We'll give you the numbers from the real engine further down, and they aren't zero.

## Rain as a rule

The idea of wearing ground down with simulated rain is old, and the maths we use comes from people who study real landscapes. It is called the stream power law. It says that a stream cuts into rock faster when it carries more water and when it runs down a steeper slope. The effect of the water is usually taken as its square root. So a river with a hundred times the water cuts ten times as fast.

That single rule gives you a landscape, if you let the rock rise at the same time. Where little water runs, the ground goes up until it's steep enough that a trickle can keep pace. Where a lot of water runs, the ground hardly has to slope at all. So valleys are low and flat, ridges are high and steep, and rivers get gentler as they get bigger. Nobody has to draw any of it.

Our version runs on a grid. Twenty times in a row, it does this:

1. Every cell finds the neighbour it drains to. That is the one with the steepest way down, out of eight.
2. It gathers its own rain and whatever its neighbours passed on to it.
3. The rock rises a bit, and the stream cuts it back.
4. Ground steeper than the rock can hold falls down to the slope it can hold, and soil creeps a little.
5. A cell that is lower than all its neighbours is filled up to its rim.

Here is the heart of step 3, from the engine:

```rust
let running = largest(a[i] - head[i], 0.0);
let f = wear * running.sqrt() / run[i];
// The higher, the slower: no ground passes the top.
let share = h[i] * inverse;
let slower = largest(1.0 - share * share, 0.0);
let up = rise[i] * slower * (1.0 - 0.97 * floor[i]);
let v = (h[i] + up * RATE + f * below) / (1.0 + f);
```

`a` is the water that comes through the cell. `run` is the distance to the cell it drains to, and `below` is that cell's height. The last line is the part worth copying. The obvious way to write it is to compute how much the stream cuts and subtract it. If you do that with a long time step, a big river cuts more than the height it has, digs a hole below its own outlet, and the whole thing blows up. So you'd have to take thousands of tiny steps.

This line solves for the height *after* the step instead. When there's almost no water, `f` is near zero and you get the old height plus the uplift. When there's an enormous river, `f` is huge and you get the height of the cell below. It can never go past it. However long the step is, the answer lies between those two. That's how twenty steps can be enough. (The people who worked this out for whole landscapes are Braun and Willett, in 2013. Their version walks the entire river tree from the sea up. Ours looks only one cell down, which is worse for long rivers and better for us, for a reason we will get to.)

This is what twenty steps look like on one place.

:::gallery
![A shaded relief map with speckled valley floors and rough small bumps.](./assets/steps-0.jpg)
![The same area after five steps. The speckles in the valleys are gone and the ridges are smoother.](./assets/steps-5.jpg)
![After ten steps, side valleys are deeper and join the main ones.](./assets/steps-10.jpg)
![After twenty steps, every slope is divided into clear ribs and gullies.](./assets/steps-20.jpg)
:::

*Nine tiles, about 19 km across, before the water runs and after 5, 10 and 20 steps. Blue is the water each cell has gathered by then.*

If you look at the first one and think it already has valleys, you're right. We don't start from noise at this size. We start from the same place worn at half the detail, which started from the same place at a quarter of the detail, and so on up. Each level only has to add the gullies that its bigger brother was too coarse to have.

The numbers move the way you'd hope. Over those nine tiles, there are 102 closed pits before the water runs and 45 after the last step, and the median slope goes from 16° to 22°. In the hills at another spot, it's 73 pits before and 9 after.

![Line chart. Pits per square kilometre against erosion steps. In the hills it falls steadily from 0.21 to 0.03. In the mountains it falls from 0.29 to 0.18 after five steps, stays near 0.2, and ends at 0.13.](./assets/steps.svg)

The mountains stall in the middle. New pits open while old ones fill, because the ground is still moving under the water. The last step is a special one, and we'll explain it when we get to the rivers that ran in circles.

## A tile that ignores its neighbours

Now the hard part. All of the above works on a map. You make a square of ground, you run water on it, you save it. Our planet has a surface of 510 million km². At 50 m a cell that's two hundred billion cells, and we'd like you to be able to fly to any of them without waiting.

So the ground is made in tiles of 128 × 128 cells, when somebody comes near. And that raises an awkward question. The water in a tile comes from the tiles next to it, and theirs from the ones next to them. To make one tile properly, you'd need its whole river basin.

You can't have that, so you have to decide what you give up. We decided to keep one thing above all: a tile must come out the same no matter who asks for it, when, or which other tiles exist. If that isn't true, two players on two machines see different valleys. Or you leave a place and come back, and a hill has moved. And there would be a step in the ground wherever two tiles made in a different order meet.

To get it, we count how far information can travel. In one step, a cell looks at the cells next to it, and it does that twice: once to see which way the neighbours drain, and once to take their water. So after one step a cell knows about things two cells away. After twenty steps it knows about things forty cells away, and nothing further.

That is a hard limit, and it's a gift. If you make a window that is more than forty cells larger on every side, run the twenty steps on all of it, and then throw the margin away, the middle can't have been affected by the edge of the window. The bad cells creep in from the border, two per step, and they stop before they get to anything we keep.

![A tile and its apron. A 226 cell wide window surrounds a 128 cell tile. Shaded bands show the cells spoiled by the window's edge moving inward two cells each step and stopping before the tile. Beside it, two neighbouring windows overlap, and in the overlap both compute the same cells.](./assets/window.svg)

Our margin is 47 cells: two for each of the twenty steps, and seven more for smoothing river courses and widening valley floors at the end. A tile is 128 × 128 cells with a ring of two around it, so we work on 226 × 226, which is three times the cells. We pay for two thirds of the work and throw it away.

What we get back is simple to test. We make two tiles that share an edge, each in its own window, and compare the cells they have in common. They're the same to the last bit. Then we make a tile on its own, and again after making others, and compare those. There's no seam to blend, no lock to take between tiles, and four threads can make four of them without talking to each other.

It also explains why we only look one cell down when a stream cuts. The better method follows the whole river, and then a cell depends on another one that's a hundred kilometres away. Twenty times one cell is something we can put a fence around.

## So how does a big river get in?

There's an obvious hole in this. A tile at the finest level is 6.2 km wide. A cell can only gather water from forty cells away, and that's two kilometres. The Amazon would come out as a brook.

The answer is that a tile isn't made from nothing. It has a parent. The planet is cut into six square faces, as we described in [the first of these posts](/2026-12-24-cracks-in-our-planet), and each face is a tree of tiles. At the top there's one map of the whole planet, with cells of about 50 km. Each level below has cells half as large, and there are eleven of them, down to 49 m.

:::gallery
![A map made of large flat squares, a dozen across, in brown and green.](./assets/level-6.jpg)
![The same area in smaller squares. A light ridge and a dark valley can be made out.](./assets/level-8.jpg)
![Smaller squares again, with the main valleys visible.](./assets/level-9.jpg)
![The finest level, where every slope has its own gullies.](./assets/level-11.jpg)
:::

*One place, 19 km across, at four of the eleven levels: cells of 1,555 m, 389 m, 194 m and 49 m. Each one is worn on its own, starting from the one before.*

When a tile is made, its parent's rivers are laid into it as chains of cells. Those cells aren't free to choose where they drain. They follow the parent's river, and they start with the parent's water. So a river that rises two thousand kilometres away enters the window with the right amount of water in it on the very first step, and it cuts like a big river from there on. The tile adds the small tributaries that the parent couldn't see.

The other direction matters too. If a cell in the fine tile gathers more water than the parent says is there, something has gone wrong, because all of that water would have to come from outside. So the parent's figure is also the most a cell may gather. Without this cap, a small mistake in a valley's shape can steal a river from the valley next door.

You could ask why the fine level doesn't just wear the parent's rivers away and choose new ones. It would. We have to hold the parent's cells no higher than the straight line between the two ends of their stream, or a bump of new detail would dam the river, the water would find another way around, and the river on your map wouldn't be the river you see when you land.

The way down from the whole planet to your feet looks like this:

```mermaid
flowchart LR
  A["Noise layers:<br/>continents, ranges, hills"] --> B["Whole planet<br/>50 km cells, worn once"]
  B --> C["Tile at 25 km"]
  C --> D["...each half the size,<br/>20 steps of rain..."]
  D --> E["Tile at 49 m"]
  E --> F["Streams as curves,<br/>fine noise, cliffs, caves"]
  F --> G["Blocks of 10 cm"]
```

A cold place, somewhere nobody has been, needs one tile of every level and a few of their neighbours. That's about thirty tiles. Each takes about 22 ms on one processor core. So a place appears after something like two thirds of a second of one core's work, and there's more than one core. After that it gets cheap, because a tile covers 6 km. Flying at 300 m/s, you need a new one less than once a second.

## Rivers thinner than a cell

Cells of 49 m are fine for hills. They're no good for a stream you can jump over.

We could have gone on halving, down to a metre. It would have cost four times the tiles at each level, and in the end you'd still have stairs in the river bank. Instead the last level stores its streams as curves. Each cell knows which neighbour it drains to, how much water it carries, and a point somewhere near its middle with a direction. A stream is a smooth curve through those points. It leaves and arrives along the direction at each one, so it doesn't have corners, and a side stream joins at a slant, the way they do.

How wide is it? On real rivers, width goes roughly with the square root of the water, so ours does the same. We picked the constant so that a river draining a thousand square kilometres of wet land is 80 m across. The depth follows the width. The bed falls evenly from one point to the next, so water in it always has somewhere to go.

All that is stored in two words per cell: 32 bits for the height, the direction it drains, the amount of water and the share of flat valley floor, and 32 bits for the point and direction. A tile is 140 KB on the graphics card, and we keep up to 64 MB of them there.

A side effect is that anything else in the engine can ask about water. There's one function that takes a point and tells you how much water runs there, whether you're in a river or under the sea, and how far the nearest stream is. The materials use it, so valley floors are greener than the slopes above them.

![A valley on the default planet, 25 km deep, drawn on the CPU from the engine's terrain function with plain colours and no trees. Nothing in this picture was placed by hand. The river's course, the flat floor, the gullies on the left and the bands of red rock come out of the layers and the rain.](./assets/valley.jpg)

![Another one, from the preview tool we used while tuning. No trees, clouds or final lighting here either.](./assets/river-valley.jpg)

## Four things that went wrong

**The grid showed.** Water that can leave a cell in eight directions makes rivers that run in eight directions. On a big even slope you get parallel gullies, all straight or all at 45°, like a comb had been dragged over the hill. So each cell has its own small preference: its eight ways down are weighed by slightly different random factors, by up to four parts in a hundred. A neighbour that's really steeper still wins. When two are nearly the same, chance decides, and that breaks up the comb. The slope that rock can hold also varies from cell to cell, or every mountainside would stand at the same angle.

**Rivers looped.** Some rivers ran for a while, turned round, and flowed into themselves. A river can't do that if water always goes down, and ours does always go down. The trouble was in the pit filling. In the last step, a pit is filled to its rim. But the streams that fed the pit had already been worn to a height of their own, and sometimes the filled pit ended up higher than the stream that ran into it. There was no step after that one in which the water could notice and turn. So the stored direction said "flow this way" and the ground said the opposite. The rule we added is one line of reasoning: in the last step, a pit is filled no higher than the lowest thing that drains into it. That leaves some pits not quite full. We prefer a puddle to a river that runs uphill.

**Flat worlds came out flat.** Our engine isn't only for planets. You can have a world that is a plane of a few kilometres, or one that goes on for ever. On those, the first version gave us nearly level ground everywhere. No error, no odd values, just very dull land.

The rain was the reason. How hard water works depends on how much rain falls, and that's read from a climate map by position. On a flat world, the lookup gave the climate at the middle of the map for every place. So the whole world had the weather of one point, and the water worked equally hard everywhere.

There was also one thing that didn't go wrong. After the change, a check said that almost no trees grew on the new landscape. We'd just moved every hill on the planet, and trees depend on slope, height and moisture, so that seemed likely enough. But the forests were fine. The check was looking at them from the wrong side of the hill.

**A search got expensive.** A demo that starts on a mountain slope took five minutes to open. It wasn't the terrain. The demo looks for a nice slope to start on, and it did that by asking for the height at 9,216 points far apart, at the finest level. When height was noise, that was nothing. Now each of those points wanted thirty tiles of its own. We made the search coarse first and fine later, and it takes about three seconds. If you change a function from "costs nothing" to "costs nothing the second time", go and find out who calls it.

## Where the rain comes from

We've said "rain" a lot, and rain isn't the same everywhere. A mountain range has a wet side and a dry side. The middle of a continent is dry because it's far from the sea.

So the planet map at the top of the tree has a climate too. It has 393,216 cells of about 50 km over the whole planet, and it's made once, when the world is made. First we compute the height of each cell from the layers. Then for each cell:

- **Temperature** follows latitude, from a value at the equator to a value at the poles, with some noise. Height makes it colder, and that part is done later at full detail, so snow follows the actual peak and not the 50 km average.
- **Moisture** starts from the rain belts we have on Earth: wet around the equator, dry at the latitude of the Sahara, wet again where the westerly storms pass, dry at the poles. Then we walk *against* the wind until we find the sea. The further we walk, the drier it is. If there was ground on the way that is higher than where we started, it's drier still, because the clouds had to climb over it and lost their rain.
- **Rivers** put a little of it back along their banks.

![The climate map of the default planet, flattened. Brown is dry, green is wet, white is cold. East and west coasts differ because the wind does.](./assets/climate.jpg)

![What the materials make of it: sand and dry grass inland, green along the wet coasts, snow in the cold.](./assets/globe-map.jpg)

With wind alone, a place right behind the beach would be a desert whenever the wind blows the wrong way. So we also take the shortest way to the sea in any direction, and the coast gets some of its moisture from that.

Then the same rain runs on the same map, to give the tree of tiles its root. This time we do it properly. The grid is small enough to follow every river from its spring to the sea, using the priority flood that Barnes and others published in 2014: you start with the sea in a queue, always take the lowest cell, and add its neighbours, so each cell learns its way out before anything higher does. It's a lovely algorithm. You can write it in twenty lines.

For Earth, all of it takes 10 to 12 seconds on four slow cores, and more than half of that is computing the heights. The result is 1.6 MB, saved on your disk, so you wait once. Worlds larger than ours get larger cells and not more of them, so that's also the worst case.

What do we get? We counted the land cells of the default planet by moisture. About a quarter of the land has between 0.2 and 0.3, on a scale where 0 is bone dry and 1 is a rain forest. Below 0.18 the ground turns to sand, and below 0.32 to dry grass.

![Bar chart of land by moisture. Tenths from dry to wet: 2.5, 7.3, 29.1, 25.1, 14.5, 8.6, 5.4, 2.8, 1.8 and 1.6 percent.](./assets/moisture.svg)

Trees read the same two numbers. Woods want rain. Broad leaves give way to needles below a yearly mean of 7.5 °C, and at 0.5 °C the trees stop. So the tree line sits high on a mountain near the equator and comes down to the plains as you go north, and nobody wrote a rule for that.

## The same bits twice

There are two computers that need to know where the ground is. The graphics card draws it. The processor stands your character on it, checks where you dig, and puts trees on it. If they disagree by a centimetre, your feet float or your shovel misses.

We had a choice between keeping one copy and sending it over, or computing it in both places. We compute it twice, and we made a promise that is easy to say: they give the same bits. That isn't "close enough". The same 32 bits, for every column, on every card.

You can't promise that with ordinary floating point numbers. One card fuses a multiply and an add into a single operation with a single rounding. Another doesn't. The compiler is allowed to pick. So all the noise is computed with integers. Multiply two 32-bit numbers, add, shift, wrap around on overflow. Every machine agrees about that.

The rain is different. It's floating point code, and it runs only on the processor. The tiles are then packed into integers and sent to the card. From there on, both sides read the same integers with the same integer arithmetic. The test that checks it goes through the planet for 22 minutes on a cloud machine and compares every bit.

(That test taught us something about threads as well. On a PC, eleven terrain tests failed that had never failed in the cloud. Nine of them failed only when everything ran together. The 22-minute test kept all the shared worker threads busy, the tiles were waiting in line behind it, and the other tests were looking at a planet whose ground hadn't arrived. Making tiles now has threads of its own. It's a good thing the test was slow, because a game would have found it with some other long job.)

Integers have traps too. When you multiply two fixed-point numbers, you have to throw away the low bits, and you can round to nearest or simply cut them off. Cutting is faster and it's still the same on every machine, so all our bit-for-bit tests passed. But cutting always goes down. Do it fifty times per column and the ground sinks a little, more where the products are negative. A test that looks at the statistics of the ridges noticed that mountains and valleys were no longer mirror images. Rounding costs an extra addition. Both sides being equal isn't enough. They can be equally wrong.

## Every sixteenth column

Fifty octaves for each column, and there's a column every ten centimetres. When we measured where the time went, almost half was spent on computing gradients of noise, and most of that was for octaves with wavelengths of hundreds of columns.

Think about what that means. The continent's height changes by next to nothing from one column to the next, and we were computing the continent again for each one.

So now the large octaves are computed at every sixteenth column in each direction, and the ones between are blended. For a tile of 64 × 64 columns that's a grid of 7 × 7 points instead of 4,096. The small octaves are still computed for each column.

There are two things you have to be careful with. The first is ridges. A ridge is made by taking smooth noise and folding it where it crosses zero, and the fold is the crest. If you blend folded values you get a round crest. So we blend the smooth noise and fold afterwards, in each column. Erosion gullies and crater rims are folds that can't be handled like that, so they're never blended.

The second is that this can't be a drawing trick. If the card blends and the processor doesn't, they disagree. So the blended version *is* the terrain, on both sides. It's written into the definition of the world. The old version, where each column does all the work, is kept as a reference for a test. The biggest difference between the two is 0.13 of a block at the finest level, which is 13 mm.

Then there was the table. Each column went through all fifty octaves and asked of each one: does it matter at this level? Is it a large one? Is its region switched off? The answers are the same for every column of a level, so we work them out once and hand the column a short list of what to do.

| Generating ground on an RTX 3060, `mountain_slope` and `ground` views | µs per tile |
|---|---|
| Every octave in every column | 41 to 43 |
| Large octaves at every 16th column | 38 to 40 |
| And a list per level instead of the whole table | 32 to 34 |

The clever change saved about three microseconds. The list saved six.

One more, for people who write shaders. We first kept those 7 × 7 points in an array at the top of the file, shared by the functions that needed it. In the shading language we use, WGSL, such an array is cleared to zero for every invocation of every entry point that could reach it, whether it uses it or not. Our hottest kernels got between 2 and 3.5 times slower because of an array they never touched. It lives inside one function now.

## Caves you could draw on paper

Everything so far gives each column one height. You can't walk *under* anything.

We did have caves before. They were made the way many voxel games make them: take two 3D noises, and wherever both are close to zero at the same time, there's a tunnel. Minecraft has a famous version of this, and at its scale it works very well. Ours had tunnels that went nowhere, got thin and stopped. They followed every hill above them. The entrance was wherever a tunnel happened to touch the surface. You couldn't ask the engine "is there a way from this cave to that one?" because it had no idea.

What we wanted was what Deep Rock Galactic does: rooms first, then tunnels between the rooms, then noise on the walls. There's also a nice paper by Axel Paris and others from 2021 that grows cave networks from geology in the same spirit. The difficulty is the same as with rivers. We need to know what is at a point without having built the whole cave system.

So caves are placed. The planet is divided into squares of about 200 m. For each square, a hash of its coordinates decides if it has a cave at all. If it does, the square gets a hub, some way below the ground, maybe a chamber or two joined to it, maybe a tunnel up to the surface, and maybe a tunnel to the hub of the next square, if that one has a cave as well. Those links are what turns many small caves into systems that go on for kilometres. It's never more than 13 simple shapes for a square, and a column needs to look at three squares at most.

![Caves under 1.2 km of the default planet, from above. Each box is ground the generator has to look at because a cave shape may pass through it. Blue is deepest, about a hundred metres down, and orange is close to the surface. Outside the boxes no cave code runs at all.](./assets/cave-plan.jpg)

![A vertical cut through the cave in the middle of that map, 190 m across. Two chambers with flat floors, a passage between them, a link leaving to the right, and the way up. The way up bends out of our slice before it reaches the grass.](./assets/cave-slice.jpg)

Notice the floors. The bottom of every tunnel and chamber is cut flat, because people have to walk there. And there's a rule that narrows a cave to nothing when it gets near the surface, unless it's meant to be an entrance, so you don't get a field full of holes.

Cliffs work in a similar way. On steep ground, the surface is pushed in and out along the direction it faces, by a wave that follows the height. The result is ledges and overhangs in bands, like layers of hard and soft rock. Our older version could only lean the whole hillside sideways, and it had to compute the height of the ground again at the place it leaned from.

:::compare
![A steep valley with the cliffs switched off](./assets/cliffs-off.jpg)
![The same place with them. The camera stands under an overhang that was not there before](./assets/cliffs-on.jpg)
:::



You'd expect to pay for all this. It turned out cheaper in most places, because a column now tests two or three simple shapes that may touch it. Before, every block in a deep band under the ground had to ask the noise.

![Bar chart in microseconds per tile, before and after. Earth cave 40.6 and 34.3. Earth mountain slope 41.8 and 34.2. Desert cave 45.8 and 24.8. Moon ground 36.9 and 39.2.](./assets/caves.svg)

The Moon pays. It had no noise caves to get rid of, and now it has lava tubes, so every tile near you does 2.4 µs of looking for them. That's about 6% of its generation. We know how to skip it for squares with nothing in them, and we haven't done it. The two cave rows also compare different caves, since the system that made the old ones is gone. They're the same kind of view and not the same picture.

## What the engine makes, measured

At the top we gave you numbers from a prototype. Here are the same measurements on the ground the engine makes today. We took three places, 32 km across, sampled every 50 m, with the rain layer removed and then with it.

| Default planet, seed 7 | Hills, noise | Hills, worn | Mountains, noise | Mountains, worn | Snow range, noise | Snow range, worn |
|---|---|---|---|---|---|---|
| Closed pits per km² | 2.2 | 0.4 | 1.9 | 0.6 | 1.5 | 0.8 |
| Under water if every pit filled up | 21.6% | 9.4% | 12.1% | 6.1% | 14.3% | 6.0% |
| Median slope | 10° | 13° | 10° | 19° | 13° | 16° |
| The steepest tenth starts at | 22° | 24° | 18° | 35° | 23° | 30° |

So it's better by a factor of two to six, and it's not zero. Some of the reasons are harmless. A stream that is five metres wide falls between samples that are 50 m apart, and then its valley looks closed when it isn't. Fine noise is added after the rain, and it makes small dents.

The two orange patches in the picture at the top aren't harmless. They're valleys several kilometres wide with no way out. We let some basins keep their water on purpose: in dry country, the planet map allows a low point with little rain to be an end, as the Dead Sea is. There are 150 of those on the default planet. We haven't checked whether these patches are two of them, or places where a tile couldn't dig its way through a ridge in twenty steps. On Earth such a basin would hold a lake or a salt flat. Ours holds grass.

:::compare
![A map of rounded hills with large orange patches covering more than a fifth of it.](./assets/hills-noise.jpg)
![The same hills cut into branching valleys, with one large orange patch left in the middle.](./assets/hills-worn.jpg)
:::

*The hills from the table. The patch in the middle on the right is about 13 km across.*

## How others do it

Very little of this is new, and we'd like to say where it comes from. The stream power law and the way to solve it in long steps come from geomorphology. Guillaume Cordonnier and others brought it to computer graphics in 2016, with terrain made from uplift and rivers. Hugo Schott and others have shown how to do that at several scales, so that coarse rivers guide fine ones. The priority flood is from Barnes, Lehman and Mulla.

There's another school that keeps noise and bends it to look worn. Rune Skovbo Johansen has a beautiful filter that carves gullies along the slope of any height function, and each point still stands alone. We use an effect of that family for gullies smaller than our cells. It's cheap and it looks right up close. What it can't do is send the water anywhere, and that's what we were missing.

Games mostly do erosion in the editor. You run a tool on a map of a few square kilometres, an artist fixes it by hand, and the game ships the result. If your world is a map, please do that. It'll look better than ours, because someone has looked at it. We need the other way because nobody will ever look at most of our planet before you get there.

## What is not done

- **There are no lakes.** A basin that can't drain should fill up to its lowest pass and spill over. We know which basins those are, and there's nothing that puts water in them.
- The rivers in the pictures are coloured ground. They have a bed, a width and an amount of water, and there isn't any water in them yet. We have [water that flows](/2026-12-24-seven-systems-drew-water), and nobody has connected the two.
- The large closed basins above need an explanation, and then probably a fix.
- Twenty steps are few. A real river evens out its whole course, and ours only knows its bed from one level to the next. If you follow one for a long time, you'll find stretches that are too steep and stretches that are too flat.
- Where six faces of the planet meet, two sets of tiles are blended over eight cells. The ground is continuous there. A valley that crosses such an edge can get shallow for 400 m.
- At 49 m the rain stops, and functions take over. If you know where to look you can tell: small gullies don't always lead to the stream you can see below them.
- A tile costs 22 ms of a core. We haven't tried to run the rain on the graphics card. It would have to give the same bits on every card, and we gave up on that for floating point.
- Cave floors are made of the same rock as the walls. They should have gravel, or mud.
- Everything here was timed on one graphics card, an RTX 3060, and the times on the processor are rounded.

*Next, part 3 of 6: [Every level change moved the ground by half a voxel](/2026-12-24-half-a-voxel)*
