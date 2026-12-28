---
title: "Save a Rust file, see it in the running game 1.9 seconds later"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "hot-reload", "subsecond", "linker", "linkme", "msvc", "cargo", "game-dev", "pulsar"]
description: "You can now change what a function does while the game runs, and every object stays where it was. It works by patching the running program, because loading game code as a library kept bringing a second engine with it. On Windows it built without a warning and crashed at start, over a flag we had not set. Changing a struct still means a restart, and on Windows an edit still takes nearly five seconds."
thumbnail: ./assets/thumb.jpg
---

Our game built on Windows, linked, and died before its first frame. Nothing in the build log was wrong. The same code on Linux had taken 46 live edits in a row, each one showing up in the running game about two seconds after we saved the file.

This post is about both halves. How you replace code in a Rust program that is running, and what a linker can do to you when you ask it for something slightly unusual.

First, what it's like to use. You start a game with Build & Run, with a switch called Hot reload turned on. The game runs. You change a number in a function, save the file, and the running game does the new thing. The objects are where they were, with the values they had. If the code doesn't compile, the game carries on with the old code and the errors show up in the Problems panel. If you change something that can't be swapped under a running game, such as the fields of a class, the game saves itself, closes, is rebuilt and carries on from the save.

<video controls muted playsinline preload="metadata" src="./assets/blog-laptop-live-edit.mp4" style="width:100%;aspect-ratio:16/9"></video>

*The game's own window on a Windows laptop. While it runs, a 45 becomes a 240 in the class that turns the blocks, and the file is saved. The blocks speed up 4.7 seconds after that, from the angle they had. Nothing is cut.*

## Two ways to replace code in a running program

There are two ways to do this. You can compile the game's code as a shared library and reload it, which is what most engines do. Or you can patch the functions of the running program. We went with the second.

We know what the first one costs, because our editor's plugins are shared libraries. Three of the things that have gone wrong with them have the same root.

Components were registered twice. Meshes said the project had no path, while the project was open on the screen. Libraries refused to load after a dependency was updated. In each case there was a second copy of something that is meant to exist once.

Rust makes this easy to fall into. If the engine is a crate and the game library depends on that crate, the library gets the engine compiled into it. All of it, with its own `static` variables. Now there are two registries of component types, and the one the game library writes to isn't the one the engine reads. You can avoid it by making the engine a shared library too, and we do that for the parts that matter most. Then every crate anybody shares has to be on the list. The one you forget has two copies, and it doesn't say so.

A patch is a small library as well, in the end. The difference is what it's linked against.

| | Patch the running program | Game code as a library |
|---|---|---|
| Engine state (registries, statics, type ids) | One copy, the running game's | A second copy of every crate linked into the library, unless each one is shared |
| Old code | Stays loaded, so old pointers stay valid | Unloading leaves pointers to nothing; not unloading avoids that |
| A changed struct | Not safe while running | Not safe while running |
| What the engine must change | The few places that call a class's functions | Loading, handing over state, matching crate hashes for the whole game |
| The build you ship | The same as before | Two ways of linking to look after |

Other people have been on both roads. [Fyrox](https://fyrox-book.github.io/beginning/hot_reloading.html) reloads a library and calls it experimental, with possible memory corruption. Unreal's [Live Coding](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-live-coding-to-recompile-unreal-engine-applications-at-runtime) patches the running program. And in Rust, Dioxus wrote [subsecond](https://docs.rs/subsecond/latest/subsecond/), which patches functions, and Bevy uses it. We built on subsecond's loader and wrote the part that makes the patches ourselves.

## One table and one atomic load

The old function can't be overwritten safely while somebody may be inside it. So nobody touches it. The new version is loaded somewhere else, and whoever calls the function is told the new address.

That works if there are few callers to tell, and in an engine there are. A game's code is reached through function pointers the engine stored at the start: a class's `begin_play` and `tick`, and the methods that scripts can call. Everything below those is the game's own code calling itself, and the patch contains the whole game crate. New `tick`, new helpers, all of it.

So there's one table from old address to new address, and the engine asks it before it calls into the game:

```rust
/// The newest version of `function`, a function pointer.
#[inline]
pub fn current<F: Copy>(function: F) -> F {
    match redirections() {
        Some(table) => redirected(table, function),
        None => function,
    }
}
```

`redirections()` is one relaxed atomic load of a pointer that is null until the first patch. It's compiled into every build, because it costs nothing you could find, and the calls it guards are per class and not per object.

The game loads a patch between two ticks. At that moment no game function is running on the main thread, and nobody holds half of anything. It takes less than a millisecond. The two seconds are spent on the other side, in the editor.

![A save is compared with the running source. Changed bodies are compiled, linked against a stand-in for the running program and loaded between two ticks. Anything else saves the game, builds and starts it again](./assets/flow.svg)

## Patch, or start again?

The dangerous case is a changed struct. An object that was made with the old layout is sitting in memory, 48 bytes long, and new code thinks it's 56. It reads eight bytes of somebody else's data and calls it `health`.

So before anything is compiled, the new source is compared with the source the running game was built from. Not by line. Each file is parsed and reduced to an outline: what's left when you take out everything that may change freely, such as function bodies, imports, new helper functions, and constants no type depends on. If two versions have the same outline, the game can take the edit. If not, it starts again.

The rule for anything the comparison doesn't understand is that it stays in the outline. A doubt is a restart. You lose eight seconds and never an object.

A few cases took some thought:

- **Constants.** `const SPEED: f32 = 4.0` may change. `const SLOTS: usize = 8` may not, if there's a `[Item; SLOTS]` in a struct somewhere. So constants are allowed unless their name appears in anything that has a layout.
- **Statics.** The patch contains the whole game crate, so it also contains a new copy of each `static` in it, back at its starting value. An edit to a file with a counter in a `static` would reset the counter. That's a restart as well, even though the edit itself was harmless.
- **Macros.** We don't expand them, so a changed macro is a restart.
- **Formatting and comments** change nothing at all, and nothing happens.

The restart is worth having even without the patching. It relies on [saved games being a diff of the level](/2026-12-24-saved-game-is-a-diff), so an object with a new field comes back with the field at its default and everything else as it was. The code is compiled *before* the running game is asked to close. A typo in a struct never costs you the game you had open.

## The patch that was empty

Our first patch, on a small sample with the parts that matter, compiled and linked and loaded. Nothing changed.

It contained none of the game's code.

A generated game never mentions the functions of the code crate by name. Classes announce themselves through a registry that is filled before `main`, so there's no line anywhere saying `use game_code::Door`. The linker looked at the crate, found that nobody asked for anything in it, and left it out. Correctly.

Naming one function of the crate and compiling it as a single unit fixed the sample. The real thing goes further. The program is linked with every function kept, since you never know which one somebody will edit, and with `main` exported.

`main` is exported so that we know where the program is. Operating systems load a program at a random offset, for security. The debug symbols say where each function is in the file. The game tells the editor where its `main` ended up, and the difference between the two is the offset for everything else.

Reading all those symbols takes a while, 3.4 s for a debug build and 1.4 s for release on Linux. It happens once per start of the game, in the background, so you only notice if your first edit comes very soon.

## Cargo, and which engine this is

The first step of a patch is an ordinary `cargo build` of one crate. We were surprised by how much can go wrong in it.

Cargo decides which features of a dependency are on by looking at everything it's asked to build. The game was built together with its plugins. If you now ask for the game crate alone, some of those plugins aren't in the picture, a few features of shared crates go off, and Cargo compiles different versions of them. The patch would then be code for an engine that differs from the running one in ways nobody can see. So the command for a patch names every package that the original build named, and only the linking is left out.

And sometimes Cargo has a good reason to compile something else, because somebody has changed the engine itself since the game was started. The tool watches for that. If any crate other than the game's own had to be compiled, the new code belongs to another engine, and the answer is a restart.

There's one more thing to take out of what Cargo gives us. The classes of a game register themselves before `main`, through small functions that the system runs when a library is loaded. A patch contains all of the game's code, so it contains all of those too, and loading it would register each class a second time. The initialisers are switched off in the object files before linking. (That's the very fault, everything twice, that made us avoid libraries in the first place. It came in through the back door.)

## An object file that stands in for a running program

Now the odd part. The patch calls engine functions. Those are in a process that's already running, and no linker on any system links a library against a running process.

So we make a false object file. For every symbol the patch needs and doesn't have, it defines that name as the address the real one has in the running game. The linker is happy, since all names are defined. The patch calls straight into the engine that is already there: its registries, its world, its one copy of everything.

This step comes from Dioxus' own tool, adapted, with three changes for our case. One of them is a lovely bug. On Windows the stand-in for a function was a tiny jump:

```
movabs rax, <address>
jmp    rax
```

Load the address into a register, jump to it. RAX is a scratch register, so nobody minds. Except that a function with a large stack frame first calls a helper named `__chkstk`, which touches the stack one page at a time, and it takes the size of the frame in RAX. Our sample had a function with an 8 KiB local array in it, for no better reason than to try one. The jump put an address where the size should be. The helper then tried to reserve a few terabytes of stack. The fix is a jump that needs no register at all, `jmp [rip+0]`, with the address right behind it.

There was a quieter one. Any code that uses a float refers to a symbol called `_fltused`. It has no content; it only tells the C runtime that floats exist. Each library is expected to have its own. We looked for it in the program, didn't count it as found, and would have treated every edit to a function with a float in it as impossible. In a game that's every edit.

And one that isn't technical. To learn what's missing we read the linker's errors, and on a PC with Windows in another language, the errors are in that language. The tool now looks for the codes, `LNK2019` and `LNK2001`, which are the same everywhere.

## 46 on Linux, none on Windows

With a real generated game, one class, every plugin of the engine and no window, Linux took 46 edits in a row as a debug build and 47 as a release build.

| Linux, four cores, headless | Debug | Release |
|---|---|---|
| Edits in a row, all taken | 46 | 47 |
| Save to running, median | 1.9 s | 1.9 s |
| Save to running, longest | 2.3 s | 3.2 s |
| Changed class: save, build, carry on | 9 s | 10 s |
| Memory the game gained over the run | 6 MB | 6 MB |

![Bars: function edit 1.9 s in debug and release; changed class 9 s in debug, 10 s in release](./assets/speed.svg)

Then Windows, where the game built, linked and crashed at start. Debug and release, every time, before a single patch.

The crash was in the engine's list of Blueprint nodes. We keep those in what the `linkme` crate calls a distributed slice. Every crate can put an entry on the list with an attribute, the entries go in a specially named section of the object file, and the linker lays all the pieces of that section next to each other. At run time, the start and end of the section are the start and end of an array. No code runs to register anything. It's a neat trick and it relies on one thing: the pieces really are next to each other.

They weren't. There were gaps.

## A flag nobody set

We had added `/OPT:NOREF` to the linker's arguments. It means "keep functions even if nobody refers to them", which is what we needed. The Rust compiler normally passes `/OPT:REF`, the opposite, and ours came later, so ours won.

Now, a line in the documentation of Microsoft's linker. With `/DEBUG`, incremental linking is on by default, *unless* `/OPT:REF` or one of its friends is given. In an ordinary Rust build `/OPT:REF` is always there, so incremental linking is always off, and nobody thinks about it. By replacing one flag we had turned on a different feature, without a warning.

Incremental linking leaves room. The idea is that the next link can change one function in place, so it puts padding between the parts of a section to let them grow. It also puts little jumps in front of functions, so that they can move. The padding landed between the entries of the node list, and the engine walked over it as if it were entries.

![With incremental linking off the entries of the list touch each other. With it on there is padding between them, and the engine reads the padding as an entry](./assets/padding.svg)

The repair is one argument that says out loud what we'd been getting for free:

```rust
&["/EXPORT:main", "/OPT:NOREF,NOICF", "/INCREMENTAL:NO", "/DEBUG:FULL"]
```

If you use `linkme` or `inventory`, or anything else that builds lists out of linker sections, and you pass your own arguments to MSVC's linker, put `/INCREMENTAL:NO` among them. `NOICF` is there for a similar reason. The linker can fold two functions with identical code into one. Then two functions share an address, and a table keyed by address can't tell them apart.

After that, Windows took every kind of edit we tried, without a crash.

| Windows 11, release, PC at 100% with another build | |
|---|---|
| Edits in a row, all taken | 21 |
| Save to running, median | 21 s |
| Save to running, longest | 57 s |
| Changed class: save, build, carry on | 3 min 28 s |

Please don't quote that 21 as how fast it is on Windows. The machine was fully loaded by another build the whole time. In one debug edit that took 47 seconds, Cargo spent 34 of them waiting before it compiled anything, with 5 seconds of processor time to show for it.

Later we tried it on a Windows laptop with nothing else running, an ARM machine with 20 cores. There we made four edits, in a game with a window and a small scene. From saving the file to seeing the blocks turn faster took 4.5, 4.7, 4.8 and 5.3 seconds. That's a fairer number, and still a small one: four edits aren't a median. We had promised ourselves three seconds and 50 edits as the bar on Windows, and it hasn't passed either yet.

Of the 1.9 seconds on Linux, most is Cargo looking at about 700 crates to conclude that one has changed, and then compiling the one.

## The edit that arrived while we were busy

The next bug has nothing to do with Windows, and you can try it on any tool that compiles in the background. Save an edit to a function. Then, while that's compiling, add a field to a class and save again.

The first save had been compared, found harmless, and sent to Cargo. Cargo doesn't compile the text we compared. It compiles what's on the disk when it gets there, and by then the second save was on the disk. So the changed class was patched into the game, with all the old objects in it, a moment before the restart that the second save would have caused. When it happened to us, the class simply stopped ticking. On a different day it would have been the eight bytes of somebody else's data.

This is an old mistake with a name, time of check to time of use, and we walked straight into it because "check, then compile" reads like one step. Now the sources are looked at again when Cargo is done. If a file was written in the meantime the result is thrown away, and the newest version is compared and compiled instead.

| Seconds between the two saves | Before | After |
|---|---|---|
| 0.3 | not tried | restarted, no patch |
| 0.6 | patched, then restarted | restarted, no patch |
| 0.9 to 1.2 | patched, then restarted (1.0) | restarted, no patch |

On a machine where a compile takes 2 seconds you have to be quick to hit this. On one where it takes 50, you hit it all the time, which is how the overloaded PC earned its keep.

## How the editor and the game talk

The game is another process, and it may be anywhere, so the two talk over a local TCP connection, one line of JSON per message. The editor starts the game with an address and a random token in an environment variable. The game connects, says the token, says where its `main` is, and then mostly waits.

The token is there because of a simple question: what else on this machine could connect to that port? Whoever does can tell the game to load a library, which is another way of saying "run my code". Without the token, any program on the computer could. A game that's started without the variable doesn't open or contact anything.

The patches go into a folder of the build directory, which is emptied when the next game starts and holds at most 200 of them. The save that a restart uses is one file, replaced each time.

## How we tested a thing that changes itself

Some parts are easy to test. The comparison is a function from two texts to an answer, so it has a long list of small cases: a comment moved, a constant used in an array length, a derive added, a file that doesn't parse because you're in the middle of typing.

The rest needs a real game. The tool builds one with every plugin, starts it, edits its source, and waits for the game to say that it's running the new version. The class in it counts its ticks and keeps a value from the start, so that a patch that quietly made a new object would show. Then it does the unpleasant ones: a function of the standard library the game had never used, an engine function it had never called, an edit in a second file, and an edit with a syntax error in it, followed by the repair.

The syntax error is the most common edit there is. You save in the middle of a thought all day long. What should happen is nothing, and that took as much care as the patching.

## What a patch can't reach

The old code is never unloaded. That's what makes it safe, and it's also the limit. Anything the game stored that points to code keeps pointing to the old code: a closure in a field, a `Box<dyn Trait>` you made earlier, a thread that's running a loop. A new body is reached the next time the engine calls the class. A thread you started in `begin_play` won't notice.

An optimising compiler can also merge two functions that happen to be the same. Edit one, and there's a single old address that needs two new ones. We notice and restart.

Each patch stays in memory and costs its size, a little over 100 KB in the runs above. After 200 of them the game is started again.

## What is not done

- We haven't tried the switch in the editor itself yet. All of the numbers come from a small command-line tool that uses the same code and the same generated game. It's off by default.
- The games we measured have one small class each. A game with a lot of code of its own will take longer per edit, and we haven't measured how much.
- On Windows we have four edits on an idle machine, and we want 50. On a PC with an ordinary Intel or AMD processor we only have the numbers from the overloaded one.
- macOS isn't supported. Its loader refuses our stand-in file.
- Play in the editor works in another way and doesn't have this yet. Neither do phones, headsets, or a game running as several copies for multiplayer.
- A shipping build contains none of it, and that's meant to stay so.
- The engine itself is a different and much harder case. It has [a post of its own](/2026-12-24-editing-the-running-editor).
