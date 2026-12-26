---
title: "A server tick took 1.16 seconds. Now it takes 10.6 milliseconds"
date: "2026-12-24"
author: ["Tuafo", "tristanpoland"]
tags: ["rust", "multiplayer", "networking", "replication", "scenedb", "lock-free", "performance", "pulsar"]
description: "With 250 players and 10,000 moving objects our multiplayer server managed not quite one update a second, and spent 84 to 94% of its time copying. It kept a private copy of the world for every player. Now players who stand near each other share the work, and 1,000 of them run at 30 updates a second. It has never run over a real network."
thumbnail: ./assets/thumb.jpg
---

We put 250 players on our server for the first time. They weren't people. They were 250 programs without a window, each with a real connection, looking round a flat world in which 10,000 objects walked about.

The server is supposed to update the world 30 times a second. A tick, one round of everything, has 33 milliseconds. It took 1,161.

Of the 250 players, 116 lost their connection, because a server that answers once a second looks a lot like a server that has died. 199 attempts to join got no answer at all.

We hadn't broken anything. This is what the server had always been like, with nobody there to notice. It had been written for a handful of friends in one level, and it did that well.

## Measure the boring thing first

Before that test we had a design for a better server and no idea how bad the present one was. We decided to build the measuring tool first, and to keep the design in the drawer until there was a table to hold it against.

The tool is called `net_bots`. One process runs the server a real game runs. A second one runs the players, which use the same connection code as a real client with no game behind it. Between them is UDP, over a wrapper that loses 5% of all packets in both directions and delays the rest by 40 to 50 ms. Objects walk about, some are destroyed and replaced every second, players leave and come back. The world gets larger with the number of objects, so a player always has about 100 in sight.

At the end everything stands still, and each player's picture of the world is compared with the server's. A fast server that's wrong is of no use to anybody, so the tool fails if a single object is missing, misplaced or left over.

This was the first table, on a four-core machine in the cloud that the players had to share:

| Players | Moving objects | Tick | Updates per second | Memory |
|---:|---:|---:|---:|---:|
| 50 | 1,000 | 21.3 ms | 30.0 | 61 MB |
| 100 | 1,000 | 39.2 ms | 24.0 | 79 MB |
| 250 | 1,000 | 136.7 ms | 7.3 | 163 MB |
| 50 | 10,000 | 233.5 ms | 4.3 | 163 MB |
| 100 | 10,000 | 507.5 ms | 1.9 | 260 MB |
| 250 | 10,000 | 1,161.4 ms | 0.9 | 554 MB |

Everything was correct. Every player who still had a connection ended with exactly the server's objects. It was just late.

Fifty players and a thousand objects is where it stopped being a 30 Hz server. And if you look down the last column, it isn't only slow. It takes ten times the memory for ten times the objects, *times* the players.

## 84 to 94% copying

The profile was not subtle. Between 84 and 94% of every tick was one thing: copying each changed object into each player's session.

The design was the obvious one, and we'd guess most first versions look like it. For each player the server keeps a record of what that player knows. When something changes, it's written into the record of every player who can see it. When it's time to send, each record is compared with what the player has confirmed, the difference is packed, and off it goes. It's easy to reason about. Loss is easy to handle, because each record knows what got through.

And the work is players times objects, for every tick, before a single byte is sent. If two players stand side by side they see the same things, and the server does everything twice.

![Before, each changed object was copied into every player's own record and encoded there. Now it is written once into the segment of its grid cell, encoded once, and the result is handed to every player in range](./assets/before.svg)

## One copy, or many small ones

The first idea was to swing all the way over. One shared state of the world, everything written once, and players only remember which version they last confirmed.

The second idea was not to have one shared state for the world, but segments per grid cell that need no lock, with a small and well bounded shared part. It's the shape some of the large systems for massive worlds use, where a cell is a thing you subscribe to.

On paper you can argue for either. So we prototyped both, with 5% loss, and both checked at the end that what a player decodes is exactly what the server has.

| Players, objects | One shared world | Segments per cell |
|---|---:|---:|
| 1,000 players, spread out | 4 ms | 4 ms |
| 5,000 players, spread out | 35 ms | 15 ms |
| 1,000 players in one crowd | 12 ms | 3.6 ms |
| Memory at 5,000 players | 108 MB | 190 MB |

The cells won where it counted, in the crowds and in the large worlds, and paid with 24 to 40% more bytes and with memory. The reason it wins is that work is shared between people who stand near each other. In a crowd, everybody wants the same cells.

We took the cells. (The bytes came back to haunt us, in [another post](/2026-12-24-prototype-five-times-faster).)

## How it works now

**The ground is a grid of 50-metre cells.** The objects in a cell are kept in segments of a few objects each, and a segment is a plain block of bytes: a fixed record per object, one after another. Positions are stored as whole steps from the corner of the cell, so they're as exact 100 km from the origin as next to it.

An object that walks over the edge of a cell changes segment, a little past the edge and not on it. Otherwise something standing on the line would change back and forth forever.

**The game's thread writes and hands over.** At the end of a tick it goes through what changed, writes those segments, and passes them to the network thread through a channel. That's its whole part. It takes no lock, and it never waits. If the network thread is behind by four ticks, the changes stay where they are until there's room, and by then they are newer changes. A slow network costs a bounded amount of memory and nobody gets old news.

**A second thread does the rest.** It keeps the last 32 versions of each segment. For each player it works out which cells are in range and which of them are due. For each segment, it compares the newest version with the version the player last confirmed, and packs the difference. And here's the trick: nearly all players near a cell have confirmed the same version. So the difference is worked out once per *version in use*, and the finished bytes are handed to everybody who needs them. In a crowd of 500, one or two comparisons serve all of them.

What's left per player is a copy, the encryption, and the send.

**Far things are sent less often.** A segment in the nearest third of the range goes out in every update, then in every second one, then in every fourth. Each player has a budget of bytes, and within it the most overdue goes first, so nothing starves at the back of the queue. The client shows things about three updates behind the server and moves them evenly in between.

**Nothing is sent twice.** When a packet is lost we don't repeat it. By the time we know, its content is old. The next difference is simply taken against the last version the player did confirm. The one case this misses is an object that stops moving, whose last packet is lost, and who then has no reason to be sent again. So something that has come to rest is sent once more, when its packet must be lost if it was going to be.

**Beside that stream is a reliable one** for the things that have to arrive: this object exists, this one is gone. A client makes an object when it has both, the introduction and the state, in whichever order they came.

![A grid of 50 m cells from above with a player in the middle. The 9 nearest cells are dark blue and go out 30 times a second, 13 around them 15 times, 21 at the edge of the range 7.5 times. 9 dashed cells just outside stay only if they were already in range](./assets/interest.svg)

## The same table again

| Players | Moving objects | Tick before | Tick now | Updates/s before | Updates/s now | Memory before | Memory now |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 50 | 1,000 | 21.3 ms | 1.3 ms | 30.0 | 30.0 | 61 MB | 48 MB |
| 100 | 1,000 | 39.2 ms | 1.1 ms | 24.0 | 30.0 | 79 MB | 48 MB |
| 250 | 1,000 | 136.7 ms | 1.2 ms | 7.3 | 30.0 | 163 MB | 52 MB |
| 100 | 10,000 | 507.5 ms | 8.7 ms | 1.9 | 30.0 | 260 MB | 100 MB |
| 250 | 10,000 | 1,161.4 ms | 10.6 ms | 0.9 | 30.0 | 554 MB | 104 MB |

![Line chart. Before: 233.5 ms at 50 players, 507.5 at 100, 1,161 at 250. Now about 10 ms from 50 to 1,000 players](./assets/ticks.svg)

Before, the line went up with the players. Now it's flat. The tick doesn't know how many players there are, since its only job is to write down what changed. About half of the 10 ms is the test itself moving 10,000 objects about.

The players' share went to the other thread, and that one does grow:

| Players, 10,000 moving objects | One update, network thread | Slowest 1% | Sent per player |
|---:|---:|---:|---:|
| 50 | 1.7 ms | 2.7 ms | 13.5 kB/s |
| 100 | 2.3 ms | 3.0 ms | 13.7 kB/s |
| 250 | 5.0 ms | 10.1 ms | 13.7 kB/s |
| 500 | 7.6 ms | 14.2 ms | 13.9 kB/s |
| 1,000 | 17.7 ms | 33.4 ms | 14.4 kB/s |

1,000 players and 10,000 moving objects ran at 30 updates a second, on about one core's worth of work and 121 MB. The players themselves kept up to three of the four cores busy at the same time, so the times in that table were measured in a crowded room. The slowest 1% at 1,000 players sits right on the limit, and we don't know where it would be on a machine that has only the server to run.

The same 250 players and 10,000 objects as a picture, with the slow second drawn to scale:

![Two bars at the same scale. Before, one tick took 1,161 ms, of which 1,094 were copying changed objects into every player's record. Now it takes 10.6 ms. Enlarged below: 4.2 ms finding what changed, 6.4 ms the rest, and 5.0 ms on a second thread, all well inside the 33.3 ms limit](./assets/tick-profile.svg)

## Where it falls over

With 50,000 moving objects it doesn't hold. The tick takes 47 ms and the server does 19.4 updates a second.

Half of that is the test moving 50,000 objects. The other half is the step that finds out what changed and writes the segments, 23 ms of it, and that runs on one thread. It could be cut up by cell, which is the kind of thing the cells are good for. We haven't done it.

The other uncomfortable case is everybody in one place. 500 players around the same 1,000 objects: the tick is fine at 1.2 ms, but each player gets 59 kB/s and the slowest 1% of updates take 29.7 ms. Sharing makes a crowd cheap to work out. It doesn't make it cheap to send, because everyone does have to be told about everyone.

## Two mistakes that were found by reading

The bots compare every object at the end of a run, so you'd think that's that. When it was all green we read the code once more, front to back, and found two faults.

The first is one that no run had shown. It needs a player who jumps. If you teleport across a level with more than 10,000 objects in it, more objects leave your view and enter it in one update than we had made room for. Bots don't teleport. Players in a game with fast travel do nothing else.

A nastier one was in plain sight. A test with four players on a bad connection failed about one time in three, and we'd got used to starting it again. When packets were lost in an unlucky pattern, the server decided that the line was much worse than it was, and sent far too little for several seconds. After the fix it passed ten times out of ten. A test that fails now and then is telling you about a case that happens now and then.

## Walking without waiting

A fast server doesn't make a game feel fast. If your line has 100 ms of delay and your character moves when the server says so, you press a key and a fifth of a second later your feet start.

So the player's own machine doesn't wait. It walks the character at once, and the server walks it too. Both do it in the same numbered steps of 1/60 of a second, from the same nine bytes: which way, where you look, jump, crouch, sprint. The server's answer says "after step 412 you stood here". If that's within a centimetre of where the player's machine had put the character at step 412, nothing happens. If not, the machine goes back to 412, takes the server's position, and plays every later step again.

The nine bytes have no position in them and no speed. That's deliberate. A client can't tell the server where it is, only what it would like to do, so a client that lies about its walking speed gets walked back. It also can't ask more often than time passes. The server plays the asks at no more than 1.05 times its own clock.

We ran a dedicated server with four clients over a line with 100 ms of delay each way and 5% loss, and had them walk, sprint, jump and crouch:

| | |
|---|---|
| Your own character starts to move | in the same tick as the key |
| Corrections in 6 seconds of walking and sprinting | 1 a player, for the fall at the start |
| Your own character once it stands | exactly where the server has it |
| The others once they stand | within 2 mm, which is the size of the steps we send |

The one correction is when the character drops to the ground at the start. When there is one, you don't see a jump. What's drawn slides over to the right place, and has covered half the distance in a tenth of a second.

What this doesn't do is guess about others. If another player bumps into you, your machine didn't see it coming, and you get a soft pull. Other players are shown 100 ms in the past, and the server doesn't yet rewind time to check a shot against what you saw.

## 10,000 people who think

All the numbers so far had objects that walk in straight lines. Games have people.

We replaced the 10,000 objects with 10,000 of our NPCs in a town of houses, one in four a guard on a round and the rest out for a walk, with about 700 in each player's sight. With 250 players, one tick took 54.5 ms, and the server did 18 updates a second. A good part of it was people deciding to go on doing what they were doing: 14 ms a tick, for NPCs in which nothing happened.

Now they decide when something happens. They see somebody, they arrive, a timer runs out, a door opens. In between they walk.

| 250 players, 10,000 NPCs | Before | Now |
|---|---:|---:|
| Tick | 54.5 ms | 22.8 ms |
| Slowest 1% of ticks | 72.5 ms | 32.5 ms |
| Updates per second | 18 | 29.9 |

32.5 out of 33.3 is a server with nothing left over. It's also a bad case on purpose, since with 250 players in one town nearly every NPC is near somebody. How an NPC got that cheap is [a post of its own](/2026-12-24-ten-thousand-people).

## A server without a renderer

For a long time our engine couldn't be built without its renderer. A mesh component has a material, a material has a pipeline, and there you are, linking a graphics API into a program that will run in a rack.

The dedicated server is a second small package around the same game code, without a feature called `client`. That feature is what pulls in the window and the renderer, and what tells each plugin whether to bring its graphics half. All 29 plugins build without it. What's left of the renderer is 16 tiny crates which hold default values, since a component still has to know what its own fields start at. They link nothing.

It saves 16 to 19 MB of memory and, more to the point, it starts on a machine with no graphics driver. The package leaves out textures, sounds and materials too. Meshes have to stay, since the physics makes its walls out of them.

One detail we got wrong in our heads first: what a server should do when it falls behind. The obvious thing is to catch up by running the missed ticks in a burst. That's how a short hiccup becomes a long one, because the burst takes time and more ticks are missed meanwhile. When ours is more than 250 ms behind it lets that time go and says so in the log.

## Slow lines and fake players

A server that's fast on a good connection can still drown a bad one. If a player's line takes 10 kB a second and you send 16, the rest queues up in a router somewhere, and what arrives is seconds old. So the transport learned to notice, and to send less.

| 100 players, a line of 10 kB/s each | Without | With |
|---|---:|---:|
| Sent to each player | 16.1 kB/s | 6.8 kB/s |
| Half of what they see is at most this old | 500 ms | 100 ms |
| 99% of it is at most this old | 2,700 ms | 800 ms |

Less than half the data, and three to five times fresher.

Then the other kind of bad day. Anybody can send a server packets that say "hello, I'd like to join" from an address that isn't theirs. We sent 200,000 of those a second while 200 real players were on, some of whom left and came back. Rejoining took 366 ms for half of them, against 364 without the flood. Nobody lost a connection. The network thread was busier, 15.5 ms against 3.5, and nearly all of that was reading the junk.

That works because the server remembers nothing about a stranger. It answers with a cookie, a number that only it could have made, and starts to spend memory on you when you bring it back. TCP has done this against the same attack for thirty years, and [QUIC](https://www.rfc-editor.org/rfc/rfc9000#name-address-validation) does it with a token.

If you run a server with a flood like that on Linux, look at `net.core.rmem_max`. With the 208 kB many systems have, the socket's buffer fills with junk while the server is sending, and real packets go in the bin with the rest.

It asks for the cookie always, also on a quiet day. Asking only under attack would save an honest player one round trip. It would also give the server a second way of letting people in, which nobody would ever test until the day it was needed.

Lost packets turned out to be a poor measure of a bad line, too. A radio link can lose 20% of everything whatever you send, and if you slow down for that you slow down forever. What we watch is the queue. When a round trip takes 30 ms longer than the shortest of the last ten seconds, our packets are standing in line somewhere, and we send less than arrives until the line is gone. And if sending less for five rounds hasn't changed anything, the queue belongs to somebody else in the house, and we go back up.

## 3,300 lines lighter, for a while

The old sessions, interest maps and per-player senders went, with their tests and benchmarks. Nothing else had used them.

And soon after that we replaced a good part of the new code as well, because it turned out that our scene database had been able to do the job all along, in a way, almost. [That's the next story.](/2026-12-24-prototype-five-times-faster)

## What is not done

- It has never run over a real network. All of these numbers come from one machine talking to itself, with loss and delay made by a program.
- The players shared the machine with the server. A server of its own would be faster, and we don't know by how much.
- A steadily moving object still changes in every update. If we sent its velocity, a client could work out the next positions by itself.
- One system call per packet. We tried Linux's way of handing over many at once, and it saved less than 10% of a send.
- 50,000 moving objects.
- A player on an older build can't join a newer server. The protocol has a number, and it has to match.
