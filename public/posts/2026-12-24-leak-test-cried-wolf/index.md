---
title: "Our leak test cried wolf"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "memory", "allocator", "testing", "dynamic-linking", "malloc", "pulsar"]
description: "A test said we leaked one block of memory per tick, and twenty each time a light was switched. We leaked nothing. It was counting on one side of a wall between shared libraries. Fixing the counter then found ten things that really did pile up, and our fix for one of them broke the Windows build."
thumbnail: ./assets/thumb.jpg
---

We have a test called `heap_does_not_grow_over_ticks`, and it was red. It builds a small world, runs it for thousands of ticks and checks that the heap ends where it started.

It said the heap didn't. With 20 objects reacting to a key press each tick, there was one more live block after every tick. With 20 objects switching their lights on and off, there were about 20 more. At 60 ticks a second that's over a thousand blocks a second from switching lights.

It also said something odd that we didn't take seriously enough at first. In a few of the other scenarios, the number of bytes in use was going down. Tick after tick, the world was giving back memory it had never taken.

A leak is a common fault. A negative leak is a fault in the counter.

## Which allocator?

The test counted the way most Rust projects do it. You write a type that wraps the system allocator, add to a counter in `alloc`, subtract in `dealloc`, and put `#[global_allocator]` on it. From then on every `Box` and `Vec` in the program goes through your counter.

Every one in the program, as long as the program is one piece.

Ours isn't. The engine is linked from shared libraries, so that an editor plugin and the editor use one copy of the scene, one copy of the profiler and one copy of the type registry. (Why that matters is a long story, with a component registry that quietly existed twice in it.) And each Rust shared library that is built this way carries its own little set of allocator shims, the functions that `Box::new` really calls. A `#[global_allocator]` in the test program changes the program's own set. The libraries go on calling theirs.

Both sets end at the same place, `malloc`, so nothing goes wrong. You can make a box in a library and drop it in the program. The memory is freed properly. Only the counting goes wrong:

![A block made in the test and freed in a library is counted once, as a leak. A block made in a library and freed in the test is counted once, as memory given back that was never taken](./assets/shims.svg)

The build flag that makes this happen is `-C prefer-dynamic`. It asks the compiler to use the shared version of the standard library and of anything else that comes as one. Without it, everything is linked into one executable, there is one set of shims, and the usual counting allocator is right. That's why the pattern is in so many projects and why it's good advice for nearly all of them. It is also why the test had been trusted: it was written in the usual way, by the book, for a program that is one piece.

An event is a block the test makes and the engine drops. One a tick. A light's change record is made on one side and dropped on the other, once for each light. Twenty a tick. The "leak" was a precise measurement of how many objects crossed the wall.

## Count where everything ends up

If all the sets of shims end at the platform's allocator, that's the place to stand.

On Linux this is almost fun. A program may define its own `malloc`. When it does, the dynamic linker finds the program's version before the C library's, for every library in the process. So the test defines the whole family, and each function counts and passes the call on under glibc's internal name:

```rust
#[no_mangle]
unsafe extern "C" fn malloc(size: usize) -> *mut c_void {
    made(__libc_malloc(size))
}

#[no_mangle]
unsafe extern "C" fn free(ptr: *mut c_void) {
    if !ptr.is_null() {
        BYTES.fetch_sub(size(ptr), Ordering::Relaxed);
        BLOCKS.fetch_sub(1, Ordering::Relaxed);
    }
    __libc_free(ptr);
}
```

`free` isn't told how big the block was, so the size comes from `malloc_usable_size`, in both directions. There are a few traps. `realloc` with a size of zero frees the block. `posix_memalign` returns its pointer through an argument. If you forget `memalign`, everything with a large alignment looks like memory from nowhere again.

Windows has no such trick, and doesn't need one. Rust's system allocator and the C runtime both take memory from the process heap, and that heap will list its blocks if you ask. So there we lock the heap, walk it with `HeapWalk` and add up. It's slow, which is no problem twice per test. On macOS the malloc zones keep statistics, and we read those.

With the new counter the test ran 9,000 ticks of every scenario. Growth: exactly zero. Not "small". Zero blocks, zero bytes.

It's a nice property of an engine that the answer can be exactly zero, by the way. A game that allocates in its tick and frees in the next will wobble, and then you need a tolerance, and a tolerance is where small leaks live.

## Then we looked for the real ones

The test was fine, the engine was fine, and we could have stopped. But a counter you can trust is a good tool, and we'd had a real leak before: an editor that held about 11 GB of graphics command memory, which has [its own post](/2026-12-10-editor-ram). So we made it a sweep: everything that grows while the engine or the editor stays open.

The first new thing was a scenario. The test had only ever ticked a world. Now it also loads a level, plays it and closes it, 170 times over. Most real leaks aren't per tick, since those are found in a day. They are per something you do forty times in an afternoon.

Ten things came out of the sweep:

| What stayed in memory | For how long |
|---|---|
| Two gamepad threads and their data, for each press of Play | until the program ended |
| As many GPU command encoders as had ever been in flight at once | until the graphics device was closed |
| The render graph of every camera capture ever placed | as long as the renderer |
| The pipelines of every version of every material you edited | as long as the renderer |
| A closed level's whole world, held by the helper that draws text cursors | until you opened another level |
| Files of streamed levels that nobody was waiting for any more | until the program ended |
| Up to 100 whole images in an image's undo history, and 200 whole sprites in a sprite's | as long as the document |
| A file listener for every Blueprint editor ever opened | until the program ended |
| A copy of every AI provider's name and models, for each refresh of the chat panel | until the program ended |
| A revision number for each deleted material | as long as the renderer |

Hardly any of these is a leak in the textbook sense, where the last pointer to a block is lost. Rust makes those rare. Everything here was still reachable. There was a list, and the list was only ever added to.

The world held by a text cursor helper is our favourite. The helper needs to know which editor is in front, so it kept a reference to its state. A strong one. You closed the level, and the tab, the panels and the viewport went, but the helper still had the state, the state had the world, and the world had everything. It let go when the next level editor registered itself. So if you closed your one level and worked on a script for an hour, the level stayed too. The reference is weak now, and the editor whose tab comes to the front installs itself.

The undo history is a different sort. Keeping a hundred steps sounds modest until a step is a whole 4K image. An undo step can now say how many bytes it holds, and a history drops its oldest steps past 512 MB as well as past its count. The latest step always stays, however large it is. Sprites went a step further and share unchanged cels between steps.

The camera captures are the kind you only find by looking for it. A capture is a camera in the level that draws into a texture, for a mirror or a security monitor. Each has its own render graph, and the renderer filed those graphs under the capture's id. Delete the capture and the file stays, since nobody told the renderer. The materials are the same mistake with a different key. Each edit of a material makes a new version, each version compiles its own pipelines, and the old ones were kept in case somebody still used them. Drag a colour slider back and forth and you can make a lot of them.

What these have in common is a map whose key is something that can go away. The question to ask in the same sitting as you write one is: who removes from this, and when? If the answer is "the renderer's end", it had better be small.

## How to find a list that only grows

The method is plain. Take something a person does all day, such as open, play and close, and do it over and over with the counter running. If the count per round is zero, go on. If it isn't, take a heap trace of a round in the middle. The first rounds are no use, because they fill caches that are meant to be filled.

It only works if the count is exact, so that one block per round shows. And it needs patience with the warm-up. Pools and lazily made tables all look like leaks on the first lap, and some of our scenarios even gave a cache back while they were being measured. How long a warm-up can be is the next section.

We also ran the same idea over whole frames with moving objects. After 280 frames the scene settles at 0 bytes a frame.

## Four and a half megabytes that weren't

Closing a renderer left about 4.5 MB of ordinary memory behind. That was measured, repeatable, and clearly a leak.

Then we closed more of them. The second renderer left 5.2 MB. By the fourteenth it was 1.4 MB.

A leak doesn't get smaller. A cache filling up does. A heap trace put nearly all of it in the command buffers of pooled encoders. Each encoder keeps the longest command list it ever recorded, and it takes a few rounds before every encoder in the pool has met a long one. The number of live graphics objects came back to the same value each time.

![Bars: 5.2 MB for the second renderer, 1.4 MB for the fourteenth](./assets/renderer.svg)

We've left it as it is. It taught us to ask for a second point before we call something a leak, and for a tenth if we can afford it.

## The threads, twice

The gamepad threads deserve their own paragraph, because we got them wrong twice.

The level loop showed threads left over after each Play. That was a false alarm, since our loop hadn't ended the session the way the Stop button does, so of course things were left over. Then we fixed the loop, and there were still two threads per Play. Different ones this time, small, and they belonged to the gamepad library. Each session made its own instance of the library, and its threads outlived it. Now there's one instance for the whole program. We ran 240 more sessions and they added no blocks at all.

All tests were green. On Linux.

On Windows, the engine no longer compiled. The gamepad code has a part that only exists there, a re-export in it pointed to something that had become private, and no Linux build ever looks at that line. We had checked our change, and we had checked it on the wrong system.

There's a cheap lesson in it. `cargo check --target x86_64-pc-windows-msvc` runs on Linux without a Windows machine, and takes a fraction of a build. It would have caught this one.

## The card that came back with the same name

One more red test turned up while we were at it, in the scene database: `a_new_device_gets_its_own_pool`. It isn't a leak, but it's a cousin, since it is also about who owns memory.

All the geometry on the graphics card lives in one shared pool per device. The pool is looked up by comparing devices. Now and then a graphics device is lost, because a driver restarts or a laptop changes cards. The editor makes a new device and carries on. The test makes a device, loses it, makes another, and checks that the second one gets a fresh pool.

It got the old one. The pool of a card that wasn't there any more, full of buffers that belonged to nobody.

wgpu 30 compares two devices by an id, and the ids are counted per `wgpu::Instance`. If you start over with a new instance, its first device has the same id as the first device of the old one. `==` says they're the same. (wgpu 31 compares addresses, so this goes away with the upgrade.) Until then we ask the layer below as well:

```rust
fn same_device(a: &wgpu::Device, b: &wgpu::Device) -> bool {
    a == b && backend_device(a) == backend_device(b)
}
```

The usual advice is the reverse. A key made from the device's *address* can be reused after the device is gone, so you should take an identity token instead. We'd followed that advice, and it was the token that wasn't unique. The address is safe here for a small reason: the pool keeps a handle on its device, and an address can't be reused while somebody still holds it.

## A bug report we could not reproduce

We also had an old report of a packaged game that grew by 12 to 25 MB a second. To see whether the sweep had fixed it, we ran the desert example on a PC with an RTX 3060, with ray tracing on, for four minutes. It held 3,919 MB after one minute and 3,926 MB at the end.

So: not 12 MB a second. Also not zero, about 0.07. And the run had the camera standing still, and used a build that wasn't packaged. So we count it as open. A test that fails to show a leak in four minutes of standing still has shown very little.

## What is not done

- The new heap counter was compiled for Windows and hasn't been run there yet. The macOS one hasn't been confirmed either.
- Ray tracing on our software graphics driver crashes after about 40 frames, so the scenarios with rays only show a warm-up.
- The weak reference in the text cursor helper has no test of its own.
- The counter sees `malloc`. Memory a library maps straight from the system, and everything on the graphics card, is outside it. The [memory post](/2026-12-10-editor-ram) is about that half.
- The old report stays open until we've walked through a real level for longer than four minutes.
