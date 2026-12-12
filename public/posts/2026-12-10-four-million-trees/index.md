---
title: "A 16 KB level with four million trees"
date: "2026-12-10"
author: ["tristanpoland"]
tags: ["rust", "helio", "foliage", "impostors", "wgsl", "gpu-driven", "pulsar"]
description: "Our 1.6 km forest level had not finished loading after 20 minutes. This is the file format, the converter and the GPU path that replaced one level object per tree, with the bugs in the order we made them."
thumbnail: ./assets/thumb.jpg
---

At 17:23 on 9 December a benchmark script started loading `forest_full_1600m_old.level`, a 1.6 km square of forest with 165,099 objects in it. At 17:44 the coordinator stopped it. `load_from_file` had not returned. The process sat at 0.9 GB of RAM on one core and had not drawn a frame, so the log for that run is empty apart from the start line. The machine was the one every number in this post comes from: an RTX 4090 under DX12 on Windows, with the editor's own viewport unless a line says otherwise.

About twenty minutes after it was stopped, the same benchmark loaded a 10 km forest with 4,163,129 plants in it. The log says `level loaded in 0.5 s`.

That level had been through a converter that moves the plants out of the level and into a binary file beside it, 16 bytes a plant. In the latest conversion of the same forest the level that remains is 15,900 bytes of JSON, and the trees are 65,476,456 bytes next to it.

This post is how we got there: the record, the file, the converter, and then the GPU path that reads the file without ever turning a tree back into an object. Most of it is the GPU path, because that is where most of the bugs were. It ends with what is still broken, which is a fair amount.

![A meadow at ground level with a line of trees behind it](./assets/floor-sun.jpg)
*The `floor` station of the benchmark map with the sun behind the camera. Every tree and grass clump in it is a 16-byte record in a file beside the level. Captured from the editor at 2560 x 1440; no timing was taken for this frame.*

## Why a level object per tree stops working

A tree placed in a Pulsar level used to be a mesh object like any other. It got a SceneDB entity, a transform row and a component, and it took part in everything an object takes part in: selection masks, the ray-tracing scene (one TLAS instance per mesh entity), the per-object representation rows that decide between geometry and impostor, previous-frame transforms for motion vectors, and the rows of virtual geometry. That is a lot of machinery to hang off something that, in a forest, has four interesting numbers: where it stands, which way it faces, how big it is, and what species it is.

The load is where it hurt first. Our level-loading notes have a rule that came out of an earlier audit: nothing done per object during a load may search the level, because any per-object step that scans the world turns the load quadratic. Most of those scans were removed. One was still there when the 1.6 km level was tried: `children_of` walks every object. We have not proven that it is what kept `load_from_file` busy for 20 minutes. Nobody profiled that run, and we have not re-timed the old level since. What we know is that 165,099 objects did not load in 20 minutes on one core, and that the per-object path was not going to get to four million.

So the decision, made in the plan before any code: trees, bushes and rocks become a list. The list lives in a binary file beside the level. Shaders read its records directly. A tree in that file has no entity, no selection, no ray-tracing instance and no row in the object batch. Everything that needs to see a stored tree learns to read the file's format instead.

Grass stayed where it was. Pulsar already places grass on the GPU around the camera from a density description, and that works. The stored list is for plants that need to be in the same place every time you look: trees that a level designer or a generator put there one by one.

## Sixteen bytes

This is the record, from `helio_foliage_api::stored`:

```rust
#[repr(C)]
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Pod, Zeroable)]
pub struct StoredInstance {
    /// East-west position: 0 is the cell's west edge, 65535 its east edge.
    pub x: u16,
    /// North-south position, as `x`.
    pub z: u16,
    /// Height: 0 is the cell's lowest plant, 65535 its highest.
    pub y: u16,
    /// Turn about the vertical axis, in 65536ths of a turn.
    pub yaw: u16,
    /// Tilt about the x and z axes: -127..=127 spans 30 degrees either way.
    pub tilt: [i8; 2],
    /// Uniform scale in 1 / 2048.
    pub scale: u16,
    /// Index into the file's type table.
    pub kind: u16,
    /// Free bits for variation (a seed).
    pub variant: u16,
}

const _: () = assert!(std::mem::size_of::<StoredInstance>() == 16);
```

Everything in it is relative to a cell. The world is cut into square cells, 128 m on a side by default, and a record's x and z are positions inside its cell in 65536ths of the edge. Over 128 m that is 2 mm a step. Height is relative too: each cell stores the lowest and highest base of the plants in it, and y is a fraction of that range. A cell on flat ground gets very fine height steps; a cell across a ravine gets coarser ones, still far below anything you would see on a tree. Tilt keeps half a degree, scale 0.05%.

`variant` was described in the first version of the file as "free bits, nothing reads them yet". It is read now. The benchmark map we used for most of the work stores a per-tree tint seed there, and the impostor G-buffer applies it to the leaves. A level whose records carry 0 is untouched.

The cell is 32 bytes:

```rust
#[repr(C)]
pub struct StoredCell {
    pub coord: [i32; 2], // covers coord * edge .. (coord + 1) * edge
    pub first: u32,      // index of its first instance
    pub count: u32,
    pub min_y: f32,      // lowest instance base, metres (what y counts from)
    pub max_y: f32,      // highest instance base
    pub top_y: f32,      // highest point of any plant: base + type height * scale
    pub edge: f32,       // repeated per cell so a shader needs no side table
}
```

`top_y` exists so the cell's bounding box can be tested before any of its plants are touched. `edge` is the file's cell edge again, once per cell, which costs 4 bytes and saves the shader a binding.

The file around them is plain. Little endian. A 32-byte header (magic `PULFOLI\0`, version 1, cell edge, then the counts of types, cells and instances). A type table: each type is a mesh asset path, its material overrides as JSON, and a radius and height in metres. Zero padding to a multiple of 16. The cell table. The records, 16 bytes each, which a reader can hand to the GPU as they are. An FNV-1a 64 checksum of everything before it. The instances of a cell are contiguous and sorted by type, and the writer orders cells by coordinate and plants inside a type by position, so the same input always produces the same bytes. That matters more than it sounds: it means a converted level can be diffed, and two conversions of the same source can be compared with `cmp`.

On the GPU side there is exactly one decode. `stored_instance.wgsl` holds it, and every pass that reads a stored plant (the cull, the impostor expansion, the shadow casters, the near drawer, the traced-shadow source) includes that one snippet:

```wgsl
struct StoredInstance { xz: u32, y_yaw: u32, tilt_scale: u32, kind_variant: u32, }

fn stored_position(r: StoredInstance, cell: StoredCell, edge: f32) -> vec3<f32> {
    let q = vec3<f32>(f32(r.xz & 0xffffu), f32(r.y_yaw & 0xffffu), f32(r.xz >> 16u)) / 65535.0;
    let west = f32(cell.coord.x) * edge;
    let north = f32(cell.coord.y) * edge;
    return vec3<f32>(west + q.x * edge,
                     cell.min_y + q.y * (cell.max_y - cell.min_y),
                     north + q.z * edge);
}
```

The plan said, in so many words, that stored plants would "not get expanded 208-byte rows": the shaders would read the 16 bytes and nothing else. That held for the cull. It did not hold for drawing, and the reason comes up further down.

Four million trees at 16 bytes is 64 MB. The cells add almost nothing: the 10 km trees layer has 6,390 of them, about 200 KB. When the file is loaded, a SceneDB worker decodes it, and a foliage host part uploads it once into one buffer per stored layer, published under a fixed name. We kept it out of the shared GPU pool on purpose. The pool's buffers move when they grow, and its binding size cap is 128 MiB by default. A 64 MB layer fits under that, with less headroom than we wanted.

## The converter

Nobody was going to place four million trees by hand in a new format, and we had forests already, as levels full of mesh objects. So the second slice of the work was a converter: `foliage_component::stored_level`, run through the example `convert_level`. It reads a level, takes its plant objects, groups them by mesh plus material overrides into types, writes the stored file and writes the level back with those objects removed and a `StoredFoliageComponent` in their place, pointing at the file.

The 1.6 km forest was the first thing it converted: 163,055 plants into 2.6 MB. That is the same forest that had not loaded in 20 minutes. The run queue had a "1600 m stored" job for the converted copy, and it was never reached before the queue was paused; in hindsight that is the comparison we should have run first.

Then the 10 km forest. The first conversion put everything into one layer: 4,163,129 plants, 42 types, 66,818,312 bytes of stored file, and a level file that went from whatever it was before to 1,371,795 bytes. The run took 119 s, of which 70 s was cargo building the example. The later version (v3) splits plants into three layers by what they are:

| Layer | Plants | Types | Cells (128 m) | Bytes |
|---|---|---|---|---|
| trees | 4,079,431 | 16 | 6,390 | 65,476,456 |
| shrubs | 8,300 | 4 | 14 | 134,056 |
| ground cover | 77,436 | 22 | 19 | 1,241,544 |
| total | 4,165,167 | | | 66,852,056 |

The level that remains is 15,900 bytes. The v3 run reported 96 s, including a 68 s build, so the conversion itself is about half a minute for four million plants. We did not time it separately.

The converter had one bug that took a GPU run to find. Every stored type has a radius and a height, read from the plant's glTF so the cull can build a bounding sphere. Every type in the first converted file had a radius of 8 m and a height of 16 m. Those are the fallback values. `gltf_size` read every `VEC3` accessor in the file to find the bounds, and the first one without a `min`/`max` (the normals) made it fail, so every mesh fell back. Nothing complained: an 8 by 16 m sphere is a plausible tree. It showed up first in the CPU cost model, whose box areas for the nearest trees came out at more than a thousand screens. The fix reads only the `POSITION` accessors of the glTF's meshes, warns when a mesh has no glTF, and has a test named for exactly the mistake: `a_plants_size_is_the_bounds_of_its_positions_not_of_its_other_accessors`. In the corrected file alder_A is 5.5 m in radius and 16.4 m tall, beech_B 6.2 by 23.7.

## The first GPU run

The first GPU run of the converted 10 km level was on the evening of 9 December. The level loaded in half a second. Then the impostor atlases came in: none after 9 s, 5 after 39 s, 26 after 69 s, all 42 after 144 s. No device loss. Screenshots, stats and pass timings were written. And there was not a single tree in any of the pictures.

`meshes.impostor.instances` read 0, which looked like an answer and was not one. That counter belongs to the object batch's cull. A stored plant has no entity and never adds to it, so it would have read 0 on a working run too. The useful evidence was in the timings: `StoredFoliageCull` took 0.032 ms and `StoredFoliageExpand` 0.215 ms with the same p50 in the walk, the aerial view and the centre view. Work that follows the camera does not cost the same from the ground as from 4 km up. The cull was listing nothing.

The cull dispatched one workgroup row per stored layer, over layers `0..min(handle_table_rows, 64)`. A SceneDB pool's handle table is indexed by the component's entity index, not by any layer number. In the 1.6 km test level and in every unit test, the stored layer was the only object and sat at row 0. In the 10 km level it was the last of about 2,050 objects, so its row was far past 64 and no workgroup ever reached it. The fix publishes the layers' rows as a small buffer, `foliage_stored_layer_rows` (a count, then the rows), which the cull binds and maps its workgroup rows through. While we were there we added counters the GPU writes and the host reads back a frame or two late: `foliage.stored.listed`, `.tested`, `.cells`, `.far`, `.near`, `.overflow`, `.as_impostors`, `.no_atlas`. The next run could answer "listed? drawn? missing an atlas?" from a JSON file instead of from screenshots.

The second bug was reported from the editor the same evening: above a certain height, every tree moved up with the camera by a step, then again after about the same distance more. Every Helio frame is camera-relative. `follow_origin` snaps the frame's `world_origin` to 1024 m cells, and the cameras are built relative to it. Every drawer that publishes rows publishes them relative to that origin. The stored cull read plants in world metres, straight out of `stored_position`, and tested them against an origin-relative camera. Every plant sat `world_origin` away from where it was, culled against the wrong place and drawn offset by 1024 m multiples, which changed whenever the eye left its cell. The fix subtracts the origin in the cull and in the expansion, so the model, previous model and bounding sphere are frame-relative. The test steps the origin by (1024, 2048, -3072) and checks that no plant moves.

That bug also made our second set of benchmark numbers useless, which we only noticed afterwards. The v2 run had started at 19:05; the origin fix landed at 19:19. The walk camera (origin -1024) and the aerial camera (origin z -6144) had been listing the plants of somewhere else. Only the centre camera, whose origin was 0, had measured the right forest.

The third was a Hi-Z test. The cull dropped cells and plants hidden behind the previous frame's depth pyramid, which is the standard move and seemed free. In a forest it took out the interior: what was hidden last frame was mostly other trees, and with a moving camera and plants that change representation, "hidden last frame" is a weak promise. We removed it from the default path. It survives as `foliage.stored_occlusion`, off, with a sphere a quarter wider than the box's bound and the previous frame's matrix rebased to this frame's origin. The web reference we compared against later had come to the same place on its own: its notes say Hi-Z in the far field "hid no work".

## The cull

What the cull does now, in `stored_cull.wgsl`, in two dispatches.

`cs_cells` runs one lane per cell, one workgroup row per layer. A cell survives if a sphere around its box (from `min_y` to `top_y`) passes the frustum, is inside the draw distance and, if the occlusion setting is on, is not proven hidden. Survivors go into a list.

`cs_instances` then runs one workgroup per surviving cell and walks its plants. Each plant goes through `stored_decide`, which is short enough to show most of:

```wgsl
let scale = stored_scale(record);
let base = stored_position(record, cell, cell.edge) - cull.origin.xyz;
// A sphere around the plant: its box's centre, wide as it is tall or broad.
let reach = max(kind_info.radius, kind_info.height * 0.5) * scale;
let center = base + vec3<f32>(0.0, kind_info.height * 0.5 * scale, 0.0);
if !sphere_visible(center, reach) {
    return dropped;
}
let away = distance(center, camera.position_near.xyz);
if cull.draw_distance > 0.0 && away - reach > cull.draw_distance {
    return dropped;
}
var class_ = CLASS_NEAR;
let ratio = mesh_impostor_switch_ratio(camera, reach, away, cull.view_height, cull.switch_pixels);
if cull.switch_pixels > 0.0 && ratio >= 0.0 && ratio <= 1.0 + max(cull.dissolve_band, 0.0) {
    class_ = CLASS_FAR;
    if ratio > 1.0 {
        class_ = CLASS_NEAR | CLASS_FAR;
    }
}
```

`mesh_impostor_switch_ratio` is the same function the mesh objects use to decide between geometry and impostor, so a stored tree and a placed tree of the same species change representation at the same distance. A ratio inside the dissolve band marks the plant both near and far, and both drawers draw it with complementary dither masks. After that, a near plant whose type's geometry is not resident falls back to far: better a box than a hole. A far plant smaller than `far_point_pixels` on screen becomes a point (more on those below), with a per-plant hash moving the threshold up or down a little so the change from impostor to point does not draw a ring around the camera. Each plant also gets a depth bin and the octave of its size in pixels, packed beside its class.

The first version of `cs_instances` added every surviving plant to the global output list with its own `atomicAdd`. On the aerial view that is millions of atomics on one address. The cull cost 0.76 to 3.3 ms there, depending on the frame. The fix is the usual one: lanes count into workgroup memory, lane 0 does one global `atomicAdd` per round of 64, and each lane writes at its workgroup's base plus its own offset. After that change the cull measured 0.18 ms at the aerial station. We should have written it that way the first time.

## Drawing four million impostors (or 1.26 million of them)

The far field is drawn by the impostor G-buffer pass from the meshes plugin, the same pass and the same atlases as for any mesh object with an impostor. How those atlases work (12 x 12 views of each tree, octahedral, a ray march through the depth map in the fragment shader) is in [the impostor post from last week](/posts/2026-12-05-smart-impostors), and much of it is an adaptation of SmartImposter by Sam ([SamG-Coder](https://github.com/SamG-Coder)), which is MIT licensed and which we have been reading closely for two weeks. We won't repeat it here.

What stored foliage had to add was a way to hand that pass instances that are not objects. `ImpostorGBufferPass` takes extra sources through `helio_mesh_api::ImpostorSources`: a source offers an instance buffer, a visible list, indirect args and a slot table, and the pass draws them after the object batch, with the same pipeline and the same per-atlas bind group.

And here the plan's "no expanded rows" died. The impostor pipeline's vertex shader reads `GpuInstanceData`, the row every drawer in the engine uses, 212 bytes once the visible-list entry is counted. Teaching it a second decode path for 16-byte records was possible and is still on the list, but `GpuInstanceData` is shared by every drawer, and the change belongs to another plugin. So the stored path got an expansion pass, `stored_expand.wgsl`, which turns the cull's far list into rows. It is seven stages:

- `cs_args` turns the list's length into a dispatch size.
- `cs_measure` counts far plants into 64 depth bins.
- `cs_policy`, one lane, cuts those bins into bands.
- `cs_count` counts plants per band and atlas slot.
- `cs_layout`, one 256-lane workgroup with a scan, gives each band-slot pair its first row and its room.
- `cs_list` writes the rows.
- `cs_finish` clamps the counts into the indirect args.

The atlas slot of a plant's type is found on the GPU by binary search of the type's 128-bit atlas key in the `impostor_ready` table, which the meshes plugin keeps sorted. No CPU knows which atlas a stored tree uses.

The bands are there for early depth. The impostor fragment shader marches a box per tree, and the cost of the far field is marched fragments: proxy area times overdraw times steps. Our CPU cost model (`examples/impostor_cost.rs`) put a number on it for the aerial view of the 10 km forest: 2.68 M plants listed in 4,062 frustum cells, whose boxes covered 9.6 screens. Each pixel was marched by about 9.6 box fragments, each at least 6 depth steps plus the reads. About 35 M fragments a frame, which is what the 15 ms we measured there was made of. Vertices, 1.82 M of them, and draw calls were not the cost.

Drawing near trees first lets the hardware's early depth test throw away the box fragments behind them. The first version of the bands cut distance at fixed edges: 8 m, then every 2.4x. Seen from 4 to 12 km up, every plant in the 10 km forest fell into the last band, so the aerial view got no ordering at all and early depth rejected nothing. The bands are now quantiles of the frame: the cull stamps each plant with one of 64 fixed depth bins (8 m, then every 0.2 of an octave), `cs_measure` counts the bins, and `cs_policy` cuts the cumulative count into up to 8 bands with as many plants each. No readback, no CPU. Draws are band by atlas slot, so up to 8 x 42 = 336 indirect draws, nearest band first. We were worried the 336 bind-group switches would show on the CPU; a test that records them on a software adapter took 0.21 ms against 0.10 ms for 42.

Then the rows. A row per drawn plant, 212 bytes. The rows start at 131,072 and grow to what the last frame needed, up to `foliage.impostor_row_budget_mb`, 256 MiB by default, which is 1.26 M plants. Past it, the farthest band loses plants, never a whole atlas slot (an earlier version laid rows out in slot order, so one species could vanish from the horizon). The first aerial reading on the 10 km level listed 3.49 M plants, built rows for 1.27 M and dropped 2.22 M: 64% of the plants went through the cull and three expansion stages to be thrown away. That number is what made the far points worth building.

There is a thinning setting for when rows run out, `foliage.thin_distant_impostors`. It gives up plants from the smallest size octaves first by a stable hash rank, keeps at least a quarter of each, and draws a survivor `1/sqrt(share)` wider so the octave keeps its coverage. It is off. Turning it on changes what is drawn in the distance, and we have not shown anyone a picture of it.

## Points for the trees you cannot see

A tree 3 km away at 60 degrees field of view is a few pixels tall. Marching a 36-vertex box through a 12 x 12 view atlas for it is mostly waste. The WebGPU port of SmartImposter (also by Sam, also MIT), the second project we benchmarked against, does something much cheaper for those trees, which it calls the far field. We ported it. `stored_points.wgsl` credits it in its header.

A far plant under `far_point_pixels` becomes a point. The cull lists points from the end of the same visible list, so there is no second buffer to size. The points pass is a compute rasteriser in two passes over the list: the first does an `atomicMax` of each point's depth bits into a screen-sized buffer, the second writes the point's id wherever its depth won. A pack pass and a full-screen resolve (`points_resolve.wgsl`) then write the surviving points into the G-buffer the way the impostor pass writes a texel: albedo, normal, occlusion, roughness, transmission. The reference's own numbers for this, in its results file, are 16 M points in 0.77 ms.

The plugin default for `far_point_pixels` is 2, the reference's value. The benchmark project sets 6. At the aerial station that moved the impostor G-buffer pass from 6.8 to 1.8 ms and the expansion from 2.1 to 0.24 ms, and the plants drawn as impostors fell from 359k to 47k. The image difference against the reference capture did not move (31.67, 31.58, 31.53 at 2, 6 and 10 px). Six pixels looked like a free 6 ms.

It was not quite free. Looked at instead of measured, the 6 px picture had a whitish-pale band in the middle distance, from about 1.5 to 5 km, where the reference was dark green. At 2 px it was green. The per-pixel difference had not caught it because the band is a soft brightness shift over a large area, and the metric we were using averages that away.

The cause was the point's colour. Each point used one mean colour for its whole atlas, all 144 views averaged together. The mean normal of a tree seen from every side points mostly up, and a short mean normal with no baked occlusion gets lit like a sunlit roof. The reference's far point samples the atlas texel of the view that faces the eye. So did ours, after the change: the atlases got per-view mean rows (`impostor_mean`, a 64-byte `ImpostorMeanRow` per view, about 9 KB per atlas), and each point blends the three views around the eye's direction in the plant's space, with the same view-mapping functions the impostor march uses. That code moved into a shared snippet in the meshes API so the march and the points include the same file. The point also takes the record's tint seed now, and its normal faces the eye, as the reference's does.

| Station | Before (diff / GPU ms) | View means, 6 px | View means, 2 px |
|---|---|---|---|
| aerial | 33.34 / 4.5 | 31.89 / 4.5 | 31.99 / 10.2 |
| far | 38.60 / 3.7 | 36.33 / 3.8 | 36.23 / 7.2 |

The diff column is the mean per-pixel difference against the reference capture of the same station; lower is closer. With view means, 6 px measures the same as 2 px at less than half the cost at the aerial station. The benchmark keeps 6. These GPU numbers are from the editor viewport at 1861 x 1074 with TSR balanced, which renders internally at 1247 x 720; they predate the full-clock table at the end.

The white speckles on the far hills are a different problem and are still there. In the albedo debug view, our far plants vary in brightness 2.5 times as much pixel to pixel as the reference's. A single pale pixel is a whole stand-in tree: our benchmark has no conifer, so the 690k pines of the reference layout are drawn as aspen_A, a light deciduous green, with a tint that can brighten it to 1.26. That is an asset gap. The engine is doing what it was told.

![Rolling forested hills with mountains behind](./assets/far.jpg)
*The `far` station. The trees here are impostors and, farther out, 6 px far points shaded from per-view means. The pale speckle on the distant slopes is stand-in deciduous trees where the reference layout has pines.*

## The near trees, and a cost that depended on the window

Inside the switch distance a stored plant is drawn as geometry. There are two near drawers. Virtual geometry is opt-in per layer and is off on every layer of the benchmark, for reasons in the last section. The classic drawer, `StoredNearPass` in `stored_near.wgsl`, sorts near plants into one indirect draw per material section of each type, writes 208-byte rows for them, and offers them to the G-buffer through `ClassicSources`. Near plants are few, so the rows are cheap. The hand-over between the near mesh and the impostor is a dissolve over a 16 x 16 Bayer pattern keyed by the plant's sphere, the same pattern on both sides, so for the frames a tree is in the dissolve band, every pixel of it comes from exactly one of the two.

`switch_pixels` sets where a tree changes. It is measured in pixels of the internal frame: a tree whose bounding sphere is taller on screen than `switch_pixels` is near. At 720 px internal height and 60 degrees, a 16 m tree switches at about 16 m away with the setting at 640. That is close. Trees in the middle of the screen at walking distance are impostors, and they look like it when you stand still: an atlas texel is 8 to 12 cm on a full-size tree, magnified 8 to 10 times at that distance. The impostor pass now drops its random coverage threshold to a deterministic edge once a pixel is smaller than a texel, which helped the fuzz. It did not make an impostor at 20 m into a tree.

So we tried moving the switch out. At 200 (roughly the reference's distances, about 25 m for the same tree) the floor station's picture improved by 1.3 levels on our 8 x 8 block metric, and the frame cost 7 ms more, nearly all of it `GBufferClassicSources` at 7.6 ms. On an 8.3 ms budget that is not a trade anyone would take. 640 stayed.

The benchmark project's own setting is 320, and that is where the confusing part started. In one session the floor station at 320 cost 5.75 ms in `GBufferClassicSources`, against 0.34 ms in the run before. The floor of the benchmark map is a meadow, and each grass patch on it is a stored plant too: 105 clumps, 449k triangles. At 320, 83 of those patches were near, drawn as full geometry. We could not reproduce it. In a later editor at 146 fps the same station at 320 cost 0.61 ms. The note we wrote at the time says "left unexplained".

The explanation is in the definition. The switch is in pixels of the internal frame, so the number of near plants grows with the viewport's height. The 5.75 ms editor was drawing at 74 fps with its tabs duplicated and its viewport docked differently: a larger internal frame. A third run, one editor at 140 fps, listed 20 near plants at 320 (0.62 ms) and 7 at 640 (0.17 ms). In the full-clock run at the end of this post, at the larger viewport, the floor at 320 costs 6.28 ms in that pass and 0.53 ms at 640. The same setting value means a different distance in a different window, and a grass patch of 449k triangles is expensive enough that the difference is most of a frame.

| `switch_pixels` | What was measured | `GBufferClassicSources` |
|---|---|---|
| 640 | full clock, ~3.4 MP viewport, floor | 0.53 ms |
| 640 | 0.9 MP internal, 7 near plants | 0.17 ms |
| 320 | 0.9 MP internal, 20 near plants | 0.62 ms |
| 320 | larger internal frame, 83 near patches | 5.75 ms |
| 320 | full clock, ~3.4 MP viewport, floor | 6.28 ms |
| 200 | floor, viewport size not recorded | 7.6 ms |

The rows are not comparable to each other except within a viewport size, which is the point of the table. Two things follow. A switch expressed in screen pixels should probably be expressed in angle, so it means the same distance at any resolution, and the grass patch is the wrong asset to draw as near geometry at all: real grass near the camera wants the GPU-placed path, where a blade costs what a blade should. Neither is done. The project file still says 320, which is why the floor in the table at the end is 5 ms over budget in one column.

![A meadow at ground level, grass close to the camera, trees behind](./assets/floor.jpg)
*The `floor` station. The grass clumps are stored patches of 449k triangles each, the same records as the trees; the ones close enough are drawn as full geometry.*

## Sun shadows from trees that are not objects

Until 10 December, stored plants cast sun shadows only through the cascade shadow maps: a cull per shadow face, the seven expansion stages again, and an impostor shadow draw. Binary depth with a stochastic draw per texel. It worked, and a forest under a ray-traced sun (`shadows.sun_mode = rays`, the default) got no tree shadows from it at all, because the rays did not know the stored plants existed.

Meanwhile the meshes plugin had built a traced shadow path for impostors, `ImpostorTrace`. It is described properly in its own plan, but in outline: a grid, `ImpostorTraceGrid`, of 512 x 512 cells laid across the sun's plane, 8 m each, which lists for every cell the impostor casters whose shadow volume crosses it. A receiver pixel walks its ray toward the sun through that grid, and for each caster it meets it marches that caster's sun-facing atlas view: a coverage decision per 0.12 R layer, 16 thresholds, up to 40 steps. One ray per pixel, averaged over up to 16 frames of the frame's pixel history. The first prototype of it, on 5 December, was judged "not a net win": foliage came out far too dark. The cause was the receiver finding its own surface. A sunlit leaf's march started from the sun's side and ran down to the leaf, and since the views disagree on its depth by a texel or so, it hit itself. The march now stops 5 cm, a quarter pixel and a texel short of the receiver. It was approved on the 6th.

Stored plants joined it on the 10th, as "placed casters". A caster with no instance row can be offered through `helio_mesh_api::TracedCasterSource`. On a frame where the grid rebuilds, each source records its own dispatches that append caster rows with their own placement (a frame-space origin, the rotation's first two columns as snorm16 pairs, an inverse scale) and add to the cells' counts. The stored-foliage source is `stored_traced.rs` and `stored_traced.wgsl`: one lane per plant in the stored cells the grid's window reaches, run only on a building frame. Placed casters go into no shadow-map face, so every receiver traces them.

The grid rebuilds when its window moves (every 64 cells of eye travel, 512 m), when the sun turns, or when a source's plants or the atlases change. The rest of the time it costs nothing to keep. At the aerial station, after the fixes below, `ImpostorTrace` measured 0.3 to 0.4 ms (at 0.9 MP internal) and the grid 0.02 to 0.08 ms on rebuild frames. The reference's own shadow trace, by the numbers its authors recorded, takes 2.3 to 5.5 ms. Its design is different: a static 2.5D grid traced in the lighting pass, with a fitted extinction instead of a march. We are not claiming the comparison is like for like, only that ours is not the expensive part of the frame.

![Debug view: casters listed per traced-grid cell over a forest, colour by count](./assets/debug-casters-per-cell.jpg)
*Debug view 73, casters listed per grid cell, at the `canopy` station. Colour is the count, from blue (few) through green to yellow. The checkerboard on open ground at the right is, as far as we can read it, the grid's own cells.*

The first time we turned it on for stored plants it did nothing. Three separate bugs, found in this order.

The grid looked for the sun by scanning the light list for the brightest light with a shadow index. A ray-traced sun has no shadow index (its shadow intent is a flag), so with `sun_mode = rays`, which is the benchmark's mode and the default, the tracer never ran at all, for entity impostors either. It now reads `DIRECTIONAL_LIGHTS` row 0, the lights plugin's own pick of the sun, the same way the sun-rays pass does. Three entry points and a light-list snippet went away with it.

Then traced shadows vanished after the benchmark jumped from one station to the next, and stayed gone. Debug view 74 (casters marched) was black. The grid holds casters in the frame's space, and its build key had no world origin in it. When the origin moved with the eye, the window could come out the same in grid coordinates, nothing rebuilt, and every ray missed every caster, which were all 1024 m multiples away. The 1024 m frame origin, the same one that moved every tree up a step on the first night, had found another way in. The origin's bits now fold into the grid's revision. Two of our earlier sets of parity numbers at the canopy station had been captured in that state and are not usable.

The third was a band. At the aerial station there was a light ring around the eye between 1.4 and 1.8 km, with a dark disc inside it. The traced reach was taken from the last shadow cascade's end, 1400 m, whenever a shadow cull had left instance casters out of the faces. The far stand-in (next section) started at 1800 m. Between the two, nothing shaded anything. The reach is now the grid's window less half a snap, 1792 m with 8 m cells, always.

![Debug view: casters marched from the aerial station, colour only near the camera](./assets/debug-casters-marched-aerial.jpg)
*Debug view 74, casters marched per pixel, from the `aerial` station after the fixes. Colour is the number of casters a pixel's sun ray marched. The coloured region ending in a hard edge, with black beyond, is what we read as the grid's window; past it the far cover term does the shading.*

We also tried 16 m cells, which doubles the reach to 3584 m. Before the reach fix it made the far numbers worse (aerial 33.55 to 36.36), because the far stand-in moved out to 3584 m and nothing filled the gap. It also lists four times the area's plants: 2.17 M casters on this map, against `foliage.stored_traced_casters_k` of 1024k, so half were dropped. 8 m stays. Measuring 16 m again with the reach fix in is on the list.

![Forest edge from above the canopy, tree shadows on a clearing](./assets/canopy.jpg)
*The `canopy` station. The benchmark runs with traced shadows on, so the tree shadows on the clearing come through the grid from the stored plants' atlases. None of these trees is a level object.*

## Past two kilometres: the canopy as a grid

Beyond the traced reach there are no per-tree shadows, and there should not be: a tree at 5 km is a few pixels. What there should be is the forest as a whole darkening the ground under it. The web reference does this with a stand-in: past its trace range, ground under canopy gets `sun * (1 - 0.8 * cover)`, and the plants themselves stay fully lit. We did the same, with one difference that the G-buffer forced on us.

`meshes_component::canopy_cover` splats the stored cells (and any other foliage source) top-down onto a 256 x 256 grid, about 31 m a cell, covering 4 km: canopy bottom, top and cover per cell, about 1 MB. It rebuilds on the CPU when the eye moves a sixteenth of the radius or a source changes, and is published as `RAY_CANOPY_COVER`. The sun-rays pass reads it past `sun_far_cover_from`, 1800 m:

```
far_sun = 1 - 0.8 * cover * depth_into_canopy
```

The reference knew which pixels were ground. Our G-buffer holds ground and crowns together, so the depth of the shaded point into the canopy stands in for that: 1 at or below the canopy's bottom, 0 at its top. The ground gets the full darkening, crown tops none. Nothing per pixel inside the trace range.

There was a wrong turn on the way. The ray-tracing scene also has canopy volumes: one axis-aligned box per stored cell, with a density, so sun rays and GI rays can be attenuated by "forest" without tracing trees. At the aerial station they drew a dark band across the foreground with straight edges. We first blamed the sun's trace range. Then we made the boxes front-face only with a transmission floor of 0.15, and the band survived. With `volume_density_scale` at 0 it disappeared; with the sun range at 500 m it stayed. A cell's box is its axis-aligned bounds, and on a slope (the river banks, in this map) the box holds a lot of air above the crowns, and a dense cell's box is nearly opaque to a low sun. The boxes now serve GI rays only. `shadows.sun_volume_shadows` is off by default, and the sun's canopy darkening comes from the cover grid at every distance. What we lost: nothing, as far as we can tell. The boxes never gave dappled light inside the canopy, only cell-wide dimming.

The second use of the cover grid is the sky. Under a forest, the ground sees very little sky, and our ground under the canopy was too bright against the reference. `helio_pass_mesh_rays::canopy_sky` is a full-screen pass that multiplies the canopy's sky visibility into the frame's indirect occlusion, using the web reference's gap model: four zenith bands, crossings per band from the crown cover index of the cells above the point, `exp(-x)` gaps, averaged. We set the side index equal to the top one, since our cells carry a bounding radius and not a measured side area. The setting is `ray_tracing.canopy_sky_occlusion`, default 1.

![Debug view: combined ambient occlusion at the canopy station, canopy sky term off](./assets/debug-ao-canopy-off.jpg)
*Debug view 12, combined ambient occlusion, `canopy` station, with the canopy sky term off. White is unoccluded.*

![Debug view: combined ambient occlusion at the canopy station, canopy sky term on](./assets/debug-ao-canopy-on.jpg)
*The same view with `ray_tracing.canopy_sky_occlusion` at 1. The ground under the crowns goes from a mean of 0.78 to 0.28.*

It costs 0.01 ms at 0.9 MP. It is as strong as designed. And the picture did not get measurably closer to the reference. The canopy floor's brightness went from 1.94 to 1.81 times the reference's; the six-station sum of differences moved by less than the one-level noise between two captures of the same state. When we split the floor's light into its parts, 1.2 of its 1.6 (light over albedo) was the direct sun. Even a black sky would leave the canopy floor about 1.4 times as bright as the reference's. We had estimated this term would be worth 1 to 3 levels. It is worth about zero on the metric and a visible improvement in the debug view, and we kept it because it is physically the right thing and costs nothing. The floor's brightness is a sun-and-ground question we have not answered.

## 1.72 GB of atlases, and a bigger number we caused ourselves

Forty-two impostor atlases are resident for the 10 km forest, one per stored type. Each is 12 x 12 views in a 256 square per view, with mips, and four maps: colour (albedo and occlusion), material, depth with coverage, normal. Raw, that is 16 bytes a texel. Block-compressed (BC7 for colour and material, BC5 for depth-and-coverage and normal, the material map from level 1), it is 3.25 bytes a texel, the same figure the reference reports, without its padding of every atlas to the largest. 42 of them come to 1.72 GB. SmartImposter's 62 variants come to 1.8 GB and the web reference's 8 variants to 0.72 GB. Our memory audit put atlas size down as "not a gap" and moved on.

An earlier reading of `meshes.impostor.atlas_bytes` said 2,898,874,368 bytes, 42 atlases of about 69 MiB. The 1.72 GB comes from 40.9 MB per atlas in the later memory audit. The notes do not reconcile the two numbers, and we have not either.

The 1.72 GB has fat in it. The project bakes every mesh at a 256 square regardless of its size (`bake_texel_cm = 0`), so each of the 26 small plants (grass, ferns, shrubs) costs the same 40.9 MB as a beech. A size-scaled frame of 64 to 96 texels would be 3 to 6 MB for those, so somewhere around 0.8 to 1 GB of the total is ground cover baked at tree resolution. That is an estimate; it needs the meshes' radii to be exact. Changing it changes the picture of every small plant, so it waits for someone to decide it.

The bigger number is system RAM. The atlases are stored on disk as `PIMP` files of raw RGBA8, 192 MiB each, and BC-encoded on every load, on rayon, in strips of 64 rows. Then they are uploaded in 32 MiB `write_texture` slices. A full upload is 1.72 GB, and our impostor host was reloading atlases more often than it needed to. The driver keeps its staging blocks. We think that explains most of about 18 GB of driver memory we saw in one session. "Think" is the honest word: the 32 MiB-block cause is inferred from the code and the shape of the growth, not measured slice by slice. Both references upload once from BC blocks on disk. The fix (stop the reload loop, then one persistent staging ring and `copy_buffer_to_texture`, then BC on disk) has been handed off, and as we write this we do not know whether it has landed.

The stored records themselves, for comparison, are 16 B x 4.16 M = 66.6 MB, uploaded once. The 212-byte impostor rows are budgeted at 256 MiB, and the shadow casters' rows at another 256 MiB. The records are the smallest part of the forest by a wide margin.

## Making the map Sam's

Most numbers after the first-light section are from a different map. To compare honestly against SmartImposter and its WebGPU port, we built their forest in Pulsar: `forest_ref_layout.level` is the reference's own layout, 4,007,012 trees of six types, plus 147,532 grass patches, on the reference's 60 km terrain with its river, viewed from the reference's six camera stations (`floor`, `canopy`, `ridge`, `aerial`, `high`, `far`) at 60 degrees. Four of the six tree types are stand-ins: we do not have the reference's pine, oak or birch, so the pines are aspen_A, the oaks aspen_B and the birches alder_C. That shows, and the parity work treats it as an asset gap.

Building that map found one more bug in the stored path, the kind that hides in every picture until someone asks the right question. The `far` station had no trees. It never had, in any picture we had taken of it, and we had been comparing those pictures against the reference's forest. The cull's first pass dispatches one lane per cell up to `MAX_CELLS_PER_LAYER`, which was 8,192. The reference layout's trees file has about 13,500 cells of 128 m (it is 15 km across). The last third of the forest was never tested, never listed, never drawn, and nothing counted it. The constant is 32,768 now (23 km of 128 m cells), and a file with more cells than that fails to load with the reason in the log.

![Forest canopy from above with a clearing](./assets/bench-canopy.jpg)
*The `canopy` station on the reference-layout map as captured for the parity comparison (1920 x 1080, fov 60). This and the full-clock table below are from this map, not from the 10 km forest at the top of the post.*

## What a frame costs

The editor's viewport is paced: a focused viewport whose frames only have wind and water moving renders at `viewport.ambient_fps`, 15 fps, and at 15 fps the GPU clocks down to 825 to 1965 MHz and every pass reads 4 to 6 times slower. For most of the parity work we did not notice that, and a whole pass's worth of GPU numbers had to be relabelled "ratios only". The fix was a variable read once at startup, `PULSAR_VIEWPORT_AMBIENT_FPS`, which sets this process's pacing without touching the shared editor setting. At 0 the editor ran at the display's 146 Hz and the GPU at 2670 to 2700 MHz.

The conditions for the table: RTX 4090, editor viewport about 2760 x 1225 (3.4 MP, 92% of the pixels of 2560 x 1440, measured from a window capture), TSR balanced, the reference-layout map, `far_point_pixels` 6, traced sun shadows on, GI off and texture feedback off in the benchmark project (the references have neither). Pass sums in ms over two 5 s windows. A build was running on the CPU during the first window; it moved the fps (90 to 140) and not the GPU pass sums.

| Station | `switch_pixels` 640 | 320 | Largest pass at 640 |
|---|---|---|---|
| floor | 8.2 | 13.3 / 13.4 | ImpostorGBuffer 2.58 |
| canopy | 9.8 / 9.7 | 10.0 / 10.2 | ImpostorGBuffer 4.68 |
| ridge | 9.1 / 9.1 | 8.9 / 9.0 | ImpostorGBuffer 3.26 |
| aerial | 7.8 / 8.7 | 9.2 / 8.7 | ImpostorGBuffer 2.96 |
| high | 3.8 / 4.1 | 4.1 / 3.7 | GBuffer 0.89 |
| far | 7.6 / 6.3 | 7.4 / 7.5 | ImpostorGBuffer 2.63 |

The target is 8.3 ms, 120 fps, on this card at 2560 x 1440. The viewport was 8% short of that, and most passes scale with pixels, so add 5 to 8% to read the table against the target. Then `high` and `far` pass. `aerial` is on the line. `ridge` and `canopy` are 0.6 to 1.7 ms over. The floor is 5 ms over at 320 and about on the line at 640: the difference is the 6.28 ms of grass patches drawn as near geometry from the previous section.

The impostor G-buffer is the largest pass at four of the six stations, 2.6 to 4.7 ms. At the floor, the next ones are `SunRays` at 0.98, `GBuffer` 0.76, TSR 0.55 and `GBufferClassicSources` 0.53. At the aerial station the far points are 1.22 ms. The stored cull and expansion do not appear in the top five anywhere; at the aerial station in the earlier 0.9 MP run they were 0.18 and 0.3 ms.

For what it is worth, the web reference's own numbers at the same stations, on an RTX 5080 at native 1080p, are 6.8 to 9.86 ms. Different card, different resolution, no TSR, different shading. We list them because they are the bar we were measuring ourselves against for two weeks. The columns do not line up.

There is no true 2560 x 1440 frame in this post. The editor's panel on this monitor cannot be that size, and the full-clock run used the largest viewport we could get. Before the full-clock work we had estimated 7.5 to 8.0 ms at the worst station by fitting a straight line through two internal resolutions, and that estimate was low: canopy came in at 9.8.

## What is not done

Virtual geometry renders trees badly. The near field can draw stored plants through our virtual-geometry path, from the same records, with a third run (`VgRun::FOLIAGE`) that expands only the plants that survive the cull into its rows. The expansion and the classification are built and tested on a software adapter. On trees it renders badly, and we have not written down why. So it is opt-in per layer and off on every layer we benchmark, and all the near-tree numbers in this post are the classic drawer. Fixing it is its own project.

The 3 km level resets the GPU. A 3 km forest, converted the same way (the conversion itself succeeded), resets the GPU when it loads. We have not found the cause. It sits between the 1.6 km level that never loaded as objects and the 10 km level that loads in half a second as a stored file, which makes it embarrassing as well as unexplained. Nobody loads it without asking first.

The `high` station has a grid of square seams. From 4 km up, the near forest shows square patches, some darker, some lighter, in a regular grid, with a sharp edge where a darker disc around the eye meets the lighter forest beyond it.

![The forest from high above, with a pattern of square darker and lighter patches](./assets/high-grid.jpg)
*The lower part of the `high` station's capture. The square patches in the forest are the open problem. The edge of the darker disc may be the traced reach meeting the far cover term. That is a guess.*

We do not know the cause yet. The square size looks like a cell of something, and there are several grids with cells in this post: 128 m stored cells, 31 m cover cells, 8 m traced-grid cells, 1024 m frame-origin cells. We have not measured the pattern's period against any of them. It is under investigation, and this post will not guess further.

The rest, shorter:

- We have no true 2560 x 1440 timing. The full-clock table is 92% of those pixels, plus an estimate.
- The full-clock table is on the reference-layout map with 4.0 M trees. The 4.16 M-plant 10 km forest has never had a full-clock six-station run in its converted form.
- The old 1.6 km level has not been timed again, with or without `children_of` fixed, and its converted copy has never been loaded on its own for a straight comparison.
- Atlases are still raw RGBA8 on disk and encoded at every load. The reload fix was handed off; we do not know its state.
- Impostors are not occluded by impostors. A tree hidden by a nearer impostor tree is listed, given a row and drawn; early depth makes it cheap but not free. That needs a depth pyramid rebuilt between bands and a second cull.
- The impostor drawer still reads 212-byte rows. Reading the 16-byte record in its vertex shader would take the row budget from 512 MiB (instance plus shadow) toward 30 MB, and would probably let us stop dropping the farthest band. It needs a second decode path in a drawer every other plugin shares.
- `switch_pixels` is in internal pixels, so its distance changes with the window. It should be an angle.
- Grass near the camera is stored patches of 449k triangles drawn as near geometry. It should be the GPU-placed grass, which knows how to draw a blade cheaply.
- The ground under the canopy is too bright against the reference, and the sky term did not fix it. The cause is in how the sun's light and the ground's albedo split, and we have not found it.
- The far land is darker and more saturated than the reference's. A data fix (the aerosol's absorption) closed 3 to 4 of about 30 levels; the rest is the sky model.
- One `FoliageVolume` component is meant to replace both the old foliage component and the stored one, with cell-level editing and undo over the base file. It is designed and not started.
