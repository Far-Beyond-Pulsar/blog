---
title: "A saved game is a diff of the level"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "save-games", "scenedb", "ecs", "level-streaming", "game-dev", "pulsar"]
description: "Our saved games write down everything that changed since the level loaded, as a patch of the level file, and nobody has to mark anything. The hard part was telling an object the player destroyed from one that had only been streamed out of memory. It hitches when tens of thousands of objects have changed, and no real level has been through it yet."
thumbnail: ./assets/thumb.jpg
---

There is a moment in our test for saved games where a box is falling. A Blueprint in a packaged game, with every plugin of the engine in it, calls Save Game while the box is in the air. Then it calls Load Game. The level loads again, the variables come back, and the box is in the air at the height it had, still falling at the speed it had.

Nobody told the save system about the box. There is no save class, no list of things to save, no tick box on the velocity.

That was the question we started from. When a player saves, do you write down what the developer marked, or everything that changed?

## Two answers

Unreal gives you an empty `USaveGame` object. You add the fields, you gather the values before saving and you put them back after loading. It's flexible and it's also a chore that never ends, since every new feature of the game has a saving half that somebody has to remember. The [SPUD](https://github.com/sinbad/SPUD) plugin makes it a lot better with an interface per class and a flag per property.

Skyrim has it the other way round. Its saves hold [change forms](https://en.uesp.net/wiki/Skyrim_Mod:Save_File_Format): for each object that differs from the game's data, a patch with flags for what differs. Drop an apple in a cave, come back forty hours later, and there it is. No designer ever marked that apple.

We went with everything. If something is saved that shouldn't be, you see it at once and there's a component to switch it off. If something isn't saved that should be, you find out from a player.

It's one constant, so a project can turn it round:

```rust
pub const SAVED_BY_DEFAULT: bool = true;
```

And a **Save Game component** on an object, or on a class, says otherwise for that object and everything under it. The nearest one wins.

## A patch, keyed by id

Everything in a level file has a stable id. So a save can be a patch of that file: these objects are gone, these are new and here is what they're made of, these values are different.

![The level file, plus the changes in the save, gives the level as the player left it. Untouched objects are not in the save](./assets/patch.svg)

The last line of the picture is the reason we like this shape. An object nobody touched isn't in the save, so it takes whatever the level says today. You ship the game, a player saves, you notice a rock blocking a door and move it. In the player's old save, the rock has moved. A save that wrote down every object would have kept the rock in the way for good.

It cuts the other way too. A value the player changed beats a newer level. A component field added after the save was made gets its default. A field that was removed is ignored. Script variables go through the same migration as when a script is reloaded.

Loading is then mostly a thing we already had. The save's header is read first, and a damaged file is refused there, with the running game untouched. The worker that reads the level file applies the patch before anybody sees the level, so physics and rendering never hear of an object that shouldn't exist. The changed values are written while the level comes in, a few per tick, and then the scripts start.

There's one small dance at the end. Every script has a `begin_play`, which sets up a new game: full health, empty inventory. It has to run, because it also finds the objects the script talks to. So the saved variables are put in, `begin_play` runs, and then they're put in again.

## Knowing what changed

To save the difference you could compare every object with the level file. With 20,000 objects that's slow, and it's slow at the worst moment.

Our scene database already keeps journals: a list, for each component type, of the rows that were written. The renderer uses them to upload only what moved. The save system became one more reader. Once per tick it reads the journals and remembers which objects have been touched since the level loaded.

When you save, only those objects are copied on the game's thread, and nothing is compared or written there. A worker reads the level file again, works out which values really differ, compresses the result and writes it beside the old save before swapping the two. The previous save is kept as well.

| Objects that change every tick, of 20,000 | Following the changes, per tick | Making a save, on the tick |
|---|---|---|
| 0 | 0.001 ms | 1 ms |
| 1,000 | 0.06 ms | 3 ms |
| 20,000 | 1.2 ms | 71 ms |

![Bars: 1 ms with no changed objects, 3 ms with 1,000, 71 ms with 20,000](./assets/cost.svg)

The last row is a visible hitch. At 60 frames a second, 71 ms is four frames. You need a level where twenty thousand things have been moved by the player to get there, but somebody will build it. Spreading the copying over several ticks would need a picture of the world that holds still while it's copied, and we haven't built that.

## Gone is not destroyed

Our levels can also [stream](/2026-12-24-streaming-made-flying-slower). Objects far from the camera leave the world and come back from disk when you get near.

Now look at the rule for destroyed objects. The level file has a barrel. The world doesn't. So the player destroyed it.

Or the player is standing 400 metres away.

To the save system these look exactly alike. Save the game at one end of a large level, and everything at the other end would have been recorded as destroyed. Load it, walk back, and the town is gone.

The reverse goes wrong too. A cell that streams in puts objects in the world that weren't there when the level loaded, which is what a spawned object looks like. Save now, and each of them exists twice after loading.

What saved us is that both kinds of event go through the same journals, and we control when the streaming happens. So the tracker reads the journals just before a streaming step and again just after it. Whatever is in between was done by the streaming, and is not an act of play. What the player destroyed stays destroyed, also after its cell has left.

![The journals are read just before and just after the streaming step. Changes between the two readings came from streaming and are not saved](./assets/journal.svg)

A third problem shows up on loading. The save says the guard at the far end has 35 health. The guard isn't in the world yet, so where does the 35 go? We could keep it on a list and apply it when the guard arrives, and then again when he has left and come back. Instead, any object the save speaks of never leaves. It's taken out of its cell when the level is split up, and it stays in the world. Its value is written once.

That has a price: those objects no longer stream. After forty hours of a player moving things around, a good part of the level may be permanent. We think that's the right trade for now, since a wrong guard is worse than a guard who takes up some memory.

## The levels you left

You go into a cave, kill what's in it, and walk out again. In most engines the cave is a different level, and a developer has to do something for it to stay cleared.

Since a save is a patch and a patch can sit in memory, leaving a level makes one. The level you walk out of is captured the way a save would be, minus the player and what the player carries, and kept. When you go back, that's a load from memory. When you save, the levels you left are written along.

It also has a trap that we wrote in bold in the documentation, because each developer will hit it once: **a New Game button has to call Forget All Levels.** Otherwise the second playthrough starts in a world where the cave is already empty. A level that remembers everything also remembers it for the next hero.

## Players who come and go

On a server the player isn't always there. Somebody logs out in the middle of the woods with a sword in their hand. What's saved?

When a player leaves, their controller and character are captured whole, with everything they carry, and put in a record under the player's identity. When they come back their objects are put into the running level under the ids they had, `begin_play` does its little dance, and the player stands in the woods again with the sword.

It gets interesting when the sword belongs to the level. It was lying on a table in the level file, and the player picked it up. While they're away, is the sword on the table? If you forget to think about it, the answer is yes, and it's also in their record, and next Tuesday there are two of them.

So we made a rule: a thing is in one place. What a player carries is gone from the level in a save, and it's in that player's record. When they come back and put it down, it's an object that play made, with the id it always had, and from then on it stands for the level's own. Ids are never given out twice, so an absent player's things can't collide with anything that was made while they were gone.

That took more tests than all the rest: leaving in every tick of an ongoing return, coming back into a level that has been left in the meantime, a save made with them there and loaded without them.

## The file

The unglamorous part, for completeness. A save is a header with a checksum, a small readable head for a load menu (which level, when, how long you've played), and the body as JSON compressed with zstd. JSON was the lazy choice and we've been glad of it. When something is wrong with a save you can look at it.

The new file is written next to the old one and swapped in whole. The one before it is kept. If the checksum doesn't match, that older one is loaded, with a warning. A file from a newer version of the game is refused and left alone, because the worst thing you can do to somebody's save is to understand half of it and write it back.

The engine never deletes a player's save. We have [a rule that everything on disk has a limit](/2026-12-08-everything-on-disk-has-a-limit), and this is the one folder where the limit only warns.

## What we checked

The tests build a level, change it in every way a save can hold, save, and load it into another run. Beyond that: a level that streams, saved far from where it started. A save made before the level streamed, loaded into one that does. Sublevels inside sublevels. Damaged files, truncated files, files from a newer version. And the box.

The server's saves came later and were tested with more violence. A server with a permanent world writes the same kind of patch every few seconds, and [a test kills it at random moments while its players trade](/2026-12-24-object-came-back-twice). That test found faults in the ordinary saves as well. A generator does random things to a world and compares a quick save, made from the journals, with a slow one that looks at everything. It found 14 mistakes, each of them needing several rare events in a row. Two or three were in the slow save too. We run 500 rounds now, about 12,500 comparisons, whenever that code changes.

:::compare
![The frame in which the game is saved](./assets/box-save.jpg)
![The first frame with the saved state in it, after the box had landed and the game was loaded](./assets/box-load.jpg)
:::


*Same height, to the pixel, and in the next frame it goes on falling. The faint outlines on the wall and the ground are from the frames before the load. Our anti-aliasing remembers a little.*

## What is not done

- It has not been tried on a real level, or timed on Windows. The numbers are from a synthetic world.
- Waits in progress are not saved. A script that was waiting five seconds starts over with its next event.
- What the physics engine keeps to itself, such as contacts, joint impulses and sleeping, isn't saved. Velocity is, which is why the box falls on.
- Clients in a multiplayer game can't save. The server can, for everybody.
- If a script changed an object that streams, and its cell left before you saved, the change is lost. The running game had lost it too.
- There's no tick box for a single variable, only for an object.
- The 71 ms.
