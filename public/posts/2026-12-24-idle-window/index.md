---
title: "An idle window woke up 730 times a second"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "wgpui", "ui", "winit", "windows", "performance", "deadlock", "pulsar"]
description: "A window with nothing moving in it asked for a frame every 4 ms, for as long as the program ran. We fixed the framework and the editor hardly changed, because its own panels were asking too. On the way we found two places where the editor could stop for good, and one of them was the watchdog."
thumbnail: ./assets/thumb.jpg
---

We opened the smallest program our UI framework has. `hello_world` is one window with a line of text in it. Nothing moves and there is nothing to click. We left it alone for ten seconds and counted.

It drew 245 empty frames a second. Its main thread woke up about 730 times a second to do that. It used 3% of a processor core to show a sentence that was already on the screen.

3% isn't much. But our editor is built on the same framework, it's open all day, and it's often in the background while a game or a compiler wants the machine. On a laptop, a thread that wakes 730 times a second is also a thread that never lets the processor go to sleep.

## The comment that knew

The loop was easy to find, because it came with an essay. The function winit calls before the event loop goes to sleep, `about_to_wait`, asked every window for a redraw, on a timer. Above it was a comment of about thirty lines, written by us, about an earlier fault in the same place:

> this loop, unthrottled, drove `request_redraw()` [...] at 15,000-30,000Hz while genuinely idle, pinning a full CPU core for no visual benefit

So we had been here before. The loop had once run as fast as it could, up to 30,000 times a second, and the repair had been to cap it. The cap was a constant:

```rust
const IDLE_POLL_INTERVAL: std::time::Duration = std::time::Duration::from_millis(4);
```

4 ms is 250 a second, picked to sit above the refresh rate of any screen, so that no window waits for a frame it could have shown. As a repair for 30,000 it was a good one. It just left the question underneath alone. A window that has nothing new to show doesn't need 250 chances a second to say so.

The timer had one real job left. After an input event the window kept presenting for a second. That was there from when the window presented its own frames. Since then a compositor had taken presenting over, and the code behind the grace period had become a no-op. The timer was keeping a mechanism alive that did nothing.

And there was a number we'd been fooling ourselves with. The editor shows a UI frame rate. It counted these empty frames, so an idle editor proudly reported about 245.

## Ask first

The new loop asks each window whether a frame would do anything. If no window wants one, it sleeps.

```rust
for window in self.windows.values() {
    if !window.wants_frame() {
        continue;
    }
    let last_requested_at = &window.0.state.last_redraw_requested_at;
    let due_at = last_requested_at
        .get()
        .map_or(now, |last| last + FRAME_POLL_INTERVAL);
    if due_at <= now {
        last_requested_at.set(Some(now));
        next_wake = next_wake.min(now + FRAME_POLL_INTERVAL);
        window.window().request_redraw();
    } else {
        next_wake = next_wake.min(due_at);
    }
}
```

The reason this can't miss anything is worth a sentence. Everything that can make a window want a frame, such as a click, a finished task or a changed value, runs on this thread, inside an event. By the time the loop reaches this point the event is over, so whatever it changed is already visible to `wants_frame`. There is no moment in between where somebody else could flip the answer.

There's one exception, and it's why the loop still wakes now and then. When the graphics device is lost, that can happen on another thread, and no event arrives. So the loop looks once a second.

```rust
/// How long the event loop sleeps when nothing happens. Another thread losing
/// the GPU device sends no event, so `recover_lost_device` has to look.
const IDLE_WAKE_INTERVAL: std::time::Duration = std::time::Duration::from_secs(1);
```

On the cloud machine where we'd counted the 730, ten seconds of an idle window went from 7,300 wake-ups to 20.

![Bar chart: 7,300 wake-ups before and 20 after](./assets/hello.svg)

Then the same program on a Windows 11 PC with an RTX 3060, three runs of ten seconds each, before and after the whole set of changes:

| `hello_world`, still, 10 s | Before | After |
|---|---|---|
| CPU time | 703 to 938 ms | 0 to 31 ms |
| Main thread switches | 3,406 to 7,217 | 10 to 20 |
| Threads | 102 to 103 | 37 to 40 |
| Private memory | 150 to 159 MB | 143 to 155 MB |

The threads are from another change. The framework started eight worker threads per processor core at launch, which is 256 on a machine with 32 of them, and now starts them when there's work.

## The editor hardly noticed

We put the new framework into the editor and opened a level on the same PC. Menus worked, tooltips worked, typing and scrolling and resizing worked. It ran 122 to 124 threads where it had run 172 to 176. We looked at its idle CPU time, and it hadn't clearly dropped.

That's an unpleasant kind of result, because nothing is broken. The fix was right, it was in, and the program it was meant for behaved as if it wasn't.

The editor was asking for the frames itself.

A level editor shows a lot of state the UI framework can't see. The renderer lives on its own threads. The selection sits behind a lock. The physics, the camera, the build queue and the asset loader all change without telling a panel. So each panel had what we call a frame pump: a small function that runs before each frame, compares the state with what the panel last drew, and marks the panel for redrawing if there's a difference. It was written to avoid something worse, which was redrawing everything on every frame.

The pump ran in `on_next_frame`. And at the end of each run it asked for the next one, because otherwise it would never run again.

![Before, each pump asked for a frame so that it could look again. After, the window calls the pump before a frame, after an event and ten times a second, and sleeps otherwise](./assets/pump.svg)

Every panel did this, including the ones hidden behind another tab. It had never shown, because the framework's own timer kept the thread awake anyway. Two causes, one on top of the other, and removing the first only uncovered the second.

## A way to look without asking

What the panels needed was a different promise from the framework: call me when something may have changed, and don't draw because of it.

```rust
/// Calls `callback` when something it reads may have changed, until it
/// returns `false` or the subscription is dropped: before every frame,
/// after the UI thread handled an event or ran a task, and ten times a
/// second otherwise.
pub fn watch_for_changes(
    &self,
    callback: impl FnMut(&mut Window, &mut App) -> bool + 'static,
) -> Subscription
```

Ten times a second is a trade, and it has a cost. If another thread changes something and wakes nobody, the panel now shows it within 100 ms instead of 4. For a status line that's fine. For the viewport it wouldn't be, and it doesn't apply there, since a frame the renderer publishes still wakes the window straight away.

The pleasant part was that no panel had to change. They all went through one helper, `spawn_frame_pump`, so the helper moved to the new call and that was it. One panel did need frames whatever happened, the one that runs while a VR headset is in use, and it says so with one line:

```rust
pub fn keep_running(window: &Window) {
    window.on_next_frame(|_, _| {});
}
```

It now also stops when you leave VR. Before, it hadn't.

A test window with five such watchers went from 460 ms of processor time in ten seconds to 10.

## Measured in the real thing

For the editor itself we used a laptop: Windows on ARM64, RTX Spark, DirectX 12, a release build, the `voxel_blocks` example open and no input. Averages of 10-second samples.

| | Main thread switches | Main thread CPU | Whole editor CPU |
|---|---|---|---|
| Level in front, before | 5,222 | 609 ms | 2,074 ms |
| Level in front, after | 1,321 | 279 ms | 1,695 ms |
| Text tab in front, before | 5,129 | 516 ms | 755 ms |
| Text tab in front, after | 921 | 143 ms | 354 ms |

![Grouped bars: level in front 5,222 before and 1,321 after; text tab in front 5,129 before and 921 after](./assets/editor.svg)

The before rows come from one start of the editor and the after rows from two, with three or four samples each. A second "before" start was disturbed, so we threw it out.

1,321 is not 20. With a level in front, the renderer is drawing the level, and each frame it publishes wakes the window. That's the part of the editor that does have something to show. The last column says the same: with a text file in front the editor halves its processor time, with a level in front it saves 18%.

The comparison nearly went wrong in a dull way. Our test runs keep their settings apart from the laptop's own, and in some pairs the two builds had started on different graphics APIs, one on Vulkan and one on DirectX 12. The totals were quite different and none of that was our change. We only kept pairs where the log said the same thing on both sides. (The same trap caught us with [the people who had no legs](/2026-12-24-no-legs).)

## The watchdog that froze the thread it was watching

While we were starting the editor over and over for these samples, one start showed no window for 20 seconds. We started it 190 more times and it didn't happen again.

We can't prove what that one start was. Looking for it, though, we found something that would do exactly that.

The editor has a watcher. If the main thread makes no progress for five seconds, the watcher writes down where it's stuck, so that a bug report has more in it than "it froze". To do that on Windows it suspended the main thread, walked its stack, turned the addresses into function names, and let the thread go again.

Turning an address into a name means loading the symbols of the library it belongs to. Loading symbols takes the loader lock, a lock inside Windows that is held while a library is being loaded. Now suppose the main thread was slow because it was loading a library.

![The main thread holds the loader lock and is suspended by the watcher. The watcher then waits for the loader lock. Neither can go on](./assets/loader.svg)

The main thread holds the lock and can't run, because it's suspended. The watcher will let it run as soon as it has the names, and it can't have the names, because it's waiting for the lock. Before the watcher stepped in, the main thread was slow. After it, the main thread was finished.

So now the thread is suspended for as long as it takes to copy its registers and up to 1 MB of its stack, and the walk happens on the copy, with the thread running again. The buffer is allocated before the thread is stopped, for the same reason. The memory allocator has a lock as well.

```rust
let mut stack = StackCopy::new();          // before the thread is stopped
if SuspendThread(thread) == u32::MAX { /* … */ }
let copied = GetThreadContext(thread, &mut context) != 0
    && stack.fill(process, context.u64(CONTEXT_RSP));
ResumeThread(thread);
// walk `stack` from here on
```

A test starts a thread that holds the loader lock and then captures it. That and the ordinary capture test passed 21 out of 21 runs on x64 Windows. The walker doesn't do ARM64 yet, so on the laptop these tests don't run.

## Reading twice

There was a second way to stop for good, and this one we could see. It had left stacks behind on a PC where the editor had really frozen while drawing.

The viewport panel took a read lock on the editor's state and held it while it built itself. Some of the code it called took a read lock on the same state. Two readers at once are fine. That's the point of a read lock, and it works every time you try it.

It stops working when a third thread wants to write. Our lock, like most, doesn't let new readers go ahead of a waiting writer, or the writer might wait forever. So the first read is held, a background task asks to write and queues, and then the panel asks to read a second time and queues behind the writer. The writer waits for the first read to end. The first read ends when the panel is done drawing. The panel is waiting for its second read.

There were four such places: the camera mode buttons, one overlay when it's first opened, the plugins' debug overlays, and the component tree in the properties panel. The state is now read once and handed down. The plugins' overlays read it on their own, so they're built before the lock is taken.

We never saw this freeze on the laptop, with either build. The fix rests on the stacks from the PC where it happened and on tests that count how often the state is read during a draw. Those fail without the change.

## The bookkeeping that never paid off

One more fault belongs here, because it's the opposite mistake. The timer did too much when nothing changed. This one did too much when something did.

When a view has to be redrawn, the framework lays it out again: sizes, positions, line breaks. Most of a view is usually the same as last time, so some months ago we gave every layout node an identity that survives from one frame to the next. An element whose style and children hadn't changed could then keep its node and skip the work. To find out whether anything had changed, each element's style was hashed on every redraw, and each parent repeated the work for everything below it.

We added a counter for how many nodes were really reused. Over 480 redraws of a test tree it said 0. We tried other shapes of tree. 0 in every one.

The keys never matched. And the test for the feature passed, and had passed since it was written, because it checked that the result was right, and the result was right. It was right for the reason that everything had been laid out from scratch, exactly as before, with some hashing on top.

The obvious repair would be to fix the keys. We read a little further and stopped. Had the nodes been reused, they would have kept their old positions, so the mismatch was the only thing standing between us and a UI with elements in last frame's places. So we took the whole mechanism out. It was 654 lines deleted for 69 added.

| Full redraw, no drawing, four-core cloud machine | With the bookkeeping | Without |
|---|---|---|
| Tree of about 1,000 elements | 7.1 ms | 4.5 ms |
| 40 elements, each inside the last | 0.43 ms | 0.19 ms |

![Bars: 1,000 elements 7.1 to 4.5 ms; 40 nested elements 0.43 to 0.19 ms](./assets/layout.svg)

Those trees are made up, and the saving in the editor hasn't been measured. But the lesson carries over from the first half of this post. A cache needs a number that says how often it hits. Without one, a cache that never hits looks exactly like a cache that works.

## What does want a frame

It's a short list once you write it down. A window wants a frame when something in it was marked as changed, when somebody called `on_next_frame`, when the renderer couldn't finish the last one, or when its swapchain was replaced. It never wants one while it has no area, because a minimised window's redraws are dropped anyway. That last rule matters more than it looks: without it, a minimised window with a pending change would ask, be ignored, and ask again, forever.

Two things on Windows still need the 4 ms rhythm, and only while they last. During a drag of files from another program, Windows sends no movement events, so the loop has to go and look where the pointer is. And a touchpad gesture coasts after the fingers have gone, with nobody left to send an event. Both put their own wake-up time in and take it out again when they're done.

## Other people's timers

None of this is a new idea. Immediate-mode UI libraries have had a "repaint only when asked" mode for years, and winit's own documentation points you to `ControlFlow::Wait`. The trap we fell into is a line further on. `request_redraw` is itself an event, so it wakes the loop whatever the control flow says. A program that sets `Wait` and then asks for a redraw in `about_to_wait` spins, and it looks as though the setting is broken. If your winit program is busy while idle, look there first.

## What is not done

- The pointer entering or leaving the window still redraws all of it, and so does a change of focus.
- The laptop samples are few, and the "before" side is one start. The direction isn't in doubt, but don't read 18% as 18.0%.
- The framework's `watch_for_changes` was compiled for macOS and has not been run there.
- The one start that showed no window is still a guess. The loader lock fits it, and we didn't catch it in the act.
- Ten looks a second is still ten more than zero. Each piece of state that learns to announce its changes could stop being polled.
