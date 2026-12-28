---
title: "We changed the editor's code while it was running"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "hot-reload", "linker", "debugger", "msvc", "codegen", "windows", "linux", "tooling", "pulsar"]
description: "You save a Rust file of the engine and the open editor has it, without a restart. We compile one crate, find the functions that changed and write jumps into the running program, the way a debugger would. On a Windows release build a render pass takes 4 seconds and an editor panel still takes 68. A new struct field needs a new start, and so did two out of three of our recent commits."
thumbnail: ./assets/thumb.jpg
---

There is a small panel in our editor called Renderer diagnostics. When all is well it says "No active renderer warnings". In the picture below it says something else.

![The Pulsar editor. The Renderer diagnostics panel, top left, reads "This line was patched into the running editor"](./assets/patched.jpg)

We didn't restart anything to get that line. The editor was open with a level in it and an object selected. We changed a string in the panel's Rust source, compiled the one crate it's in, and wrote the new function into the memory of the editor.

In the same session we did it again to a render pass, and turned the whole viewport purple.

![The same session after two more edits. The purple is a render pass written in Rust, the light blue outline is a shader](./assets/purple.jpg)

That was a prototype. Now it's a tool in our repository. You run `just live --project-path <project>`, it builds the editor and starts it, and from then on it watches the source of every crate: core, editor, plugins, renderer. When you save a file, one of three things happens. The editor does the new thing. Or the tool prints the compiler's errors, and the editor goes on with the old code. Or it tells you that this edit needs a new start, and why.

<video controls muted playsinline preload="metadata" src="./assets/save.mp4" style="width:100%;aspect-ratio:16/9"></video>

*One edit, uncut. The right side is the open editor. The left side is a small window made for this recording, with the file as it is on disk, what the tool prints, and the time since the save. The panel says "Render notes" at the start because that was the edit before this one. 17.6 seconds, on an RTX 4090 and a Ryzen 9 9950X3D*

That's a fast PC. On the one we measured with, further down, an edit to the same crate takes 68 seconds.

## Isn't this the same as last time?

We wrote about [hot reload for a game's own code](/2026-12-24-hot-reload-game-code) and said at the end that the engine was a different and much harder case. Here's why.

A game's code sits at the top. Nothing depends on it, and the engine reaches it in only a few places, through pointers it stored at the start. So the engine can look in a table before each of those calls, and a patch only has to change the table. The library underneath, Dioxus' [subsecond](https://docs.rs/subsecond/latest/subsecond/), is built around this. It patches the crate at the top and leaves the rest alone.

The engine is what's below. A function in the renderer's core is called from crates all over the program, by a plain `call` instruction with the address baked in. There's no table to look in, and nobody would want one on every call in a renderer.

Our game patches also contain the whole crate, so a crate with a `static` in it would get a second copy, back at its starting value. We refuse those. We counted what that would mean here: 145 of the 364 crates in the core, editor, renderer and plugins have at least one `static`.

So that road was closed before we started. In C++ people have had another one for years. [Live++](https://liveplusplus.tech/) patches a running program from outside, and Unreal's [Live Coding](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-live-coding-to-recompile-unreal-engine-applications-at-runtime), which is based on it, does so for the engine and its plugins as well as for the game. We wanted that for Rust.

## Is it worth it?

It only works when an edit changes what functions *do*. A patch puts new code next to data that stays where it is. If you give a struct another field, everything of that type already in memory has the old layout, and no jump helps with that.

How often is that the case? We didn't want to guess, so we sorted our own history. A small program parsed 560 recent commits that touched Rust code or a `Cargo.toml`, in the engine, the renderer and the plugins, and compared each file before and after.

![Bars: a changed type 246 commits, Cargo.toml 150, a generic or inline function 83, a macro or registration 53, a static 36, a trait 21, a removed file 17](./assets/commits.svg)

Only 32% of the commits changed nothing but function bodies. That looks bad for the idea. But a commit is hours of work in one lump. Of the files that were changed in place, 63% had only function bodies in them, and single saves should do better still, because the thing you save twenty times in a row is usually a number or a line of layout. We believe that last part and haven't measured it.

The other half of the question is what an edit costs without any of this. These are from the Linux prototype, one run each, on a cloud machine with four cores and a debug build.

![Bars in seconds. Render pass: patch 6.6, rebuild 90. Renderer bridge: 11.6 and 72. Renderer core: 12.1 and 113. Editor panel: 14.7 and 48](./assets/rebuild.svg)

On Windows we have one number for the same thing, and it's silly. After an edit to a render pass, an ordinary release build with every plugin linked in compiled 175 crates and took 87 minutes. The PC was busy with other work too. Still, it was one function.

## Five bytes

The trick itself is old and short. You take the address of the old function and write a jump over its first five bytes: one byte that says "jump", four that say how far.

```rust
let distance = to as i64 - from as i64 - JUMP as i64;
let mut jump = [0xe9; JUMP];
jump[1..].copy_from_slice(&i32::try_from(distance)?.to_le_bytes());
```

Every caller in the program still calls the old address. They land on the jump and go on to the new code. None of them has to be found or changed.

![Three callers in different crates still call the old address of a function. Its first five bytes are now a jump to the new version, which was written into free memory nearby](./assets/jump.svg)

The four bytes can hold a distance of up to 2 GB in each direction, which is why the new code has to sit near the program. The tool looks for a hole in the program's memory that is close enough.

Everything else in this post is about finding out *which* functions, and about the cases where those five bytes would be a disaster.

## Without Cargo

First we need the new code, from one crate and nothing else.

Cargo won't do that. If you edit a crate at the bottom, Cargo sees that everything above it depends on it, and builds all of that again. That's its job. We know something it doesn't: the edit changed what a function does and not what it looks like from outside, so the crates above are still right.

So we call the compiler ourselves. The catch is that a Rust compiler call for a crate this deep has a long list of arguments, with the exact file name of every dependency in it, and Cargo doesn't tell you what it was for a crate that's already built.

What it does have is a setting for wrapping the compiler. We keep the compiled crates of the build in a second folder, as links, which take no space. Then we run Cargo once on that copy, with every crate of ours marked as not compiled and with our tool in the compiler's place. Cargo calls us once per crate with the full arguments. We write them down, compile nothing, and say thanks.

The folder has a second use. New code has to be compiled against the very crates the running program was made from, and the next `cargo build` in another terminal would replace those. The links keep them.

Then, on a save, that one call is made again with small changes. No debug info, no link-time optimisation, no lints, and an incremental cache of its own.

There's a detail in there that we learned the hard way. In the post about game code we described a race: we compared one version of a file, and by the time the compiler read it, you had saved another. This time the crate is compiled from a copy of its folder, and the copy holds exactly the text that was compared. What you save in the meantime is the next edit.

## What changed?

Now there are two versions of a crate's compiled library, an old and a new one. Which functions are different?

You can't just compare bytes. Machine code is full of addresses, and those are holes in a library, with a note beside each that says what the linker should put there. So a function is reduced to a number made from its bytes with the holes blanked, plus what each hole refers to. By name, if the thing has a name. By its own contents, if it's a nameless constant such as a string.

And then almost every function in a file is different after you add one line at the top.

The reason sits in the constants. Each place in Rust that can panic has a little record with the file name, the line and the column, for the message. Add a line and every record below it moves by one. So those records are recognised by their shape, and the line and column are left out:

```rust
if location {
    // The line and the column: they change with every line above.
    bytes[16..].fill(0);
}
```

The price is that a panic from an unpatched function may tell you a line that's off by one or two until the next build. We can live with it.

In a debug build we also know from the source which functions were edited, and code stays with the function it was written in. In an optimised build it doesn't. The optimiser copies small functions into big ones and splits big ones up, so there the comparison of the machine code is what counts.

It doesn't always end well. Our interface library is compiled optimised even in debug builds. One edit in it made 1,829 functions look different, and the prototype refused to touch any of them. We think that was right. A tool that writes into a running program should lose an argument with itself now and then.

## Holding everybody still

Writing five bytes takes no time. But if a thread is in the middle of those five bytes when you do it, it wakes up inside an instruction that no longer exists.

So the editor has to stand still. On Linux that's `ptrace`, the call that debuggers use. We attach to each thread, check that none of them is inside the first five bytes of a function we're about to change, write, and let go. On Windows it's `SuspendThread` for each of them and `WriteProcessMemory`.

A thread that's further down in the old function is no problem. It finishes the old code, which is still there, and gets the new version on the next call.

The first Windows runs were fine too. Our prototype did 150 patches of the real editor in three sessions and 150 worked. The pause was mostly between 10 and 20 ms.

Except once, when the editor stood still for 22.8 seconds.

The PC was short of memory at that moment. We think the threads' stacks had been moved out to disk, and to ask a stopped thread where it is, Windows has to bring some of that back. One thread after the other, with the editor frozen, on a machine that was already fighting for memory. So there's a limit now. If stopping everybody takes longer than 60 ms, the tool lets all of them go and tries again a moment later.

With the limit in place, the finished tool had the opposite trouble on that PC. No edit went in at all. It gave up, waited, tried again, gave up.

The documented way to list the threads of a program on Windows is to ask for a snapshot of all threads on the computer and pick yours. This computer had 4,800. The list alone took about a tenth of a second, and that was more than the whole pause was allowed to be. There's an older function in the system that nobody documents much, `NtGetNextThread`, which gives you the threads of one program, one after the other. With that, the pauses came down to between 6 and 10 ms.

It also closed a hole we hadn't thought about. A thread that starts while we're stopping the others comes last in that order, so the loop reaches it. And once the loop is through, everybody who could have started another is standing still.

## Names that Windows doesn't write down

New code refers to things in the program: this function, that table, this static. We have their names. We need their addresses.

On Linux the program has a list of all of them. On Windows the names are in a separate file, the `.pdb`, and what we get out of it are the things that crates share with each other. What's private to a crate isn't in that list. A private function that calls another private function is the most ordinary thing in any program, and we couldn't find either of them.

But the linker knew. It filled in every hole in the code, and the results are right there in the program.

So we follow them. Start at a function whose address is known. In the crate's library its code has holes with notes: "here goes the address of `tidy_rows`". In the running program the same function is the same bytes with the holes filled in. Read what's in the hole, and you have the address of `tidy_rows`. Now you know one more function, with holes of its own.

![The same function in the crate's library and in the linked program. The library names what belongs in each hole, the program has the address. Put together they say where the private function is](./assets/follow.svg)

The bytes around the holes have to match. If they don't, the program has something else at that place, and nothing is believed.

The first run with the real editor on Windows then found a gap in that too. An optimised crate is compiled in several parts at once, and the parts hand constants to each other under names the compiler makes up, new ones in every build. We looked for them by name and they were never there. Those are now followed as well, by where they are and not by what they're called.

There's one more thing the Windows linker does. If two functions come out with identical code, it keeps one and gives it both names. That's good for the size of the program. For us it means a jump at that address would redirect both, and you'd edit one function and change two. It isn't rare. In the prototype's run it was 14% of the functions of our panel crate and 48% of those of the renderer's core, and the prototype refused each edit that hit one. The finished tool leaves such a function alone and gives the new version to its callers instead.

## The jump that would have crashed

While we were reproducing that business with the constants in a small test program, we found the fault that worries us most.

We've said that a jump is safe as long as the callers and the function agree on what goes in and what comes out. The source says what goes in. If the arguments are the same in both versions of the source, then they agree, surely.

They don't have to. When the optimiser can see every caller of a function, it's free to change the arguments. It may drop one that isn't used, or pass a number directly where the source passes a reference to it. Nobody outside can tell, because it changes all the callers at the same time. It's a perfectly good optimisation, and it may come out differently in the next build, because you edited the function and now the argument *is* used.

![In the old build the optimiser passes a number directly. In the new build it passes a reference. An old caller that is led to the new function by a jump gives it a number, and the function reads memory at that address](./assets/agreed.svg)

Nothing in the compiled library says that this happened. But we can tell for which functions it *could* have. The optimiser may only do it when it knows all the callers. So the function must be one that no other crate can call. And its address must appear nowhere except in calls, because once an address is stored somewhere, anyone might call it. We go through the whole library and look for both.

A function like that never gets a jump. The old one stays, and nobody new calls it. The new one is brought in beside it, together with the new versions of everything that calls it, and of everything that calls those, up to functions whose agreement is fixed. Those get the jump.

We're glad it turned up in the small program. In the editor it would have looked like a random crash some time after an edit, in a program full of code we'd just moved around. The test has a function of this kind in it now.

## Two ways to bring in a function

So there are two of them. A function is *redirected*, with a jump, when callers and function agree. It's *replaced*, with the old one left standing, when they might not. Closures are the other big group in the second kind.

A closure is a piece of code with a bag of variables. When you edit one so that it holds something else, the bags that already exist still have the old things in them. New code would open an old bag and find the wrong size of everything. So an existing closure keeps its old code for as long as it lives, and the next one that's made has the new code. The same goes for futures.

That sounds like a real limit for an editor, where every button has a closure behind it. In practice you rarely notice. Our panels build their buttons again each time they draw, so a click handler is new with the next frame.

And "the next frame" was another surprise. The first panel edit in the prototype went in, and the panel still showed the old text. The interface only draws what has changed, and as far as it knew, nothing had. The new line appeared when the mouse moved over it. The tool now asks the editor to draw all of its windows after each patch.

Two more things have to come with a function. If it can panic, the system needs to know how to clean up on the way out, and that's in tables that are read when a program or library is loaded. New code has to bring its own and announce it, with a different call on each system. And if the new version uses something from the standard library that nothing in the program used before, the linker has left that out, so it's fetched from the crate that has it.

## How long it takes

First Linux, in the cloud, with four processors and rendering in software. It's a debug build of the full editor with every plugin linked in. One session, 22 edits, and all of them went in.

![Stacked bars in seconds. Render pass: compile 0.91, find and apply 0.28. Renderer core: 2.61 and 5.42. Editor panel: 8.22 and 1.06](./assets/linux.svg)

Then a PC with Windows and an RTX 3060, and a release build, because that's what we have open when we work on the renderer. That run was 29 edits, and none failed either. Please don't compare the two charts with each other. Nearly everything about the two machines and builds is different.

![Stacked bars in seconds. Render pass: compile 2.75, find and apply 1.0. Renderer core: 14.8 and 1.35. Editor panel: 66.5 and 2.0](./assets/windows.svg)

| | Linux, debug | Windows, release |
|---|---|---|
| First edit of a render pass | 2.0 s | 6.5 s |
| First edit of the renderer's core | 19.5 s | 35.1 s |
| First edit of an editor panel | 19.5 s | 157.2 s |
| Editor stands still | 3 to 37 ms | 6 to 10 ms |

The first edit of a crate takes about twice as long. In an optimised build the tool compiles the crate twice then, once as it was and once as it is now. The program was optimised with other settings than ours, so comparing against its crates would show differences you didn't make. In a debug build it's just that the incremental cache is still empty.

The render pass is where we wanted it. You save, you look over, and it's there. The panel isn't. 68 seconds is better than building and starting the editor again, and it's not a way to nudge a margin by two pixels. Nearly all of it is the compiler working on one very big crate, and that crate is the problem. When we looked with the prototype, an edit changed one of its 256 parts, and most of them were compiled again anyway. In debug the same crate takes 9 seconds, on the smaller machine.

There was also a funny one in the tool itself. On its first run on the PC it built the editor, as it should, and compiled most of it from the beginning although nothing had changed. When you start a program with `cargo run`, Cargo sets some variables that describe the program's own package. Our tool was started that way, started Cargo in turn, and passed them on. The build script of `ring`, a cryptography crate that a good part of the editor stands on, asks to be run again when one of those variables changes. So it was, and everything above it too. Now the tool forgets what it was told before it calls anyone.

## When the answer is no

Two thirds of our commits had something in them that can't go in live. For those the tool gives you a reason, and quickly. A new struct field was refused in 0.2 seconds, with the name of the struct. A syntax error took 4 seconds, with the compiler's own words.

And then you press Enter in its terminal.

On Linux it builds the new editor while the old one is still open. If the build fails, you keep the one you have. If it works, the old editor writes down what's open and ends, and the new one goes on from there. On Windows nobody can replace the file of a program that's running, so there the editor has to end first.

![After a new start. The curve called "Handed over" was never saved. It came back selected, with the camera where it had been, and the tab still has its mark for unsaved changes](./assets/kept.jpg)

What comes back is the same project and tabs, and each level with its unsaved changes, the camera and the selection. The level's file isn't touched. We checked that it had the same checksum before and after, because the lazy way to do this would be to save your work for you, and maybe you didn't want it saved.

If another tab has unsaved changes, say a script or a material, the editor refuses, names the tab and stays open. Undo history doesn't come along.

It takes about two minutes from pressing Enter until the next edit can go in, on both machines. On Linux you can keep working in the old editor for the first minute and a half. It's a build and a restart like any other, but you come back to the place you left.

## Shaders were easier, and also broken

A lot of tuning in a renderer happens in shaders, and those don't need any of this. The editor already read changed shader files by itself.

It did it badly, though. An edit to one shader threw away all 418 pipelines and built them again. With software rendering on Linux the frame stood still for 68 seconds of the 96 it took. Now only the pipelines that use the edited file are built, and the frame goes on with the old ones until the new ones are ready.

![Before an edit to the shader that writes the surfaces of the scene](./assets/shader-before.jpg)

![After it, with the editor drawing all the way through. The edit changes the colours of nearly everything, so that it can't be missed](./assets/shader-after.jpg)

| RTX 3060, Windows, release | Pipelines built | Kept | Save to picture |
|---|---|---|---|
| `fxaa.wgsl` | 1 | 415 | 3.9 to 4 s |
| `postprocess.wgsl` | 11 | 405 | 3.2 to 4 s |
| `gbuffer.wgsl`, first edit | 3 | 413 | 25.9 s |
| `gbuffer.wgsl`, later | 3 | 413 | 8.6 s |

That run showed two more faults: the meshes were gone for four seconds after an edit to `gbuffer.wgsl`, and every edit still replaced all the render passes. Both are fixed. We've seen the fix work with software rendering and not yet on the RTX 3060.

## Testing it

You can't run the whole editor for each change to a tool like this, so the test has a small program of three crates: a program, a door, and a handle for the door. It's in a loop, printing what it does, while the test edits its source and waits for the words to change.

```rust
// One that keeps what is in statics and thread locals.
run.edit("door/src/lib.rs", "\"opened {} {} wide", "\"is open: {} {} wide");
run.says("door: live");
run.says("is open: front 80 wide, a steel one rings 5");
```

The door counts how often it was opened in a `static`, and again in a thread local, and panics if the two ever disagree. So if a patch quietly brought a second copy of either, the program would end. It has a closure made at the start and a new one in each round, and the test waits for the new one to change *and* the old one to stay the same. It panics on purpose through freshly patched code, to see that things are cleaned up on the way out.

It runs in debug and in release, on Linux and on Windows. The release half is where most of the trouble comes from, and faults that we first met in the real editor on Windows have a place in it now. The handle has a build script that asks for the same variable as `ring`'s.

## Nothing of it is in your editor

None of this is in the editor we ship, or in a game. It's a separate program that changes another one from outside, with the permission any debugger has. The editor's side of it is two small commands on its tool server, one that means "draw everything again" and one that means "write down what's open and end".

There's also a button in the status bar, Reload Code, but only in an editor that the tool has started. It says how many edits are waiting, and you can choose to have them go in when you click and not at every save. It can't do anything itself. All it sends is "please apply".

We wanted it that way from the start. Something that writes into a running program is a fine thing to have on your own machine. It has no business anywhere else.

## What is not done

- A panel edit takes 68 seconds in a release build. The crate has to be divided, or compiled with lighter settings.
- We haven't tried a debug build of the real editor on Windows. The small test program works in both.
- In the real editor, all plugins were linked into the program. Patching a plugin that was loaded as a library of its own has only been tried with a small program.
- The longest run was 50 patches, by the prototype. We haven't worked a full day with it. The memory of replaced functions is never given back. It was about 6 MB over those 50.
- A generic function, or an inline one, that other crates use needs a new start, because each of them has its own copy.
- It runs on 64-bit Linux and Windows with an Intel or AMD processor. macOS and ARM would each need work of their own.
- If the program was optimised as a whole at link time, there are no separate crates left to compare with, so it doesn't work there.
- Edits to 25 of the shader files only show when the view is opened again.
- Undo history, a running game and a shared editing session don't survive a new start.
