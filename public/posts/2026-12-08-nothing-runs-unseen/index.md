---
title: "Nothing Runs Unseen: Every Job and Thread in the Pulsar Editor"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "async", "concurrency", "tooling", "tracing"]
description: "A blank viewport or a frozen window usually leaves nothing to read. In Pulsar, everything the editor does beyond a single UI callback is a task with its own log, every thread is registered, and the editor reports itself when it blocks its own UI. This is how that works."
thumbnail: ./assets/tasks-window.jpg
---

An editor does a great deal that nobody asked it to do out loud. It indexes files, builds thumbnails, starts language servers, compiles shaders, saves layouts and creates renderers. When one of those goes wrong, the symptom is almost always silence: a tab that stays empty, a viewport that stays black, a window that stops answering. The log, if you open it, is a single stream where everything is mixed together.

We wanted a different answer to "why did that not load?". In Pulsar the answer is to open one window, find the job, and read what it said.

![The Tasks window: a list of editor jobs with their states, and the selected job's own log.](./assets/tasks-window.jpg)

To give a sense of scale: we asked a running editor what it was doing about a hundred seconds after it opened a level. It had **98 threads** and had recorded **50 tasks**. Every one of them had a name.

## 1. The rule

Anything the editor does that is more than one UI callback runs as a **task**. A task can be listed, logged, cancelled and diagnosed when it stalls. Nobody starts background work with a bare `std::thread::spawn` or `tokio::spawn`; there are four entry points instead, picked by where the work has to run.

| Entry point | For | Runs on |
|---|---|---|
| `submit_async` | I/O and waiting, the default | a pool worker, as a future |
| `submit` | blocking work such as builds and imports | a pool worker |
| `tracked` | a future some executor already owns | that executor |
| `scope` | work that must stay on this thread | inline |

Two things that matter most are not left to the caller's good manners. Opening an editor tab and initialising the renderer on its first frame always run as tasks, because there is exactly one path to each and the task is built into it. A plugin's editor cannot opt out.

## 2. A log per task

A task is only useful if its log contains its own lines and nobody else's. That is harder than it sounds with async code, where many futures share a thread and take turns on it.

Every task runs inside a `tracing` span, and the task's future is wrapped so that the span is entered **for each poll** and left when the poll returns. A log layer routes anything emitted inside the span into that task's buffer. Two tasks interleaving on one thread cannot mix their lines, because a line belongs to whichever of them was being polled when it was written.

The consequence for people writing editor code is pleasant: there is no logging API to learn. Use `tracing` as usual, and name the stages as you go.

```rust
global().submit_async(desc, |ctx| async move {
    ctx.set_phase("Reading level file");
    let bytes = read(&path).await?;

    ctx.set_phase("Parsing");
    tracing::info!(bytes = bytes.len(), "level read");
    parse(&bytes)
});
```

The phase names pay for themselves the first time something hangs, because the stall report says which one it stopped in.

## 3. Noticing a stall

A watchdog looks at every task once a second. "Stalled" is not one condition, so the report names which kind it is:

| Kind | What it means | Reported after |
|---|---|---|
| Queue wait | queued while every worker is busy | 10 s |
| Never polled | a future that was built and then never awaited | 5 s |
| Blocked poll | synchronous work inside async code | 2 s |
| Blocked thread | an inline task holding the UI or render thread | 1 s |
| Pending | awaiting, with no log, progress or phase change | 15 s |
| No progress | a blocking job that has gone quiet | 30 s |

"Never polled" is worth calling out. A future that nobody awaits does nothing, raises no error and logs nothing. It is one of the quietest mistakes Rust async allows, and here it shows up as a row.

## 4. The editor reports itself

The UI thread has one job, which is to stay responsive. We check that it does, and each failed check becomes a **failed task** with the place to fix it.

- **Blocking calls.** Every function of the engine's file system layer checks whether it is on the UI thread. If it is, the report names the call and the caller's file and line.
- **Slow UI work.** The UI framework brackets each window event, render, action and listener. Anything over 50 ms is reported by what it was.
- **Unresponsive.** A timer beats on the UI thread every 100 ms. If the beats stop for half a second, a watcher records what the thread was inside, by share of samples.

This is not a clean sheet, and the editor is the first to say so. In the hundred seconds we measured, 20 of the 50 tasks had failed, and the ones we read were these reports: a file index query on the UI thread, a redraw that took 134 ms. That is the system working. Each of those used to be a small hitch that nobody could name. Now each is a line with an address on it.

![The Failed tab, listing slow and blocking work on the UI thread with the source location of each.](./assets/failed-tab.jpg)

A good example of what this catches: a `cargo build` writes tens of thousands of files into a project's `target` folder. The file watcher reindexed every one, and the file manager rebuilt its tree on the UI thread for each event. The window went "Not Responding". The fix was to ignore build output, batch bursts of changes and rebuild the tree in a task.

## 5. Every thread

Tasks describe work. A **thread registry** describes the workers, including the ones running no task at all. The same window shows every thread grouped by role, with its owner, whether it is running or waiting and for how long, and the task on it.

![The Threads view: threads grouped by role, with owner, state and current task.](./assets/threads-view.jpg)

The count moves as the editor works: the screenshot above, taken a few minutes into a different run, shows 85. The 98 from our first sample break down like this:

| Role | Threads |
|---|---|
| Compute (rayon) | 48 |
| I/O | 15 |
| Editor task workers | 12 |
| Services | 10 |
| Async (tokio) | 8 |
| Main, render and other | 5 |

Knowing this at all is the point. The engine builds the global rayon pool and the tokio runtime itself, so their workers register as they start. The renderer cannot depend on editor code, so it starts its threads through a small seam of its own, which the editor connects to the task system and a standalone game does not.

## 6. Services have a heartbeat

A render loop or a file watcher never "finishes", so success and failure are the wrong questions. These are **persistent tasks**: they beat once per pass, and silence is what gets reported. A loop that is waiting on purpose marks itself idle, so a quiet inbox is not mistaken for a hang.

![The Services view: long-running loops, each with its category, current phase and state.](./assets/services-view.jpg)

## 7. Keeping it true

Rules like this decay one convenient `spawn` at a time. A test reads the source tree and fails if a file creates a raw thread, runtime or thread pool and is not on an allow list that records why. The list is only allowed to shrink.

There are limits worth stating. A crate that builds its own private runtime is invisible to the registry. Observer callbacks are timed as one group rather than individually. Plugins loaded as separate libraries have their own copy of the UI framework's state, so their UI work is not bracketed yet.

## 8. Why it is worth it

The cost is a rule contributors have to learn and a handful of wrappers. What comes back is that "it just sat there" stops being a bug report you can do nothing with. There is a row, it has a name, it says which phase it reached, and its log is already open.
