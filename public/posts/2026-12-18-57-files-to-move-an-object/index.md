---
title: "It took 57 files to move an object while the frame reads it"
date: "2026-12-18"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "scenedb", "ecs", "concurrency", "multiplayer", "collaboration", "editor", "performance"]
description: "A Pulsar level sits behind one reader-writer lock, and moving one object meant taking all of it. Shared editing made that hurt and multiplayer would make it worse. Why SceneDB's per-row writes sat unused, how making Transform a cell turned every plain read into a compile error, what it costs and where it stops."
thumbnail: ./assets/thumb.jpg
---

This is one of a set of posts about Pulsar, released together.

- [We joined a full project from an empty folder](/2026-12-18-joined-from-an-empty-folder): how a second editor gets the project, and why it can't touch anything until it has it.
- [Moving an object took 150 ms to show up on the other screen](/2026-12-18-150ms-to-move-an-object): where the lag in a shared level was, and the netcode that replaced it.
- [Everyone in the same Blueprint](/2026-12-18-everyone-in-the-same-blueprint): sharing graphs and other editors' documents.
- [Editing one object shouldn't stop the whole scene](/2026-12-18-editing-one-object): how one row is written while others read it, and what the editor writes that way.
- This one: why the editor needed it, the readers that had to change, and what it costs.
- [Every light in Helio now goes through one path](/2026-12-18-every-light-one-path): the renderer's lighting rebuilt around a single path.

At 9:27 on the morning of 18 December we committed a change to make the editor hold its scene lock for less time, and ended the message with a sentence we didn't like writing: writes stay exclusive, because SceneDB's shared writes need every reader of the component to use shared reads first. SceneDB, our scene store, had been able to write one row from any thread since the day before. The editor couldn't use it.

By 10:54 there was a commit that did. It touches 57 files in the engine repository, and 18 plugin repositories have a commit of their own. This is why we went to that trouble.

## One lock

A Pulsar level lives in a SceneDB world, an archetype ECS, and everything that wants it shares one `Arc<parking_lot::RwLock<SceneDb>>`: the panels, the renderer, the play-mode runtime, the collaboration thread. Any number of readers or one writer. It is a sensible first design and it carried us a long way.

It gets worse in a particular way as writers are added. SceneDB has a stress program, `shared_hammer`, in which writer threads store 32-byte values into their own entities while one thread reads and another plays the renderer. Through an `RwLock` with `get_mut`, one writer managed 15.61 million writes a second and eight managed 3.75 million. The writers never touch each other's data. They queue anyway, and the cores you add go into the queue.

## Other people in your level

What pushed it from untidy to urgent was [shared editing](/2026-12-18-150ms-to-move-an-object). When someone else drags an object, their positions arrive on a network thread, which smooths them and writes them into your world. It steps about 2,000 times a second, so it caps those writes at one every 8 ms, 125 a second. Each one needed the write lock that the renderer also wants every frame, so the net thread waited at most 2 ms and then gave up on those samples. The editor counts how often, in a number called `scene_lock_skips`.

Edits that aren't drags are heavier. A changed property or component is compared and rewritten, and the comparison re-encodes every component on the object. On a 2,000-object scene, mean of 200 calls:

| components on the object | read | write of an unchanged object |
|---:|---:|---:|
| 1 | 13 us | 39 us |
| 16 | 188 us | 295 us |
| 64 | 1.23 ms | 1.70 ms |
| 256 | 6.14 ms | 7.70 ms |

Real objects have a handful of components. At 256, one remote edit holds the whole level for close to half of a 60 Hz frame.

Multiplayer in a running game would be the same shape with more of it: a server or a client applying state for many moving entities every tick is exactly a lot of small writes to rows that have nothing to do with each other.

## Shorter holds first

The 9:27 commit is the cheap half, and worth doing whatever else happens. A remote node is now compared under the read lock and only the differences are written, so a move writes the `Transform` and doesn't reinsert the name and visibility along with it. Selection outlines from other people are worked out under the read lock too. And the renderer used to take the write lock every perspective frame to ask the level's content where the ground was, for the near and far planes. Most levels have no content that answers. It now asks, under the read lock, whether anyone would.

## The readers were the problem

SceneDB's first shared access, from 17 December, had a `SharedView` for writers: a world with `get` and queries taken away. That kept a writer safe from anything going through the view. It did nothing about everyone else, who held the ordinary read lock and called `world.get::<Transform>(e)`, which returns a plain `&Transform`. A plain reference promises Rust that the value will not change while you look at it. A writer storing into that row at the same moment is a data race, however carefully the writer behaves.

We could have written "don't do that while shared writers exist" in a document. The editor has readers in the renderer, the panels, scripting, the scene inspector and more than a dozen plugins. So the rule went into the type.

![Before, world.get returns a plain reference whose fields are read one at a time; after, it returns a wrapper whose only read is load, a whole consistent copy](./assets/type-rule.svg)
*The same call, before and after.*

`Transform` is now a cell around the value it used to be:

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
#[repr(C)]
pub struct TransformValue {
    pub position: [f64; 3],
    pub rotation: [f32; 3],
    pub scale: [f32; 3],
}

// SAFETY: `Copy`, no handles, 24 + 12 + 12 bytes with no padding.
unsafe impl pulsar_scenedb::SharedPlain for TransformValue {}

pulsar_scenedb::shared_component! {
    #[derive(Clone, Debug, Default, PartialEq)]
    pub struct Transform(TransformValue);
}
```

You can still `get` it, and you get a `&Transform`, but there is nothing in it to read except `load()`, an atomic copy of the whole value. `t.position` no longer compiles. With `&mut World`, which no shared writer can coexist with, `get_mut()` hands out the plain value with no atomics at all. Queries through `&World` became read-only, and the `&mut` patterns moved to `query_mut`.

This is what made the migration tractable. We had written a list of reader sites by searching, and the list was wrong in the way such lists are; an earlier version had missed the plugins entirely. With the cell, the compiler holds the list. Most of the 57 files are one line repeated: `.load()`, then use the local. Load once, because two loads can see two different writes.

It also meant we didn't have to replace the lock. SceneDB has a `SharedWorld` with its own reader and writer gate, and an earlier version of our plan swapped the engine's `RwLock` for it, which would have changed a type named in about fifty files. It turns out a read guard is enough: `scene.read().world.shared_view()` is the writer handle. The lock stays. A transform write just sits on the reader's side of it now, next to the renderer's GPU flush.

[The other post](/2026-12-18-editing-one-object) goes through how the row write works and which of the editor's writes use it.

## What it measures

One desktop: Ryzen 9 9950X3D, 16 cores and 32 threads, RTX 4090, Windows 11, release builds. `shared_hammer`, 64 entities, each writer on its own, 1 second per cell. No run reported a torn read or a lost write.

![Bar chart of writes per second at one and eight writers: the write lock falls from 15.61 to 3.75 million while shared writes rise from 27.05 to 224.80 million, and stay above 137 million with journal, GPU mirror and change tracker attached](./assets/writes.svg)
*Grey is a lock around the whole world.*

| writes/s, millions | 1 writer | 8 writers |
|---|---:|---:|
| `RwLock` write lock, `get_mut` (before) | 15.61 | 3.75 |
| shared write | 27.05 | 224.80 |
| + coalesced journal | 30.24 | 186.19 |
| + GPU mirror | 21.22 | 157.50 |
| + mirror + change tracker | 20.36 | 137.85 |
| bevy_ecs behind `RwLock<World>` | 11.92 | 5.09 |
| raw seqlock array, no ECS | 71.58 | 658.68 |

The last shared row is the closest to how the editor's scene is built. The Bevy row is what a thread outside its scheduler can do, which is to take a lock; it says nothing about systems inside the scheduler. A bare array of seqlocks is still several times faster than we are.

The frame thread in the hammer also records how long it waited for exclusive access. At eight writers the median was 2.4 us behind the write lock and 0.9 us with shared writes (0.8 with everything attached), and the 99th percentile 41.7 us against 27.1 us. That wait is for SceneDB's own gate, which the hammer uses and the editor doesn't.

Put all eight writers on one entity and the gain mostly goes: 4.30 million shared against 3.88 million locked. One row is one row.

Now the bill. Each transform row grew from 48 bytes to 56 for its sequence number. And readers pay, because `load()` copies the value as separate atomic words and checks the sequence around them. Nanoseconds per entity, from `shared_read_bench`:

| entities | walk all, plain | walk all, shared | lookup by id, plain | lookup by id, shared |
|---:|---:|---:|---:|---:|
| 1,000 | 0.60 | 1.30 | 6.90 | 8.00 |
| 10,000 | 0.55 | 1.29 | 7.40 | 8.76 |
| 100,000 | 0.55 | 1.36 | 9.17 | 9.87 |
| 1,000,000 | 0.91 | 1.60 | 18.11 | 15.03 |

A pass over every transform is a bit more than twice as expensive. At 100,000 objects that is about 136 us instead of 55. Lookups by id pay a nanosecond or so, and the million-entity lookup, where shared comes out ahead, is noise. We took the trade. It is a real one, and a scene that reads all its transforms many times a frame and never writes them concurrently is worse off.

## Where it stops

Two writers on the same object: the last one wins.

A group move is committed as a batch of up to 16,384 rows. The GPU flush takes all of it or none, and so does anyone holding `&mut World`. Another reader under the read lock can see half, and will see the rest when it next looks. Shared writes reach the GPU at the flush, not at the moment of the write.

Spawning, despawning and adding or removing components still take the write lock. So do physics write-back and scripts, because the engine hands systems `&mut World`. Only `Transform` is shared-written.

The renderer also still takes the write lock during a drag. A moved object advances the world's revision, and the scene step and the construct pump run exclusively when it does. A drag write waits for those like any new reader. What changed is that the write doesn't add an exclusive hold of its own, and a remote move no longer needs one either.

And it breaks an API. Every plugin that read a transform had to change.
