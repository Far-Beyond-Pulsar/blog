---
title: "Streaming the level made flying slower"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "streaming", "performance", "scenedb", "level-design", "profiling", "pulsar"]
description: "We taught the engine to keep only nearby objects in memory. In our tests a step of it took microseconds. On a real PC the level loaded in 26 seconds instead of 70, and flying over it went from 20 to 30 milliseconds a frame. So we held it back, and went looking for four costs that had nothing to do with streaming."
thumbnail: ./assets/thumb.jpg
---

A level in our engine used to be loaded whole. Every tree, lamp and barrel is in memory from the moment the level starts until it ends, however far away it is.

That's a fine way to do it until somebody makes a big level. Then it takes a minute to load and runs badly, because even an object that nobody can see is an object. It has rows in tables, and the engine goes through those tables.

The usual cure is to stream. Cut the level into cells, keep the ones near the player, fetch the next ones when the player moves. [Unreal's World Partition](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition-in-unreal-engine) does it, and now we have one too. On our test machine it was wonderful:

| 99,856 objects over 3.2 × 3.2 km | Whole level | Streaming |
|---|---:|---:|
| Objects in the world | 99,856 | 1,303 at the start, 3,140 at most |
| Putting the level into the world | 910 ms | 10 ms |
| One step of streaming, flying at 100 m/s | | 0.0002 ms at the median, 1.6 ms at the worst |

That's a four-core cloud machine without a graphics card. The objects were little test things with one component. So the next step was to try it on a real PC, with real meshes.

## 20 ms, then 30

The PC has an RTX 3060. The level had 20,000 meshes and 500 lamps. We flew across it at 100 metres a second, once with streaming off and once with it on.

| RTX 3060, 20,667 objects | Off | On |
|---|---:|---:|
| Loading | 70 s | 26 s |
| Memory at the highest point | 5.0 GB | 4.0 GB |
| Objects in the world | 20,667 | about 750 |
| Frame, standing still | 29 ms | 11 ms |
| Frame, flying | 19.8 and 20 ms | 29.5 and 30 ms |
| Slowest frame, first crossing | 42 ms | 77 ms |

(Rough numbers. Another build was running on that PC at the time, which is also why standing still was slower than flying in the first column. But a difference of half again isn't noise.)

Loading was better and memory was better. Standing still was a lot better. And the moment you did what streaming is *for*, which is to move through a large level, it got worse by half.

It would've been easy to leave it at that. It was off by default. All tests were green, and there was a table with 910 ms and 10 ms in it. "Some cost while cells come and go" sounds quite reasonable. But a streaming system that makes flying slower doesn't do its job, so we went to see where 10 ms can hide.

![Bars. Standing still: off 29, on 11. Flying: off 19.9, on 29.75. Worst frame of the first crossing: off 42, on 77](./assets/verdict.svg)

## How it works, in short

A level is split when it's loaded, on a worker thread. The unit is a tree of objects: a lamp post with its lamp and its sign goes as one. Each unit has a size, from how far its parts matter: the radius of a mesh, the range of a lamp. Units go into cells of 64 metres, and anything too large for those goes into cells of 128, or 256, and so on.

![A square map with small cells near the player and larger cells further out for larger objects](./assets/cells.svg)

The player has a range, 256 metres unless you change it. A small cell is fetched when it comes within that. A cell twice the size is fetched from twice as far, so a house appears when it's about as large on the screen as a crate is when a crate appears. A cell leaves when you're 15% beyond its range, so walking back and forth across the line doesn't fetch and drop the same cell all day.

All of that may take 2 ms of a frame. If there's more to do it goes on in the next.

What streams has to be asked for twice. A level has to turn it on, and a kind of object has to say that it's safe. A static mesh says yes. A thing with a script on it says nothing, and stays, because a script may be counting. An object that some other object refers to stays as well. We'd rather keep too much than have a door whose switch has been taken away.

None of that turned out to be the problem.

There's one more rule, and it's the hardest one to get right. What happens to a thing you've changed?

If you push a crate and walk away, its cell leaves. When you come back it's fetched from the level file, and there the crate stands where it always stood. In most games you'd shrug. In a game where you've just built a wall of crates, you wouldn't. So an object that play has moved, renamed, hidden or given a new part stays in the world until the level ends, and the rest of its cell leaves without it. An object you've destroyed is remembered, and left out when its cell comes back.

That's the simple version. The better one is to let the crate go together with a note of what changed, and we have the machinery for that, because it's the same note that [a saved game](/2026-12-24-saved-game-is-a-diff) is made of. We'd rather have the simple version working first.

## Four things that weren't streaming

A profile of the flight had spikes all over it, and the streaming step itself was small. The time was in the places that hear about it when an object arrives. About 136 objects came or went every second, and each made somebody else do far too much.

### One tree told all the trees

Models are shared. A thousand trees use one file, and SceneDB, our scene database, ties the file to all of its users once it's loaded. When a new tree arrived that used a file that was already there, the file was tied to its users again. All of them.

So one tree coming in marked every tree's row as changed. The renderer looks at what changed, and dutifully sent up a thousand rows that were what they'd been before.

No one had noticed because nobody loads a tree at a time. A level loads them all at once, and then binding to everybody is what you want. Now the file is tied to the newcomers only.

### Every column its own errand

An object's data lives in columns: positions in one, bounds in another, material numbers in a third. When something changes, the changed columns are sent to the graphics card.

Each column did that on its own. Its own upload, its own list of commands, its own submit. With one object moving that's a few small errands. With objects coming and going in all kinds, dozens of columns each went to town for a few bytes. Now they share one upload, one pass and one submit.

### Asking the disk where the file is

When a mesh component is read, it needs its file, and the code asked the disk where that is. For each object, even if the last hundred had used the same file. And it did so while holding the lock on the world, so everyone who wanted to read anything waited as well.

On the PC it took 0.42 ms to put one object into the world, and most of that was the question to the disk. In the cloud, on Linux, the same question costs next to nothing. That's the reason our tests had been so happy.

The answer is remembered now.

### A lock for nothing

The step took the world's write lock in every tick, looked around, found that nothing had to be done, and let go. A renderer that wanted to read had to wait for that. Now it first asks with a read lock whether anyone has moved more than a sixteenth of a cell since everything was in its place. Nearly always the answer is no.

| Per frame, 20,164 meshes, 600 frames | Before, mean / slowest 5% / worst | After |
|---|---:|---:|
| The streaming step | 0.24 / 1.25 / 2.0 ms | 0.22 / 1.07 / 2.8 ms |
| Tying files to objects | 0.84 / 5.65 / 7.8 ms | 0.05 / 0.28 / 0.6 ms |
| Changes to the graphics card | 0.84 / 4.75 / 9.7 ms | 0.07 / 0.28 / 2.1 ms |

(Cloud machine, software graphics, only the database and the mesh class.)

![Bars before and after: streaming step 1.25 to 1.07, tying files to objects 5.65 to 0.28, changes to the graphics card 4.75 to 0.28](./assets/spikes.svg)

Look at the first row. We'd spent our time on the streaming step, tested it, tuned it, given it a budget. It was a tenth of the bill.

There was one temptation we're glad we resisted, which was to spread it all out. Bring in one object per frame, tie files once a second, and the spikes are gone from the profile. The same work would have been done, only later, and everything would arrive late. All four of these were work that nobody needed. You only find that out if you ask why it's there before you ask where to put it.

Something we can't make go away, though: any change to the scene makes the renderer look again at what it derives from the scene. One moving object costs that as well. In a level where cells come and go there's always a moving object, so to speak.

## Again, on hardware

For the second real run we used a laptop, a Windows ARM64 machine with an RTX Spark, with nothing else running on it. The same kind of level, 20,667 objects, crossed twice at 100 m/s, each setting run twice in turn. 2800×1575, Vulkan. **This isn't the machine from before, so don't put these numbers next to the others.**

| While flying, laptop | Off | On |
|---|---:|---:|
| Median frame | 28.0 to 30.0 ms | 25.4 to 26.0 ms |
| Slowest 1% | 40.4 to 44.6 ms | 31.7 to 32.7 ms |
| Frames over 33.3 ms | 23 to 29% | 0.1 to 0.5% |
| GPU, median | 23.5 to 25.1 ms | 20.0 to 20.6 ms |
| Level in the world after | 2.0 s | 1.4 s |
| Objects in the world | 20,667 | 460 to 750 |

The median is a little better. The line we like is the third. A frame over 33.3 ms is one you miss at 30 frames a second. That was one in four, and now it's one in some hundreds.

There's a catch in that table, and it's better if we say it than if you find it. The gain comes from drawing less, on a machine that is held back by its graphics card. A frame in which cells change still costs the processor about 2 ms more than one in which none do. If your level is held back by the processor, you'll gain less, or nothing. We haven't measured that case.

## Things that fell over on the way

A few other parts of the engine had never met a level that changes this much.

**Taking a crowd out of the world.** Removing 20,000 objects took 9.7 seconds. To remove an object you remove its children, and to find those, the code went through every object and asked who its parent is. 20,000 times. Now the world keeps a list of children. 25 ms.

**Things that are asleep.** 100,000 components in which nothing happened took 14 ms a tick. We went by each of them to see whether it wanted anything. Now the ones that want something are on a list, and an empty list takes 1.2 µs.

**A saved game.** An object that has been streamed out isn't in the world. An object that you've destroyed isn't in the world either. For the code that writes a save, the two looked the same, and a game saved in the north would have come back without the south. [That's in the post about saves.](/2026-12-24-saved-game-is-a-diff)

**Where the player is.** The renderer only reported the camera's position while something was loading, because until then nothing else had needed it. Once everything near you was there, nothing was loading, so no position was reported, so nothing new was fetched. You could walk to the end of the world and find it was the end.

## What it looks like at the edge

Nothing. Beyond the range there's nothing at all.

:::compare
![Everything is in the world. 180 m above a test level of boxes](./assets/edge-off.jpg)
![With streaming, range 256 m](./assets/edge-on.jpg)
:::



From high up you see an island with yourself in the middle. The range is measured upwards as well, so from 700 m up, with a range of 256, there's no island either. At eye height it depends on your level. In this one the near boxes hide the far ones, and we could hardly tell the two pictures apart. With towers on the horizon you'd miss the towers. What's missing is something that stands in for the cells that are out, a rough block of a building until the real one comes. We have such [stand-ins for trees and meshes](/2026-12-05-smart-impostors), but they're made for things that are in the world. Until that's built, a level with long views needs a longer range, and gains less.

## What we do differently now

The cloud test was right about everything it measured. A step does take a fraction of a microsecond. It had one kind of object, no files, no renderer, no other user of the lock, and a disk that answers at once, and all four faults were in what it had left out. We've written nearly [the same paragraph about our server](/2026-12-24-prototype-five-times-faster), so it seems we need to hear it more than once.

What saved us was a dull rule: a performance change isn't done until it has run on a real machine, in the case it was made for. For streaming that's flying.

## What is not done

- Stand-ins for what's out of range.
- In the editor a level is always whole, and so is the first level when you press Play there.
- Multiplayer. A server would have to stream around every player, and a client mustn't take out what the server has put in.
- Colliders. A mesh you can stand on stays in the world, because we can't yet promise that the ground is there before you are.
- A light whose colour was changed by a script forgets that when it leaves and comes back.
- A level that's held back by the processor. We'd like to know.
