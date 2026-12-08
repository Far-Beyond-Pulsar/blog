---
title: "A Profiler That Records Your Whole Session"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "profiling", "optimization", "tooling", "gpu"]
description: "Our old profiler kept the last million events and loaded all of them before showing anything. The new one streams to an indexed file as it records, opens a multi-gigabyte recording without reading most of it, and counts whatever it loses. This is how it is built and what is still unproven."
thumbnail: ./assets/profiler-session.jpg
---

The interesting frame is rarely the one you were ready for. A hitch shows up while you are doing something else, or after the level has been open for ten minutes. A profiler that only keeps the last stretch of events, or that falls over when the file gets large, teaches you to record short and hope.

We have written before about [Helio's per-pass GPU timing](/2026-06-29-gpu-profiler) and about [profiling the UI framework itself](/2026-07-26-ui-flamegraph-profiler). This post is about the editor's profiler window and the storage under it, which we rewrote around one idea: **record everything, for as long as you like, and make opening it cheap.**

![A recording in the Profiler window: the frame time strip, CPU and GPU lanes, frame details and the function table.](./assets/profiler-session.jpg)

## 1. What was wrong with the old one

Before replacing it we measured it, on a synthetic load of 2.9 million events.

| What | Old profiler |
|---|---|
| Events that survived an in-editor capture | 1,000,000 of 2,949,409 |
| What its dropped-event counter said | 0 |
| Time to open, on the UI thread | 11.2 s |
| Memory after opening | 4.25 GiB |

Two thirds of the capture was gone and the counter said nothing was. Memory worked out to about 1.5 KB per event, so a recording of a few hundred million events could not be opened at all.

## 2. Recording

Open **Tools > Flamegraph Profiler**. The start screen lists what can be recorded: this editor, and other processes on the machine that publish themselves. Games started with Build & Run are listed automatically, and any other game can be started with `--pulsar-profile`.

![The profiler's start screen: the processes that can be recorded, the recording options and recent sessions.](./assets/profiler-start.jpg)

There are three options. You can lift the frame rate cap and vsync while recording, capture video memory with its owners, and stop automatically after 5, 10, 30 or 60 seconds.

While it runs, events stream into a `.pprec` file in the project's `.pulsar` folder as they arrive. The writer holds one partial chunk per track, a string table and the set of live allocations, so its memory does not grow with the length of the recording. The practical limit is your disk. Recordings count as your data: the editor never deletes them for you.

## 3. Nothing is lost quietly

Any recorder can be outrun. The producer queue holds about a million events, and the shared-memory ring that carries another process's events is bounded too. When either is full, events are refused, **counted** and written into the file as a gap. The timeline marks where, and the details of a frame say how many records were lost in it.

The same rule applies to values that cannot be read. A memory figure that is not available is absent, never zero.

If the editor or the game dies mid-recording, the file has no index at the end. It is rebuilt by walking the blocks. What had been flushed, at most two seconds old, is kept, and the viewer tells you the recording was not finished.

## 4. A file you can open without reading it

The old recordings were SQLite databases, at 118 bytes per event. The new format is built for the questions a viewer asks.

- **Tracks.** One track is one lane at one nesting depth. Its spans follow each other, so each chunk of 2048 rows covers a tight time range and compresses well.
- **Totals per chunk.** Calls, total time, self time, minimum and maximum per name. Aggregating a long range reads totals, and rows only at the edges.
- **Levels of detail.** Merged copies of each track from 8 microseconds up to 17 seconds, which keep the count, busy time and longest member of what they merged.

Opening reads the index, the strings, the frames and the coarsest levels. Everything else is read as you look at it, into a 256 MiB cache. A paint never touches the file: what is missing is drawn from a coarser level while a background task fetches it. Drawing cost follows the number of pixels, not the number of events.

## 5. The numbers

These are from a generated recording of 300 million events, 5.24 GiB, on our development machine (32 threads, 62 GiB of RAM, NVMe, RTX 4090), with the operating system's file cache warm.

| What | Budget | Measured |
|---|---|---|
| Writer throughput | 2 M events/s | 4.80 M events/s |
| Writer memory, peak | 200 MiB | 49 MiB |
| File size | 32 bytes/event | 18.8 bytes/event |
| Open to first picture | 500 ms | 40 ms, plus 13 ms overview |
| Pan or zoom from memory, p95 | 4 ms | at most 2.0 ms |
| Viewer memory, peak | 600 MiB | 190 MiB |
| Aggregate the whole recording | 6 s | about 0.5 s |

Be careful with the timings: they measure the **data work**, not painting. That distinction cost us. The first version had good numbers and still felt slow, because drawing the timeline through ordinary UI elements took about 22 ms a frame while dragging. The timeline is now a single instanced draw into its own GPU surface. We have not published a timing for that yet.

On the instrumented side, a scope costs 5.2 ns when profiling is off and 206 ns while recording.

## 6. Reading a frame

The strip along the top shows every frame against a budget you choose. Where many frames share one column, it shows the worst of them. A recording opens on its worst frame, because that is usually why you made it, and **Next spike** takes you to the following one.

A frame has a CPU part and, when the renderer reports it, a GPU part. The budget is held against whichever is longer. Start-to-finish latency is shown beside it and not judged, since a healthy pipelined renderer runs one frame on the GPU while the CPU records the next.

GPU work is placed on the CPU timeline using calibrated clocks on DX12 and Vulkan. Where that is not possible, passes are drawn hollow and dashed and labelled as durations only. We would rather show that we do not know than place them by guesswork.

Click a span for its details: self time, who called it, what it called, what it waited on and how this call compares with every other call in the recording.

![The Span details for a selected scope, with where it was called from and what it called.](./assets/profiler-span.jpg)

Below the timeline, tabs list functions, the call tree, sync waits, scripts and memory changes for the selected frame or range. Statistics export as CSV, and the whole trace exports as a Chrome trace that Perfetto and Speedscope also open.

Because a recording can also be read as a SQL table, external tools can query it. That is covered in [Your Editor Has an API for AI](/2026-12-08-your-editor-has-an-api-for-ai).

## 7. What is not proven yet

- Recording a **separate game process** from the window has not been verified end to end.
- **Video memory capture** has not been verified in a real editor session. By design it can miss an allocation made and freed between two reports.
- **Headset data**, the display refresh lane in particular, has not been checked against a real headset.
- Open times from a **cold disk** have not been measured, and nothing here has been checked on **Linux or macOS**.
- Process memory is not sampled on macOS, and there is no data source for a VR compositor or headset link, so those have no lanes.

Old `.db` recordings still open. They are converted once into the new format, without the memory or headset lanes they never held.
