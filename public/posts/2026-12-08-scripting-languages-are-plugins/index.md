---
title: "Scripting Languages Are Plugins"
date: "2026-12-08"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "plugins", "scripting", "typescript", "blueprints", "compiler", "lsp"]
description: "Pulsar's engine does not know what TypeScript is. A language is one plugin that registers itself once, compiles classes to a shared bytecode and optionally brings a language server. This is the registration, the module format, and what it takes to add a language of your own."
thumbnail: ./assets/typescript-class.jpg
---

Most engines have a scripting language, and it is woven through them. The file browser knows its extension, the build knows its compiler, the editor knows its server, and the runtime knows its object model. Adding a second one means finding all of those places.

We said earlier that [every kind of object in Pulsar is a plugin](/2026-11-17-every-kind-is-a-plugin). Languages follow the same rule. **The engine knows no language.** Blueprints and TypeScript are both plugins, and so is Rust support in the code editor. Remove one and nothing in the engine notices.

![A TypeScript script class open in the Pulsar code editor.](./assets/typescript-class.jpg)

## 1. One registration

A language is described by one value that its plugin adds when it loads. This is TypeScript's, in full:

```rust
pub const LANGUAGE: plugin_editor_api::Language = plugin_editor_api::Language {
    origin: pulsar_plugins::origin!(),
    id: compile::LANGUAGE_ID,
    display_name: "TypeScript",
    file_extensions: &["ts", "mts", "cts"],
    language_ids: &[],
    highlight_id: "typescript",
    class_markers: &[CLASS_FILE],
    config_files: &["tsconfig.json"],
    compiler: Some(script_language),
    server: Some(&SPEC),
};
```

The two fields at the bottom are both optional, and that is what lets one shape cover quite different things. TypeScript has a compiler and a server. Rust has `compiler: None`: it gets a language server and highlighting, and scripts are not written in it.

`class_markers` replaces a surprising amount of special-case code. A directory holding `class.ts` is a TypeScript class; one holding `graph_save.json` is a Blueprint class. The file browser, the viewport's placement check and the packager all ask the registry, so none of them needs to name a language.

![The Extensions window showing the TypeScript plugin and what it registers: a language and its settings.](./assets/language-plugins.jpg)

## 2. Everyone compiles to the same thing

A language's job is to turn a class into a **module**: bytecode for the engine's script VM. From there the engine loads, links, runs and hot-reloads it without knowing where it came from. A Blueprint graph and a TypeScript file that describe the same behaviour end up as the same kind of object, in the same store.

Here is a whole TypeScript class:

```typescript
export default class Door extends ScriptClass {
    isOpen: boolean = false;
    openings: int = 0;
    openSeconds: number = 2.0;

    async open(): Promise<void> {
        if (this.isOpen) {
            return;
        }
        this.isOpen = true;
        this.openings += 1;
        await wait(this.openSeconds);
        this.close();
    }

    close(): void {
        this.isOpen = false;
    }
}
```

It looks like TypeScript, and a TypeScript editor is happy with it, but no JavaScript runtime is involved. Fields become the class's variables, methods become VM functions, and `await wait(...)` becomes a single `Wait` instruction that suspends the call in game time with its registers intact.

![The same engine, authored visually: a Blueprint class graph.](./assets/blueprint-graph.jpg)

## 3. What the VM will not do

The module format is deliberately small: functions over typed registers with explicit jumps, per-instance variables, events and subscriptions. It has `bool`, a 64-bit `int`, a 64-bit float, strings, entities, component references, engine value types, lists, maps and tuples.

It has **no closures, no user-defined structs, no function references, no exceptions and no dynamic dispatch**. So the TypeScript front end is a subset, and it is strict about it. Imports, generics, object literals, `switch` and `try` are errors with a message, not things silently ignored.

That choice creates a real wrinkle. The TypeScript language server accepts all of TypeScript, and the engine's compiler accepts only part of it. A file can be perfectly valid to one and wrong to the other. We do not try to merge the two opinions. Both are shown side by side, each labelled with where it came from, and the compiler's check runs on your unsaved text as you type.

![A file the TypeScript language server accepts, with three errors from the engine's compiler: a closure, a switch and an int mixed with a float.](./assets/diagnostics.jpg)

The autocomplete cannot drift from the compiler, because both come from the same place: the plugin generates `pulsar.d.ts` from the native registry that the compiler checks calls against.

## 4. Renaming a field without losing your data

Hot reload has an awkward case. If you rename `health` to `hitPoints` while the game runs, is that one field with a new name, or one deleted and one added?

Each variable carries a stable id, and state carries across a reload by that id. TypeScript source has nowhere natural to keep one, so the plugin keeps them in a small `class.schema.json` next to the class, which you commit. A `@renamedFrom` annotation and a `migrate` method handle the cases ids alone cannot.

## 5. One language per class

Nothing stops someone putting both `class.ts` and `graph_save.json` in one folder. Rather than have each language check for the others, the host owns this rule: two markers is a reported problem, and so is a compiled module written by a different language than the folder now claims. A build with either one fails.

When a class fails to compile, its old module is deleted. Running yesterday's behaviour while the editor shows an error is a very confusing afternoon.

## 6. Language servers

A plugin describes its server as data and a few function pointers: how to find the executable, how to pick the project root, what to send at startup. It never owns a process. The engine does the transport, restarts, document sync and status, so every language gets those for free.

- A server that is missing is a visible status saying what to do, never a silent nothing.
- A managed install happens only if you approve it, with pinned versions and digests checked before anything is unpacked.
- Each language gets the same settings group, derived automatically.
- A language can offer more than one server. The Rust plugin has an experimental alternative to its default that you pick from a dropdown.

## 7. Adding your own

Emitting bytecode by hand is where most language projects bog down, so the VM crate includes a `ModuleBuilder` that handles registers, labels, loops, scopes and debug locations, and returns a verified module or an error. This is a complete `max(a, b)`:

```rust
let mut module = ModuleBuilder::new("Toy", &natives);
let max = module.declare_function("max", vec![Type::Int, Type::Int], Type::Int, true)?;

let mut f = module.begin_function(max);
let (a, b) = (f.param_reg(0), f.param_reg(1));
let less = f.binary(BinOp::Lt, a, b)?.expect("an int comparison");
let (then, otherwise, end) = (f.new_label(), f.new_label(), f.new_label());
let result = f.new_reg(Type::Int)?;
f.branch(less, then, otherwise);
f.bind(then);
f.mov(result, b);
f.jump(end);
f.bind(otherwise);
f.mov(result, a);
f.bind(end);
f.ret(Some(result));
module.finish_function(max, f)?;

let module: Module = module.finish()?;
```

One of the VM's tests uses exactly this to compile a tiny s-expression language and run it. A real language plugin is then a parser, a type checker, calls into the builder, and one `Language` constant.

## 8. Keeping the engine ignorant

It would be easy for a `.ts` check to sneak into the file browser one day. A gate in our build fails if core or editor code mentions a language by name, with an allow list that may only shrink. It is a blunt tool, and it works.
