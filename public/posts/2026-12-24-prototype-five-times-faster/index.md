---
title: "Our prototype was five times faster. The server gained one millisecond"
date: "2026-12-24"
author: ["Tuafo", "tristanpoland"]
tags: ["rust", "multiplayer", "replication", "scenedb", "benchmarking", "networking", "fuzzing", "pulsar"]
description: "We replaced bit-packed network updates with plain changed bytes and their offsets. Alone in a benchmark it took 7.9 ms where the old code took 43.6. In the full server, packing was a sixth of an update, and it gave back about one millisecond of 25. Every player gets a fifth more traffic. We merged it anyway, for a different reason."
thumbnail: ./assets/thumb.jpg
---

SceneDB is our scene database. It holds every object, it tracks every change, and it has a module named `replication`, which is there to send those changes over a network.

Our [new multiplayer server](/2026-12-24-server-tick) didn't use it. It asked SceneDB what had changed, and then ran its own code to decide who needs it, pack it and send it. SceneDB's replication module was sitting next to it, and nothing called it.

So we had two systems for the same job. One of them should go, and it seemed clear which one. This post is about how we chose, what a byte diff is and how to read one safely, and why a part that got five times faster took one millisecond off the whole.

## First round: ours wins, and it isn't close

Before throwing out a module you measure it. One region, 2,500 objects, about 90 of them in each player's sight, on four cores:

| | SceneDB's module | The server's own |
|---|---:|---:|
| 250 players, one update | 11 ms | 1.8 ms |
| 250 players, sent to each | 4.7 kB | 0.6 kB |
| 1,000 players, one update | 39 ms | 3.6 ms |
| 1,000 players, sent to each | 4.8 kB | 0.6 kB |

There was more. Its object ids start from zero on every server, so two servers would use the same id for different things. It told every player about every object that appeared anywhere. A lost packet wasn't repaired. That looked like the end of the matter.

It wasn't, because of what we hadn't asked: what was this module *meant* to do? It was meant to send a binary diff, the bytes that changed and their offsets. We hadn't seen it send one. So we went looking, and there was one. A type called `DeltaCompressor`, in the same module, that took an old value and a new one and wrote only what differed. It existed, it had tests, and nothing called it. A field marked "delta compressed" was sent whole, exactly like a field that wasn't marked. We had measured the module without its main idea.

If you compare two designs, make sure that you're running both of them. A result of six to one is a reason to look again, not to stop.

## What the delta compressor did

We connected it and gave it three easy questions.

**Send a position.** We sent `(1, 2, 3)` and got `(1, 2, 0)`. No error. It could handle values of up to 8 bytes, a position is 12, and it dropped the rest without a word.

**Lose a packet.** We sent 100, 90, 80, 70 and threw away the packet with the 90. The client should have ended at 70. It read 100, then 110, then 120. Each difference was added to whatever the client had, and after one gap the client had the wrong thing for good.

**Add a component to an object that already has it.** The change was recorded with the wrong contents.

Connected as it was, it took 95 ms for 1,000 players and sent 6.2 kB to each. That's slower and larger than without it.

So the first verdict had been right about the code and wrong about the idea. Because once we'd written down what a byte diff with offsets *should* be, it looked very good.

## Bytes and offsets

The server's own format packed bits. A position is a whole number of steps from the corner of its cell. The difference to the last confirmed one is usually small, so it goes out in as few bits as it needs, then the rotation, then the next object. That's dense. It also means that every value has to be taken apart and put together one bit at a time, by code that knows what each field is.

A byte diff knows nothing. An object's state is a block of bytes. Compare the new block with the old one, and write down which bytes differ, as an offset, a length and the bytes.

![A 14 byte record in two versions. Three bytes at offset 0 and one byte at offset 9 differ. The diff is a one byte head and three bytes, then a one byte head and one byte: six bytes](./assets/bytes.svg)

Two things follow. Comparing eight bytes at a time is about as fast as a computer does anything:

```rust
/// One bit for each byte of `word` that is not 0, the lowest byte first.
fn set_bytes(word: u64) -> u64 {
    const LOW: u64 = 0x7f7f_7f7f_7f7f_7f7f;
    let high = ((word & LOW) + LOW | word) & !LOW;
    (high >> 7).wrapping_mul(0x0102_0408_1020_4080) >> 56
}
```

And the diff can be shared, since nothing in it depends on who it's for. The two together, in a test version that used the grid as an index and sent changed bytes:

| Players, objects | Server's own | Bytes and offsets | |
|---|---:|---:|---|
| 1,000, 2,500 | 3.6 ms | 1.2 ms | 3.0 times |
| 1,000, 10,000 | 6.9 ms | 1.6 ms | 4.3 times |
| 5,000, 50,000 | 43.6 ms | 7.9 ms | 5.5 times |

Three to five times faster. That's the kind of number you write a title about.

## A client that reads offsets off the wire

Before going any further we had to answer another question. Byte diffs are scary. Can you guard against going out of bounds without giving the speed back?

Look at what the client does. It takes a number off the network and writes bytes at that offset into its memory. This is the recipe for half of the famous security holes there are. If the offset says 4,000 and the record is 14 bytes long, a language without checks writes over something else, and a person who can send you packets can choose what.

Rust checks every slice, so the worst case is a refused packet. But where the check goes still matters, for a reason besides safety. Suppose a packet has ten changes and the seventh is nonsense. If you check each as you go, six have been applied by the time you notice, and the client is now in a state the server never had.

So it goes through the packet twice. The first time it only reads: is each run inside the record, are they in order, do they not overlap, does the packet end where it says. Not a byte is written. If all of that holds, the second pass writes, into the client's own copy and never straight into the world.

```rust
if offset < end || offset + length > size {
    return Err(ReadError::Invalid);
}
```

"In order and apart" does more than it seems to. It means a diff can never be longer than what it can say, so nobody can send a small record with a million tiny runs in it.

The check costs 1.3 µs a packet. For a client with 100 objects in sight that is about 0.05 ms per *second* of play. We sent it 416,000 made-up and damaged packets with no crash and no write outside the block, and then ran real connections with 5 to 20% loss and 60,000 broken packets mixed in.

Both sides also compare a fingerprint of the layout when a player joins. If the client thinks a record is 14 bytes and the server thinks 16, that's the end of the conversation, and a much better one than the alternative.

## Then we put it in the server

Then we moved the new system into SceneDB, made the game's server use it, and ran the same load test as always. 1,000 players, 10,000 moving objects, 5% loss, 30 updates a second. Before and after, one after the other on the same four cores.

| Players | Objects | Finding changes | One update | Sent to each player |
|---:|---:|---:|---:|---:|
| 100 | 1,000 | 0.49 → 0.41 ms | 1.9 → 1.9 ms | 12.4 → 15.2 kB/s |
| 500 | 10,000 | 4.42 → 3.60 ms | 9.4 → 8.5 ms | 13.8 → 16.9 kB/s |
| 1,000 | 10,000 | 5.78 → 4.96 ms | 20.5 → 19.5 ms | 13.7 → 16.6 kB/s |
| 500 in one crowd | 1,000 | 0.46 → 0.37 ms | 11.0 → 9.2 ms | 39.0 → 45.6 kB/s |
| 50, lines of 10 kB/s | 1,000 | 0.58 → 0.45 ms | 1.6 → 1.6 ms | 7.2 → 7.4 kB/s |

20.5 to 19.5. One millisecond.

![Bars: prototype 6.9 ms before and 1.6 after; full server 20.5 before and 19.5 after](./assets/truth.svg)

And a fifth more traffic for everybody whose line has room for it.

## Where the other milliseconds are

The prototype wasn't wrong. It measured what it had in it. We knew what it left out: simulation, encryption, sockets, messages about new objects. No priorities, no byte budgets, no handling of loss. Confirmations arrive at once.

All of those are work the real server does for each player. It sorts what's due by how overdue it is. It fills a budget. It encrypts every packet with that player's key. It makes a system call to send it. It reads the confirmations that come back, and notices the 5% that don't.

Do the arithmetic with the prototype's own numbers. It saved 5.3 ms. Had all of that arrived, 20.5 would have become about 15. What arrived was one. And even that one was a single run, with the players on the same cores as the server, so it could have been luck. (The extra traffic isn't luck. Bytes don't have a bad day.)

So we built both versions again and ran them in turns, three times each, and this time we wrote down where an update goes.

![Stacked bars. Packed bits: reading 5.3 ms, deciding 7.9, comparing and packing 4.1, putting packets together and sending 8.4. Changed bytes: reading 5.4, deciding 5.5, comparing and packing 3.2, sending 7.6](./assets/where-time-goes.svg)

| One update, average | Packed bits | Changed bytes and offsets |
|---|---:|---:|
| Reading what players say | 5.3 ms | 5.4 ms |
| Deciding what each one is due | 7.9 ms | 5.5 ms |
| Comparing and packing | 4.1 ms | 3.2 ms |
| Encrypting and sending | 8.4 ms | 7.6 ms |
| All of it | 25.6 ms | 21.7 ms |

Comparing and packing is the part the prototype was about. It was 4.1 ms of 25.6, a sixth. Making it free would have saved a sixth. We made it a fifth faster and saved 0.9 ms. The sharing we'd built before, where one packed segment serves everybody nearby, had already taken most of the cost out. We had made a cheap step cheaper.

The surprise is the line above it. Deciding who is due what got 2.4 ms faster, and no prototype had promised that. When the code moved, we also tidied how it finds the cells around a player: distances are compared as squares, without a square root for each cell, and lists that are both in order are walked side by side where one used to be searched for every entry of the other. We think that's what it is. We haven't taken it apart to be sure. But the tidying that nobody measured gave more than twice as much as the idea we'd built a prototype for.

In all three pairs the new version was faster, by 1.6 to 4.8 ms in the median update. So the gain is real, and our first run had caught only a part of it.

This is not a new lesson. A benchmark of a part says how fast the part can be. The gain is that, times the share the part had, and you don't learn the share from the benchmark. So ask for the share first. We could have had this chart before we wrote a line of the prototype, because the server has kept these times all along.

## Why we merged it

We hadn't started this to make it faster. We'd started because there were two of them.

Now there's one. The game's own system went out with its tests and its benchmark, 3,300 lines. The core lives in the scene database, where a program that isn't a game can use it as well. A new kind of field needs no new packing code, since a byte is a byte. The part that reads data from strangers has got simpler, and that part is where simple is worth the most.

And against that, 16.6 kB a second per player where it used to be 13.7. For 1,000 players that's 2.9 MB a second more out of the server. On most hosting it's a bill, and somebody will send it to us. When a player's line is the limit the budget holds and they get 7.4 instead of 7.2, so nobody on a bad connection notices.

If the traffic starts to hurt, a bit packer can go behind the diff, for the few fields where it pays. We'd measure that one in the full server.

## What is not done

- A real network, again. One machine, simulated loss and delay.
- Deciding what each player is due is now one of the two largest parts, and nobody has worked on it on purpose yet.
- All of these runs had the players on the server's own four cores. On a machine of its own the times would be different, and probably lower.
- Rotations change in most of their bytes when an object turns slowly. A format that knows it's a rotation does better, and ours doesn't know.
- Players on the version before can't join, since the format changed.
