---
title: "Every graphics program closed before it started"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "windows", "arm64", "linker", "dependencies", "debugging", "pulsar"]
description: "On a Windows laptop with an ARM processor, our graphics programs ended with 0xC0000142 and not one line of output. A shared memory crate from years ago asked for a system library that ordinary programs are not allowed to load. Only a debugging helper used it."
thumbnail: ./assets/thumb.jpg
---

We wanted to know how our lights run on a Windows laptop with an ARM64 processor and an RTX Spark. The engine compiled, which on a new architecture is already a small party. We started the light benchmark.

It ended. No window, no log and no panic message. The exit code was `0xC0000142`.

That number is `STATUS_DLL_INIT_FAILED`. Windows had tried to bring in the libraries the program needs, one of them had said no, and the process was taken down before `main`. None of our code had run, which is why none of our code had anything to say about it. And it wasn't only the benchmark. Everything that opened a renderer did the same.

## Reading the guest list

If a program dies while its libraries load, the question is which ones it asks for. `dumpbin /dependents` prints the list. It's long and boring, `kernel32.dll`, `user32.dll`, the C runtime, and in the middle was a name we had never seen: `vertdll.dll`.

`vertdll.dll` is a real part of Windows. It's the system library for enclaves, the walled-off pieces of a process that hold secrets the rest of the process may not see. Inside an enclave you can't use the normal system library, so you get this one. Outside an enclave, it won't load. A normal program that lists it can never start.

We don't have any enclaves.

Three functions were being asked from it: `WaitOnAddress`, `WakeByAddressSingle` and `WakeByAddressAll`. These are ordinary functions for putting a thread to sleep until a value changes. Every normal Windows program gets them from a normal library.

## An import library with one wrong line

When a Rust program calls a Windows function, the linker has to know which DLL has it. It reads that from an import library, a `.lib` file that says "this name lives there". The `windows` crate brings its own import libraries, one for each architecture, so that you don't need Microsoft's SDK.

We had `windows` 0.62 in the engine. That one is right. We also had 0.34.

In the ARM64 import library of `windows` 0.34, those three functions are listed under `vertdll.dll`. The x64 one from the same version is fine, which is why no other machine of ours had ever noticed. We read the `.lib` files of versions 0.42, 0.48, 0.52 and 0.53, and all of them name the right library. It was a mistake that had been fixed years ago, in a version we should have left years ago.

![The benchmark links the engine backend, which links the debugging helper, which links shared_memory, which links windows 0.34, which asks for vertdll.dll](./assets/chain.svg)

`cargo tree -i windows@0.34.0` prints who wants a package, from the inside out. The answer was a crate called `shared_memory`, and the only one who wanted that was our own SceneDB inspector agent. It's a small helper that lets a debugging window in another process watch the scene database. It puts a ring buffer in shared memory, and we had, quite reasonably, picked a crate for that.

So a debugging helper that we almost never turn on was in every program with a renderer, and on one kind of machine it stopped all of them from starting.

## Taking it out

What the helper needs from a shared memory crate is small. Make a named piece of memory, open one by name, map it. On Windows that's a named section backed by the page file, and on Linux and macOS it's `shm_open`. The `windows` 0.62 and `libc` crates were already in the tree and have all the calls, so the replacement is one module in the helper itself.

It fixed something else on the way. On Windows the old crate kept its shared memory in a file, in a folder in `%TEMP%`. When the program was killed, the file stayed. Each was 48 MB. A section backed by the page file goes away with the last process that holds it.

The lock file lost 92 lines and gained 6. The five import libraries of `windows` 0.34 went, and `win-sys`, and old versions of `nix` and `rand`.

You can test most of a change like this without the machine that showed the fault. On Linux: a reader sees what the writer wrote, a name that's taken is refused, a name is free again when its owner is gone. The same tests and an exchange between two processes ran as a Windows program under Wine, on x64. And then on the laptop: 1,000 lights, exit code 0, frame 60 captured, and the picture looks right. `dumpbin` no longer mentions `vertdll.dll`, in the program or in any library of ours that it loads.

It has a sibling in [the shader that would not link](/2026-12-05-the-shader-that-would-not-link). Both times the code was fine and the thing that joins it together wasn't, and both times the error message described the last thing that happened and nothing about the first.

If your Rust program ends with `0xC0000142` on ARM64 Windows and works everywhere else, run this:

```
cargo tree --target aarch64-pc-windows-msvc -i windows@0.34.0
```

## What is not done

- The helper's own tests haven't been run on ARM64. The benchmark links the new code, and that's all we know there.
- Two real programs talking through the new shared memory have only been tried on x64, under Wine.
- An old build of the separate inspector program can't connect any more, because it looks for the file in `%TEMP%`. That program had already been removed from the repository.
- We haven't gone through our dependencies for the next old crate like this.
