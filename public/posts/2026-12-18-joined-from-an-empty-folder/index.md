---
title: "We joined a full project from an empty folder"
date: "2026-12-18"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "collaboration", "sync", "networking", "filesystem"]
description: "A second editor with an empty project joined ours, sat locked until it chose a sync mode, and came away with 21 of 21 files. How the join works: the preview before anything changes, the two sync modes, the edit lock under the filesystem, saves that go to both disks, and what the other person sees in the file explorer."
thumbnail: ./assets/thumb.jpg
---

This is one of a set of posts about several people working in one Pulsar project.

- This one: how a second editor gets the project, and why it can't touch anything until it has it.
- [Moving an object took 150 ms to show up on the other screen](/2026-12-18-150ms-to-move-an-object): what happens once you are both in the same level.
- [Everyone in the same Blueprint](/2026-12-18-everyone-in-the-same-blueprint): sharing graphs and other editors' documents.
- [Editing one object shouldn't stop the whole scene](/2026-12-18-editing-one-object): writing one object while the frame reads the level.
- [It took 57 files to move an object while the frame reads it](/2026-12-18-57-files-to-move-an-object): why the editor needed per-row writes, the readers that had to change, and what it costs.
- [Every light in Helio now goes through one path](/2026-12-18-every-light-one-path): the renderer's lights and shadows, rebuilt around one way of choosing a light.

Just before two in the morning on 18 December we pointed a second copy of the editor at a folder called `mu-guest` and told it to join the first one, which had a project open out of `mu-host`. The guest's project was empty. It connected, compared, and then stopped. Every editor in it was locked, and it stayed that way until we chose a sync mode. Then it fetched what it was missing.

It ended with 21 of 21 files matching the host. The only file that differed between the two was `.pulsar\trait_index.json`, which each machine derives for itself and which is never sent. The guest's own old level, the `scene/default.level` it had before joining, was not gone. It was sitting in `.pulsar\trash\sync\`.

That was two editors on one Windows machine. We have since had three in one session, which is the picture below, taken from the first of them. The other two people are drawn as small cameras with a name over each.

![A dim cathedral nave in the level editor, with two other participants drawn as camera models labelled Bo in pink and Cy in blue, each with a line showing where it looks](./assets/three-editors-a.png)
*One editor's viewport with two other people in the level. Bo and Cy are the other two editors.*

The cameras, and everything that happens once you're inside a level together, are the subject of the [next post](/2026-12-18-150ms-to-move-an-object). This one is about getting in.

## What we had before

There was already file sync in the multiplayer window. The host kept a hash manifest, a guest asked for files, the host approved each request by hand, and the files came over as a single JSON blob with all of them in it. No resume, no per-file progress. A separate P2P filesystem provider went over the network for every read and cached nothing. And the level editor had a real shared session of its own, with a "share this level" step, that nothing else in the engine knew about.

What we wanted instead is how a live code share behaves. Joining is all you do. There is no sharing panel. You can open any file in any editor, and missing or different files arrive by themselves.

So the sync engine is new, and lives in `engine_fs::sync`, under the filesystem that every editor already saves through. The session around it is a crate called `project_session`, with one `Session` per process. The screens are in `ui_session_sync`.

## Locked until safe

The rule everything else hangs off is that a guest can't change anything until their copy is synced. "Synced" means the plan has been accepted, every download it needs has been verified by its hash, and everything it replaces has been copied to the trash.

The reason is boring and it matters. A guest who can type into a script while that script is still on its way has made a change nobody planned for. The download lands on top of it, or it lands on top of the download, and either way a person loses work without being told.

Here is the whole path from the guest's side.

![A diagram of five stages of joining: Connecting, Scanning and comparing, Preview on the first time only, Transferring, and Ready, with a note that a guest cannot edit anything until Ready](./assets/join-phases.png)
*The stages of a join. Editing unlocks at the last one.*

The lock is one atomic flag in the status store that the whole engine reads, `engine_fs::sync_status`:

```rust
/// Whether this machine may change the project: always outside a session
/// and for the authority; for a participant only once their copy is synced.
pub fn may_edit(&self) -> bool {
    !self.locked.load(Ordering::Acquire)
}

/// The sync engine's verdict on a participant's copy.
pub fn set_ready(&self, ready: bool) {
    let inner = self.inner.read();
    if !self.is_active() || inner.authority {
        return;
    }
    if self.locked.swap(!ready, Ordering::AcqRel) == ready {
        drop(inner);
        self.bump();
    }
}
```

A flag in a store only helps if something refuses. We could have asked every editor to check it before saving, and then spent a year finding the editor that didn't. The check sits in the filesystem layer instead, in `sync/gate.rs`:

```rust
/// Refuse a change to a shared path while this copy is not synced.
pub(crate) fn check(path: &Path) -> anyhow::Result<()> {
    if !store().may_edit() && shared(path).is_some() {
        return Err(EditLocked { path: path.to_path_buf() }.into());
    }
    Ok(())
}
```

`shared(path)` returns something only if a session is active, the path is inside the project, and it is a path the session would actually sync. A guest mid-join can still write their layout file and their thumbnails. They can't write a level.

An editor that wants to say something better than "save failed" asks what kind of failure it got:

```rust
/// Whether a write was refused because the copy is not synced yet.
pub fn is_edit_locked(error: &anyhow::Error) -> bool {
    error.chain().any(|e| e.is::<EditLocked>())
}
```

On screen, the join window says "Editing locked until synced" in its corner the whole way through, and the rest of the editor gets a banner.

## The preview

The first time a copy meets a host, the engine doesn't know what you want done with your files, so it does nothing to them. It scans and hashes your project, asks the host for its folder listings, works out what would happen, and holds there.

![The join screen: 5 files replaced, 1 removed, 1 added, a choice between Authority is law and Merge, and a list of the files that will be overwritten](./assets/first-connect.png)
*The first-connect screen. This is a screenshot test with a fake session and the real widgets, so the project, the people and the files are made up.*

The three tiles are the part we care about most: replaced, removed, added. Under them is the list of your files that will be overwritten or removed, by name, and the button says "Overwrite my files and join". We didn't want it to say "OK".

In our real run with the empty folder, the preview read 20 added, 1 replaced, 0 removed, before a single file had changed.

![The join preview in the guest editor: 1 file replaced, 0 removed, 20 added, a choice between Authority is law and Merge, and a warning naming scene/default.level](./assets/join-preview.png)
*The preview from a real join into an empty folder. The one file replaced is the default level a new project is created with, and after joining, the guest's trash folder holds that file and nothing else.*

Pressing nothing is also an answer. With no mode stored, `Accept` is ignored by the engine, and the copy isn't even marked as belonging to a shared project, so you can leave and your folder is exactly as it was. The test that pins this down is also the shortest example of driving a host and a guest we have:

```rust
let host = project(&[("a.txt", b"session\n"), ("new.txt", b"n\n")]);
let guest = project(&[("a.txt", b"local\n"), ("extra.txt", b"mine\n")]);
let mut world = World::new(host.path());
let n = world.join_as_chosen(guest.path());
let store = world.nodes[n].store.clone();
world.until("a preview", |w| w.nodes[n].store.progress().phase == SessionPhase::AwaitingAccept);

let preview = Preview::of(&store.plan().unwrap());
assert_eq!(
    (preview.replaced, preview.removed, preview.added),
    (vec!["a.txt".into()], vec!["extra.txt".into()], vec!["new.txt".into()])
);

store.send(SyncCommand::Accept);
world.settle();
assert_eq!(world.file(n, "a.txt").unwrap(), b"local\n");
assert!(!store.may_edit());
assert!(!is_participant_copy(guest.path()), "leaving now leaves the project as it was");

set_mode(guest.path(), SyncMode::AuthorityLaw).unwrap();
world.settle();
assert!(world.file(n, "extra.txt").is_none());
assert_eq!(world.file(n, "a.txt").unwrap(), b"session\n");
```

`World` is a test harness that carries bytes between replicas through a pipe it can make lossy. Everything else there is the public API. The editor never holds a handle to the sync engine. It reads the status store and sends commands to it:

```rust
/// What the editor asks of the sync engine.
pub enum SyncCommand {
    /// Settle a conflict (`path: None`: all of them), in the plan or a later one.
    Choose { path: Option<String>, choice: Choice },
    /// Carry out the join plan; ignored while it has conflicts.
    Accept,
    /// Move this file to the front of the transfers.
    Prioritize(String),
    /// Fetch the authority's copy of a planned or conflicting file, then found
    /// at [`SyncStatusStore::theirs_copy`].
    Preview(String),
    /// Stop the accepted plan's transfers and put a plan up for review again.
    Stop,
    /// Look for changes made outside the editor now.
    Rescan,
}
```

## Two modes

You pick one on that first screen. It is stored with your copy, never synced, and you can change it later in Project Settings.

"Authority is law" is the default and it means what it says. The host's copy wins. Every file of yours that differs is replaced, files the host doesn't have are removed, and it happens on every connection without asking.

That sounds harsh for a default. We think it is what most people want when they join someone's session: they are there to work on the host's project, and a dialog about 40 stale files from last week is in the way. The cost is that someone will, one day, join with real work in their copy and not read the screen. That is why the copies are kept, and why the one screen they do see lists the files.

The planner for this mode is short. For each path that differs, it decides one of four things:

```rust
let action = match (send, here, there) {
    (true, Some(_), _) => Action::Upload,
    (true, None, _) => Action::DeleteRemote,
    (false, _, Some(_)) => Action::Download,
    (false, _, None) => Action::DeleteLocal,
};
```

`send` is the one exception to the host winning. If you saved something while connected, the connection dropped before the host confirmed it, and the host's version hasn't moved on since, your save goes up. It was made in the session and it shouldn't vanish because a cable did.

There is a trap in "remove what the host doesn't have". The host might not have a file because the host ignores it. A `.gitignore` in some subfolder of the host's project might name your local notes, and you don't have that `.gitignore` yet, so to your copy they look like strays. So before the preview is shown, the guest fetches any of the host's `.gitignore` files it lacks, and takes the paths they cover back out of the delete list.

"Merge" is the other mode. It is a three-way comparison between what both sides held at the last sync, the host's files and yours.

![The same first-connect screen with Merge selected and the button reading Review differences](./assets/first-connect-merge.png)
*Merge selected. The counts are the same; the button changes. Screenshot test, fake session.*

Anything changed on one side only takes that side, deletions included. Text changed on both gets a line merge. Everything else is a conflict, and you are only asked about conflicts. A file that only you have, on a first join, is left alone and not sent, because there is no history to say whether you made it or the host deleted it.

## The conflict screen

![The conflict screen: four conflicting files on the left, host and local timestamps for game.rs, buttons for taking newer, older, mine or the host's, and a side by side diff](./assets/conflicts.png)
*Merge mode with conflicts. Screenshot test with a fake session and real widgets.*

Each conflict shows both modification times, which side is newer, and a diff when the file is text. You can take the newer, take the older, keep yours or take the host's, file by file, or use "Resolve all" for one of those across the board. The "Accept and sync" button stays grey until there's nothing left.

Times are less trustworthy than they look, for two reasons. Your clock and the host's don't agree, so the guest measures the offset during the handshake and corrects its own file times by it before comparing. And a deletion has no time at all. If you changed a mesh and the host deleted it, "newer" has nothing to say, so those have to be picked by side, and the header says how many there are.

```rust
/// Which side wrote last. `None` when one side deleted the file (a
/// deletion has no time) or both say the same instant.
pub fn newer(&self) -> Option<Side> {
    match (self.mine?.0, self.theirs?.0) {
        (mine, theirs) if mine > theirs => Some(Side::Mine),
        (mine, theirs) if theirs > mine => Some(Side::Theirs),
        _ => None,
    }
}
```

The line merge has one extra condition we added for this engine, where many assets are JSON. Two people can each add an element to the end of the same array, in hunks that don't overlap by lines, and the merged file is missing a comma. So if the base and both sides parsed as JSON and the result doesn't, it is a conflict after all. What gets line merged at all is decided by extension. `.json`, `.rs`, `.toml`, `.wgsl` and the usual script and config types are on the list. A `.level` file isn't, so two people's changes to one level file go to a person. In a live session levels are shared object by object, which is a different mechanism and the next post's problem.

## Telling which version is which

Timestamps are for showing a person. The engine doesn't decide anything with them.

Every version of every file carries a version vector: a counter per copy of the project that has changed it. Comparing two vectors gives one of four answers, and the fourth is the one that needs handling.

```rust
pub fn compare(&self, other: &Self) -> Order {
    let above = |a: &Self, b: &Self| a.0.iter().any(|(id, n)| *n > b.0.get(id).copied().unwrap_or(0));
    match (above(self, other), above(other, self)) {
        (false, false) => Order::Equal,
        (false, true) => Order::Before,
        (true, false) => Order::After,
        (true, true) => Order::Concurrent,
    }
}
```

A version that is after yours is just installed. A version that is concurrent with yours is where the merge above runs, using the newest content both were made from, if we still have it. To have it, both ends keep copies of the text files they've agreed on, under `.pulsar/sync/`, capped at 512 MiB.

One small thing in `bump` is there for a copy that loses its record of an earlier change. The counter follows the clock, `(*n + 1).max(now_ms)`, so a copy that forgot its history still comes after what it did before.

The identity of a copy also lives in that folder. Which raises the obvious question of what happens if you duplicate a whole project directory, sync state and all, and join the original with it. The answer is that it is refused, with an error that says so: "this project copy claims to be the authority's: its .pulsar/sync folder was copied".

## Moving the bytes

Once a plan is accepted, files travel in chunks of at most 64 KiB, and chunk boundaries are cut by content, averaging about 48 KiB. With fixed offsets, inserting a byte near the start of a large file would change every chunk after it. With content-defined ones, the chunks around the edit change and the rest match what the other side already has. Every file is checked against its SHA-256 before it is moved into place, and an interrupted download resumes.

To find what differs, the two sides compare folder digests and only walk into folders whose digests don't match. Rejoining with an identical copy costs about as much as hashing it, and after the first time the hashes are cached by size and modification time.

![A progress window reading Syncing with Mara Lindqvist, 1,204 of 3,480 files, 774.4 MB of 2.2 GB, 33 percent, with the current file path](./assets/syncing.png)
*Transferring. Stop keeps the files already in place. Screenshot test, fake numbers.*

The numbers below are from a release build on one desktop (a Ryzen 9 9950X3D with an NVMe-class disk), with host and guest in one process joined by a simulated pipe, so there is no network delay in any of them.

| | 20,000 files + 512 MiB, first version | same, now | 50,000 files + 1 GiB, now |
|---|---|---|---|
| open and hash | 1.3 s | 1.1 s | 3.0 s |
| reopen, hashes cached | 45 ms | 34 ms | 101 ms |
| first join, to the plan | 3.6 s | 0.4 s | 0.5 s |
| download everything | 65 s | 18 s | 43 s |
| rejoin an identical copy | 1.2 s | 1.2 s | 3.0 s |
| 5,000 saves reaching the host | 50 s | 6.4 s | 6.6 s |

The first column is from our engineering notes at the time. The other two we ran again while writing this.

The first version's download was limited by the disk more than by anything on the wire. Tens of thousands of small files, each created, written, flushed and renamed one at a time, is a slow thing to ask of a filesystem. What fixed it was sending many small files per message and then writing, flushing and renaming them in parallel batches. Three details made the difference: flushing a batch after all of it is written, spreading the partial files over 256 folders, and grouping the renames by target folder, because renames into one folder wait on each other.

The session runs this on its own thread, registered as an editor service, because opening a large project takes seconds and nothing else should wait for it. This is the loop, with the logging cut out:

```rust
let mut replica = Replica::open(&root, authority, store.clone(), options(), now_ms())?;
'session: loop {
    let mut next = match commands.recv_timeout(Duration::from_millis(50)) {
        Ok(command) => Some(command),
        Err(RecvTimeoutError::Timeout) => None,
        Err(RecvTimeoutError::Disconnected) => break,
    };
    let mut handled = 0;
    while let Some(command) = next {
        match command {
            SyncCmd::Connect { peer, authority } => replica.connect(peer, authority, now_ms()),
            SyncCmd::Receive { peer, bytes } => {
                if let Err(error) = replica.receive(peer, &bytes, now_ms()) {
                    replica.disconnect(peer);
                    let _ = net.send(Cmd::SyncReject(peer, format!("{error:#}")));
                }
            }
            SyncCmd::Disconnect { peer } => replica.disconnect(peer),
            SyncCmd::Wake => {}
            SyncCmd::Stop => break 'session,
        }
        handled += 1;
        // Answers leave between bursts rather than after the whole queue.
        next = if handled < 256 { commands.try_recv().ok() } else { None };
    }
    for (peer, bytes) in replica.poll(now_ms()) {
        if net.send(Cmd::SyncOut(peer, bytes)).is_err() {
            break 'session;
        }
    }
}
```

The replica does no networking. It takes bytes in and hands bytes out, and whoever owns the transport carries them, encrypted, either directly over TCP or inside the relay's frames. It is allowed to assume very little about that transport. Messages can be lost, repeated or reordered; an announcement is repeated until it is acknowledged, starting at 750 ms and doubling up to sixteen times that.

## Ready

![A window reading You're in sync, with a green You can edit badge and a Start editing button](./assets/done.png)
*Ready. Screenshot test.*

`Ready` is the only place the lock comes off. It needs the accepted plan to have no downloads outstanding and no failure. A file that can't be read during the scan fails the join outright, because a file we couldn't open must not be mistaken for a file that was deleted. The same caution runs through the rest: if another program changes files between the plan being made and you accepting it, the plan is thrown away and made again. After three rounds of that it stops accepting on your behalf, so that something which keeps writing can't keep the engine replanning forever.

## Saving goes to both disks

After that, you just work. No editor in the engine has any sync code for saving. They write through `virtual_fs`, as they did before there was a session.

For a shared file, a streamed write goes to a temporary file beside the target and is renamed over it when finished:

```rust
let path = path.to_path_buf();
Ok(FsWriter::staged(stream, move || {
    // The copy may have been locked while the file was being written.
    crate::sync::gate::check(&path)?;
    layer.base().rename(&staging, &path)?;
    crate::sync::gate::written(&path);
    Ok(())
}))
```

The local write is complete and atomic before anything touches the network. `written` puts the path in a queue, the sync thread is woken, and it announces the new version to the host. Contents up to a little under 64 KiB ride along inside the announcement. The file shows as modified, then uploading, then cached once the host has confirmed it, and the host forwards it to everyone else so their disks have it too. If the host can't be reached, it stays marked as modified and is sent again later. A guest's state is written to disk as soon as they save, so this survives a crash.

So at the end of a session every participant has the project on their own disk, current as of the last thing the host told them. Nobody is reading files over the network while they work.

Two writers don't go through that function. A database file is written by a library, so it goes through `external_write`, which applies the same lock and reports the change. Anything else, say a file you edit in another program, is picked up by a rescan every 30 seconds. Those outside writes aren't held back by the lock. We can't stop your text editor.

When two people save the same file at the same moment and the changes don't merge, the host's version stays. A guest in authority-is-law mode gets it at once, their own goes to the trash, and they are told:

![Two notifications reading The host's version won, naming game.rs and beech_bark_4k.png, each with a Show kept copy button, under a read-only banner](./assets/notice-overruled.png)
*A save that lost. Screenshot test.*

The notification stays until you dismiss it. More than three at once collapse into one. In merge mode there is no automatic winner and the file sits in conflict until you choose.

The trash is bounded, like everything else we write to disk: 4 GiB or 32 session folders, and the newest one is always kept.

## What the other person sees

The file explorer reads the same status store as the lock does. Every file and folder can carry a badge: a tick for a local copy that matches the host's, a pencil for a save not yet confirmed, a globe for a file the host has and you don't yet, an arrow with a percentage while it moves, a warning triangle for a conflict. The coloured dots are the people who have it open.

![The file explorer in list view with badges beside each file: a tick, a pencil with two coloured dots, a conflict triangle, a 40 percent download and globes for remote files, under a banner saying editing is disabled](./assets/files-list.png)
*List view. Screenshot test with a fake status store.*

![The same files in grid view, with the badges in the top left corner of each tile](./assets/files-grid.png)
*Grid view of the same fake store.*

Folders summarise what is inside them, so you can see that somebody is working under `scripts` without opening it. A view looks up only the rows it draws, and repaints only when one of those changes, coalesced to at most once per 100 ms. During a large join the store changes constantly and the explorer shouldn't care about most of it.

A globe is something you'll only see while a join is running, since every remote file is fetched before `Ready`.

![The content trees of the host and the guest side by side after a join, each file and folder marked with a tick](./assets/badges-live.png)
*The same trees from a live run, host on the left, guest on the right.*

## Leaving

If you disconnect, the copy locks again. It also stays locked if you close the editor and open the project tomorrow with no host around, in either mode.

![A banner reading Read-only, This multi-user project is not connected to its host, with a button Edit without the host](./assets/banner.png)
*The same project opened with no session. Screenshot test.*

This is the choice we are least sure about. Editing offline and merging later is a perfectly reasonable thing to want. But in authority-is-law mode whatever you changed offline would be overwritten on the next connect, and letting you work all evening on files we are going to replace seemed worse than saying no up front. The button is the way out: "Edit without the host" turns your copy back into an ordinary project, after a confirmation that says joining again can overwrite what you change.

## What never travels

A project folder holds things nobody else should receive. The list of what stays put is in one file, `sync/rules.rs`, and applies in both directions, so a peer can't ask for them either.

```rust
/// What of `.pulsar/` belongs to the project rather than to one machine.
const SHARED_PULSAR: &[&str] = &[
    "project", "plugin", "asset_ids.json", "import_db.json", "import_options.json",
    "build_configurations.toml", "texture_groups.json",
];
```

That list is why `trait_index.json` was the one difference between our two folders: it isn't on it. Layout, caches, the trash and the sync state aren't either. Build output and `.git` are skipped, as is anything your `.gitignore` files cover. So are things that look like credentials, `.env` files, `.pem` and `.key` files, SSH keys and a few others, and there is no setting to override that. The price is that a guest can't build a project that needs one of those files.

Paths from a peer are checked before anything is done with them. No `..`, no drive letters, no Windows device names, and no 8.3 short names, because `GIT~1` is another way of spelling `.git` on NTFS. A path that passes through a link is refused.

Within a session we otherwise trust people. Nothing is rejected for permission or plausibility. This is an editor you invite your team into with a password, and the checks are there to stop outsiders and faults.

## Settings

There are two pages called Multi user. The one in Project Settings is about this copy of this project, and today holds the sync mode.

![The Project Settings window on the Multi user page with a Sync Mode choice between Authority is law and Merge](./assets/settings-project.png)
*Project Settings, Multi user. Screenshot test.*

The one in Editor Settings is about you in every project: the name and colour others see, and whether you want their cursors, names and cameras drawn.

![The Editor Settings window on the Multi user page with display name, colour, and three toggles for other people's cursors, names and cameras](./assets/settings-editor.png)
*Editor Settings, Multi user. Screenshot test.*

## The other two viewports

Here are the other two editors from the three-person session, each seeing a beam from one of its colleagues.

![The cathedral from a second camera position, with a pale blue-white view line crossing from the right](./assets/three-editors-b.png)
*A second participant's viewport.*

![The cathedral from a third camera position, with a pink view line crossing from the left](./assets/three-editors-c.png)
*A third participant's viewport.*

## How many people

The direct transport accepts 32 connections. The colour palette has eight entries, and the host hands each newcomer a free one while there is one, so with more people colours repeat. In the default routing everything goes through the host, which forwards each guest's change to every other guest, so the host's upload grows with the number of participants. We measured it for one case, dragging a single object for two seconds at 60 Hz over loopback, with the host forwarding to everyone:

| Guests | Host upload, everything | of which drag frames |
|---|---|---|
| 1 | 5.2 KiB/s | 1.1 KiB/s |
| 2 | 10.4 KiB/s | 2.2 KiB/s |
| 4 | 20.9 KiB/s | 4.4 KiB/s |
| 8 | 41.8 KiB/s | 8.8 KiB/s |
| 16 | 83.7 KiB/s | 17.6 KiB/s |

It is a straight line, about 5 KiB/s a guest. That is one object and one person dragging, so read it as the shape and not the ceiling: many people editing at once, or many objects in one drag, will cost more.

Once everyone is in and has the same files, the interesting part starts. In the first version of that, moving an object took about 150 ms to show up on the other screen, and [that is the next post](/2026-12-18-150ms-to-move-an-object).
