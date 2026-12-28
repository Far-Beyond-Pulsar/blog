---
title: "Seven systems drew water and none of them could fill a bucket"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "fluids", "simulation", "gameplay", "voxels", "wgsl", "architecture", "pulsar"]
description: "We had an ocean with real waves, clouds on a planet, two kinds of fog and a neural smoke solver, and a player couldn't scoop up a litre of any of it. Now a pond can be dug into, drained and carried away, with the amount exact to the last drop, and it costs nothing until somebody touches it. It's saved with the game and a crate floats in it. Oil doesn't."
thumbnail: ./assets/thumb.jpg
---

In our engine you can stand on a beach and watch [an ocean made of real wave spectra](/2026-11-06-water-is-a-volume) break on the sand. You can look at [clouds from the ground and from orbit](/2026-11-25-the-sky-is-a-system). You can fill a room with smoke from [a neural network](/2026-12-21-neural-fluids).

And then you pick up a bucket.

You walk to a pond and fill it. The pond has ten litres less than before. You carry it up the hill and pour it out, and it runs down. That's not a lot to ask. Children manage it.

We went through the engine to see which part would do it, and none could. We found seven separate systems that draw fluids. Not one of them knew how much there was.

| System | What it does well | What it couldn't do |
|---|---|---|
| Water | Ocean waves, ripples, caustics, rivers | Two flat pools at different heights. Tell a script how deep it is |
| Clouds | Weather for a planet, shadows on the ground | Lose a cloud, or gain one |
| Volumetric fog | Fog for a level, and in boxes | Get light from the sky, cast a shadow |
| Ray fog | [Light shafts](/2026-12-18-ray-fog) | Be behind anything: it was drawn last |
| Neural fog | Boxes of fog with learned lighting | See more than one sun |
| Neural fluids | A real solver for smoke and liquid | Be read by the game: it lives on the GPU |
| Underwater | The haze you see when you dive | Know about the other six |

There was one more. For some weeks we'd been working on a proper fluid solver. It had about 22,000 lines of Rust and 135 tests, and every one of them passed. It drew nothing. You couldn't have told from the running game that it was there.

This is about how we ended up with a pond.

## What a fluid is

If you ask how to simulate a lake, you've already lost. A lake of one square kilometre has 16 million columns of 25 centimetres. Nearly all of them do nothing nearly all the time, which is what makes it a lake.

So we don't start from the water. We start from the shape it has when nobody bothers it. A pond that's been left alone is a level, an amount and the ground under it. That's three facts, not a million columns. A sea is the same with a larger number.

And then there's the difference. When somebody digs into the bank, a patch of that pond stops being "the pond, at rest" and becomes columns with depths and speeds. They flow. When they've stopped flowing, and stand level again, they get folded back into the level and the amount, and the columns are gone.

**A fluid is a resting shape, plus whatever is different from it right now.** That's the whole design. The rest of this post is bookkeeping, and some of it went wrong.

![A pond at rest is a level and an amount. Digging turns a patch of it into moving columns, which fold back when still](./assets/idea.svg)

## Amounts are counted, motion isn't

The old solver had a noble goal. It would come out the same on every computer, down to the last bit, so that a hundred players could each simulate the same river and agree. To get there, everything in it was whole numbers: amounts, speeds, friction, heat. No floats anywhere, because different processors round floats differently.

It worked. It was also slow, and complicated, and every new idea had to be turned into integer arithmetic with a proof that nothing overflowed.

So we asked which of that a game needs. It needs the amounts. If you take ten litres from a pond, there must be ten litres less in it. Not 9.9998. Not "about". If the game has a price for water, or a tank that must be full for a door to open, or a thousand players with a thousand buckets, then anything that leaks a little leaks for ever.

It doesn't need the motion. In a multiplayer game the server decides, and tells everyone. Whether the ripple by the reeds is one millimetre higher on your screen than on mine isn't a question that comes up.

So we wrote a small throwaway solver, with depths as whole numbers and speeds as ordinary floats, and put it beside the big one.

| One thread, cloud machine | The old solver | The throwaway one |
|---|---:|---:|
| Error in a dam break, 1 m cells | 0.582 m² | 0.581 m² |
| 0.5 m cells | 0.407 m² | 0.406 m² |
| 0.25 m cells | 0.244 m² | 0.242 m² |
| Million columns a second, all moving | 14.6 | 88.7 |
| Million columns a second, all still | 29.2 | 89.3 |
| Water made or lost | none | none |
| A lake that drains through a dug channel | not possible | works |

It was as accurate as the old one, and 3 to 6 times faster. The last line hurt most. After all that work the old one could simulate a lake or leave it alone, but it couldn't do half of one.

We stopped working on the 22,000 lines. The tests were worth keeping and came along.

## One step

Water on a hill is a well-known problem, and we use well-known equations for it, the [shallow-water equations](https://en.wikipedia.org/wiki/Shallow_water_equations). They assume that water is wide compared to how deep it is, so you only need to know how deep each column is and how fast it goes sideways.

Depths sit in the columns, speeds sit on the walls between them. (The arrangement is from [Stelling and Duinmeijer, 2003](https://doi.org/10.1002/fld.537), and it's good at the case where water runs over dry ground, which is where many others fall apart.) A step goes like this:

1. How high is the water's surface in each column? Ground plus depth.
2. For each wall, the higher side pushes. Add that to the speed, and take away some for friction.
3. How much goes through each wall in this step? Depth times speed times time, cut off to a whole number.
4. If the walls of a column want more than there is in it, they all get the same share.
5. Move it.

And step 5 is the part this whole thing rests on. It looks like nothing:

```rust
for i in 0..N {
    h[i] += left[i] - right[i] + near[i] - far[i];
}
```

`h` is a depth, as a count of 1/131,072 of a metre. `right[i]` is what goes through the wall on the right. For the column to the right of this one, that same number is its `left`. So one of them loses exactly what the other gains. The floats have done whatever they did in steps 2 and 3, and it doesn't matter, because by the time water moves it's a whole number, and it's the same whole number on both sides.

There's a function called `balance` that adds up everything: moving columns, resting bodies, buckets, what soaked into the ground, minus what came in. It must be zero. Not close to zero. It's asked after nearly everything in the tests, and one of them does 1,000 random digs, pours and pumps and asks each time. It has never been anything else.

> [!NOTE]
> We wondered how bad plain floats would have been, and tried it for this post. A sloshing pond of 4,097 m³, 12,000 steps, depths as 32-bit floats: it was off by 40 millilitres at the worst moment. That's a lot better than we'd have guessed. The trouble isn't the size of it. With floats, a real leak of 40 millilitres looks exactly like the rounding, so you can't write a test that says zero.

## Is it right?

"No water is lost" doesn't mean that it moves like water. For that there's an old test with an exact answer. Put a wall across a channel, with a metre of water on one side and ten centimetres on the other, and take the wall away. There's a formula for what happens, from 1957.

![Water depth along a channel four seconds after a dam break. The solver with 1 m and 0.25 m cells against the exact solution; the finer one follows it closely and rounds the corners](./assets/dam-break.svg)

With cells of one metre, the front is a slope where it should be a wall. With 25 centimetres it's close. The point of the test isn't to be perfect. It's that the error has to shrink when the cells do, and to have a limit written down for each size, so that nobody makes it faster by making it wrong.

Another test closes the box, takes away the friction, and lets the water slosh for 22 minutes. If the energy ever goes *up*, something is feeding it, and one day a player's bathtub will explode. The throwaway solver failed that one: a wave of 5 centimetres grew to 7.3 before it went down. The real one never gains.

## A pond, and somebody with a shovel

Here is the solver that's in the engine, on a hillside we made up for this post. The pictures are drawn by a little script straight from its columns, so what you see is what it computes.

![A crater with 573 m³ of water, and a channel dug down the slope at 1.75 metres a second. White is water going faster than about 3 m/s. The step is the engine's own; the ground, the shovel and the drawing are a script for this post](./assets/dig.jpg)

Nobody told the water about the channel. The ground changed, and that's all the water ever hears about.

And here's what it costs:

![Moving columns over time. Zero until the digging starts, up to about 23 thousand after 30 seconds, then slowly down to 20 thousand after four minutes](./assets/moving.svg)

For as long as the pond just lies there, there are no columns at all. When the shovel gets to it, there are two thousand, and at the most twenty-three. (After four minutes it's still draining, so most of them are still awake.) A column is around 11 nanoseconds of work on that machine, so the worst moment of that picture is about a quarter of a millisecond for each step.

The number we'd promised ourselves was this: 100,000 columns moving at once, thirty times a second, in less than 5% of one core. With caves.

![Bars. Dam break over rough ground 3.5 percent, still water before it sleeps 3.5, a third of it over flooded caves 4.8, two fluids in every column 4.5](./assets/cost.svg)

Caves are what made it hard. On ordinary ground a column has one surface. Under a bridge it has two, one above the other, and in our voxel worlds a player can dig as many as they want. So a column can hold several layers, and when a cave is full to its ceiling, it isn't a surface any more. It's a pipe. The water in there pushes back with pressure, and two lakes joined by a flooded tunnel come level. When we first got that right it cost 10% of a core. It took a while to get it to the 4.8 in the chart.

## Going to sleep is hard

You'd think stopping is the easy bit. The water stands still, so stop.

It never quite stands still. A thin film on a slope always has somewhere to go. In the throwaway version we let it rain on rough hills and waited. After five minutes of game time, 28 of the 64 tiles were still busy, moving a film you couldn't see from one stone to the next. You'd have a warm processor and a wet hill.

The answer is one that soil found long ago. A film of water that thin, with nothing deeper beside it, soaks in. It leaves the world, and it's written down as having soaked, so the balance is still zero.

And there's a bit of cheating. Water slower than 15 centimetres a second that nothing is pushing loses its speed quicker than it should. A real pond rocks for a long time. Ours comes to rest in half a minute, because every pond that rocks is a pond that costs something. It says so in the documentation, in those words: *It is not physical.*

## The bucket

In the end it's one function.

```rust
pub fn transfer(&mut self, from: End, to: End, amount: Amount, terrain: &dyn Terrain) -> Contents
```

An end is a place in the world, or a container, or the outside. Move this much from here to there, and tell me what really moved. A bucket is a container, and so is a tank. A spring is a pipe from the outside to a place. A drain is one from a place to the outside. A pump goes between two places, at a rate.

What matters is what it returns. If you ask for ten litres and there are only four, you get four, and you're told four. If the bucket has room for three, it's three. It's told to you right away, not next frame, so a script can say:

```text
On Use Bucket
  moved = bucket.fill_from(aim point, 10 litres)
  if moved > 0  →  play the splash
```

The world has its own thread and takes thirty steps a second there. The game never waits for it, with this one exception. When a script moves water, it waits until the step that's under way is done, at most, because a script that's told "you got ten litres" has to be able to believe it. The physics waits the same way for a body that's in the water.

<video controls muted playsinline preload="metadata" src="./assets/bucket.mp4" style="width:100%;aspect-ratio:16/9"></video>

*Forty litres out of a pond and down a stone gutter, in the editor's play mode. The litres on screen are what the bucket's Fluid Container says it holds. The blue disc in the bucket is only a disc that a script moves up and down with that number. RTX 4090, 1920×1080*

Look at the stream in the gutter. Forty litres sound like a lot, and spread over eleven metres they're a thin wet sheet that glints on the steps. On our first gutter, with rough blocks for a bed, you couldn't see it at all, because it lay lower than the bumps. We had to pave it. There's also nothing between the bucket and the ground. The water leaves the one and is on the other, since our fluid has no drops in the air.

## Who knows where the ground is?

There was a question underneath that we hadn't seen coming. Water needs the ground. Which ground?

We have voxel terrain, that you can dig. We have ordinary meshes with physics colliders. Somebody will make a third kind. The water plugin isn't allowed to know about any of them. That's a rule we have for all plugins, since the moment one knows about another you can't remove either.

So there's now a small thing in the middle whose only job is to answer one question: *here is a column, at this spot; where is it open?* The terrain registers itself as something that's solid. So do colliders. Water asks, and gets the open heights, whoever they came from. It's also told when a region has changed, and that's how it finds out about shovels.

A pond in a voxel cave with a wooden collider for a door works, and no line of code knows that it does. We tested both kinds: a wall that disappears in a mesh level, and a channel dug into voxels with the terrain's own digging function.

## A waterfall you couldn't see

At this point we had numbers and no water. The solver is a table of depths. The [water renderer](/2026-11-06-water-is-a-volume) knows how to draw oceans and rivers. In between there's a piece that makes triangles from the columns, only for the squares that changed, and hands them over as if they were a river.

In a level made of meshes it worked. The pond lay in its basin. The wall went away and it ran out, and in 123 pictures there was no hole, no flicker and no step.

![At rest, running out, and seen from the ground. The first pictures from the test, on an RTX 3060](./assets/pond.jpg)

Then we dug a channel to the edge of a cliff, in a voxel level. The water ran along the channel, reached the end, and was gone. At the bottom there was a pool that kept filling up. From nowhere.

There were three things wrong, and each of them was enough.

The renderer draws a water surface from above, and hides whatever is higher than your eyes. It was made for the sea, where that makes sense. A waterfall is above your eyes. That's rather the point of it.

The triangles themselves went from the last column at the top to the first at the bottom, as if the surface had been stretched over the edge like a cloth. The result was a thin slanted sheet, mostly inside the cliff.

And at a tunnel, the water inside and the water outside could be at the same spot on the map but on different floors, and the code that joined neighbours didn't know. So a strip stuck out sideways beside the mouth.

Now the surface ends at the lip, and what falls is a sheet of its own, that's drawn from any side.

![The first waterfall you could see: flat, with straight sides, and no foam where it lands](./assets/waterfall-first.jpg)

That was good enough to know it worked. It wasn't good enough to look at, so the second version is thrown off the lip at the speed the water has and falls in an arc, with a front, a back and an end.

![The same place now. The foam is where the solver says a lot of water lands](./assets/waterfall-now.jpg)

The foam isn't a texture somebody placed. The solver knows how much water comes down on a column, and where two flows run into each other, so it says how white each column is. Foam travels with the water and fades. Nothing in the simulation reads it. It's for the picture, so it can't break the balance.

## The pool that was too dark

One of our test levels has a cathedral with a pool of water in it. When we opened it, the whole scene went dark every few seconds.

We looked for a lighting bug, because it was dark. It wasn't one. The pool had been set up with the settings of the open sea. It had swells of a metre, in a church. Every few seconds the water rose over the camera, and from below, it was dark. (The lamps in there were also far too weak, which didn't help us to see it.)

There's no fix in the code for that. But it says something about how water had been thought of until then. "Water" *meant* sea, and everything else had to take the waves out.

## A picture test that failed for being fast

We have a test that plays a level, takes a picture and compares it. It passed on software rendering, and failed on a PC with a real card.

The first time, the picture had been taken before the level was loaded. Fine, so it waits for the level now.

Then it failed one time in two. It played sixty frames before taking the picture, which sounds like a second. In a release build with a real graphics card and nothing to do, sixty frames are over in a few milliseconds. The water waits until the physics thread has said where the ground is. In sixty very quick frames, it hadn't.

The slow machine had been waiting for us, all that time, by being slow. The test plays until there's water now, and passed six times out of six.

## Pale patches

There's one more bug that we liked. When you looked at a still pond close up, there were pale patches with sharp edges near the bank.

They were the sky. A ripple tilts the surface a little, so the reflection it shows comes from a slightly different direction. We look that direction up by following the reflected ray until it hits something. Right at the waterline, the bank begins exactly where the water ends. The rays started a hair too far along, on the other side of the bank, and there's nothing on the other side of a bank but sky.

A similar one had turned up around the legs of an oil rig: blue copies of the legs in the water around them. You look *through* water at an angle, it bends what you see, and the bent picture was fetched from too far away.

:::compare
![Before: pale patches of sky with sharp edges on the water](./assets/patches-before.jpg)
![After: the same places mirror the bank](./assets/patches-after.jpg)
:::


*The same pond with only the water's shader changed. The ripples and the grass move, so they aren't in the same places. The thin striped edges in the reflections are in both, and that's still to do. RTX 4090, 1920×1080*

## Water as blocks

Some games are made of cubes, and water with ripples looks wrong in them. So there's a switch in the level's settings, "Show Fluids As Blocks". The same water gets flat tops, at eighths of a cell, and upright sides.

:::compare
![Two pools as smooth water](./assets/smooth.jpg)
![One of them running out, drawn as blocks](./assets/blocks.jpg)
:::

Nothing in the simulation changes. It doesn't know. We were a bit surprised how little there was to do, and then realised that we'd have been surprised by the opposite if we'd started from the renderer.

(We only got the blocks right after looking at pictures. The steps between blocks were drawn white and foamy, since a step down is what a waterfall looks like to a program.)

## What it costs to draw

On an RTX 3060, at 1196 × 696, all the water passes together take 1.2 ms of GPU time when the pond lies still, and 2.4 when it runs. Those two came from different camera positions with another build running on that PC, so don't take their difference as the price of flowing.

Making the triangles costs around 90 nanoseconds for each column that has moved. That's eight times what it costs to *simulate* the column. If we want more water, we know where to look.

We also wanted to know whether the ordinary sea had become slower through all this. On the laptop, five runs a side, the water passes took 1.89 ms before and 1.82 after. That looks like a gain. Then we compared identical runs with each other, and they were up to 17% apart. So the honest result is that we can't see a difference.

## Where fluids still can't meet

There were seven systems that draw, and this didn't make them one. It gave them something to agree on. The pond and the falls go through it. The fog, the smoke and the clouds don't yet. In the meantime, one of the seven is gone: neural fog did what neural fluids does, from a copy of the same files, so we removed it. And the media now go through a single pass that knows what's in front of what. That has [its own post](/2026-12-24-smoke-in-front-of-glass).

## Then it had to be part of a game

A pond that flows is a nice thing to look at. A game asks for more than that, and each of the things it asks for could have broken the balance.

**Things have to float.** Physics doesn't know this plugin and shouldn't, so there's another small thing in the middle. It asks whoever has a liquid: how deep is this point, how does it flow there, how heavy is it? And in the other direction, physics says which bodies stand in the water and how much room they take. We drop a crate of 500 kg into a pond, and the level rises by exactly the crate's share. After 30 seconds the crate lies within 2 cm of the height the formula gives.

It didn't at first. It bobbed for ever. A crate that sinks a little pushes water away, and then it's in deeper water, because of the water it just pushed away. The answer came one step late each time, and that was enough to feed its own waves. Now a column with a body in it pushes with the surface it's *about* to have.

**It has to be saved.** A pond that nobody has touched isn't in the save, however large it is. It's the resting shape again, and the level already has that. What is saved is the difference: water on its way, water that settled somewhere else, what's in the buckets. That's the same idea as [the rest of our saved games](/2026-12-24-saved-game-is-a-diff).

**Everybody has to see the same water.** Every player's machine runs the whole simulation, and the server only says now and then how its own water stands, for the squares that moved. Remember that our motion isn't the same on two machines, by choice. This is where that is paid for. A player who heard of a breaking dam four steps late had the same surface as the server 20 seconds later, within 8 mm.

## What is not done

- **Oil doesn't float.** Fluids mix evenly in a column. Two of them keep exact amounts, but nothing rises to the top.
- **A crate is no dam.** It pushes water aside, and water also flows through the place where it stands. What a player's own body pushes aside isn't counted.
- **No spray, and lava doesn't glow.** Falls have foam at the bottom and nothing in the air.
- **Deep water is slower than it should be.** Waves on water deeper than 5.7 metres move as if it were 5.7 metres deep. It's what keeps the step stable with cells of half a metre. The level and the amount are right.
- **No siphons.** A flooded tunnel can go down and come up again. A pipe over a hill doesn't draw.
- **The surface is seen from above only**, except for falls.
- **The sea isn't part of it.** You can't take a bucket from the ocean and have it miss a bucket. That's next, and it's mostly a question of how you'd notice.
