---
title: "Everyone in the same Blueprint"
date: "2026-12-18"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "blueprint", "materials", "multiplayer", "collaboration", "gpui"]
description: "Two people edit one Blueprint or material graph in the Pulsar editor. How graph editors share a document field by field, and how you see the other person's selection, drag and half-pulled wire."
thumbnail: ./assets/thumb.jpg
---

These posts come out together, about several people working in one Pulsar project:

- [We joined a full project from an empty folder](/2026-12-18-joined-from-an-empty-folder): how a guest gets the host's files, what it is shown before anything on disk changes, and where saves go.
- [Moving an object took 150 ms to show up on the other screen](/2026-12-18-150ms-to-move-an-object): the level editor, where the delay was and what we did about it.
- This one: several people in one node graph.
- [Editing one object shouldn't stop the whole scene](/2026-12-18-editing-one-object): writing one object while the frame reads the level.
- [It took 57 files to move an object while the frame reads it](/2026-12-18-57-files-to-move-an-object): why the editor needed per-row writes, the readers that had to change, and what it costs.
- [Every light in Helio now goes through one path](/2026-12-18-every-light-one-path): the renderer's lights and shadows, rebuilt around one way of choosing a light.

We had two editors open on one machine, in one session. We added a node to a Blueprint in the first, and it appeared in the second.

## Edits from tools

The editor runs an [MCP server, and each editor panel can offer tools on it](/2026-12-08-your-editor-has-an-api-for-ai). The material graph's tools are things like `material_graph_add_node`, `material_graph_add_connection` and `material_graph_remove_comment`. A tool edit has to reach the canvas, or it can't be seen or shared.

So there is a small bridge between the tool thread and the UI thread. The editor showing a material registers a channel for it, and a tool call asks the canvas for its graph before doing anything:

```rust
/// A request to the editor showing a material, answered on the UI thread.
pub(crate) enum LiveRequest {
    Read(smol::channel::Sender<GraphDescription>),
    /// Make the canvas's graph this one, as one undo step.
    Apply(GraphDescription, smol::channel::Sender<Result<GraphDescription, String>>),
}
```

A tool that changes something then sends `Apply`. The panel diffs the edited graph against what is on the canvas and applies the difference as commands, under one undo step labelled "AI edit":

```rust
let commands = graphy::diff_commands(canvas.graph(), &after);
if !commands.is_empty() {
    canvas
        .apply("AI edit", &commands, cx)
        .map_err(|error| error.to_string())?;
}
```

Because it goes through the same `apply` as a mouse edit, the canvas redraws, the undo history gets an entry, and the sharing code sees a change like any other. The Blueprint editor's tools have a live route to their canvas too.

We drive most of our two-editor testing over MCP, since it lets us set up both sides identically.

## What an editor has to say to be shared

Pulsar has a lot of document editors. Blueprints and materials are two; there are also render graphs, animation graphs, IK rigs, input mappings, physics materials, sprites and more. The level editor has its own replication (the other 18 December posts cover that side). We did not want to write a protocol for each of the rest.

An early section of our multiplayer plan had graph editors going through an adapter with their own operations, the way the level does. What we built for them is cruder and covers far more. An editor already knows how to turn its document into JSON, because that is how it saves, and it knows how to take JSON back. So that is the whole interface:

```rust
/// An editor whose document is replicated field by field.
pub trait SharedModel: Sized + 'static {
    /// The file the document is saved to.
    fn shared_file(&self, cx: &App) -> Option<PathBuf>;

    /// The document as it would be saved. Asked for only in a session. `None`
    /// until it is loaded: a placeholder would be sent over everyone's work.
    fn shared_snapshot(&self, cx: &App) -> Option<Json>;

    /// Take `model`, which holds others' changes. It is not an undo step, and
    /// the editor must show it (inputs and canvases included).
    fn shared_apply(&mut self, model: Json, window: &mut Window, cx: &mut Context<Self>);

    /// What the others are doing in the document changed.
    fn shared_activity(&mut self, _peers: Vec<(Peer, String)>, _window: &mut Window, _cx: &mut Context<Self>) {}
}
```

The first three are the sharing. The fourth is for seeing each other, which came later and has its own section below.

The note on `shared_snapshot` about placeholders matters more than it looks. An editor that is still loading its file holds an empty graph. If that empty graph is offered as "the document", the difference between it and everyone else's is every node they have, deleted. Both graph editors return `None` while loading or when the file failed to load.

In its constructor the editor names which parts of the JSON replicate. For a Blueprint class:

```rust
/// The fields that replicate.
pub(crate) const SHARED_FIELDS: &[&str] = &[
    "metadata/**",
    "variables/**",
    "events/**",
    "macros/**",
    "graphs/**",
    "prefab/**",
];
```

For a material it is shorter:

```rust
pub(crate) const SHARED_FIELDS: &[&str] = &["main_graph/**", "shader_metadata/**"];
```

Open tabs, pan, zoom, selection and the material preview mesh are not in either list, so they stay on your machine.

An editor reports a change by calling `cx.notify()`, which GPUI editors do anyway whenever they need to redraw. That was a happy accident of the framework: we did not have to find every place where each editor mutates its document and add a line to it.

## Cutting a document into fields

![A diagram: your graph editor keeps its canvas, selection and view; changed fields go down into a set of shared fields such as graphs / main / nodes / id / position and variables / id / name, one value each with the newest write winning, and are merged into each other editor](./assets/graph-fields.png)
*What goes between the editors. The paths are shortened.*

When the editor notifies, the sharing code waits 40 ms, asks for the snapshot, and cuts it into one value per leaf. Each value has a path. It compares the paths with what it saw last time and sends only the ones that differ:

```rust
for (path, text) in &now {
    if last.get(path) != Some(text) && opted(path) && text.len() <= MAX_LEAF {
        out.push((field(&doc, path), Value::Str(text.clone())));
    }
}
for path in last.keys().filter(|p| !now.contains_key(*p) && opted(p)) {
    out.push((field(&doc, path), Value::List(Vec::new())));
}
```

A path that disappeared is sent as an empty list, which works as a tombstone, since every real value travels as a string of JSON.

Each shared field is a register. A write carries a clock and the writer's id, and every participant orders writes by that pair, so whichever order the messages arrive in, everyone ends up holding the same value. There is no operation log for graphs and no transform step. Two people who move two different nodes write two different paths and never meet. Two people who type into the same pin default value at the same moment write one path, and one of them loses.

Lists were the first thing that could not be treated as a single value. If a Blueprint's variables were one JSON array in one register, then you adding a variable and me renaming one would be two writes to the same field, and one of them would vanish. So a list whose items each carry an `id` or `uuid` is cut per item, and the order is stored as its own field:

```rust
Json::Array(items) => match keyed(items) {
    Some(ids) => {
        for (id, item) in ids.iter().zip(items) {
            cut(item, join(&path, &format!("@{}", escape(id))), out);
        }
        let order = Json::from(ids);
        out.insert(join(&path, "@"), order.to_string());
    }
    None => {
        out.insert(path, value.to_string());
    }
},
```

A variable's name ends up at something like `variables/@<id>/name`. A list without ids stays one value, and two edits to it do not merge. That is why the Blueprint editor's snapshot goes out of its way to give things ids: events are written out with their `uid` as `id`, and prefab components with their slot id as `id`.

Splitting the order from the items creates its own problem. Say you and I each append a variable at once. Both items arrive everywhere, since they have different paths. The order field is one register, though, so one of our two orders wins, and it lists only one of the new ids. When your editor sees an order that has lost something it added, it puts the item back after whatever preceded it in your own order, and publishes the repaired order. In the rebuild from fields, an item that no order mentions is still appended at the end, so nothing is silently dropped while that settles.

Deletion has the mirror-image case. You delete a node while I am dragging it. Your delete removes its fields; my drag writes its position. Now there is a node with a position and nothing else. The rule is one line: an item without its id was removed while a field of it was being written, and it stays removed. Delete beats a late move.

### Connections

A graph's connections are a list in `GraphDescription`, and they were a poor fit for any of this. Before a graph is cut up, both graph editors rewrite the list as a map:

```rust
for c in &graph.connections {
    // One string: a connection is never half one and half another.
    let text = serde_json::to_string(c).ok()?;
    connections.insert(
        c.slot_key(),
        Value::String(text),
    );
}
```

The key is what the wire occupies. A data input takes one wire, and an execution output drives one:

```rust
pub fn slot_key(&self) -> String {
    match self.connection_type {
        ConnectionType::Execution => format!("out|{}|{}", self.source_node, self.source_pin),
        ConnectionType::Data => format!("in|{}|{}", self.target_node, self.target_pin),
    }
}
```

With the pin as the key, two people wiring different outputs into one input write the same register, and the newer wire wins. An input never ends up with two.

Two people wiring different pins write different keys and both keep their wire. The connection itself is deliberately one opaque string, so it can't be cut into leaves and reassembled from two people's halves. On the way back, wires whose node no longer exists are thrown away.

Nodes are already a map keyed by id, so each node is cut into its own fields, down to the two coordinates of its position.

### People who arrive late

A guest who opens a graph after others have been editing it for a while reads the file from their synced copy of the project. That file has the last save in it and none of the work since. Two things cover the gap. When a participant joins, everyone who holds values for it sends them again. And the first time an editor looks at its document in a session, it only takes note of its own snapshot, sends nothing, and then lays whatever the session holds on top.

The order of those two steps is important. If the newcomer's first look counted as a change, its stale file would go out with a newer clock and overwrite the session.

Values for a document nobody has open are dropped after 15 seconds, so the session does not collect every field anyone ever touched.

## The graph test

We ran three editors on one session and had them work on a Blueprint at the same time: nodes added on several sides at once, different nodes moved, wires connected, a node removed, a comment written, and saves. All three ended with the same graph, and the `graph_save.json` on each of the three had the same hash.

We then added, moved, removed and commented in a material graph, and that converged too.

Here is a Blueprint with two of them, from a run where the guest was called Bo:

![Two captures of one Blueprint event graph, the host's above and the guest's below: the same six nodes, the same wires and the same comment reading "Bo: log what the light did"](./assets/blueprint-both.jpg)
*The same Blueprint on the host's screen and the guest's.*

A matching pair of screenshots is a dull picture. The harder part is what happens while someone is in the middle of doing something.

## Their edit, your selection

A colleague adding a node on the other side of the graph shouldn't clear your selection, or drop the thing you are halfway through dragging.

The canvas has `set_graph` for load and revert. Its doc comment says what it does: "Selection is cleared." That is right for loading a file and wrong for someone else's edit.

Keeping the selection sounds like saving it, swapping the graph and restoring it. The trouble is what the canvas remembers it by. Selected nodes are held by id. Selected comments, wires and zip ties are held by index into the scene, and so is every gesture in progress: a drag is a list of `(node index, where it started)`, a wire being pulled is anchored to a node index and a pin. Those indices belong to one build of the scene. Insert a node from someone else and index 4 is a different node, so a naive restore would have you dragging their new node around.

So before the graph is swapped, the controller writes down what its indices refer to:

```rust
/// What the selection and a gesture in progress refer to, by identity: the
/// indices they hold belong to one build of the scene.
pub struct Anchors {
    nodes: Vec<(String, Vec2)>,
    comments: Vec<(String, Rect)>,
    connections: Vec<Connection>,
    ties: usize,
}
```

and `merge_graph` is the new way in for a newer version of the same document:

```rust
pub fn merge_graph(&mut self, graph: GraphDescription, cx: &mut Context<Self>) {
    let anchors = self.controller.anchors(&self.scene, &self.graph);
    self.graph = graph;
    self.scene
        .rebuild(&self.graph, self.profile.presenter(), &self.measure);
    self.controller.rebase(anchors, &mut self.scene, &self.graph);
    cx.notify();
}
```

`rebase` translates every index from the old scene to the new one by identity. The part that took the most care is the gesture. A rebuild puts every node back where the document says it is, which is where your drag started, so the nodes you are holding have to be moved again to where your mouse had taken them:

```rust
let moved_node = |scene: &mut Scene, i: usize| {
    let new = node(scene, i)?;
    scene.set_node_position(new, old.nodes[i].1);
    Some(new)
};

self.mode = match std::mem::replace(&mut self.mode, Mode::Idle) {
    Mode::MoveNodes { down, primary, origin, comments } => {
        let origin: Vec<_> = origin
            .into_iter()
            .filter_map(|(i, p)| Some((moved_node(scene, i)?, p)))
            .collect();
        // ... comments carried by the drag, the same way
        match node(scene, primary) {
            Some(primary) => Mode::MoveNodes { down, primary, origin, comments },
            None => Mode::Idle,
        }
    }
    // ... move comment, resize comment, pull a wire, marquee
    mode => mode,
};
```

If what you were holding no longer exists, the gesture ends and the thing is deselected. That is the right answer when someone deletes the node under your mouse, and there isn't another one we could think of.

The panels have the same problem one level up. The Blueprint editor remembers the selected variable, event, macro and prefab component as row numbers in their lists. Someone else inserting a variable above yours would quietly move your properties panel to a different one. `shared_apply` now turns each row number into an id before taking the model, and back into a row afterwards:

```rust
let variable = self
    .selected_variable
    .and_then(|i| self.class_variables.get(i))
    .map(|v| v.id.clone());

// ... take the metadata, variables, events, graphs and prefab ...

self.selected_variable =
    variable.and_then(|id| self.class_variables.iter().position(|v| v.id == id));
```

Text boxes had their own version of it. A name field you have focused but not typed in still holds the old name, and leaving it would write that old name back over the new one. So inputs that show a value someone else changed are updated silently, focused or not. The material editor does the same for node properties, and re-finds a comment you are renaming by its id.

### Undo

Undo in a graph editor is a stack of change sets: node added, node moved from here to there, connection removed. Alone, undoing one is safe, because nothing has happened since. With other people in the graph it isn't. You move a node, I move it again, you press Ctrl+Z, and the recorded "from" position would throw away my move.

In a session, the editors first ask the change set which of its changes are still in the graph as they were left, and undo only those:

```rust
// In a session others edit this graph: take back only what is
// still as this edit left it.
if ui::collab::Shared::get(cx).is_some() {
    let own = command.changes.still_mine(canvas.graph());
    canvas.undo_changes(&own, cx)
} else {
    canvas.undo_changes(&command.changes, cx)
}
```

So your Ctrl+Z on a node I have since moved does nothing to that node. This can feel like undo is broken, for one keypress. We think that is better than the alternative, and we are not completely sure. Nobody else's undo stack is touched by yours, and others' edits are never pushed onto it: `shared_apply` is documented as not being an undo step.

## Saving rebuilt the other person's editor

A Blueprint class is a folder asset, and saving it writes more than one file. Saves in a session go to everyone's disk, and the editor shell's habit on seeing an open file change underneath it is to rebuild that tab so it shows the new contents. Done to a shared graph, that would tear down the graph you are working in every time a colleague pressed save.

When an editor is sharing a document live it has the change already, so the shell leaves it alone. That goes for any file inside an asset whose editor is sharing field by field:

```rust
// An editor that shares its document field by field has the change
// already, and keeps what is not saved yet.
if let Some(shared) = Shared::get(cx) {
    changed.retain(|path| !shared.document_for(path).is_some_and(|d| shared.is_live_model(&d)));
}
```

## Seeing each other

At this point two people could work in one graph without damaging each other's work, and it still felt like working alone with a poltergeist. Nodes appeared. Wires moved. You had no idea where the other person was, so you found out they were editing the node you were reading when it changed.

The level editor already draws other people: their cameras as models, their selections as outlines in their colour. Graphs got the equivalent. You now see the other person's selected nodes and comments outlined, the destination of a node they are dragging, a wire they are pulling and their pointer, all in their colour, with their name on it.

![Two captures side by side. On the left, Ana's screen: her own selection on on_tick in white, a green outline and name tag reading Ben on random_bool, and a green dot labelled Ben lower down. On the right, Ben's screen: a teal outline tagged Ana on on_tick with her pointer on it, and his own selection on random_bool in white](./assets/presence-select.png)
*Selection. Left is Ana's screen, right is Ben's. Each sees their own selection the usual way and the other's in colour.*

What a canvas says about its user is one small struct:

```rust
/// What one participant is doing on a canvas. Positions are graph units.
pub struct CanvasPresence {
    pub selected_nodes: Vec<String>,
    /// Comment ids.
    pub selected_comments: Vec<String>,
    /// Where the pointer is, or was last.
    pub cursor: Option<[f32; 2]>,
    /// Nodes being dragged, at the places they have been dragged to.
    pub moving: Vec<(String, [f32; 2])>,
    /// A connection being pulled out of a pin.
    pub wire: Option<WireDrag>,
}
```

Everything in it is in graph units and by id. Ana can be zoomed out to the whole graph while Ben is nose-to-glass on one node, and each draws the other's marks through their own view transform. The same lesson as `rebase` applies: an index into your scene means nothing on my machine.

After the canvas handles an input event, it builds this struct and emits it if it differs from the last one. The Blueprint editor wraps it with the id of the graph tab it came from, so someone reading a macro does not see outlines from the event graph drawn over it:

```rust
// What we select and drag here is shown to the others in a session.
cx.subscribe(&canvas, |this, _, presence: &CanvasPresence, cx| {
    let what = serde_json::json!({ "g": this.id, "p": presence }).to_string();
    if let Some(panel) = this.panel.upgrade() {
        panel.update(cx, |panel, cx| panel.share.set_activity(what, cx));
    }
})
.detach();
```

The material editor has one graph, so it sends the struct as it is.

### It rides on presence

None of this goes into the shared fields. It would be the wrong place: fields are the document, they are resent to people who join, and a pointer position from a minute ago is junk.

The session already had a presence message per participant, carrying their name, colour, which files they have open and where their text caret is. We added one optional member to it:

```rust
/// What the participant is doing in one document (selection, a drag, the
/// pointer), in the editor's own words. Never stored.
pub activity: Option<(DocumentId, String)>,
```

The string is opaque to the sharing layer. The graph editors put JSON in it, and another kind of editor could put something else there without any change to the protocol. It is capped at 16 KiB, and the canvas lists at most 128 selected or moving items, so a select-all on a huge graph is truncated.

Presence messages are complete, never deltas, so any single one is enough and a lost one does not matter. They are numbered, and an older one is ignored. At most one goes out every 16 ms. When nothing changes, one is repeated every 2 seconds, and a participant not heard from for 8 seconds is forgotten. Pointer and drag updates go on the lossy lane.

Any state that expires on the receiving end has to be repeated by the sender, which is why a participant who has stopped to think still sends theirs.

On the receiving side, the editor turns each peer's string back into a `CanvasPresence` and hands the list to the canvas, which draws it as ordinary elements over the graph. If a peer leaves, the list is read again without them and their marks go.

### Drags

![Two captures side by side. On the left, Ana's screen with Set Enabled dragged far below its old place, its two wires following. On the right, Ben's screen with Set Enabled still in its old place, and an empty teal outline tagged Ana where she is dragging it](./assets/presence-drag.png)
*A drag in progress. Ana is moving Set Enabled; Ben sees where it is going.*

While Ana drags, Ben sees an empty rectangle at the destination, the size of the node, with her name on it. The node itself and its wires stay where they were until she lets go. Then the position is written to the document, the shared fields change, and the node jumps.

The reason is that a drag in progress has not edited anything. On Ana's side the scene moves the node around, and the document only hears about it on release. Ben's canvas draws Ben's document, which has not changed. To show the node itself moving we would have to move nodes in his scene from her presence data, and then undo that whenever her presence expires or the drag is cancelled, while he might be dragging something himself. The outline tells him what he needs (that node is taken, and it is heading there) without touching his graph.

A small thing visible in that capture: Ben's pointer, the green dot on Ana's screen, is sitting under the node she is dragging. It is where his mouse was last. A pointer stays where it was left, so it tells you where someone was looking and can't tell you whether they are still there.

### Wires

![Two captures side by side. On the left, Ana pulls a wire out of random_bool's result pin, with incompatible pins dimmed. On the right, Ben sees the same curve in teal ending at Ana's pointer, and her selection outlined on Set Enabled](./assets/presence-wire.png)
*A wire being pulled out of `random_bool`.*

The wire is sent as the node's id, the pin index, whether it is an output, and where the loose end is. The receiver looks up the pin in its own scene and draws the curve from there in the peer's colour. On Ana's side, pins that cannot take this wire are dimmed. Ben's pins are left alone, since her drag says nothing about what he can do.

![The same in a material graph: on the left, Ana pulls a blue wire from the result of an add node, with Ben's selection outlined in green on multiply; on the right, Ben sees her wire in teal and her pointer at its end](./assets/presence-material-wire.png)
*And in a material graph, with Ben's selection on `multiply` showing on Ana's side at the same time.*

Is any of this needed for correctness? No. Two people can converge on the same graph with no idea the other exists, and our three-editor test would pass without a single outline. For the case where two people want the same value, though, we think seeing each other does more than any merge rule could: you see the outline and go and do something else. There is no lock. You can still grab a node someone is holding, and the last release wins.

## Where edits collide

Two writes to one value keep one. If we both rename a variable at the same moment, one name survives, and the other person gets no notice that theirs was overwritten. For a position or a number that is fine. For a long comment typed by two people at once it is not great: a comment's text is one field. Text files in the script editor merge character by character through a CRDT; graph fields don't.

A field over 1 MiB stays on the machine that made it until the file is saved and synced. We doubt a graph gets there.

Two additions that somehow carry the same id can merge into one item.

A change waits up to 40 ms to be gathered before it is sent, and up to 40 ms again before it is applied on the other side, plus the network.

What we have measured is the trip underneath. A shared-document message sent by one participant was available to the other after 8 ms (median of 200, 8.5 ms at the 95th percentile, the same for 64 bytes and 1 KiB), in a release build on one desktop (Ryzen 9 9950X3D) over loopback TCP. That is mostly the session's net thread waking every few milliseconds. It leaves out the gathering and applying delays above, the other editor drawing the frame, and any real network.

## The rest of the editors

Because the interface is "give me your JSON, take it back", adding the other editors was mostly a matter of choosing field lists and making sure items had ids. Render graphs, animation graphs, IK rigs, input mappings, physics materials, sprites and others now share the same way. The sprite format had to grow saved ids for layers, frames, tags and slices so that two people adding a layer at once both keep it.

The drawing of peers lives in the shared graph canvas, `graphy-gpui`, so an editor built on it subscribes to the canvas's presence and hands peers back, which the Blueprint and material editors do. The other panels get field sync, and carets in their text boxes.

If we started again we would still do the field-level approach first. It is wrong in places that real operations would get right, and it asks each editor for a list of field paths instead of a protocol of its own. The places where it loses are ones we can name, and most of them go away once you can see the other person's outline sitting on the thing you were about to change.
