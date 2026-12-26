---
title: "1,394 checks said the people were whole. They had no legs"
date: "2026-12-24"
author: ["Tuafo"]
tags: ["rust", "wgpu", "d3d12", "helio", "skinning", "indirect-draw", "wgsl", "debugging", "pulsar"]
description: "On one laptop, one person in every crowd was drawn without legs. The posed vertices on the GPU were right every time we read them back. The vertex number the shader used to find them was not, and only on DirectX 12."
thumbnail: ./assets/thumb.jpg
---

We pressed Play on a laptop and the guard had no legs. Head, trunk and arms were there. The guard walked its round about half a metre above the ground, and its shadow had no legs either.

We pressed Stop, pressed Play again, and the guard was whole.

We'd been building crowds: ready-made people you can drop in a level, thousands of them on screen, seen by every player on a server. We wanted to know how long a frame takes with 10,000 of them. Instead we had to look at four people made of boxes, standing on an empty floor. This post is about how we found out which step between the memory and the picture was wrong, and about a trap in DirectX 12 that you can fall into with any indirect draw.

![Four crops from the laptop. Top left: the editor before the first Play, with a legless body in the foreground. Top right: the first Play, where the body on the right is a trunk with arms and two loose limbs. Bottom row: the same after the first Play and in the second](./assets/legs_crops.jpg)

The machine was a Windows laptop on ARM64 with an NVIDIA RTX Spark chip. The project was new and empty, with the engine's own example humanoid in it, so there was no level data to blame.

## It isn't the first Play, and it isn't the people

Our first theory was that it happens only in the first Play after the editor starts. It held for one start of the editor. Then the third Play of another start did it.

Our second theory was the NPC code, since NPCs were what had changed. So we built the scene to separate the parts. A guard, which patrols. An NPC, which strolls. A body with an animation graph and no NPC. And a body with nothing but a mesh, standing with its arms out in the rest pose. Then we went through starts and Plays and wrote down who lost what.

| Start | View | Without legs | Whole |
|---|---|---|---|
| Start 1 | Play 1 | guard | NPC not clearly seen |
| Start 1 | Play 2 | nobody | guard, NPC |
| Start 2 | Play 1 | NPC | guard |
| Start 2 | Play 2 | nobody | guard, both NPCs |
| Start 2 | Play 3 | guard | both NPCs |
| Start 3 | editor, before the first Play | NPC | guard |
| Start 3 | Play 1 | body with only a mesh | guard, NPC, animated body |
| Start 3 | Plays 2, 3 and 4 | nobody | all four |

That table killed both theories. The bare mesh loses its legs too, so it isn't the NPCs or the animation. It happens in the editor's own view before anything has been played, so it isn't Play.

It also had the best clue in it, which we read past at first: **it is always exactly one body**. Never two, never half of the crowd.

There were two more oddities. The guard sometimes had an extra arm, sticking straight out as in the rest pose, beside the two arms that were moving. And in one Play there was a small shadow on the ground with nothing visible above it.

The log had nothing. No error or warning about skinning, poses, mesh loading or streaming in any of these runs.

## Reading the bodies back

When a skinned body is drawn wrong there are a handful of things that can be wrong with it. The mesh in graphics memory. The bone weights. The bone palette (the matrices of the current pose). Or the posed vertices, which our skin cache computes once per frame in a compute pass, so that every view and every shadow map can read them instead of skinning again.

Our guess was the last: one body drawn with another body's pose, or its slot overwritten. So we wrote a check. Behind an environment variable, `PULSAR_SKIN_CHECK`, every 60th frame copies the buffers of up to 16 bodies back to the CPU and compares them with what the world says they should be: vertices, indices, weights, palette, and then the posed vertices against the same skinning done on the CPU.

```rust
match (wrong.first(), wrong.last()) {
    (Some(first), Some(last)) => format!("WRONG {} in {first}..={last}", wrong.len()),
    _ => "ok".into(),
}
```

We ran that build on the laptop, for eight Plays. 712 body checks. All of them "ok".

And everybody had legs. In all eight.

## The run that tested the wrong thing

For a while it looked as though the check had cured the patient. Reading back stalls the GPU, and a stall hides a race. That would have been a decent theory if the check had been the only thing that was different.

It wasn't. To keep our test runs away from the laptop's normal settings, we had just moved each run to a private home folder. The old folder had a `renderer.toml` in it, and that file said to use DirectX 12 with ray queries off. The new one was empty, so the engine picked its default for that machine. All eight Plays had run on Vulkan.

We hadn't chosen that. The renderer's log says which backend it uses, near the top, and we hadn't looked.

So we set DirectX 12 by hand and ran again, and the legs were gone in the first view. 1,394 body checks in that run. "ok", all of them, including while a body without legs was on the screen.

That is the point where the check paid for itself, although not in the way we wanted. The mesh was right. The weights were right. The palette was right. The posed vertices, legs included, sat in graphics memory exactly where they should. **Whatever was wrong was in how the draw found them.**

## 0, 24, 192, 216

The check printed one more thing for each body: `mesh_vertex`, where the body's mesh starts in the shared vertex pool.

Every mesh in the engine lives in one big vertex buffer. A draw says which part it wants with `base_vertex`, the number to add to each index. The first mesh to be uploaded starts at 0. If a level's other meshes got there first, the humanoid lands behind them.

Sorted by that number, a scattered bug turned into a rule:

| `mesh_vertex` | Views in two starts with the check on | Views in a third |
|---|---|---|
| 0 | 7, everyone whole | 5, everyone whole |
| 24 | 1, nothing visible | 2, nothing visible |
| 192 or 216 | 10, one body without legs in each | 2, one body without legs in each |

Vulkan, two starts with eight Plays, had the same offsets and everyone whole.

24 is the number of vertices of a cube: six faces with four corners each. 192 and 216 are eight and nine cubes. The order in which meshes finish loading isn't fixed, so sometimes the humanoid arrived first and sometimes it came after the floor and the walls. That was all the randomness there was. The "first Play" theory had been measuring which file won.

## A number that means two things

The skin cache keeps posed vertices of all bodies in one buffer, one after the other. To find a vertex, the drawer needs to go from "vertex 340 of the mesh pool" to "vertex 340, minus where this mesh starts in the pool, plus where this body starts in the cache". We store the difference once per body, in `row.offset`, and the shader adds it:

```wgsl
let row = skin_cache_rows[inst.mesh_id];
let index = vertex_index + row.offset;
```

`vertex_index` came from `@builtin(vertex_index)`. In WGSL that number includes the draw's base vertex. In Vulkan it does too. In Direct3D 12, `SV_VertexID` leaves it out.

wgpu knows about the difference and hides it for ordinary draws: it writes the base vertex to a small constant and adds it in the shader. It can't do that for free when the draw's arguments are in a GPU buffer, because the CPU never sees them. It writes the constant for indirect draws only when its own validation of indirect calls is on. A GPU-driven renderer turns that off, and ours does.

So on DirectX 12 the shader got 340 without the base. With a base of 216, every vertex lookup landed 216 vertices early.

![Posed bodies in the skin cache. On Vulkan each draw reads its own body. On DirectX 12 each draw reads 216 vertices early, so the legs of every body are drawn by the next one and the legs of the last body are drawn by nobody](./assets/offset.svg)

Follow the arithmetic and every oddity has a place. The legs are the last vertices of the humanoid. A draw that reads 216 early never reaches its own legs. It gets the end of the body before it in the cache, which is that body's legs, in that body's place and pose. So the legs of A are drawn by B, the legs of B are drawn by C, and the picture looks right, until you reach the last body. **Its legs are drawn by nobody.** Exactly one, every time.

At the other end, the first body reads before the start of the cache. `row.offset` for a base of 216 is 0 minus 216, which in 32 bits is 4,294,967,080. The bounds check catches it and falls back to the rest pose. That is the extra arm.

It explained one thing we had taken for a separate fault, too. In one Play the guard glided along on stiff legs while its arms swung. It was wearing the legs of the other NPC, who was standing still.

## We had met this one before

The most uncomfortable part is that we had fixed its sibling before. A beech tree in the editor had once lost its trunk, and we had written down the cause, with the proof and the fix: on DirectX 12, `instance_index` leaves out an indirect draw's `first_instance` when indirect validation is off. Our ordinary mesh drawers were already safe from that one. They took their draw slot from a small per-instance vertex buffer, `[0, 1, 2, …]`, because the hardware offsets vertex data by `first_instance` on every backend.

The two traps are siblings. `first_instance` is missing from `instance_index`, `base_vertex` is missing from `vertex_index`. We had met the first one twice, documented it, written a test that no mesh drawer may read `@builtin(instance_index)`, and never asked about the other builtin on the same line of the same shader.

There is a quick test for this family of bug: start the old binary with `WGPU_VALIDATION_INDIRECT_CALL=1`. For the tree that had settled it, because the whole tree came back. Here the views still had legless bodies. The constant that validation writes covers single indirect draws, and our drawers use the multi-draw form. If we had trusted that flag we would have crossed out the right answer.

## The fix

The same answer as for the slots. A second identity buffer, one number per pool vertex, bound as a per-vertex attribute. The hardware fetches vertex data with the base vertex included, on every backend, because that is what a base vertex is for.

```wgsl
fn vs_main(v: Vertex, @location(15) slot: u32, @location(14) pool_vertex: u32) -> VertexOutput {
```

The buffer belongs to the skin cache, which is the only thing that needs pool numbers. It is as long as the last vertex the frame skins and grows by doubling. Four bytes a vertex. If nothing in the level is skinned it stays at its first size and no drawer looks anything up in it.

The change went through every shader that reads the skin cache: the G-buffer, forward, transparent and shadow drawers, the coloured shadow variant and the selection outline. The test that used to forbid one builtin now forbids both:

```rust
assert!(
    !code.contains("builtin(vertex_index)"),
    "{name}: reads @builtin(vertex_index)"
);
for attribute in [&slot, &vertex] {
    assert!(code.contains(attribute), "{name}: has no {attribute} input");
}
```

It reads the source as text. That is crude, and it is also the only kind of test we have that would have caught this on a machine without DirectX 12, which is most of the machines our tests run on.

## Proof, on the backend that failed

Same laptop, DirectX 12 this time and checked, same four bodies, two starts of four Plays each, skin check on.

| View | Start 1, `mesh_vertex` | Start 2, `mesh_vertex` |
|---|---|---|
| editor before Play 1 | 216 | 216 |
| Play 1 | 216 | 216 |
| editor after Play 1 | 0 | 0 |
| Play 2 | 0 | 0 |
| editor after Play 2 | 24 | 0 |
| Play 3 | 24 | 0 |
| editor after Play 3 | 0 | 0 |
| Play 4 | 0 | 0 |
| editor after Play 4 | 192 | 0 |

Everyone was whole in all 18 views, shadows included, with no spare arm and no loose shadow. The count that matters is smaller than 18, though. At an offset of 0 the old build was fine as well. Without the fix, all 12 views at 192 or 216 had a body without legs. With it, none of the 5 did.

![Four crops from the fixed build, at offsets 216, 216, 24 and 192. Every body has both legs and a whole shadow](./assets/fix_closeups.jpg)

The body check ran 1,448 more times and said "ok" 1,448 times, as it always had.

## What we changed in how we look

The skin check was a good tool that answered the question we put to it. We had assumed that right data in memory means a right picture. A readback can't see the step after the data, and that was the step with the fault in it.

And we now treat the backend as part of a result. "Eight Plays, no fault" was true and worth nothing, because it was a different renderer from the one in the report. The same mistake turned up twice more, in a timing of virtual geometry that called itself DirectX 12, and in a window toolkit comparison. Each time a setting had been dropped quietly on the way in.

## What is not done

- The fix hasn't been run on Vulkan or with ray queries on, on that laptop. Those paths were never wrong, but the shaders they use have changed.
- See-through skinned bodies go through the changed code and weren't in the scene.
- The text test covers the mesh plugin's shaders. A drawer in another plugin that reads a mesh-pool vertex has to take the attribute itself, and nothing makes it.
- With an offset of 24, the old build should have been wrong as well. We looked at three such views and saw nothing wrong, and we didn't go back to find out what we had missed.
