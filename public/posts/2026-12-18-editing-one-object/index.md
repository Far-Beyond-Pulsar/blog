---
title: "Editing one object shouldn't stop the whole scene"
date: "2026-12-18"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "scenedb", "ecs", "concurrency", "editor", "performance"]
description: "Dragging an object in the Pulsar editor now writes its transform through the scene's read lock. How SceneDB writes one row while others read it, what a write tells the GPU mirror and the change journals, and how the gizmo, the inspector and a collaborator's moves use it."
thumbnail: ./assets/thumb.jpg
---

This is one of a set of posts about Pulsar, released together.

- [We joined a full project from an empty folder](/2026-12-18-joined-from-an-empty-folder): how a second editor gets the project, and why it can't touch anything until it has it.
- [Moving an object took 150 ms to show up on the other screen](/2026-12-18-150ms-to-move-an-object): where the lag in a shared level was, and the netcode that replaced it.
- [Everyone in the same Blueprint](/2026-12-18-everyone-in-the-same-blueprint): sharing graphs and other editors' documents.
- This one: how one row is written while others read it, and what the editor writes that way.
- [It took 57 files to move an object while the frame reads it](/2026-12-18-57-files-to-move-an-object): why the editor needed it, the readers that had to change, and what it costs.
- [Every light in Helio now goes through one path](/2026-12-18-every-light-one-path): the renderer's lighting rebuilt around a single path.

Drag an object in the level editor and, for each mouse move, the editor takes the scene's lock for reading. Then it writes the object's new position. That would have been nonsense a day earlier, when a write meant owning every object in the level.

This post is about how that write works. [Why we wanted it, and what it cost to get the rest of the engine to allow it](/2026-12-18-57-files-to-move-an-object), has its own.

![Diagram of the scene lock after the change: drag, nudge, inspector edits, remote moves and the GPU flush use read access; spawning, component changes, renaming, the scene step, the construct pump and engine systems still use write access](./assets/one-lock.svg)
*The same `Arc<RwLock<SceneDb>>` as before, with transform writes moved to the side that can be shared.*

## One row

A transform is stored in a `SharedCell`: the value, and beside it a 64-bit sequence number for that row. It is a seqlock, following Hans Boehm's [Can seqlocks get along with programming language memory models?](https://researchr.org/publication/Boehm12) (MSPC 2012), whose point is that every access to the value has to be atomic so the speculative read isn't a data race in the language's eyes. Even means stable. A writer flips it to odd, stores the value as 32-bit words, and moves it on to the next even number.

![Timeline of a sequence number going 4, 5, 6: even means stable, odd means being written. A reader that starts on an even number and finds it unchanged keeps its copy, otherwise it retries](./assets/seqlock.svg)
*The sequence number of one row.*

The reader, from `scenedb_api/src/shared.rs`:

```rust
pub fn load(&self) -> V {
    let mut spins = 0u32;
    loop {
        let s1 = self.seq.load(Ordering::Acquire);
        if s1 & 1 == 0 {
            // SAFETY: atomic loads of a live value; kept only if the
            // sequence did not move.
            let copy = unsafe { load_atomic::<V>(self.value.get()) };
            fence(Ordering::Acquire);
            if self.seq.load(Ordering::Relaxed) == s1 {
                // SAFETY: an unmoved even sequence means `copy` is one
                // whole value some writer (or the constructor) stored.
                return unsafe { copy.assume_init() };
            }
        }
        spins += 1;
        if spins < 64 {
            std::hint::spin_loop();
        } else {
            std::thread::yield_now();
        }
    }
}
```

The reader stores nothing, so readers never pull a cache line away from each other.

Not every component can live in a cell. The value type has to implement `SharedPlain`, an `unsafe` trait whose promise is no `Drop`, no pointers, no handles and no padding bytes, since it travels as raw integers. Three `f64` of position and six `f32` of rotation and scale qualify. A name, which owns a heap string, never will.

Writers come in through a `SharedView`, which any `&World` can give out. It has `write`, `update`, `write_batch` and reads, and it cannot spawn, despawn, insert or remove. `update` runs a closure while the row is held, so a read-modify-write can't lose to another writer.

The sequence is 64 bits, so a busy row can't wrap it. The write path checks that the row still names the entity asking, so a stale handle can't reach whatever has moved into its place, and a guard releases the row on drop, a panic inside `update` included. A few stripes remain, 1,024 of them picked by entity, for the two jobs that are about an entity and not a value: keeping subscriber callbacks in commit order, and uploading a GPU row that two components share.

## What a write tells everyone

A write nobody hears about is worse than a slow one. The renderer needs the new position in its GPU mirror, the change tracker has to move the world's revision, and anyone with a journal cursor has to learn that the object changed.

![Diagram of one write: after storing the value the writer sets a dirty bit for the GPU mirror and the change tracker, and marks or records in the change journals](./assets/shared-gate.svg)
*Writers take no lock belonging to the mirror or the tracker.*

Mostly it sets bits. The GPU mirror gets a mark, and `flush_gpu_mirror` later reads each marked row once, a whole committed value, and uploads it. A thousand writes to a dragged object between two frames are one upload. The tracker gets a mark that is folded in the next time somebody locks it. Journals come in two kinds. A plain cursor gets a record per write, which a drag can flood. A coalesced cursor only asks which entities changed, so it gets a bit per entity and one `Mutated` record per read. The collaboration watcher, the physics plugin and the static-move watcher open coalesced cursors on `Transform`.

Memory fences on both sides mean that a consumer which misses the new value is guaranteed to see the mark and come back.

## The editor's writes

The one function behind typed transform fields, the AI tools and remote moves updates only the fields it was asked to change:

```rust
let written = world
    .shared_view()
    .update::<WorldTransform>(entity, |transform| {
        if let Some(p) = position {
            transform.position = p;
        }
        if let Some(r) = rotation {
            transform.rotation = r;
        }
        if let Some(s) = scale {
            transform.scale = s;
        }
    });
```

So someone rotating an object while you type its height keeps their rotation. After it, the generated children of a placed class are laid out again, through the same kind of write.

A gizmo drag or a controller nudge usually moves a selection. Those collect the new local transforms and commit them together:

```rust
pub fn write_transforms(world: &World, moves: &[(Entity, TransformValue)]) {
    for chunk in moves.chunks(pulsar_scenedb::MAX_BATCH) {
        // Cannot be too large: chunked to the limit.
        let _ = world.shared_view().write_batch::<Transform>(chunk);
    }
}
```

A batch is up to 16,384 rows, and the GPU flush uploads all of one or none, so a frame never draws half a group.

Other people's moves took the most care. An edit that only moved an object is now written under the read lock, and the positions the net thread interpolates for [a remote drag](/2026-12-18-150ms-to-move-an-object) are written as one batch the same way. That broke an assumption. The net thread must not mistake its own writes for yours and send them back, and it used to manage that by reading the journals, writing, and throwing away everything new in them, inside one hold of the write lock. Under a read lock your drag can write between those steps, and "throw away everything new" would throw away your change too.

So it remembers what it wrote. When the watcher later sees a transform change on an entity it has a note for, it compares:

```rust
if kind == Kind::Transform {
    if let Some(wrote) = self.echo.remove(&ch.entity) {
        // Still what this thread wrote: not a local edit. If it
        // differs, someone else has moved it since.
        if world.get::<Transform>(ch.entity).map(|t| t.load()) == Some(wrote) {
            return;
        }
    }
}
```

The comparison is by value, which matters because a coalesced cursor says an entity changed and nothing about who changed it or how many times.

## Where it stops

Last write wins between two writers on one object. A reader under the read lock can see part of a batch and picks up the rest on its next look, and a class root can be seen moved a moment before its children. The GPU sees a write at the next flush. Everything structural, and every component other than `Transform`, still takes the write lock, as do physics write-back and scripts.

And a shared write still has to get a read guard, which waits while anyone holds the lock exclusively. The renderer does, during a drag: its scene step and construct pump run under the write lock whenever the world has changed.

## How others do it

We looked at how other ECSs let one thread poke a component while another is busy, and as far as we could find they arrange for it not to happen. [Bevy](https://cocalc.com/github/bevyengine/bevy/blob/main/release-content/migration-guides/parallelism_strategy_changes.md) runs systems in parallel when their declared accesses can't conflict. [Flecs](https://www.flecs.dev) puts the world in a read-only mode for workers and merges their structural changes at sync points. [EnTT](https://github.com/skypjack/entt/wiki/Crash-Course:-entity-component-system) leaves it to you. Unity's job safety system rejects the parallel write and offers [an attribute](https://docs.unity.com/en-us/engine/7000.0/script-reference/unity/collections/nativedisableparallelforrestrictionattribute.md) that turns the check off on your promise.

Those are good answers when you know your systems ahead of time. An editor's writes come from a mouse, a socket, a plugin's tool or an AI command whenever they like, and the one thing they usually want is to overwrite a small plain value in place.
