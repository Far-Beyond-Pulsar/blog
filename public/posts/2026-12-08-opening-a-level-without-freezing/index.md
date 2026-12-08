---
title: "Opening a Level Without Freezing the Editor"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "levels", "assets", "streaming", "concurrency"]
description: "A level load is file reads, JSON, thousands of objects and hundreds of assets, and none of it should stop the window from answering. Pulsar splits a load into a half that runs on a worker and a half that applies in memory, then budgets everything that follows. This is the split, the places that used to break it, and what still blocks."
thumbnail: ./assets/loading-overlay.jpg
---

Opening a level is the moment an editor is most likely to stop answering. There is a file to read, JSON to parse, old data to migrate, objects to create and then meshes, textures and shaders to pull in behind them. Do that on the thread that draws, and the window goes white until it is done.

Pulsar has one rule for this: **a thread that draws or answers input never reads a file, scans a directory, parses a level or waits for an asset.** That covers the UI thread, a render loop and a game's window event loop. Slow work runs on a worker and hands over plain data. The frame thread applies it in memory.

![A level opening in the Pulsar editor: a small progress box in the viewport while the rest of the editor stays usable.](./assets/loading-overlay.jpg)

## 1. Two halves

Level loading is cut at the point where the disk stops mattering.

| Half | Does | May run on |
|---|---|---|
| Prepare | read the file, parse it, migrate it, scan the project's classes | a worker only |
| Apply | spawn objects, attach components, expand classes | a thread that owns the frame, under the world write lock |

What passes between them is a `PreparedLevelFile`. It holds the parsed file and the class registry, and no world, so it can be built anywhere and handed over.

The apply half never waits for an asset. Objects arrive referring to meshes and textures that may not be loaded yet, and a pump that runs each frame binds them as they finish.

Blocking versions still exist, documented as such, for headless runs, tools and tests.

## 2. What the editor does

The editor prepares the file on a background executor. Only once that has succeeded does it clear the scene, so a file that does not parse leaves the open level alone.

It then takes the world's write lock once per object, and once more per object's components, releasing it in between. Panels that read the scene get a turn between objects, and the progress bar over the viewport moves. The first load also waits for the editor window to paint a frame before it starts, because a load that began and ended before that frame never showed its bar at all.

Then comes the long part: asset workers compiling shaders and decoding meshes and textures. The loader does not hold the lock while they work. It binds whatever has finished, releases the lock, sleeps for 16 ms and looks again. After 120 seconds it gives up waiting, logs a warning and leaves the renderer to finish.

That loop taught us something. Texture uploads are spread over frames, and they were advanced by the viewport. A viewport with nothing to redraw stops drawing, so the loader waited for uploads that nobody was performing, until the 120 seconds ran out. The load loop now advances them itself.

## 3. What a game does

A built game has a harder requirement, because there is already a level running and a player looking at it.

A `level-prepare` worker reads and parses the next level while the current one keeps playing. It also **validates** it: the format version, object ids and parent order, and that every registered component's data decodes. A level that cannot load is rejected here, and the current one carries on.

At a tick boundary the old level ends and the new one is created a slice at a time. Each tick spends **4 ms** on whole units of work: one object spawned, one object's components attached, a batch of 16 class instances expanded. A single object whose components take more than 8 ms is named in a warning. Objects appear as they spawn, and **gameplay does not tick** until the level is complete, so no script sees half a world.

Loading everything at once is the same code with an unlimited budget.

## 4. The places that broke the rule

Writing the rule down is easy. Auditing against it found paths that did not follow it.

- **Sublevels in the render loop.** Showing a level placed inside another read its file, scanned classes, parsed and created it on the frame thread, under the write lock. A `sublevel-prepare` worker now does the reading, and the frame applies the result when it is ready.
- **Sublevels after an edit or an undo.** The same work, on the UI thread. Same fix.
- **Game level loads.** These blocked the window's event loop, including a wait for assets of up to 120 seconds. They now use the flow in section 3.
- **The render pipeline preview.** It loaded a level and waited for its assets on the UI thread. It now prepares and applies, with no wait.

## 5. Then the assets arrive

A level that opens quickly and then stutters for a minute has only moved the problem. Everything after the apply is budgeted too.

![The renderer's first frames: a card in the viewport saying the render pipeline is still being built.](./assets/pipeline-building.jpg)

![The same level fully loaded: Zero-Day, a scene by Mike Winkelmann (Beeple), distributed in NVIDIA's ORCA collection under CC BY 4.0.](./assets/level-loaded.jpg)

- **Nearest first.** Assets are ranked by the distance from the camera to the closest object that uses them.
- **Binding has a budget.** At most 8 assets and 2 ms per frame. The rest waits.
- **Coarse first.** A texture is first loaded at no more than 128 texels on its longest side. The full version follows.
- **Uploads are sliced.** At most 4096 KB or 1 ms of texture data goes to the GPU in a frame. A texture already on screen in coarse form stays until the sharper one is whole.
- **Loader threads are half the cores** (at least four), so decoding does not push the frame aside.

Two details came from profiling a scene with 560 textures. Loaders could outrun the frame, and the cache evicted what they had just cooked before it was ever bound, so finished but unbound work now counts against the number of loads in flight. And binding one asset to everything that used it was a single step: for a mesh shared by thousands of objects, it took 49 to 160 ms. It now checks the clock after each object and resumes on the next frame.

The frame budgets are ordinary project settings.

![Project Settings, Streaming, Asset Loading: the per-frame budgets for binding and uploading.](./assets/asset-loading-settings.jpg)

## 6. Saving is the mirror image

A save follows the same rule. It runs as a [tracked editor task](/2026-12-08-nothing-runs-unseen): take a snapshot under a read lock, then write with no lock at all. The write goes to a temporary file beside the level and is renamed over it, so a crash keeps the old file. If you save again while a write is in flight, only the newest waiting snapshot is written.

## 7. What still blocks

This is not finished.

- In the editor, the last step of a load is still one hold of the write lock. It rebuilds every placed class instance at once, so a level full of them can pause there.
- A sublevel is read on a worker but still created in one go on the frame thread. A large one can hitch.
- A standalone game reads its first level on the event loop, and may build render pipelines there, before the first renderer exists.
- The windowed game has no loading screen. It draws an empty world until the level lands.
- The renderer's first-use pipeline creation is still on the frame thread, as is the material rebind after a texture binds. Copying changed scene rows to the GPU after a large step has cost 10 to 21 ms at worst.
- Meshes have no coarse version. Only textures load in two steps.
- Entering Play in the editor has not been audited against the rule.

We also have no before-and-after frame time chart to offer. The probe that streams a texture-heavy level and reports median and worst frames is written, but was not run when this work landed.

Still, each item is a specific place where a drawing thread does something it should not, which is far more useful than "loading feels slow".
