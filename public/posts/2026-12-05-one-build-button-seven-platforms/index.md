---
title: "One Build Button, Seven Platforms: How Pulsar Hands a Game to Its Platform Plugins"
date: "2026-12-05"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "plugins", "android", "build-systems", "cargo", "packaging", "game-engine", "tooling"]
description: "Pulsar's editor knows no platform's tools. Every target is a plugin that checks its own requirements, writes the program Cargo builds, packages the result, finds devices, installs, launches, measures and streams the log back. This is the whole system: what it gives a developer, how each part works, how an Android package is made, how to add a platform of your own, and everything putting a real game on a real phone broke."
thumbnail: ./assets/thumb.png
---

An engine that ships games to more than one platform has to know a great many things that have nothing to do with games. Where the Android NDK keeps its compilers. How a macOS application is laid out on disk. Which libraries a Windows program needs beside it to start on a computer that has never had Visual Studio. How to ask a phone whether the process it started a minute ago is still alive, and if not, why. The easy way to build this is to put each of those facts into the build code as it comes up, until the build code is a long chain of questions about which platform it is looking at.

We did not want that in Pulsar. The editor's core has been moving steadily toward [knowing nothing about specific things](/2026-11-17-every-kind-is-a-plugin): it has no notion of a mesh or a light, and a gate in CI fails the build if a core crate starts naming one. Platforms follow the same rule. The code that runs a build knows no package format, no device tool and no platform name. Each target is a plugin, and the plugin does the whole job.

![The Build Configurations window in the Pulsar editor: the platforms the installed platform plugins provide, and under them the check of what this machine needs to build the selected ones.](./assets/platform_menu.png)

Seven platform plugins ship with the engine: Windows, Linux, macOS, iOS, Android, Meta Quest and Web. They are not equally finished, and a table near the end says exactly how far each has got. This post is the full account of the system they plug into. The first part is what it gives you as someone making a game. The middle is how each stage works and why it is shaped that way. The last part is what happened when it met real hardware, which was humbling and instructive in equal measure.

## 1. What You Get

It is worth starting from the chair of the person using it, because the architecture only matters for what it makes possible there.

You open a project and press one button. The editor regenerates its glue code, cooks and encrypts your content, builds your game for each platform you have ticked, turns each build into something that platform can install, puts it on the device you chose, starts it, and then shows you everything the game and the device around it say, in the same window that showed you the compiler's output, with live charts of how much processor and memory the running game is using. When you press Stop, it stops, whether it is a window on your desk or an app on a phone across the room.

Along the way, you are told what is missing before you have waited for anything. You never edit your project to add a platform: there is no `main` to keep per target, no Android folder, no Xcode project that drifts out of date. Signing, icons, orientations, package identifiers and console windows are project settings with a page of their own for each platform. Builds are saved recipes that you can name, search and share through version control. The same pipeline is available from a command line, and to an AI assistant through the editor's local tool server. And if the platform you care about is not in the list, you can write it yourself as a plugin, without touching the editor.

Everything below is how that works.

## 2. Build Configurations

The unit of a build in Pulsar is a configuration: a named, saved recipe that says which profile to compile with, which platforms to compile for, which steps to go through, which Cargo features to enable and what extra arguments to pass. A project keeps as many as it likes in a file under its `.pulsar` folder, so a team shares them through version control, and one of them is the one the toolbar's button runs.

A new project starts with eight:

| Configuration | What it is for |
|---|---|
| Build | An optimised build |
| Build & Run | Build, then launch the game |
| Check | Type-check only, no binaries |
| Debug Build | A fast, unoptimised build |
| Debug Run | A fast build, then launch |
| Clean Build | Start from scratch |
| Update, Build & Run | Refresh dependencies first, then build and launch |
| Shipping | A clean, fully optimised build for distribution |

Beside them sits Play in Editor, which is not a build at all and is what a new project has selected, because most of the time you want to see your change in the viewport and not on a device.

There are three profiles. Debug compiles quickly with assertions on. Release is optimised. Shipping is release with link-time optimisation across the whole program, a single code generation unit and symbols stripped, which is slow to build and what you want to hand to other people.

The steps are switches: regenerate the engine's project files, update dependencies, clean, check, pack content, build and run. The configurator window shows them with a live preview of the exact commands they will turn into. This is not an illustration of what will happen. The part of the code that turns a configuration into a plan is pure, with no processes and no user interface in it, and the preview and the runner both use it, so what you read is what runs.

The platform list is long and honest. It holds 48 buildable Rust targets, from the obvious desktop and mobile ones through Linux on ARM, RISC-V, MIPS and PowerPC, the BSDs, illumos, Redox and Fuchsia, and then five consoles that are listed and cannot be built, because their SDKs are under non-disclosure agreements. The list is grouped by family, collapsible and searchable. Ticking nothing means "this machine". Ticking several builds each in turn, so one press can produce a Windows folder and an Android package from the same sources.

Anything you type in the extra arguments goes to Cargo, and anything after a `--` goes to your game when it starts. The configurator is a window with a searchable list on the left and the selected configuration on the right, with no Save button: edits apply as you make them and are written a moment after the last one.

## 3. The Contract

All of that machinery is generic. What makes it specific is the platform plugin, and a platform plugin makes one registration, called `PlatformSupport`. It is a plain structure of identifiers and function pointers:

```rust
pub struct PlatformSupport {
    pub origin: &'static str,
    pub id: &'static str,
    pub label: &'static str,
    pub handles: fn(TargetPlatform) -> bool,
    pub requirements: fn(&TargetContext<'_>) -> Vec<Requirement>,
    pub build_settings: fn(&TargetContext<'_>) -> Result<BuildSettings, String>,
    pub prepare: Option<fn(&TargetContext<'_>) -> Result<Preparation, String>>,
    pub devices: Option<fn() -> DeviceScan>,
    pub package: Option<fn(PackageRequest) -> Packaging>,
    pub ship: Option<fn(Shipment) -> Shipping>,
}
```

Read from top to bottom, it is the life of a build. The plugin says which targets are its own. Before anything is compiled it checks what building for them needs. It tells Cargo which compilers, linkers and environment variables to use. It makes whatever Cargo is going to build. It looks for devices. When Cargo has finished, it turns the result into something a device can install, and then it puts that on a device, starts it and reports back.

The editor calls these in order and passes data between them without interpreting it. The request handed to `package` describes the finished build: the platform, the project, the profile and the exact Cargo arguments, the manifest that was built, where Cargo put the binaries, a description of the game package as Cargo sees it, the packed content if this build packed it, and a folder for the output. What comes back is a path, which the editor hands to `ship` along with the device and a description of how the game should be started. Whether that path is a signed APK, a folder or an application bundle is none of the editor's business, and a new format means writing a plugin and changing nothing else.

The outcome of shipping is one of three things: installed, running, or installed but not launchable from here, with the reason. Optional steps are optional. A platform with no `package` ships whatever Cargo left behind, and a target that no plugin claims at all, such as one of the BSDs, builds with plain Cargo and is simply not checked.

Where two platforms genuinely share work, they share it in a library inside a plugin and not in the core. Android and Meta Quest are both Android packages and use one `api` crate. macOS and iOS share another for Xcode checks and application bundles. Desktop folder packaging is in the shared platform crate because Windows and Linux differ mostly in how files are named, so each one says how it names programs and libraries and the shared code does the gathering.

Each platform plugin is a repository of its own, with a descriptor, an icon and a root crate that is the single place it registers what it contributes: its `PlatformSupport`, its icon and any project settings pages. A project can disable a platform plugin, in which case its targets are not checked and its devices are not looked for. And these plugins are marked as editor-only: they are build tooling, and a shipped game never links them.

## 4. Requirements Before the First Compile

Cross-compiling a Rust engine takes long enough that finding out about a missing tool at the end is a real cost. So before the first step of a build, every platform the plan compiles for is asked for its requirements, and anything missing stops the build there. The configurator shows the same checks under the platforms you have ticked, so you can fix your machine before you ever press the button.

A requirement has three states. It can be met, and says what was found and where. It can be missing, in which case it carries both the problem and a remedy: a command to run or a thing to install. Or it can be unknown, when something could not be determined, and an unknown never blocks a build. That third state matters more than it sounds. A check that cannot run should not become a lie in either direction.

For Android the list is the Rust target, the SDK, an NDK with a compiler for the target at API level 26, `cargo-apk` and a Java development kit. The plugin looks for the SDK where the environment points and then where Android Studio puts it on each operating system, and it will use the Java that ships inside Android Studio if there is none on the path. Windows wants Visual Studio's C++ tools and the Windows SDK for MSVC targets, or MinGW for GNU ones. Linux wants a compiler and linker, and off Linux reports a cross linker without insisting on it. Apple targets want a Mac, Xcode and the Rust target. The web reports a missing web runtime, every time, on purpose.

One subtlety is that the Rust target is asked of the toolchain the *project* builds with. A project with its own toolchain file may use a different Rust from the engine's, and the check follows the project.

The engine downloads nothing, installs nothing and accepts no licence on anyone's behalf. It tells you what is missing and how to get it, and the decision stays yours.

## 5. A Project With No main

Here is the decision that shaped the rest. A Pulsar project holds a game, and it holds no program.

The reason is that what an entry point looks like depends on who is going to load the binary. On a desktop it is an executable with a `main`. On Android there is no executable at all: the system starts a Java activity, which loads a shared library and calls into it. Our first attempt at Android added a few Android-specific lines to the project's own library, and it was clearly going to be the first of many such additions, one per platform, in every user's project, kept correct by hand. We threw it away.

So the platform makes the program. Before every check or build, its `prepare` function generates a package in the target directory, in a folder per platform. That package takes the project's dependencies, patches, profiles, features and lockfile, with relative paths made absolute and development dependencies and the project's own targets left out, and adds one small source file, `pmain.rs`. That file compiles in the modules the engine generates and carries the content key. For Windows, Linux, macOS, iOS and the web it produces a program. For Android and Quest it produces a C-compatible dynamic library with an `android_main`. Cargo is pointed at the generated manifest and at the project's usual target directory, and the project's own files are not touched.

By default the entry file is hidden in the build folder and written afresh every time. A project setting writes it into the project instead, under `platforms/<platform>/`, for the cases where someone needs to change how their game starts: an initialisation call a platform SDK demands, a custom crash handler, a different startup order. The file carries a generated marker, and deleting the marker makes the file yours, after which no build overwrites it. You get the convenience of never thinking about entry points and the freedom to take one over the day you need to, per platform, without affecting the others.

The same step has one more job that is easy to miss. SceneDB and the profiler are used through shared interfaces whose implementations are loaded while the game runs. Nothing links against those implementation libraries, so Cargo has no reason to build them. `prepare` adds them to the generated manifest, from wherever each interface comes from and with the same features, names them on the command line beside the game, and every package carries them. The exporter and the command line tool go through the same function, so there is one way to make a game and not three.

A related fix lives in the regeneration step. A game has its own lockfile, which can drift from the engine's. The first Windows build after one of our graphics library forks moved failed deep inside the renderer, because the game had resolved a newer commit of a branch than the engine was built against. The generated manifest now carries the exact commit the engine's lockfile pins for every dependency named by branch, and an existing game lockfile is moved to the engine's commits when it is regenerated. Nothing is upgraded behind your back.

## 6. Packing Content

Packing is where the project stops being a folder of source files and becomes a game.

Every script class is compiled with whichever language plugin owns it. Every compiled module is verified and linked against the engine's native functions and the project's declared events, so a script that calls something that does not exist fails the build, not the player's session. Levels and classes are cooked: class references resolved, editor-only data dropped, asset paths made relative to the content. Plugin folders are snapshotted, so a game carries the default classes and input mappings its plugins provide. And the whole set is written as a pak set into a `Content` folder where the game binary will appear, so that running the program Cargo produced finds its content beside it.

A pak set is a table of contents and a series of containers of bounded size. Each file is cut into blocks, each block is compressed with zstd, or stored raw if that is not smaller, and encrypted with ChaCha20 under a per-project key, and any block can be decoded on its own, so reading one asset touches only that asset's blocks. No file name appears anywhere in plain text. We say clearly in the code what this is worth: the game has to hold the key to read its own content, so it keeps your assets from being browsed, copied out or edited in place, and it is not a secret from a determined person.

Updating a pak set reuses what it can. A file whose bytes did not change keeps its blocks where they are; changed and new files go into new containers numbered after the existing ones; the table of contents is replaced atomically, and only then are containers nothing points at deleted. When too much of the set has become dead weight, it is written again from scratch. An interrupted build leaves a working set behind. The practical result shows up on a device: after a small change, the editor sends the phone the few containers that are new and not several gigabytes.

Packing also has to know the difference between the editor and a game, which we learned the direct way. The first packaged build on the phone rejected every render pipeline it was given, because one node in the pipeline graphs, the overlay that draws editor panels in a VR headset, is only ever registered by the editor. Removing it by hand from the graphs would have fixed one symptom. Instead, render graph nodes can now be declared editor-only: the VR overlay, the selection outline, the editor grid and the checkerboard drawn in portal openings. The editor's graphs keep them. Every graph the packager ships has them removed, with the chain joined up across each gap and anything that read from them rewired. A plugin author who adds a debugging overlay marks it with one call and it never reaches a player.

## 7. The Entry to a Run: Devices

Beside the Build button sits the target device control. It reads "This device" until you open it, at which point each platform plugin goes looking for its own devices and the answers join the list as they arrive. The Android plugin asks `adb` for phones and emulators, and the architectures each one supports. The Quest plugin picks the headsets out of the same list, and a device reported by both is shown once, as the headset. On a Mac, Xcode's tools list iPhones, iPads and booted simulators. On other systems an Apple device on a cable is still listed, greyed out, so you can see that it was seen and why it cannot be chosen.

That is a theme: devices are never silently missing. A phone that has not yet authorised this computer shows as unauthorised. One that has stopped answering shows as offline. A device the selected configuration does not target is greyed with the platform you would need to tick. Your choice is remembered when you unplug, and selected again when the device comes back or a configuration targets it again.

If a configuration cannot run on this machine, say an Android-only one on Windows, and exactly one connected device can take it, the run goes there without asking. If several can, you are asked which. And if you have chosen a device, a successful build is followed by shipping to it, which is part of the build: the build is not reported as successful until the device has the game and, for a run, has started it.

## 8. The Build Dashboard

Every build opens a dashboard, and it follows whatever build is current.

The output pane is the build's own log, in the same table, with the same level filters and search, as the engine's log. It is not a terminal scrolling past: it is queryable while it runs, and multi-line compiler errors stay as readable rows. A processes pane lists the running Cargo command and everything it started, each compiler process by crate, build scripts and linkers, busiest first, which is how you find out that the thing taking four minutes is one dependency's build script. A resources pane charts the build's processor and memory use and the machine's over time.

Then the game starts, and the dashboard changes under you. A line announces which device the game is running on, the game's output follows the compiler's in the same log, and the charts switch from the build's resource use to the game's: its memory, resident and swapped, its processor use, and the device's. On a desktop these are sampled from the processes the editor started. On Android they are read from the device's `/proc` once a second. Where a platform cannot measure something, the chart says so instead of drawing a flat zero.

Stopping is real. Cargo runs compilers, build scripts and linkers as children of its own, and killing only Cargo leaves them compiling. Cancel kills the whole tree. For a running game, stopping means dropping the handle the platform gave back, and each platform arranges that dropping it ends the game: a process killed, an app force-stopped on the phone.

## 9. Failures You Can Act On

A build that fails shows a dialog with one card per compiler error, and you can read them without scrolling through a thousand lines of successful compilation. It also becomes a finding in the editor's Problems panel, under the Build source, where it stays until the next build replaces it. A game that fails to start, or crashes, is a finding under the Game source, and the end of its error output is saved as a crash report in the project. The Tail that holds that output is bounded, so a game that logs without end cannot grow the editor's memory while the editor watches it. There is also audio feedback when a build ends, which sounds trivial until you have tabbed away during a long one.

## 10. Running on This Machine

Desktop platforms share one way of running a game: the packaged program is started with its libraries' folders on the library path, its output piped into the log, with backtraces turned on.

It can also start several copies. The number of copies comes from the play settings, which is how you test a multiplayer game: one button builds once and opens a listen server and its clients. Shader compilation would make that miserable, since every copy would compile every pipeline at once, so all copies share one driver pipeline cache. The first compiles and saves it, and the others wait for a signal that it is ready, up to a minute and a half, and then load it. Only the first copy registers with the profiler, because each registered process needs a ring buffer and a thread of its own.

## 11. Packages for the Desktop

On Windows and Linux the package is a folder that runs by itself: the program, every shared library it depends on, found by following the dependency names from the program through the build output and the Rust toolchain, the implementation libraries, and the content, hard-linked where the disk allows so that packaging does not copy gigabytes.

On Windows, the MSVC package also carries the redistributable C++ runtime, so the folder starts on a machine that has never seen Visual Studio. A project setting decides whether release builds open a console window, which by default they do not, and the generated entry file carries that choice. Another setting names a certificate by thumbprint and a timestamp server, and `signtool` signs the package's own files with them. Linux builds are linked to search their own folder for libraries, with the extra linker flags the engine's shared libraries need.

## 12. Apple Packages

macOS and iOS produce application bundles with an `Info.plist`, the libraries found relative to the program, and the content. A macOS app keeps program and libraries in one place and content in the resources folder, and the entry file points the game at it. With nothing configured, it is signed for the machine that built it, which is all you need while developing. Give the project a signing identity and it turns on the hardened runtime with a secure timestamp, applies your entitlements if you have any, and with a notarisation profile it submits the app to Apple, waits, and staples the result, so the build you hand out opens without warnings.

iOS needs a bundle identifier, and for a physical device an identity and a provisioning profile. Installing and launching go through `simctl` for a simulator and `devicectl` for a device, both of which stay attached and print what the app writes until it ends, so the log arrives in the dashboard the same way.

Neither of these has yet been run on a Mac. They are written, and that is all we claim.

## 13. Making an Android Package

The Android plugin builds its packages with [`cargo-apk`](https://github.com/rust-mobile/cargo-apk), which wraps a Rust library in a `NativeActivity` application. It reads everything it is told from a metadata table in the manifest, so the plugin adds that to the manifest `prepare` generated, never to the project's. Whatever a project's own metadata already says is kept, except where a setting says otherwise.

`cargo-apk` runs Cargo itself, which sets a trap. If its compiler settings differ from those of the build that has just finished, even slightly, Cargo treats it as a different build and compiles the entire engine a second time. The plugin therefore gives its own build step exactly the compilers, compiler flags and target directory that `cargo-apk` will use, including a folder `cargo-apk` adds to the link search path, so the second run finds everything already done.

Linking a Rust engine for Android found three more things to solve: the windowing library needs its native activity backend selected, SQLite symbols have to be exported by the profiling library as on Linux, and one mesh processing library needs LLVM's C++ runtime, because the NDK's `libstdc++` is an empty stub.

`cargo-apk` also does not know about Rust's own toolchain. The engine's libraries stay shared on Android, including the Rust standard library, and `cargo-apk` only searches Cargo's output and the NDK, warning about anything it cannot find and carrying on. A warning there becomes a game that dies the instant it starts. The plugin hands the standard library over explicitly, then opens the finished package and checks that every library the game needs and every content file is actually inside. A broken package is a failed build.

### Where content goes

An APK is a zip file without the 64-bit extension, so it cannot hold more than about four gigabytes, and our test project is far larger than that. Where content goes is a project setting with three values. Automatic, the default, puts content inside the package when it fits under a limit, two gigabytes unless you change it, and beside it otherwise. You can force either.

Inside the package, content travels with an index, and the game unpacks it into its own storage the first time it starts, on a thread of its own while the application is already answering Android, because unpacking can take minutes and Android's interface thread will not wait politely. Beside the package, the editor installs the APK and then copies the content into the app's external files folder, sending only what changed. Android has a trap here too: a folder created through the debugging shell is closed to the app that is supposed to read it, and the game reports, truthfully, that there is no content. Opening up the permissions after the copy fixes it.

### Settings

The Android page in Project Settings covers content location and the size limit, the package identifier, the app's name, the orientation, which is landscape, portrait or following the device, the target SDK level, and an icon, given as a PNG in the project. Debug and release builds are signed with the standard Android debug key, created if it does not exist. A release keystore is picked up from the environment, and a Shipping build refuses to proceed without one, so you cannot accidentally ship something signed with a key every Android developer in the world has.

### Living on a phone

A game on Android is not in charge of its own lifetime. When you leave it, the system takes its window away. Pulsar drops its surface and stops simulating, and when you return it makes a new surface on the same device and does not count the time away as game time, so nothing jumps. The same applies on iOS.

## 14. Launching, and Listening

Starting a game is the plugin's work wherever the game runs. The editor asks for a launch with arguments, environment variables, a number of copies and somewhere to send output and measurements. The plugin answers with a running game, which is a future that passes lines along until the game ends. Dropping it stops the game, and that is all the Stop button does.

On Android "output" means a good deal more than what the game prints. A game on a phone can fail for reasons the game never hears about, so the plugin follows the device's whole log from just before installation and keeps every line written under the app's user, which includes the game's own lines, Android's, the graphics driver's and any native library's, plus every line from anyone else that names the app, its user or its process: the installation, the window, the death and the system's explanation of it. A native crash's report, which a separate system process writes, is captured too.

The game itself announces how it ends, and what it says is understood on both sides. When a process vanishes without saying goodbye, the plugin notices, asks Android for the recorded exit reason, and tells you in words: that the device ran out of memory and ended the game, which was holding so many gigabytes, or that it exited with a status, or that you closed it yourself, which is not a failure.

That last distinction is the difference between a log you trust and one you learn to ignore.

## 15. Without the Editor

Everything the Build button does can be done from a command line. The `pulsar package` command takes a project, an output folder, a profile and a target, and runs the same sequence: compile every language's scripts headlessly and load every compiled module into a runtime with the engine's natives and the project's capability list, so that any error stops packaging; cook classes, levels and assets; and build the game through the same platform `prepare` the editor uses, which makes it the natural entry point for a build server. There is a command for just compiling scripts, too, which is a quick check for a continuous integration job.

## 16. With an Assistant

The editor hosts a Model Context Protocol server, off by default and bound to the local machine with a fresh token each time it starts. Among its tools are the build ones: list the configurations, select one, start a build with or without running it, stop it, read its status including the current step, percentage and failures, and page through the build's or the game's output with a cursor. Starting a build through it does exactly what the button does, window and notifications included, because it goes through the same function.

We used this constantly while bringing up Android. An assistant could watch a build, read the phone's log as it arrived, and point at the failing line without anyone copying text between windows. It was how we traced both the graphics driver bug and one of our own bugs described below.

## 17. Writing a Platform

The most important thing this design gives you is that the list of platforms is not closed to you.

A platform plugin is an ordinary Pulsar plugin: a descriptor, a root crate and one registration. You say which targets you handle. You return requirements, each with a remedy written for your users. You return the environment Cargo needs. If your platform wants a different kind of binary, you write its entry file through the same helper the shipped plugins use, which is little more than a name, a kind, the attributes you want and the function that writes `main`. If it has devices, you list them. If it has a package format, you produce it. If it can start things remotely, you return a running game and push lines into the output you were given, and the dashboard, the Problems panel, the stop button and the assistant tools all work with your platform without knowing it exists.

That covers a studio with a build lab that wants a device list made of its test racks, or a custom Linux handheld with its own packaging, which can take the place of the shipped Linux plugin in the projects that need it. The plugin can live in a private repository, and the editor needs no fork for any of this.

One limit is worth stating plainly. The list of target platforms itself is still a fixed table in the core, and a plugin cannot add a new entry to it. Consoles in particular are listed in that table without a target Cargo can build, so supporting one takes more than a plugin today. Opening up the table is the next step for this part of the design.

## 18. What a Real Phone Broke

Everything above was written, type-checked and tested on a desktop before it met a Galaxy S25. The phone then found a series of problems that no desktop test could have.

The first was a loop. When setup failed, the game ended its process, and Android, seeing an app disappear from the foreground, started it again, which failed again, for as long as you cared to watch. The game now returns from its entry function instead, and is not set up at all until its content is ready.

The second was a black screen followed by the system killing the game for memory. The cause was a missing method. The component that serves files out of pak archives had not implemented opening a file as a stream, so it inherited a default that read the whole file first, and the files it was being asked to open were the pak containers themselves, more than six gigabytes of them. This one affected every packaged game on every platform, and it took the smallest device to make it visible.

The third was the pipeline rejection described earlier, from a node only the editor registers.

The fourth was storage. Some loaders can only open real files, so the game unpacks its assets from the paks into a cache before starting. Each new build has new content and therefore a new cache folder, and for content copied beside the package nothing ever removed the old ones. After a day of rebuilding, one test game was holding about 42 gigabytes on a phone, on a device that had very little to spare. The game now deletes what earlier content unpacked before unpacking its own. That fixes the growth and not the underlying design: content still takes its space more than once, and everything packed is unpacked whether or not the starting level uses it. Reading assets straight from the paks is the proper answer and is still ahead of us.

The fifth was the most misleading. Runs began ending with "The connection to the device was lost", with the cable firmly in place and the phone answering every other question. The log reader read the device's log as lines of text, and Android's log is not guaranteed to be text. A line from an unrelated application, containing bytes that were not valid UTF-8, produced a read error, which the reader treated as the connection closing, and since ending the watch force-stops the app, the editor then killed a perfectly healthy game in the middle of loading. The phone's own log showed the pattern with unfair clarity: each time, a bad line arrived, and a fraction of a second later came our own command to stop the game. The reader now splits the log as bytes and replaces what it cannot decode. It is a small fix to a good lesson, which is that anything reading another system's output should assume it will eventually contain something unreasonable.

The sixth was a shader compiler in the phone's graphics driver that fails on certain perfectly valid shaders. It was interesting enough to get [its own post](/2026-12-05-the-shader-that-would-not-link).

It is also worth saying what the system did right during all of this. Every one of those failures arrived in the dashboard with the phone's own account of it beside the game's. The memory kill was reported as a memory kill. The driver's complaint was right there in the log, from the driver. We were slowed down by not understanding things, and rarely by not being able to see them.

## 19. Where Each Platform Stands

Writing code for a platform is not the same as supporting it, and we hold the line there. A platform is done when a build of a real project has started on it from the editor and its log has arrived. This is where each stands:

| Platform | What exists | What has been run on it | Largest gap |
|---|---|---|---|
| Android | Requirements, entry, APK, settings, devices, install, launch, logs, exit reasons, measurements | Built, installed, launched and logged from the editor on a Galaxy S25 | Memory and storage use, touch input |
| Windows | Requirements, entry, package folder, runtime, console and signing settings, launch, logs | A package folder was built from the editor, before the runtime and signing work | Verification on a clean machine |
| Linux | Requirements, entry, link settings, package folder, launch, logs | Nothing yet | A Linux machine |
| macOS | Requirements, entry, app bundle, signing, notarisation, launch, logs | Nothing yet | A Mac |
| iOS | Requirements, entry, app bundle, signing settings, devices, install, launch, console | Nothing yet | A Mac, a device, touch input |
| Meta Quest | The Android package under Quest's name, headset detection | Nothing yet | A VR runtime for games |
| Web | A clear refusal | Not applicable | The engine does not run in a browser |

A Meta Quest build is currently the flat Android application. It is not yet a VR application, since games have no OpenXR path of their own: the headset runtime lives with the editor. The Web plugin exists to say no clearly, because the engine today loads shared libraries, reads from a disk, links native code and runs threads of its own, and a browser offers none of that to a WebAssembly module. Making it work means static linking, content over the network and a different threading model, and that is a project of its own.

## 20. What Comes Next

The order is set by what real use has shown. First, the phone's memory and storage: reading assets out of the paks without unpacking them, and packing only what the levels you ship actually reference. Then leaving and returning to a game under real conditions, touch input, and audio that pauses in the background. Release readiness for stores, with app bundles as well as APKs. Then the desktop packages on clean machines, then Linux and the Apple platforms on real hardware, and then the two long ones, a real VR path for headsets and, if it is wanted, the web.

## 21. What the Shape Buys

The value of the arrangement showed up while things were broken. Every Android problem in the list above was fixed in the Android plugin or in the code a packaged game runs, and none needed a new branch in the editor. The platform that packages a game differently, signs it differently or reports its death differently does so entirely in its own repository, and the editor's build code reads the same as it did when there was one target.

For a developer using the engine, that turns into something simple to say. You write your game once, with no platform code in it. You pick where it should go. The part of the engine that knows that place does the rest, tells you what it needs, shows you what happens, and when it cannot do something, says so. Where it does not yet reach, you can extend it yourself. One of these platforms has now been tested hard enough to show that the shape is right, and the others have a place waiting for their knowledge to live.
