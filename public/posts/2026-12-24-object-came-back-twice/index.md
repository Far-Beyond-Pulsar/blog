---
title: "One object in 10,000 came back twice"
date: "2026-12-24"
author: ["Tuafo", "tristanpoland"]
tags: ["rust", "multiplayer", "distributed-systems", "persistence", "testing", "networking", "pulsar"]
description: "We ran one game world on servers that kept dying, 59 of them in fifteen minutes. No player lost a connection. One object existed twice. It took every server writing down every object's history to find out that a server had mistaken its neighbour's things for its own. It all ran on one machine, at two updates a second."
thumbnail: ./assets/thumb.jpg
---

The run had taken fifteen minutes and gone better than we had a right to expect. 10,000 players in one world. The world cut into zones, each on a server of its own. A program that kills a server every few seconds, for no reason, while the others carry on. 59 servers killed. Not one player lost their connection.

Then the last step of the test, which counts. There should have been 10,000 objects. The count was off by one.

One object in 10,000, after 59 deaths, sounds like a rounding error. In a game it's somebody's sword. And "one in 10,000" isn't how it works anyway. The fault either exists or it doesn't, and if it does, it'll find the item that somebody spent a year on. We ran it again, rougher, with a kill every four to eight seconds, and it doubled 7 objects out of 2,000.

This is what happens to the map in such a run. We recorded it later, over four minutes and with the fault fixed. The crowd walks to one end of the world and then to the other. 15 servers died, 13 of them while we were recording. Nothing was lost and nothing was there twice.

![Time runs to the right and the world from west to east runs up. Borders appear where the crowd is and disappear where it has left, between 2 and 6 zones at once. 13 crosses mark servers that were killed, and the zone goes on after each](./assets/split-map.svg)

## The setup

A world too big for one server is cut into zones. Each zone has one server that decides what happens there. Players don't connect to those servers. They connect to a gateway, which shows them all zones as one world, so walking from one zone into the next is not an event for them.

A server of a zone does three things that matter here.

**It keeps its zone in a store.** Every few seconds it writes what has changed: which objects of the level are gone, which moved, which are new. If the server dies, the next one reads the level file and then the store, and carries on. This is [the saved game that is a diff of the level](/2026-12-24-saved-game-is-a-diff), kept up to date all the time.

**It hands over what leaves.** When something walks out of the zone, it goes to the neighbour in a numbered parcel. The object leaves this world in the same write that puts it in the parcel. The parcel is sent once that write is on the disk, and thrown away once the other side says that it's on *its* disk. At any moment, if you add up the worlds and the parcels, the object is there once. We'd tested that rule alone with a million moves, with random crashes and lost messages, and then with three real game worlds: 1,000,041 moves, 4,639 crashes, nothing lost and nothing doubled.

**It knows what stands just across the border.** If there were nothing beyond the edge, a guard at the border would see an empty field, and a ball would roll through a wall that's 10 cm on the other side. So the neighbour sends copies of what stands within 50 metres. Scripts can find the copies and bodies bump into them. The copy isn't run and it isn't owned. It's a picture of something that lives next door.

We were proud of all three. They'd each been tested hard. And together they made a second sword.

## 7 of 2,000

The rough run was a gift. A fault you can reproduce in seven minutes, 7 times in 2,000, is a fault you can catch.

The first idea was to look at the parcels, because moving is where things get lost. We read that code again and couldn't find anything, which fits with the million moves it had survived.

So we made the test tool say more. Before, it had said "one too many". Now it names each object that is lost or doubled. Then we had every server write down the history of every object: came with the level, loaded from the store, left in parcel 118, arrived in parcel 7, written as gone, written as there. It's a silly amount of log. We ran it until it happened again and read one object's life from the start.

![An object leaves the east zone for the west one. The west server sends a copy back across the border. When the east server restarts and writes its whole world, it takes the copy for its own object and forgets that the object is gone. After the next restart the level's object comes back in the east while the real one is in the west](./assets/border.svg)

A server also knows what stands just across its border, and when it wrote down what had left, it counted those as its own. That's the whole fault.

Step 4 needs a closer look. In normal running a server writes only what changed, and nobody had touched this object, so the store went on saying "gone". But the first write after a start is a whole one. The new server can't know what the last one had written and what it had only been about to write, so it goes through everything the level had and asks the world: is it here? The world has an entity by that name. It's a copy, but the question wasn't "is it mine".

So "gone" was erased. Nothing looks wrong. The object still exists once, in the west. The east has a copy, as it should. You could stop the test here and count, and the count would be right.

Then the east's server has to die a second time, while the object is still in the west. The next one reads the level file, where the object is, and the store, which no longer says that it left. And there it is again, standing where the level designer had put it.

Two crashes of the same zone, with an object from the level that had walked out of it and stopped within 50 metres of the edge. Each of the three parts was right on its own terms. The store was right that something with that name was in the world. The copy was right to be there. The move had been perfect. We hadn't asked the one question that needs all three at once.

The fix is a function with a long name for a short question:

```rust
/// The object `id`, unless what is there of that name is only a copy of what
/// another server keeps: here it is as gone as before.
pub(super) fn kept_here(world: &World, id: &str) -> Option<Entity> {
    let object = world.entity_for(id)?;
    world.get::<Copied>(object).is_none().then_some(object)
}
```

And a test named `a_zone_knows_what_stands_across_its_edge`, which fails without it and takes a fraction of a second, against the fifteen minutes it took to see the thing the first time.

## The herring

There was a second symptom in those runs, and for some time we were sure that it had the same cause. Players still saw objects that had been removed.

It would fit so well. A server thinks a dead object is alive, so it tells the players about it. We fixed the first fault and ran again, and some players still saw removed objects.

It was the test. At the end of a run it stopped everything, compared what each player saw with what the servers had, and counted differences. It closed the servers before the last news had got to the players. The news of a removal was on its way, and the test asked before it arrived.

We'd like to say that we checked the tool first. We didn't. We "fixed" something in the server for it, and the fix wasn't enough because there was nothing there to fix.

## The same run again

| 10,000 players, 10,000 objects, 15 minutes | First run | After the fix |
|---|---|---|
| Zones cut in two | 18 | 18 |
| Zones joined again | 17 | 16 |
| Servers killed | 59 | 59 |
| Directors killed (the program that draws the borders) | not kept | 11 |
| Connections lost | 0 | 0 |
| Objects lost or doubled | 1 | 0 |

Then the rough ones, four runs of seven minutes, with a server killed every four to eight seconds. 308 servers and 59 directors died. Nothing was lost and nothing was doubled. Of all the objects that players had in view at the end of the long run, 224,141 of them, none was wrong.

When a server dies, its zone stands still for its players until another one has taken over. That took 1.0 seconds at the median and 8.1 seconds at the worst. For that you need a spare server that is doing nothing. With none left, the zone waits.

## Who decides where the borders are

The kills are half of this test. The other half is that the borders move.

A world doesn't have the same number of people in every corner, and the busy corner changes. So one more program, the director, watches how much each server has to do. When a zone's server uses more than 70% of its time for five seconds, the zone is cut in two, at the place where both halves have about as much to do. When a zone is quiet for a minute, its ground goes to its neighbours and its server goes back to waiting.

In the test, all 10,000 players are drawn to one corner of the world and then to the one across. That's what made the 18 cuts. In a simulation of the decisions alone, a whole day of crowds and crashes, there were up to 39 zones at the busiest hour and one again at the end. That simulation takes seconds. The director's code knows no clock, no network and no disk. It gets told what time it is and what has happened, and answers with what to do. We'd recommend that to anyone who writes a program that makes decisions about other programs.

It sounds dangerous to change who owns the ground while people walk on it, and with servers dying in the middle of it. The reason it isn't is that the director has no say in what is safe. All it does is change the map. Whatever stands on ground that has changed hands leaves in parcels, by the rules it would have left by if it had walked. If two servers go by different maps for a moment, an object may travel twice. It can't be in two places, since each store has one writer and a parcel is only thrown away when the other side has it on disk.

So when the director itself is killed, nothing much happens. The world is played on with the borders it has. The only thing missing is somebody to replace a server that dies in the meantime, and when the director is started again it waits a few seconds, counts who's there and goes on.

A border rests for 15 seconds after it has moved. Without that, two neighbours with about the same load would push the same field back and forth all evening.

## Trades

The object that came back twice was scenery that had wandered off. What people really worry about is trades. I give you the sword, you give me the gold, and the power goes out.

On one server, the rule is that a trade that runs in one tick is written in one transaction. After a crash it's there for both or for neither. If a game wants to tell its players "done", it asks for a save and waits until the disk says it has it.

The test for it is simple and unkind. Players trade all the time, and the test tool kills the process at a random moment, starts it again and compares. The tool keeps its own list of the trades that were confirmed. Every one of them must be there, and none of them in half.

We did that 1,000 times with a file as the store, and 1,000 times with Postgres. 164,674 trades were confirmed, and none was lost, doubled or in part.

![Log bars: confirmed trades 164,674 with 2,000 kills; moves between three game worlds 1,000,041 with 4,639 crashes; moves between three real processes 151,963 with 1,000 kills](./assets/kills.svg)

One thing the kill test found had nothing to do with servers. A player takes an object that belongs to the level, puts it back, takes it again, and the game is saved. After loading, it was there twice, in the player's hands and on the shelf. That fault was in ordinary saved games on one machine, and a lonely player with bad luck could have had it.

A last limit, and a game has to know about it. A trade between two players who stand in different zones isn't one step. Each server writes its own half. Bring both to one zone first, or make it two trades that can each be undone.

## How much of this to believe

All of it ran on one machine with four cores: every server, the gateways, the director, and 10,000 players. So the world was sent about twice a second and not thirty times. Each player had about ten objects in sight, and no character of their own. It says that the bookkeeping is right when servers die. It says nothing about how the thing performs, and we didn't try 10,000 players at full rate, because that needs several machines.

There's a reason we still trust a slow run for this. The faults are in the order of events, and killing things at random on a machine that's far too busy gives you some terrible orders. A comfortable machine would have hidden it for longer.

## What is not done

- Servers on different machines. Every byte so far has gone over a loopback.
- Cutting the power. A kill ends a process, but the disk is still there and so is its cache. Both stores wait for the disk to say that it has the data, and that's as good as the disk's word.
- Windows and macOS.
- A trade across a border as one step.
- A crash loses what happened since the last write, up to 5 seconds. A game that can't live with that asks for a save at the moments that matter.
