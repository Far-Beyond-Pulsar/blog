---
title: "Everything on Disk Has a Limit"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "tooling", "caching", "logging", "cargo", "build"]
description: "Caches, logs and recordings only ever grow unless something decides otherwise. In Pulsar every folder the engine generates has to declare what bounds it, and a test fails when one does not. This is the rule, what it deletes, what it never touches, and the separate story of a 570 GB build folder."
thumbnail: ./assets/cache-settings.jpg
---

One of our projects once held a 27 GB texture cache, 7.8 GB of profiler recordings, and a 4.3 GB write-ahead log sitting beside a 47 MB database. Engine logs from 389 runs added another 1.2 GB.

No single piece of code was wildly wrong. Each wrote something reasonable. **Nothing had ever decided how large any of it should be.** So we made that decision compulsory: everything the engine generates has a declared limit.

![The Streaming page of Project Settings, showing the size limit for the cooked asset cache.](./assets/cache-settings.jpg)

## 1. Four kinds of answer

Every folder the engine writes, in a project's `.pulsar/` directory or in your user's app data, is listed in one file with a policy:

| Policy | For | What happens |
|---|---|---|
| `Capped` | caches and disposable output | a sweep deletes the oldest entries |
| `LimitedByOwner` | a writer with its own limit | that writer enforces it |
| `UserData` | things you made or may want back | never deleted; a warning in the log past a size |
| `DoesNotAccumulate` | settings and records rewritten in place | nothing to enforce |

The line between the first and third is the important one. A thumbnail can be made again. A profiler recording cannot.

```rust
at("thumbnails", capped(256 * MIB, 20_000, 0, HOUR)),
at("crash-reports", capped(64 * MIB, 50, 5, HOUR)),
at("profiling", Policy::UserData { warn_bytes: 2 * GIB }),
at("screenshots", Policy::UserData { warn_bytes: 512 * MIB }),
```

![The Flamegraph Profiler's start screen, listing recent recordings with their age and size. The engine never deletes these.](./assets/profiler-sessions.jpg)

## 2. What the sweep will not delete

A capped folder has four numbers: maximum bytes, maximum entries, how many of the newest to keep regardless, and a minimum idle time. An entry written within that idle time is left alone, because a second editor on the same machine may be using it. Links are neither followed nor counted.

```mermaid
flowchart TD
    A[Entries, newest first] --> B{Among the newest to keep?}
    B -- yes --> K[Keep]
    B -- no --> C{Written recently?}
    C -- yes --> K
    C -- no --> D{Fits within the byte and entry limits?}
    D -- yes --> K
    D -- no --> E[Delete]
```

This means a limit can be passed for a while. We prefer that to deleting a file out from under a running process. An entry that refuses to be removed, such as a library still loaded, also stays.

The per-user sweep runs when the editor starts and the project sweep runs when the project's first scene is created, both off the UI thread. The project sweep also clears `*.tmp` files older than an hour under the cache, which is what a crash leaves behind halfway through a safe write.

## 3. Logs that cannot run away

A log is different from a cache: it grows while you watch, so trimming it later is too late. Engine logs go through `CappedLog`, which keeps at most three segments of 24 MB each:

- `engine.log`, the newest lines;
- `engine.start.log`, the first segment, because how a run started is usually what you need;
- `engine.previous.log`, the segment before the current one.

Whatever came between the start and the previous segment is gone. Older runs are then trimmed to 30 folders and 256 MB.

A cap limits a flood but does not fix it, and a flood pushes the useful lines out. In one 84 MB log, **78 MB was a file watcher announcing the same task phase on every pass.** Setting a phase now logs only when it changes.

SQLite deserves its own mention, since that 4.3 GB file was one. A write-ahead log is not shrunk by default. Our file index sets `journal_size_limit` to 64 MB.

## 4. A test that reads the source

A rule in a document lasts until someone is in a hurry. So a test reads the engine, editor and plugin source and fails on:

1. a folder under `.pulsar/` or the app data that is not declared;
2. a database in write-ahead mode with no size limit;
3. a new file that opens something for appending.

The third has an allow list that records what bounds each exception, and the list may only shrink. It has four entries, among them the capped log itself and the terminal's `>>`, which is your command and your file.

The test reads text, so it is easy to slip past by accident. It does not see a folder name held in a constant, a path assembled another way, a file written somewhere else, or a file that is rewritten ever larger. Review has to catch those. There is also a more basic gap: while the engine's version is below 1.0, our CI skips tests, so today this one runs only when someone runs it.

## 5. The build folder was far worse

The engine's limits do not cover Cargo's `target` directory, and ours reached **570 GB**. One build of the workspace needs about 30 GB.

The rest was history. Cargo does not delete an artifact when it stops building a crate that way. Every different set of features, profile or compiler flags produces a new hashed copy that stays. The debug dependency folder held 47,789 distinct build units for 1,305 crates, and about 437 of 451 GB in repeated crates was older copies.

Two things followed. First, we cut what each copy weighs. Reducing debug information to line tables, and dropping it for dependencies, took one test build from 27.6 GB to 22.2 GB, and backtraces still name every function, though dependencies lose their file and line numbers. Turning off incremental compilation would have saved much more, and we rejected it: rebuilding after a small edit went from under a minute to 163 seconds.

Second, a script prunes what is stale:

```text
just disk                  # where the space goes
just clean-stale           # what would be removed
just clean-stale --apply   # remove it
```

It keeps the newest three copies of each crate and the newest incremental data, never touches anything modified in the last 30 minutes, and deletes nothing unless asked. It cannot know which copy your next build wants, so a build shape you have not used lately compiles again.

The script treats the symptom. The cure is fewer variants: one shared target directory instead of one per task, the same build commands each time, and no one-off profile overrides left lying around.

## 6. What is still open

- Profiler recordings are only warned about, and the warning is a log line that is easy to miss. Recordings in the older database format are far larger than the current one.
- The cooked asset cache has a limit you can set (32 GB by default), but it is applied only when a project opens, so a long session can exceed it. The default is large on purpose: a cache smaller than one scene gets thrown out and rebuilt on every launch.
- `target` directories are handled by a script you have to remember to run.

## 7. The habit

The useful part is not any particular number. Most of them will turn out wrong for somebody. It is that adding a new cache now forces one question before the code is finished: how big may this get, and who deletes it? Answering takes a line. Not answering took us gigabytes to notice.
