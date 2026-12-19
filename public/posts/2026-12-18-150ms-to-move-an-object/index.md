---
title: "Moving an object took 150 ms to show up on the other screen"
date: "2026-12-18"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "multiplayer", "collaboration", "networking", "udp", "scenedb", "replication", "editor"]
description: "Two editors shared one level. Camera avatars moved fine and dragged objects lagged badly, at about 150 ms per edit. The session was running on the UI thread behind a write lock on the whole editor state. This is what we built instead: a net thread, quantised delta state for drags, and a UDP lane. A test harness on the new path now reports about 47 ms, measured a different way."
thumbnail: ./assets/thumb.jpg
---

This is one of a set of posts about several people working in one Pulsar project.

- [We joined a full project from an empty folder](/2026-12-18-joined-from-an-empty-folder): how a guest gets the host's files, and what stops them editing before the copy is safe.
- This one: why a dragged object lagged on everyone else's screen, and the netcode under the level editor.
- [Everyone in the same Blueprint](/2026-12-18-everyone-in-the-same-blueprint): sharing graphs and other documents field by field.
- [Editing one object shouldn't stop the whole scene](/2026-12-18-editing-one-object): writing one object while the frame reads the level.
- [It took 57 files to move an object while the frame reads it](/2026-12-18-57-files-to-move-an-object): why the editor needed per-row writes, the readers that had to change, and what it costs.
- [Every light in Helio now goes through one path](/2026-12-18-every-light-one-path): the renderer's lights and shadows, rebuilt around one way of choosing a light.

On the night of 16 December we committed the first version of shared level editing. Two editors, one level, a host and a guest. You could see the other person's camera in your viewport and their selection got an outline in their colour. Their cameras moved well enough. Their objects did not. Drag something in one editor and the other editor showed it late and in jerks, and the report from the person sitting in front of it was that object movement was still awful while the camera avatars were fine.

We measured it through the engine's MCP server, which lets a script drive a running editor, and got about 150 ms from an edit on one side to the change on the other. The clock we were measuring with is coarse: each MCP call costs about 30 ms, so read that as 150 give or take one of those steps.

We rebuilt the path the next day. There is also a measured number for the new code, from a test harness, and it was taken so differently from the 150 ms that the two should not be subtracted or divided. Both are described below.

![A dim hall in the level editor viewport with rows of benches and five light-bulb icons. Two other participants are visible as wireframe heads with a coloured screen in front of each and a beam pointing where they look, tagged Bo in pink and Cy in blue](./assets/three-editors-a.png)
*Three editors in one level, seen from the third one. Bo and Cy are the other two, each drawn where their editor camera is and pointing where it looks. The level is dark; the grid lines and the bulbs are editor furniture.*

## What a shared level is made of

A bit of background first, because the lag came from where this machinery ran, and most of the machinery survived the fix.

The level is one replicated document. To the replication layer a scene is a set of JSON nodes, one per object, holding the object's fields and its component instances. An edit is a list of small operations on those nodes. These are all of them, from `engine_collaboration`, with the comments trimmed a little:

```rust
pub enum Edit {
    /// A new object: its whole node (fields and components).
    Create { id: String, node: String },
    /// Remove an object and every descendant.
    Remove { id: String },
    /// Set the value at `path`. `value` is JSON.
    Set { id: String, path: String, value: String },
    /// Remove the key at `path`.
    Unset { id: String, path: String },
    /// Move an object under another (or to the root), refusing a cycle.
    Reparent { id: String, parent: Option<String> },
    AddComponent { id: String, after: Option<String>, component: String },
    RemoveComponent { id: String, instance: String },
    MoveComponent { id: String, instance: String, after: Option<String> },
    /// Sibling order: place the object right after the sibling `after`.
    MoveSibling { id: String, after: Option<String> },
}

/// One user action: edits applied together or not at all.
pub struct SceneOp(pub Vec<Edit>);
```

Nothing in there knows what a light or a mesh is. A component is `{class_name, enabled, data}` and is found by an instance id inside its data, never by its position in a list. A plugin that adds a component class gets sharing without writing any.

One participant is the authority. Ops go to it, it checks them against roles and limits, puts them in an order, and tells everyone. Each other participant applies its own edit immediately, queues it, and replays its pending edits on top of whatever the authority confirms. If the authority refuses one, it is rolled back. That is the usual optimistic-apply arrangement, and it lives in a crate called `collab` in our UI repository, which has no knowledge of scenes or of GPUI. The scene side plugs in through an adapter.

We did not write our own text merging for the text fields. We use [Loro](https://github.com/loro-dev/loro), and picked it after feeding two libraries 20,000 random and mutated update buffers, because updates arrive from another machine and the importer must survive garbage. Loro took all of them without a panic in 79 ms. The other candidate, yrs, panicked 141 times and spent about 335 seconds, some single inputs running for seconds. That test says nothing about how the two compare as CRDTs, only about what you can safely put behind a socket.

Objects are addressed by their stable string id. When a participant creates something during a session, the id carries their participant number, `u3-17` for the eighteenth thing participant 3 made, so two people creating objects at once cannot collide and nothing needs renumbering afterwards.

The nice property of this design is where edits come from. The editor already had one function every command goes through, and it already captured the affected objects before and after for undo. A replicated edit is the difference between those two captures. Every command, including plugin commands we have never seen, shares itself for free.

The trouble is everything that does not go through a command. A gizmo drag writes transforms straight into the world, frame after frame, and only records itself when you let go. A property field might write a component directly. A tool might do anything. How the first version found those is the second half of why it was slow.

### Refusals, and undo

Applying your own edit before the authority has seen it means sometimes taking it back. The replica keeps two things: the confirmed state, which is what the authority has accepted in its order, and a queue of your pending ops. What you see is the first with the second replayed on top.

When someone else's op lands on a field you have an edit pending for, the confirmed state takes theirs and yours is replayed over it, so your value stays on your screen. The authority's order then decides. If yours is sequenced after theirs, yours is the final value everywhere. If it was sequenced before, your acknowledgement arrives after their op and your screen settles on their value with no extra message. When the authority refuses an op, for a role you don't have or a target somebody deleted, that op is dropped along with anything queued that depended on it, the reason comes back typed, and the undo entry goes with it.

Undo is the part that changes most. An editor's usual undo is a stack of snapshots, and restoring a snapshot in a shared level would erase everything other people did since. So while a session is open, undo is yours alone and works field by field: it reverses what you did and leaves their changes to the same object standing. The editor's own history is not used during a session and is cleared when the session ends.

The convergence tests run a seeded network that cuts, reorders, duplicates and corrupts, and then check that every replica ended with the same document. The scene version has a soak of 2,000 seeds that is ignored by default and passes in 27 seconds when asked. None of that says anything about speed. All of those tests passed on 16 December, on the build that lagged.

## The version that lagged

Here is the loop that ran the session, from the commit on 16 December. It is real code and the comment is the original one.

```rust
// A shared editing session: move its bytes, apply what the others did,
// share our selection and our drag. It runs about every 8 ms while a
// session is open (a drag is sampled and shown at the display's pace;
// the 50 ms loop below would step it at 20 Hz)
let collab_state = Arc::clone(&shared_state);
cx.spawn(async move |this, cx| loop {
    let open = collab_state.read().scene.collab.is_some();
    cx.background_executor()
        .timer(std::time::Duration::from_millis(if open { 8 } else { 100 }))
        .await;
    // ...
    let (notify, refresh) = {
        let mut s = collab_state.write();
        let selection = s.scene.selected_objects();
        match s.scene.pump_collab(&selection) {
            // ...
        }
    };
    // ...
})
.detach();
```

`cx.spawn` in GPUI runs the future on the UI thread. `collab_state` is the level editor's whole state, and `.write()` takes it exclusively. So every 8 ms or so, the thread that draws the interface took the lock that nearly everything in the level editor reads through, and did all of this while holding it:

- read bytes from the socket and decode them;
- on the host, run the authority: validate, order, encode replies for every guest;
- apply remote ops into the scene world;
- sample the objects you were dragging and turn them into ops;
- look for edits nobody had recorded;
- hash everyone's presence to see whether an outline or a camera had changed.

Each item was reasonable when written. They were all written by someone thinking "this is cheap, and it has to happen about as often as a frame".

Two of them deserve a closer look, because they are how you end up at 150 ms without any single thing being slow.

A drag was streamed as ordinary ops. While you dragged, `stream_moves` compared each selected object's transform with what it had last sent and, at most every 16 ms, built a batch of edits in the JSON form above. Those went down the reliable, ordered path: authority checks, sequence numbers, acknowledgements. A guest stopped sampling when 24 ops were waiting to be confirmed. This is a lot of ceremony for a position that will be obsolete in one frame, and a reliable ordered stream has the property you least want for it: when one message is late, everything behind it waits.

Receiving had its own delay, on purpose. Samples arrive unevenly, so a module called `glide` drew remote objects 66 ms behind the newest sample and interpolated between the ones it had. The document held the authority's value and the world held an eased one, and the two were kept apart for every moving object.

Then there was the search for unrecorded edits. A function called `settle` kept a shadow copy of every object's node as the session last knew it. When the scene's revision changed and nothing explained it, it captured the whole scene again and compared. We knew that was expensive. It was capped at levels of 1,500 objects, and it rate-limited itself by timing each scan and waiting ten times as long before the next one. It was still a whole-scene capture, on the UI thread, inside the write lock.

## Turning knobs

The first response to "it lags" was to turn the obvious knobs. How long to coalesce edits before sending. How far behind to glide. How long to wait between scans. None of it changed anything you could feel.

In hindsight that result was the diagnosis. If three delays that are all supposed to be part of the latency can be changed and the latency does not move, the time is being spent somewhere else: waiting for a turn on the UI thread, and waiting for a lock that the renderer and every panel also want. The session could only make progress when the UI got round to it, and while it made progress nothing else could.

The camera avatars fit this. A camera is one small latest-value message. It is never queued behind older cameras in any way you would notice, applying it writes nothing into the scene, and drawing it was at that time a screen-space overlay on top of the viewport. It went through the same pump as everything else and came out looking fine, because it asked almost nothing of the pump. Objects needed the scene written, the authority run, and a scan on the side.

## A net thread

On 17 December the session moved onto its own thread. There is one per open shared level, registered with the editor's task system like any other long-running service, so it shows up in the Tasks window with a heartbeat and its own profiler scopes (`collab::net::tick`, `recv`, `decode`, `host_step`, `encode`, `send` and so on).

The thread owns everything that used to happen in the timer: the connection, the authority or the replica, the pose stream, interpolation and change detection. The editor holds a handle. Calls on the handle either push a command into a bounded queue, write a latest-value cell (selection, camera, text caret), or read an immutable snapshot the net thread last published. None of them does I/O. In the other direction, the net thread sets a few flags in a small outbox and wakes the UI, which swaps the flags out and bumps the scene revision.

One pass of the thread is short enough to show whole:

```rust
pub(super) fn step(&mut self) -> bool {
    profiling::profile_scope!("collab::net::tick");
    let t0 = Instant::now();
    let now_us = self.now_us();
    let now = now_us / 1000;
    self.watch.lock().now_us = now_us;
    let mut busy = false;
    busy |= self.drain_commands(now, now_us);
    busy |= self.protocol(now, now_us);
    self.flush_presence(now_us);
    busy |= self.detect_local(now, now_us);
    busy |= self.send_poses(now, now_us);
    busy |= self.interpolate(now_us);
    self.marks();
    self.publish(now_us);
    // counters, and wake the UI if the outbox has something
}
```

It has no timer of its own to wait for. After any activity it keeps stepping and yielding for 40 ms, so the reply to a burst leaves within one step. When things are quiet it parks for 500 microseconds at a time, and a command from the UI unparks it at once.

This is a thread that spins while anything is moving, which is a trade-off we should be plain about. It costs a core's attention during a drag in exchange for never adding a timer tick to the path.

### Sharing one world without copying it

The obvious way to give a net thread a scene is to give it a copy and reconcile. We didn't want a second copy of a level, so the net thread uses the same `Arc<RwLock<SceneDb>>` the editor and the renderer use, and never touches the editor state at all:

```rust
impl LiveScene {
    /// Run `f` with read access to the world.
    pub fn with_world<R>(&self, f: impl FnOnce(&World) -> R) -> R {
        f(&self.scene.read_recursive().world)
    }

    /// [`Self::with_world_mut`] that gives up after `wait` instead of blocking
    /// (the renderer holds the scene every frame): `None` when it could not
    /// get the lock.
    pub fn try_with_world_mut<R>(&self, wait: Duration, f: impl FnOnce(&mut World) -> R) -> Option<R> {
        let mut scene = self.scene.try_write_for(wait)?;
        Some(f(&mut scene.world))
    }
    // ...
}
```

A remote op takes the write lock for one object write. Interpolated positions and selection marks are less important than the frame, so they use the `try` form with a 2 ms limit and skip the step if the renderer has the scene. A skipped interpolation write loses nothing: the next evaluation produces a newer position anyway. The skips are counted.

The thread also has to be restrained. A step can run about 2,000 times a second, and writing interpolated positions at that rate would mean fighting the renderer for the lock it needs every frame, to produce positions no display will ever show. Interpolation writes are limited to one every 8 ms.

### Finding edits without scanning

The whole-scene scan is gone. SceneDB, our entity store, keeps a change journal per component type, and you can open a cursor on a journal and ask what happened since you last looked. The new watcher opens cursors on transform, name, visibility, render properties, parent, sibling order, stable id, component metadata and every registered component class. Reading them costs one integer comparison when the world has not changed, and is proportional to the number of changes when it has.

The catch with watching a world that you also write to is that you hear yourself. Apply a remote move, read the journal, find a transform changed with no local command to explain it, and send it straight back. Every write the net thread makes is wrapped, inside one lock hold, in a `collect` before it (take what other people wrote) and a `discard` after it (skip what I just caused):

```rust
let mut watch = watch.lock();
watch.data.forget_object(id);
let now = watch.now_us;
watch.collect(w, now);
let r = write_node(w, id, node);
watch.discard(w);
r
```

A journal can overflow if enough changes at once. Then the watcher rebuilds its index from the world, and the host sends a digest of the scene so anyone who missed something notices and resyncs.

What the watcher finds is sorted into two paths. A change of name, visibility, parent, component data and so on waits until it has been quiet for 120 ms, so that typing a name is one edit and not twelve, and then goes down the reliable path as ordinary ops. A changed transform goes somewhere else entirely.

### What the watcher does with what it finds

Each dirty object carries a small record of which things changed about it: transform, name, visibility, properties, parent, place among siblings, newly created, and which component instances were added, removed or modified. That record turns into the same `Edit` values a command would have produced:

```rust
if d.name {
    edits.push(set("name", &node["name"]));
}
if d.visibility {
    edits.push(set("visible", &node["visible"]));
    edits.push(set("locked", &node["locked"]));
}
if d.props {
    edits.push(set("props", &node["props"]));
}
if d.parent {
    edits.push(Edit::Reparent { id: id.to_string(), parent: node["parent"].as_str().map(str::to_string) });
} else if d.order {
    // ... a MoveSibling naming the object now in front of it
}
```

Before the edits go out, the ready objects are sorted parents first, so a guest is never asked to create a child under something it has not heard of, and sibling moves are ordered so each follows the move it depends on.

Component data needed one more step. A sculpted terrain or a painted mask is a very long array inside one component, and a stroke changes a handful of its elements. Sending the whole array for that would be silly, so the watcher keeps the last value it shared for each instance, bounded at 16 MiB in total, and when an array of more than 32 elements differs in at most 64 places it sends those elements by index. The cache is dropped for an object the moment a remote write touches it, because diffing against a stale copy would be worse than not diffing.

There are limits, and we would rather hit them loudly. An op holds 256 edits and one value may be 256 KiB. A change bigger than that is not shared, and the editor says so in the session's error field instead of dropping it in silence. If it was the host's edit, the next digest makes the others resync and pick it up.

One thing sits outside this design: something that writes component memory without going through SceneDB leaves no journal entry, and nothing can detect it.

## Drags are state

A drag is the case where the reliable path is wrong. Nobody needs the eleventh-to-last position of a cube. If a message with a position is lost, the right response is to send the current position, which is different by now, and the old one can stay lost.

So moving transforms go through a separate crate, `pulsar_state_sync`. It knows nothing about editors, scenes, transports or JSON. You give it a key and a handful of numbers, and it produces datagrams that any lossy channel may carry, delay, duplicate, reorder or drop.

![Diagram of a dragged object going from your editor's UI thread, to your net thread which quantises and encrypts, across to the other editor's net thread which interpolates about 35 ms behind, and up to its UI thread](./assets/drag-pipeline.png)
*The path of a drag. The diagram folds the encryption into one net thread box; in the code it happens one thread further down, in the thread that owns the connection for the whole project session.*

### Numbers that are equal on both ends

The first thing the crate does with a transform is throw away precision. Each number, called a lane, is stored as an integer multiple of a step:

```rust
/// Position (3), rotation in degrees (3), scale (3): the transform every
/// scene entity has. Steps: ~0.5 mm, ~0.0055 degrees, 1/4096.
pub fn transform() -> Arc<Self> {
    Self::new(vec![
        Lane::linear(1.0 / 2048.0),
        Lane::linear(1.0 / 2048.0),
        Lane::linear(1.0 / 2048.0),
        Lane::angle_degrees(360.0 / 65536.0),
        Lane::angle_degrees(360.0 / 65536.0),
        Lane::angle_degrees(360.0 / 65536.0),
        Lane::linear(1.0 / 4096.0),
        Lane::linear(1.0 / 4096.0),
        Lane::linear(1.0 / 4096.0),
    ])
}
```

Half a millimetre is well under what you can see while something is being dragged. Once both sides hold integers, "are we the same" has an exact answer, and the difference between two states is a small integer that packs into a byte or two. Angles wrap, so going from 359 degrees to 1 degree is a step of +2 and not of -358.

Only lanes that changed are written, behind a bit mask. Keys are sent once: the editor's keys are strings, and the first frames carry "index 7 means this object", repeated until the other side acknowledges it, after which the object is just a 7.

### The resend rule

This is the part of the crate we like best, because there is no retransmit queue in it.

The sender keeps, for every entity, its current value and the newest value the other side has acknowledged. An entity whose current value differs from the acknowledged one is "pending". Every frame is built from the pending set. That is the whole reliability mechanism. If a frame is lost, its entities are still pending, and the next frame that includes them carries their values as of now.

Sending a pending entity in every frame would waste bandwidth while the acknowledgement is still on its way back, so there is a pace:

```rust
fn due(&self, s: &Slot<K>, ts_us: u64) -> bool {
    if s.fresh {
        return true;
    }
    let wait = if self.max_sends > 0 && s.sends_since_change >= self.max_sends {
        self.refresh_us
    } else {
        self.resend_us
    };
    ts_us >= s.sent_at + wait
}
```

A value that just changed goes out at once. One that has been sent and not yet confirmed waits 60 ms, about a round trip and a half on the links we had in mind, before going again. The `max_sends` branch is for fields that are allowed to be sloppier than a transform; the editor doesn't use it.

The acknowledgement side is this:

```rust
pub fn on_ack(&mut self, ack: u32, bits: u32) {
    if ack == 0 {
        return;
    }
    let acked = |seq: u32| seq == ack
        || (seq < ack && ack - seq <= ACK_WINDOW && bits & (1 << (ack - seq - 1)) != 0);
    // for each in-flight frame that is acked:
    //     for each entity it carried:
    //         the values it carried become the baseline, if newer
    //         if the current value still equals them, it is no longer pending
}
```

The acknowledgement is the number of the newest frame received plus a 32-bit field saying which of the 32 before it also arrived, and it rides on frames going the other way. So one lost acknowledgement costs nothing, because the next one repeats it.

Note what is remembered about an in-flight frame: the values it carried. When the acknowledgement comes back, those values become the baseline, even if the object has moved since. The next delta is taken from something the receiver is known to hold.

On the receiving side the rule is newest wins, per entity. A late frame can never move an object backwards. It is still kept as a possible baseline, because the sender may delta against it.

### When it does not all fit

A frame has an exact byte budget, 1,000 bytes in the editor (which leaves room for the envelopes inside one datagram), with at most six frames per peer per step. If more entities are due than fit, each one that misses out carries its priority forward and adds to it next time, so the ones that have waited longest get to the front. Nothing can be starved by a busy neighbour.

The editor also limits what it streams to 256 objects at once. A larger selection is not sampled while it moves; it is committed when it stops.

Decoding treats the other machine as hostile. Every count is checked before it sizes anything, and the tests throw 30,000 random frames at it, plus every truncation and bit flip of real ones, expecting an error each time and never a panic.

### What it costs on the wire

The crate has a deterministic network simulator in its tests: a simulated clock and a link that loses, duplicates, reorders and jitters. In it, six different random seeds with 5 to 30% loss, 5% duplication, 40 ms of jitter and 300 moving entities all converged on the exact quantised truth, and an idle link with everything acknowledged sends nothing at all.

For bandwidth, with every entity doing a random walk of up to 10 cm per frame at 60 Hz, which is a harder pattern than a hand on a gizmo:

| Moving entities | Loss | Upstream |
|---|---|---|
| 100 | 0% | 50.7 kB/s (8.4 bytes per entity per frame) |
| 1,000 | 0% | 496 kB/s |
| 1,000 | 10% | 499 kB/s |

These are from a simulation on 17 December, headers and acknowledgements included. A later benchmark, after the frame format gained a tick field, put steady motion at 5.9 bytes per entity and the same random walk at 8.3, with 0 for idle. Ten percent loss barely changes the total, which is what you get when a resend replaces a newer send instead of adding to it.

For the common case in a level editor, one person dragging a few things, bandwidth was never going to be the problem.

## Showing it on the other side

A received sample is not written to the world as it arrives. It goes into an interpolator, which draws each moving object a little in the past, between two samples it already has:

```rust
impl Default for InterpConfig {
    fn default() -> Self {
        InterpConfig { delay_us: 35_000, hold_us: 120_000 }
    }
}
```

35 ms is about two intervals of the 60 Hz sample stream. A late packet lands inside that window and nobody sees a stall. We had 66 ms in the first version. There is no extrapolation: past the newest sample the object holds still, because a cube that overshoots and snaps back while someone is trying to place it is worse than one that waits. After 120 ms of silence it is written once more, exactly, and released.

Two local rules sit on top. An object you are dragging yourself ignores everyone else's samples. And the interpolator remembers what it last wrote; if the world holds something different, you touched the object, so it lets go:

```rust
let cur = w.get::<Transform>(e).copied();
if let (Some(cur), Some(shown)) = (cur, p.shown.get(id)) {
    if cur != *shown {
        // Someone else (the local user) moved it: theirs wins.
        p.interp.forget(id);
        p.shown.remove(id);
        continue;
    }
}
```

### Then one exact op

Quantised positions are fine to look at and wrong to save. A position rounded to half a millimetre that gets written into a level file is a small lie that accumulates.

So when a dragged object has not changed for 300 ms, the net thread sends one ordinary `Set transform` op with the full values, down the reliable path, for every object that came to rest, up to 200 edits in one op. That op is what everyone's document ends up holding. The stream before it was only ever something to look at. If you recorded the drag with a proper command, that command covers it and is one undo step; the stream is never a step of its own.

This split made one of our own tests wrong. The old test for dragging 50 objects asserted that the number of poses sent equalled the number of ops times 50, which stopped meaning anything once a drag was no longer ops. It is now `a_selection_of_fifty_objects_streams_as_poses_and_commits_as_one_op`, and the name is the design.

The host does one more thing for guests. It does not copy a guest's datagram to the other guests; it takes the values out and feeds them into its own sender for each of those peers, encoded against what that peer has acknowledged. A guest on a bad link gets resends paced to their link, and the others are unaffected.

## The UDP lane

A lossy protocol over TCP is only half lossy. TCP will retransmit the lost packet whether you want it or not, and hold back everything behind it while it does.

The direct connection therefore has two lanes, and this code now lives in `pulsar_net`. Reliable frames go over TCP. Lossy frames go over UDP if the UDP lane has proved itself, and over TCP if it has not. The client probes for a path every 250 ms at first; the lane counts as up while something authentic arrived in the last 3 seconds; a path that fails is retried every 5 seconds. The fallback is one function:

```rust
/// Send a lossy frame on UDP. False means "use the TCP lossy lane": the
/// lane is down, or the frame does not fit one datagram.
pub fn send(&mut self, payload: &[u8], now: Instant) -> bool {
    if !self.lane.up(now) {
        self.lane.note_fallback();
        return false;
    }
    match self.lane.seal_data(payload) {
        Some(dg) if self.io.send_to(&dg, self.dest).is_ok() => true,
        _ => {
            self.lane.note_fallback();
            false
        }
    }
}
```

The connection is encrypted and authenticated by the join token: an X25519 exchange mixed with the shared secret, then ChaCha20-Poly1305 on every record, using `ring`, with UDP keys derived from the TCP handshake. A datagram is accepted only if it is newer than any accepted before, so replays and stragglers drop out. One limit worth knowing: a shared-secret exchange of this kind is not a password-authenticated key exchange, so a short token you made up yourself could be guessed offline by someone who recorded the handshake. Use the generated ones.

We have tested the lane against simulated loss, duplication, reordering and a blocked path on loopback sockets. A session through our relay server has no UDP lane.

## What reading an object costs

One number on the object path is worth showing, because it is the one that will bite first on a heavy object.

Reading an object for replication encodes all of its components to JSON, and writing one compares them all. In a release build, on a scene of 2,000 objects, with one object carrying a varying number of light components, mean of 200 calls:

| Components on the object | Read | Write, nothing changed | One read and write at 25 Hz |
|---|---|---|---|
| 1 | 13 us | 39 us | 0.13% of a core |
| 16 | 188 us | 295 us | 1.2% |
| 64 | 1.23 ms | 1.70 ms | 7.3% |
| 256 | 6.14 ms | 7.70 ms | 34.6% |

It is linear, about 24 microseconds per component to read and 30 to compare and write. For the handful of components a normal object has, this is around 1% of a core and nobody cares. At 256 it is a third of a core, on every editor in the session, the authority included.

The shortcut looks obvious: a transform-only op could read and write a node with no components in it. But the adapter keeps the node it read as the undo for that op, so a node without components would delete the components when somebody pressed Ctrl+Z.

The drag stream does not pay this at all, since it reads nine numbers per object. It is the reliable op at the end, and every other kind of edit, that does.

## The second window that looked broken

With two editors side by side on one machine, the one we weren't clicking in looked broken. It was the viewport pacing policy doing its job. The editor draws a window that does not have focus at a reduced rate, 8 frames a second by default, because a level viewport left running at the display's rate in the background once held most of the GPU. Eight frames a second is one every 125 ms. Watching the other person's drag arrive in the window you are not using is the one case where that policy is exactly wrong: the positions can be perfectly fresh and you still see them in steps.

It is now a setting, Editor Settings, Viewport, "Reduce Frame Rate When Unfocused". It stays on by default, and its description says to turn it off to watch a second editor during a shared session.

If you are testing anything networked with two windows on one desk, check what your unfocused window is doing before you blame the network.

## Who is on the other end of the wire

One thing changed between the first and the second version that has nothing to do with latency. The first direct connection was plain TCP with a token in the hello message, and our own notes said to run it inside a VPN. The encrypted transport above was written on the 17th, and the project session that landed on the 18th uses it, both directly and through the relay, where the records are sealed between the two editors and the relay only moves them.

The handshake is small enough to describe. Client and host each send a fresh public key and a nonce, derive keys from the exchange mixed with the join secret, and then each proves to the other that it got the same result. The secret itself never crosses the wire. Handshake messages have fixed sizes, a handshake that takes more than 5 seconds is dropped, and at most 8 may be half finished at once, so a stranger who finds the port cannot make the host allocate much. After that, any record that was edited, replayed, dropped or reordered on the TCP side closes the connection.

The transport can also issue a credential per person and revoke one without changing the token everyone else uses.

The primitives are from `ring`. The protocol that combines them is ours.

## Seeing each other

Latency is what you notice when something moves. The other thing you need in a shared level is to know where people are before they move something.

Each participant's presence carries their colour, name, selection, text caret, and their viewport camera as a position, yaw and pitch. It is latest-value data on the lossy lane, and each channel is paced on its own: camera and caret at most every 16 ms, selection at once. A participant not heard from in 5 seconds is removed, so a crashed editor's camera doesn't hang in your level. Someone who is only standing still, host included, repeats theirs at a third of that time.

The camera was first drawn as a flat overlay, a camera body with a lens projected onto the viewport. It was a flat drawing on top of the image and did not sit behind anything in the scene. On the 17th it was replaced by a model drawn inside the scene by a small Helio pass for editor-only markers. The pass is told a list of poses, colours and labels. It knows nothing about editors or sessions, and a marker is not an entity, so it costs the scene nothing and a shipped game can never have one.

![Two close crops of the participant markers: each is a translucent wireframe head with a grid-patterned coloured panel in front of it and a thin beam leading away, one pink and tagged Bo, one blue and tagged Cy](./assets/camera-avatars-close.png)
*Cropped and enlarged from the first screenshot. The head is where their camera is, the panel is their view, and the beam says which way they are looking.*

The head is a signed distance field traced inside one quad, so its outline is exact at any distance, and it is grown when far away so it never gets smaller than a 22 pixel radius. The marker glides between presence samples with a 40 ms time constant, and a jump of more than 500 units is shown as a teleport.

The beams turn out to be useful from the other windows too. In these two the person's head is out of frame and the beam still says someone is looking across the hall.

![The same hall from another angle: a single pale blue beam crosses the viewport from the right edge toward the benches](./assets/three-editors-b.png)
*From another of the three editors. The blue beam is Cy's.*

![The hall from a third angle: a single pink beam crosses the viewport from the left edge toward the aisle](./assets/three-editors-c.png)
*And from a third. The pink one is Bo's.*

Selection is drawn by the renderer as well. What another participant has selected gets the same outline treatment as your own selection, in their colour; yours stays yellow and wins where they overlap. It takes one extra mask target in which each drawer writes who selected the pixel.

![The host's viewport: the other editor's selected pews outlined, their camera and name tag at the top right, and the host's own gizmo on a candle](./assets/remote-selection.png)
*From a live session. Ben has the pews selected, so Ana sees them outlined, while her own gizmo is on a candle.*

## Testing something that has two of everything

A collaboration bug needs two editors, and usually needs them to do things in an order you cannot reproduce by hand. Two choices in this code made it testable.

The protocol crates never read a socket or a clock. The host and client take bytes and a time in milliseconds and return bytes. A test can hold a message for a second, deliver two in the wrong order or cut the link, all deterministically and from a seed.

The editor session works the same way when nobody spawns its thread. `NetCore` is stepped by calling `pump()` on a clock the test sets with `set_clock`. The same detection, pose stream and interpolation run as in the editor, with the difference that a test decides exactly when 300 ms of rest have passed. A separate file does spawn real threads over loopback TCP, for the questions only real threads answer, such as whether a step ever waits on a lock it should not.

What this does not give you is the editor. The net thread sharing a scene lock with a live renderer, a second window drawing at 8 frames a second, a person who drags something and says it feels wrong: the lag in this post was in that gap. A test can tell you the replicas agree and have no opinion on how long agreeing took.

The status tool's `net` report has the counts to look at when something seems off: ops and bytes in and out, pose frames and samples, lossy frames dropped, objects being interpolated, command queue depth, round-trip time from a ping every 500 ms, the last and longest step in microseconds, skipped scene locks, journal overflows.

## What it measures

We can list what is no longer in the path. The UI thread does no decoding, encoding, authority work or scene scanning for the session. A drag is no longer a stream of reliable JSON ops. The receive delay went from 66 ms to 35 ms. We can list the delays still designed into it: samples at most every 16.7 ms, 35 ms of interpolation, interpolated writes at most every 8 ms, 300 ms of rest before the exact value is committed. Adding those up would give you a number, and it would not be a measurement, because it leaves out the network, the two renderers and whatever we have not thought of.

### The test harness

There is a test for this, `collab_net.rs`, and on 18 December, in a release build, it printed:

| Direction of the drag | End-to-end mean | 95th percentile |
|---|---|---|
| Host to guest | 46.8 ms | 50.4 ms |
| Guest to host | 46.6 ms | 50.3 ms |

Here is what that is. One test process holds two scenes and two sessions, each on its own net thread, joined over TCP on the loopback address. There is one object. The sending side writes its x position straight into its scene 60 times a second, moving at a constant 10 metres a second for two seconds, without recording a command, the way a gizmo drag does. A sampler thread reads the receiving scene 60 times a second. Because the speed is constant, any x it reads says when the sender wrote it, and the lag is the difference between that moment and the moment of reading. The first 400 ms are thrown away.

So it covers change detection, the pose encoder, a socket, the decoder, the 35 ms interpolation delay and the write into the other world, and the age of a sample between two writes. It does not include an editor. No renderer is taking the scene lock, no UI thread is involved and no frame is drawn or presented. The socket is the plain loopback one, so there is no encryption, no UDP lane, no project session in between and no network. The interpolation delay alone is most of the figure.

The 150 ms was read from outside two running editors, over MCP, at about 30 ms resolution. It and the 47 ms measure different things with different instruments, and the gap between them is not the speed-up. What the test does give us is a repeatable figure for the session's own share of the path, which will fail loudly if it gets much worse: the assertions are a mean under 120 ms, a 95th percentile under 200 ms and no single step more than four times the average.

We also ran the original measurement again on the new code: the same two editors on the same machine, a script moving an object in the host through MCP and polling the guest, 30 times.

| From | Median | Range |
|---|---|---|
| Before the call that moves the object | 51 ms | 39 to 67 ms |
| After that call returned | 31 ms | 29 to 36 ms |

One poll takes about 31 ms, so every change had already arrived by the first time we looked. Against about 150 ms before, and about 120 ms after the set returned, that is the like for like comparison, and it can't resolve anything finer. The unfocused frame rate setting was left at its default for this run.

For the record, the 150 ms was taken like this: a script moved an object in the host editor through MCP and polled the guest until the value arrived, both editors on one desktop (a Ryzen 9 9950X3D with an RTX 4090). Readings ran from 145 to 182 ms, about 120 ms of it after the call that set the value had returned.

For the record, the sessions themselves changed shape on the 18th. You no longer start a shared level by hand. The project session carries everything, and opening a level is enough to share it. How you get into one of those from an empty folder is in [the first post](/2026-12-18-joined-from-an-empty-folder).
