---
title: "Our editor used 14.7 GB of RAM and 11 GB of it was the graphics driver's"
date: "2026-12-10"
author: ["tristanpoland"]
tags: ["rust", "wgpu", "d3d12", "memory", "debugging", "editor", "windows", "pulsar"]
description: "A Pulsar editor doubled its RAM in sixteen minutes of screenshots. We accounted for every resident byte, found about a thousand wgpu command encoders and the NVIDIA driver memory behind them, and fixed it twice: a capture that waits for the GPU, and an encoder pool that shrinks."
thumbnail: ./assets/working-set.svg
---

At 11:13 on 10 December one of our editors held 14.7 GB of RAM. It had been running for sixteen minutes. It had two levels open, `default.level` and `forest_ref_layout`, and at 09:56 that morning another editor with the same two levels open had a working set of 7.43 GB. Nothing new had been loaded into the big one. What it had been doing for those sixteen minutes was taking screenshots: agents were driving it over the editor's MCP server, capturing the forest in a loop.

Everything below was measured that day on one Windows machine with an NVIDIA GPU, on wgpu's D3D12 backend. The GPU has resizable BAR, which matters later.

It wasn't the first editor to do this. On the big forest levels we had seen working sets between 14.5 and 25.8 GB while video memory use was a fraction of that, and we had started taking a healthy editor apart that morning to find out why. The one at 14.7 GB was the first bloated editor we took apart the same way. And the number didn't come down: an editor that took a burst of captures stayed at its new size when the captures stopped, and the next burst raised it again.

## The tools said it wasn't the scene

The last time an editor of ours got this big (12 GB, then 21 GB committed) it was textures. Every texture a material referenced was decoded to full-size RGBA8, held as an asset payload for as long as anything referenced it, and uploaded with no mips and no size cap. That episode left us with a residency cache with a byte budget, cooked BC7 textures with a size cap, and a Memory Explorer window in the editor with views for the heap, the GPU allocator, plugin owners and textures. So the obvious places to look already existed.

They didn't help. The SceneDB Inspector, which lists every scene the editor has open and what its components hold, showed nothing close to 14 GB. The VRAM Map, which draws video memory as a treemap by owner, put VRAM use at 6.1 GB, and video memory isn't the RAM we were short of anyway. The heap tracker in the Memory Explorer only counts allocations made after you switch it on, so it could not say anything about memory that already existed. Its MCP twin, `memory_heap`, had a different problem: in the build we were running, its call stacks resolve to whatever exported symbol is nearest, so a lot of our memory appeared to have been allocated by `git_filter_source_path`. Fine for sizes. Useless for names.

So we stopped asking our own subsystems what they owned and asked Windows what the process had.

## Counting every resident byte

A process's working set is the set of its pages that are in RAM right now. Windows will tell you, for every committed region of a process, what kind of memory it is (private, a mapped file, an executable image) and its protection flags (`VirtualQueryEx`). It will also tell you, page by page, whether that page is in the working set (`QueryWorkingSetEx`). Put those together and you can split the working set by what backs it, and check the split by adding it up. If the groups don't sum to the working set, you've missed something.

The first pass, at 09:56 on the healthy editor, was a PowerShell script using `Add-Type` over those calls, run from outside the editor so nothing had to be rebuilt. It also used `ReadProcessMemory` to look inside regions and `CreateToolhelp32Snapshot` with `TH32CS_SNAPHEAPLIST` to walk heaps, plus the `\GPU Process Memory(pid_<pid>*)\*` performance counters for Windows' dedicated and shared GPU memory per process. Once it worked, the same walk went into the editor as an MCP tool, `memory_process`, so any agent or person can ask a running editor where its memory is. The code is in `ui_log_viewer` (`utils/process_memory.rs`, `scan_attribution`). It is read-only, runs only when called, and takes a few hundred milliseconds on a 20 GB process.

Two facts about Windows' numbers make this harder than it sounds.

The first is write-combined memory. Graphics memory that the CPU can see shows up in the process as private memory with `PAGE_WRITECOMBINE` set, and Windows counts it in the process's private bytes. It can be two very different things. When it is resident, it is system RAM the driver handed out (Task Manager calls this shared GPU memory). When it isn't resident, it is a CPU window onto video memory, and costs no RAM at all. On a resizable-BAR GPU every D3D12 heap is mapped like that, so private bytes over-states RAM use by the size of every VRAM heap. The working set doesn't. The tool's rule is simple: a write-combined allocation with any page resident counts as GPU memory in system RAM; one with none resident is a VRAM window. It also groups the resident write-combined allocations by size, because a driver pool shows up as many allocations of exactly the same size.

The second is that the driver uses your heap. It keeps CPU-side objects in the process's default heap, the same one Rust's allocator draws from. So "heap" in these numbers means our Rust data plus whatever the driver put there, and you can't tell them apart without looking at the contents.

Here is the healthy editor, the one at 7.43 GB:

| What backs it | Committed | In RAM |
|---|---|---|
| Heap and other private memory | 4.72 GB | 4.09 GB |
| GPU memory in system RAM | 2.66 GB | 2.66 GB |
| Windows onto VRAM | 4.01 GB | 0 |
| Mapped files | 1.09 GB | 0.53 GB |
| Executables and libraries | 0.90 GB | 0.21 GB |
| Sum in RAM | | 7.49 GB |

7.49 GB against a working set of 7.43 GB. On the four editors we checked the tool on, the resident groups summed to between 100 and 101 percent of the working set, so the split misses nothing big. (It comes out slightly over. We haven't chased the last percent.)

Look at the VRAM windows: 4.01 GB committed, none of it in RAM. That is the GPU allocator's device heaps, mapped through the BAR. Anyone reading private bytes would have charged that to the editor.

The GPU memory in RAM was mostly one size. 67 allocations of exactly 32 MiB, 2.08 GB, plus 0.58 GB of the GPU allocator's host blocks (staging buffers, `MAP_WRITE`). The mapped files were mostly the NVIDIA shader cache (`DXCache/*.nvph`), a 32 MB profiler ring buffer and fonts.

Then the bloated editor at 14.7 GB:

| What backs it | In RAM |
|---|---|
| Heap | 9.30 GB |
| GPU memory in system RAM | 4.82 GB, of which 125 blocks of 32 MiB |
| Mapped files and executables | 0.74 GB |
| Working set | 14.7 GB |

![Two stacked bars of the editor's resident memory by what backs it. The healthy editor sums to 7.49 GB: heap 4.09, driver command blocks 2.08, staging 0.58, mapped files and executables 0.74. The bloated editor sums to about 14.9 GB: 7.2 GB of NVIDIA driver objects in the heap, 2.1 GB of other heap, 3.85 GB of driver command blocks, the rest staging, mapped files and executables.](./assets/working-set.svg)

Mapped files and executables were about where they had been. The heap had grown by 5.2 GB and the GPU memory in RAM by 2.2 GB, most of that as more 32 MiB blocks: 125 against 67.

## What was in the blocks

`ReadProcessMemory` on one of the 32 MiB blocks: mostly zeros, apart from words such as `0x200206C0`. That word is an NVIDIA push-buffer method header, an incrementing method on the 3D class `0x1B00`, `SET_REPORT_SEMAPHORE_A`. Push buffers are what the GPU front end reads commands from. The blocks were command memory, the storage behind `ID3D12CommandAllocator`, and they appeared in no wgpu allocator report. The driver allocates them itself.

The heap growth took longer. The extra heap was in regions of about 15.6 MiB. Each started with the Windows heap segment signature `0xFFEEFFEE` and belonged to the process's default heap. Inside, the segments were packed with 608-byte objects, and the only code pointer in each object pointed into `nvwgf2umx.dll`, NVIDIA's D3D12 user-mode driver. The bloated editor had 456 of these segments, about 7.2 GB.

At that point we knew the driver owned about 11 of the 14.7 GB, and the 32 MiB blocks were command memory. We didn't yet know what the 608-byte objects were for. wgpu counts what each device holds, and `memory_process` reports those counts too. In the bloated editor one of them stood out: `command_encoders = 985`.

## Why there were 985 encoders

wgpu-core keeps a pool of free command encoders per device (`CommandAllocator` in `wgpu-core/src/command/allocator.rs`). When you create a command encoder, it pops a free one or makes a new one. When the GPU finishes with it, `release_encoder` pushes it back. Nothing ever removes one. On D3D12 each of these raw encoders owns one `ID3D12CommandAllocator`, and resetting a command allocator reuses its memory without returning any. So the pool ends up the size of the most encoders that were ever in flight at once, for the life of the device, and every one of them keeps its share of driver memory.

That's a sensible design for a game that draws the same frame shape forever. An editor has bursts.

Normal viewport frames in our editor are limited to two in flight per renderer, and an editor that only draws its viewports sits at 20 to 80 encoders. Helio, our renderer, uses about ten encoders per frame: it cuts the graphics work into a new segment every 100 microseconds of recording, and adds compute, scene derivations and uploads on top.

Captures don't go through the viewport's frame loop. `capture_viewport_tile`, in the level editor's `thumbnail.rs`, renders a screenshot tile by drawing `capture_settling_frames()` warm-up frames first. That is 90 frames, the history the temporal resolve wants before a still image is clean: scene time is frozen, so each one is the same picture drawn again with fresh stochastic samples, and the last is the one that's kept. The loop submitted all of them back to back and waited once, at the end. Each frame holds its encoders until the GPU finishes it, and the CPU can submit 90 frames far faster than the GPU can draw them. 91 frames at about 11 encoders each is about a thousand encoders in flight from a single capture. The pool grew to fit, and then stayed that size.

This also explains the shape of the growth. We sampled the healthy editor every 15 to 30 seconds through the morning while other agents ran screenshot loops and renderer rebuilds against it. It went from 7.43 GB at 09:56 to 8.23 GB at 10:34, its 32 MiB block count from 67 to 79, and then it sat at exactly 8.23 GB and 79 blocks, idle, until 10:52. No slope while idle. It was a ratchet: each capture that put more encoders in flight than ever before raised the pool's high-water mark and the driver memory that came with it, and nothing ever lowered it.

The editor at 14.7 GB was the same ratchet, with more captures. It started at 10:57, was at 13.4 GB at 11:12, and 14.7 GB a minute later after a few more.

## Waiting for the GPU

The first fix is in the capture loop. A viewport keeps at most two frames on the GPU, so a capture should too: after each warm-up frame is submitted, if more than two are in flight, wait for the oldest.

```rust
const SETTLING_FRAMES_IN_FLIGHT: usize = 2;
let mut in_flight = std::collections::VecDeque::with_capacity(SETTLING_FRAMES_IN_FLIGHT + 1);
for _ in 0..engine.capture_settling_frames() {
    let submission = engine
        .render_capture_tile(device, queue, &view, width, height, format, crop)
        .ok_or_else(|| "Helio did not submit a screenshot warm-up frame".to_string())?;
    in_flight.push_back(submission);
    if in_flight.len() > SETTLING_FRAMES_IN_FLIGHT {
        let oldest = in_flight.pop_front();
        let _ = device.poll(wgpu::PollType::Wait {
            submission_index: oldest,
            timeout: None,
        });
    }
}
```

The obvious worry is that captures get slower, since the CPU now stops and waits up to ninety times per tile. We measured that before keeping it. For the test only, the limit was read from a scratch file, so one build could run all three settings. Then four captures each, interleaved, of the forest layout at 2560x1440:

| Frames in flight | Capture time | Encoders after |
|---|---|---|
| No limit (the old loop) | 1196-1858 ms | 544-715 |
| 4 | 1209-1471 ms | 70 |
| 2 | 1177-1414 ms | 35-46 |

Same capture time, about a fifteenth of the encoders. In hindsight that's obvious: a capture is GPU-bound either way, and letting the CPU run ninety frames ahead doesn't make the GPU draw them any faster. The scratch-file switch went back to a constant afterwards.

There was also an independent check. Editor 24884 was built at 11:34, from a tree that had the throttle but not the wgpu change below. It held 67 command encoders through nine captures a minute. The bloated editor, built at 10:55 before the throttle, had reached 985.

What we haven't done is compare the throttled captures with the old ones image by image. The capture draws the same frames and only waits between them, so the output should be identical, but that's reasoning, not a comparison.

## Two editors closed at 11:44

While this was going on we had several editors open at once, each built in its own target slot, and they all shared the machine's RAM. We ran a memory watchdog script alongside them that suspended an editor when free RAM fell too low. Between 11:01 and 11:10 it did exactly that. A baseline editor we started for comparison restored a saved layout with the forest level open twice, which made it useless as a baseline and also pushed free RAM under 5 GB, and the watchdog suspended another editor for a minute. That was the watchdog doing its job.

At 11:44 two editors exited that nobody had asked to close.

Our first suspect was the watchdog. At that time it found editors by process name, so a script meant to watch one editor could act on every editor on the machine. We never confirmed that it was the cause, and we never found another one. We rewrote it to take a single process id and touch nothing else. If you write a watchdog for a machine where several people or agents run the same program, that's the part to get right first.

## Giving encoders back

The throttle stops captures from creating a thousand encoders. It doesn't return the encoders an editor already has, and it does nothing for other bursts. Renderer rebuilds and level loads that run while the GPU is behind reach 30 to 40 encoders. Harmless in themselves, but the pool still only ever grows.

So the second fix is in wgpu-core. We maintain a fork of wgpu with a handful of patches Helio needs; this one makes the free pool shrink to what is used. The rule is a low-water mark. Over a window of 2048 encoder acquisitions, the pool tracks the fewest free encoders it held at any moment. At the end of the window, that many were never needed, so it destroys that many, oldest first. The pool hands out the most recently returned encoder, so the bottom of its stack is the coldest. In a steady state the low-water mark is zero, so nothing is destroyed and nothing is re-created. After a burst, the burst's excess goes at the end of the next window.

```rust
fn end_of_window(&mut self) -> Vec<T> {
    self.low_water = self.low_water.min(self.free_encoders.len());
    self.acquired += 1;
    if self.acquired < TRIM_WINDOW {
        return Vec::new();
    }
    let unused = self.low_water.min(self.free_encoders.len());
    let trimmed = self.free_encoders.drain(..unused).collect();
    self.acquired = 0;
    self.low_water = self.free_encoders.len();
    trimmed
}
```

`acquire_encoder` calls this under the pool's lock and drops what it returns after releasing it, because destroying a raw encoder frees driver memory and we didn't want that happening under a lock every encoder creation takes. 2048 acquisitions is a second or two of frames at tens of encoders a frame. That's long enough that ordinary variation between frames never trims an encoder about to be needed again, and short enough that a burst's leftovers go soon after it ends. The window is a constant; we didn't add a setting for it.

There are two unit tests in the fork (`cargo test -p wgpu-core --lib command::allocator`). One runs a steady state of eight encoders in flight for four windows and checks that nothing is destroyed and only nine are ever made. The other starts with a 500-encoder burst, runs the same steady state for two windows, and checks that the pool ends between 8 and 10 encoders, that every burst encoder is accounted for, and that none was re-created.

To try it in the editor without touching the workspace manifests, we built with a `--config` file containing `[patch.crates-io]` and `[patch."https://github.com/Far-Beyond-Pulsar/wgpu"]` entries pointing all ten wgpu crates at the fork's working copy. Both tables are needed, because our workspace hack crate names the git source directly. `Cargo.lock` was restored afterwards.

This is also where the 608-byte heap objects got their owner. In an editor built with the trim and the switchable capture limit, an unthrottled capture took the pool to 652 encoders and the driver's heap segments to 103, about 1.6 GB. Four throttled captures later the trim had run: 43 encoders, and 10 segments, about 0.16 GB. The heap's resident bytes fell by 0.8 GB. Destroying encoders destroyed the objects, so the 608-byte objects are the command allocators' CPU-side state in the driver.

![Bars of wgpu command encoder counts. The editor before the fix reached 985 after 16 minutes of captures. In the capture A/B, no limit gave 544 to 715, a limit of 4 gave 70, and a limit of 2 gave 35 to 46. An editor built with the throttle held 67 through nine captures a minute. An unthrottled burst took the pool to 652; after the trim it was 43.](./assets/encoders.svg)

We also ran nine renderer rebuilds in another editor with the trim, by toggling `rendering.screen_space_reflections` through the level editor's session-setting MCP tool. Encoders went 21, 33, 25, 35, 31, 40, 19: up during each burst, back down after it (33 to 25, 40 to 19). The working set peaked about 2 GB above its resting size during each rebuild, since the old renderer, the new one and the shader compiles are all alive at once, and then settled. The heap's committed size over the nine went 3.92, 4.36, 4.37, 4.86, 4.99, 4.75, 4.80, 4.52, 4.53, 4.56 GB. That's a plateau: the heap keeps pages it has used once, so a peak leaves its committed size raised, but it didn't climb with each rebuild. Not a leak.

One thing the trim does not do is run on its own. It counts acquisitions, so an editor that stops drawing keeps its pool until it draws again.

The trim is on a branch of our wgpu fork, `helio/v30.0.1-encoder-pool`, and is not merged or pinned yet. The editor's builds don't have it. The capture throttle is in the editor.

## What the trim doesn't get back

After the trim, in the editor that went from 652 encoders to 43, there were still 81 of the 32 MiB blocks resident: 2.69 GB. With 43 encoders alive. The driver keeps its push-buffer blocks pooled after the command allocators that used them are destroyed. So the trim gets back the heap part of a burst. The command memory stays. As far as we can tell from outside the driver, the only way to not pay for that memory is to not have the burst, and that's the throttle's job.

That's the main reason we kept both fixes. The throttle alone leaves the pool's ratchet in place for every other kind of burst. The trim alone gets back the 608-byte objects but leaves the driver holding gigabytes of command memory after every unthrottled capture.

## What is not done

The driver's heap objects don't only come from encoders. Editors with a bounded pool still carry segments of them: editor 24884, with 67 encoders, had 237 to 244 segments, and another editor with 57 encoders had 371 after the user loaded a second project's content into it. In the bloated editor, the 456 segments grew to 461 in 100 seconds. We don't know what those are inside the driver. Finding out needs ETW heap tracing with stacks (`wpr -heaptracingconfig`), which on this machine changes every later start of the traced executable, not just one run. So we haven't run it.

The 32 MiB blocks the driver keeps after a burst are still there, as above. Up to 2.69 GB in the case we measured.

About 1.3 GB of the healthy editor's heap is ours: CPU copies of mesh data. Sampling allocations of 4 MiB or more found about 0.8 GB of float vertex data (tree meshes, positions within plus or minus 20 m, and one terrain allocation with positions in the thousands) and 0.46 GB of 32-bit indices. These are the meshes' loaded payloads, held as SceneDB asset payloads for as long as a component references them, and they duplicate the 0.76 GB vertex pool and 0.2 to 0.28 GB index pool on the GPU. The level's mesh files are 1.5 GB on disk. Every open copy of a level holds its own, so two open copies of the forest hold two. Dropping them after upload needs every CPU reader of mesh data (BLAS builds, picking, impostor preparation, physics) to go through the residency cache instead. That work belongs to the meshes plugin and hasn't been done.

The renderer rebuild's 2 GB transient peak is still there. It isn't a leak, but it is 2 GB at once, and with several editors on one machine it is the kind of peak that pushes free RAM under the watchdog's line.

Running several editors with the MCP server on has its own bug. Each one writes the same `endpoint.json` in the app data folder and deletes it when its server stops, and closing a window doesn't always get there, so a second editor hides the first one's token. A per-process endpoint file would fix it. Related, the `viewport_screenshot` tool can't find a forest viewport when the same level is open in two tabs, which is the layout the baseline editor at 11:01 restored itself into.

We also haven't run the `ui_log_viewer` and `ui_level_editor` test suites or clippy since these changes. The editor builds, and the `process_memory` unit test for the attribution split passes.

Looking back, the step that mattered was checking the sum. Our own tools each reported their part correctly, and none of their parts was the problem. Once the groups added up to the working set, the 32 MiB blocks and the 15.6 MiB heap segments were what was left over, and both belonged to the driver.
