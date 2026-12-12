---
title: "We added one river and the viewport went black"
date: "2026-12-10"
author: ["tristanpoland"]
tags: ["rust", "helio", "water", "rivers", "aerial-perspective", "atmosphere", "wgsl", "rendering", "pulsar"]
description: "An unused water row read as an ocean at the frame origin's height, and every camera below it was underwater. How we found it, the river that exposed it, and the haze, banks and foam work that came after."
thumbnail: ./assets/thumb.jpg
---

On 10 December the viewport went black. All of it, solid black. I was flying around the test map in my own editor: going down low did it, and so did going far out from the middle.

The same thing showed up in a second editor at two of our six fixed benchmark cameras, the ones called `aerial` and `far`. Both had a river in the level that had been added that morning. Turn the river off and every camera rendered. Turn it on and some of them didn't.

The river's code turned out to be innocent, but it is where the day started, so it is where this starts.

## Why the level had no water

We have been rebuilding one map so we can compare it, camera for camera, against two open source renderers that draw it: [SmartImposter](https://github.com/SamG-Coder/SmartImposter), a Rust and Vulkan forest renderer that uses hardware ray tracing, and its [WebGPU port](https://github.com/SamG-Coder/SmartImposter-WebGPU), both by Sam ([SamG-Coder](https://github.com/SamG-Coder)) and both under the MIT licence. Same heightfield, same plants, same sun, six camera stations (floor, canopy, ridge, aerial, high, far). A separate post covers that bench. The scores below are its numbers: the average difference per pixel against the reference's render, in 8-bit levels, with the sky masked out. Lower is closer.

From the air, the reference has rivers. Ours had grass where they should have been.

The reference has no water object at all. Its terrain file, `terrain.bin`, stores two extra layers next to the heights: a 32-bit float per node for how deep the water is above the bed, and a byte per node for how near that node is to water. The native renderer carries the depth in each terrain vertex's UV channel; where the interpolated depth is over a centimetre, the hit is river bed (albedo times 0.55), and the ray generation shader shades a water surface `depth` metres above it. The WebGPU version does the same thing in raster: its terrain vertex shader lifts the vertex by the depth.

Our layout tool wrote only the bed heights into our terrain mesh, with a comment saying the depth layers weren't used. The level's old `river_0.mesh` was a textured mesh from a previous map. Nothing in the level was water.

Inside the ±11.9 km our terrain covered, `terrain.bin` has 26,893 wet nodes. The water is shallow, 0.49 m deep on average and 1.2 m at the deepest. Its surface runs from 86 m up to 409 m: a river that falls 300 m along its course, which our water plugin couldn't draw.

## What our water could draw

The water plugin draws volumes. A volume is one 256-byte row on the GPU: a box, a rest height, wave and colour parameters, some flags. Its surface is either an unbounded ocean (an FFT grid centred on the camera) or a bounded box like a lake. Either way it's one flat plane, and there are at most 8 volumes.

You could stack small lakes down the valley, but you'd run out after eight and the steps would show. Shipped engines usually make a river a spline-driven water body whose surface is a generated mesh following the course. The reference keeps it in the terrain. We went with a mesh, because it keeps water in the water plugin and any tool can write one.

### A surface from a file

A volume can now name a `.watersurface` file in `WaterVolumeComponent::surface_file`. The format: the bytes `PWSF`, a version (1), a vertex count, an index count, then four `f32`s per vertex and three `u32` indices per triangle. The fourth float is the water's depth there, unused for drawing (it comes back later). The decoder refuses a damaged file, down to a coordinate that isn't finite.

The bench tool (`ref_layout water`) writes it straight from `terrain.bin`: every terrain cell with a corner under water, split along the terrain's own diagonal, each vertex at `bed + depth - 1 cm`. The surface then comes out of the ground exactly where the reference's 1 cm test says there's water, so the shoreline is wherever the surface leaves the terrain and nothing has to compute it. Over the full 60 km map that comes to 97,912 vertices and 132,586 triangles, 3.2 MB.

The file is decoded on a SceneDB worker thread into two GPU pools that every volume shares, each with a table giving a volume's offset and count. The surface pass draws every mesh surface in the scene with one non-indexed draw over the whole index pool. For index `i`, the vertex shader `vs_mesh` checks which volume's range contains it (at most 8 tests, because there are at most 8 volumes), pulls the vertex, and places it relative to the volume's owner:

```wgsl
let v = surface_vertices[vertices.x + local];
let owner = 0.5 * (vol.bounds_min.xyz + vol.bounds_max.xyz);
let world = owner + v.xyz;
```

The CPU never learns how big any river is: the draw count is the pool's length, and an index nobody owns lands outside the clip volume. Fragments go through the same `fs_main` as the ocean: refraction from the depth buffer, Beer-Lambert absorption, in-scatter, Fresnel reflection of the sky and of screen-space reflections, a sun glint, and contact foam.

The level got one volume called `River` with the reference's optics (absorption (0.42, 0.10, 0.075) per metre, F0 0.02, no waves) and a box of 120 by 2 by 120 km around the whole map.

A mesh surface has no single plane, so it gets no planar reflection capture and no FFT crests. It also has no medium the camera can be inside. It's only seen from above, so `water_volume_contains` returns false for it and there's no underwater fog or caustics. That decision comes back in a minute.

We didn't get a clean GPU time for it. The editors were running at 8 to 15 frames per second with the GPU clocked down. Toggling the river at the aerial station, the water simulation pass read 1.2 ms, about 5% of that slow frame. Scaled to the 4.3 ms full-clock aerial frame that's roughly 0.2 ms, ocean FFT included. It's an estimate.

## The water had no haze

Building the surface pass turned up an older bug, which applied to the sea too: distant water got no haze at all, while the land next to it did.

The sky plugin builds an aerial-perspective volume, a 32×32×32 texture covering screen position and distance, with the light the air scatters toward the eye in RGB and the transmittance in alpha. The sky's composite pass applies it to everything already in the lit target. Water is drawn after that composite, so it never got any.

The volume is now a frame contract other passes can read, `helio_frame_api::lighting::sky::SKY_AERIAL`, with one shared lookup, `aerial_perspective_at` in `frame_sky.wgsl`, which the sky's composite and cloud trace now call too (two copies of it deleted). The water surface now ends with `color * a + rgb`, falling back to a 1-texel volume when there's no sky.

## The black frames

Back to the black screen.

With the river off, every camera came back, so the river looked guilty. The mesh surface was a few hours old. What found the cause was bisecting on camera height. The picture went black exactly when the eye was below the frame origin's height. At the aerial station the camera was at 888 m and the frame origin was at 1024 m: black. At 500 m: black. At 950 m: black. At 1100 m, 1600 m and 3205 m: fine. Twenty kilometres up, with the origin at 20,480 m: black again.

That origin is the large-world part of the renderer. To keep `f32` precision near the camera, Helio renders relative to an origin that snaps to a grid of 1024 m cells (`helio::camera::WORLD_ORIGIN_CELL`) and moves with the eye. So "below the origin" isn't a fixed altitude. It depends on which cell the camera is in.

The volume rows are a fixed array, and the rows past the placed volumes are all zeros. Two helper functions, `water_volume_covers` and `water_volume_contains`, decide whether a point has water over it or is inside water. They checked whether a row was bounded (`world_phase.z`), and a zero row isn't bounded, so it read as an ocean. An ocean with all its fields zero has its surface at height 0 in frame-relative space, which is the origin's height. Neither function checked whether the row had been placed at all.

The underwater pass, `underwater_fog.wgsl`, takes the first volume that contains the eye. The river's own row holds no medium, so the next candidate was the empty row after it: an infinite ocean at the origin's height, with zero colour and zero everything else. Any eye below the origin was "underwater" in that ocean, and the whole picture was drawn through its empty medium. Black.

None of that is in the river code. The bug was in the water plugin before the river existed. The river is what exposed it: it was the first scene we looked at whose only water was a bounded or mesh volume.

The fix is one function in `water_volume.wgsl`:

```wgsl
fn water_volume_live(vol: WaterVolume) -> bool {
    return any(vol.bounds_max.xyz - vol.bounds_min.xyz > vec3f(1e-4));
}
```

`water_volume_covers` returns false for a row that isn't live and `water_volume_contains` builds on it, so the underwater fog, the caustics and the surface all see no water in an unplaced row. Two private copies of the extent test elsewhere in the plugin now call it instead.

We also added a guard where the surface leaves its pass. One bad value from the water doesn't stay one bad pixel: exposure, bloom and the temporal history spread it over the picture. `water_finite` in `surface.wgsl` checks the exponent bits of each channel and replaces Inf or NaN with 0:

```wgsl
fn water_finite(c: vec4f) -> vec4f {
    let exponent = bitcast<vec4<u32>>(c) & vec4<u32>(0x7f800000u);
    return select(c, vec4f(0.0), exponent == vec4<u32>(0x7f800000u));
}
```

A bad value now costs one dark pixel. The temporary NaN probe we used to find the bug was removed.

### A test that runs the shader

The regression test, `plugins/vendor/water/feature/tests/volume_rows_gpu.rs`, compiles the real `water_volume.wgsl` into a small compute shader and runs it on a software adapter (`force_fallback_adapter`), so it doesn't need a GPU. It sets up four rows: a zero row, a river given as a mesh whose box covers the whole map, a 20 m lake, and an ocean. Then it asks each row about two points: an eye at (500, -136, 300), below the origin and far from the lake, and a point one metre under the lake's surface. Each answer comes back as four bits (covers, contains, live, mesh), and the asserts read about how you'd expect:

```rust
assert_eq!(at(0, p), 0, "a zero row is no water at all (point {p})");
assert_eq!(at(1, p) & 3, 0, "a mesh surface has no flat surface or medium (point {p})");
assert_eq!(at(2, 1), 4 | 2 | 1, "a point in the lake is in it");
assert_eq!(at(3, 0), 4 | 2 | 1, "an ocean covers and holds everything below the eye");
```

It fails against the old functions, where the zero row "contains" the eye. If the machine has no software adapter, the test prints a skip marker and returns.

While the fixed build wasn't yet verified, we turned the River off in the bench level on disk so that nobody else would hit the black screen in the meantime.

### What we checked by hand

The test covers the functions. On the fixed build we also flew the reported cases again: the camera 3 m above the river, then 0.3 m above it, then under the river surface. Then 70 km out, past the edge of the 60 km terrain. Then 20 km up and 60 km up, where the origin's cell is far above the river's height. All six stations. Last, we flew back into the river views after being in a black frame, to make sure the temporal history recovered on its own instead of holding onto the black.

All of them rendered. We don't have a screenshot of the black frame from before the fix, which is awkward for a post with this title.

## How it looked at the end of the morning

The level changed in other ways that morning: the terrain now reaches ±60 km like the reference's (at 11.9 km, our skyline had been the cut edge of our mesh), it has the reference's rock, scree and snow zones, and the haze has less aerosol near the ground (0.004 per km with a 6 km scale height, against the reference's 0.002). Those belong to the bench post. With the river on:

![Three panels from the aerial station, top to bottom: ours at the start of the session, ours at the end of the morning with the 60 km terrain, the mountain zones, the lower haze and the river on, and the reference renderer. In the reference the river corridors are open water with pale banks; in ours they are almost entirely hidden under the forest](./assets/aerial_start_end_reference.jpg)

The river is in there, and you can hardly see it. From this grazing view our crowns close over channels 10 to 30 m wide. Our stand-in species are bigger (the oak 1.64 times wider, one beech 14% taller), and the reference paints pebble bars and mud along its banks, which our ground had no layer for.

![Three panels from the far station, top to bottom: ours at the start, ours at the end of the morning, and the reference. The mountains on the right are now present in ours but are paler and flatter than the reference's warm brown rock](./assets/far_start_end_reference.jpg)

And our far mountains are lavender and flat where the reference's are warm and brown.

## Haze in colour, without dual-source blending

Our first theory for the lavender was the composite. It scaled the scene by one grey transmittance, the mean of the three channels, in a single blend: `dst × alpha + src`. The air takes blue first, though. At 30 km and about 0.7 km up with our haze, the real transmittance is roughly (0.76, 0.62, 0.36) against a grey 0.58. With the grey value, distant rock loses 24% of its red and keeps 61% too much blue. The reference applies `exp(-βt)` per channel.

The one-pass way is dual-source blending, a second fragment output the blend unit uses as a per-channel factor. That's a device feature (`DUAL_SOURCE_BLENDING` in wgpu) our device doesn't request, and the engine has to run on Quest, Android and the web, where you can't count on it.

So it's two draws with ordinary blending, in the same render pass on the same target:

1. `fs_attenuate`, blend `(Zero, Src)`: `dst × src`. It writes the per-channel transmittance (multiplied by the clouds' clearance), so the lit scene is scaled per colour. It writes 0 on sky pixels.
2. `fs_composite_add`, blend `(One, One)`: `dst + src`. It adds exactly what the single draw used to add: the air's light, the clouds, and the sky wherever nothing was drawn.

The aerial kernel in `atmosphere_luts.wgsl` now writes a second 32³ `rgba16f` volume (256 KB) with the per-channel transmittance. It's published as `SKY_AERIAL_TRANSMITTANCE` and read through `aerial_transmittance_at`, which uses the same slice mapping as `aerial_perspective_at`. The water surface reads it as well, since it composites itself. The old single draw is still there for the off position of `sky.aerial_colour_transmittance`, which is on by default.

On paper the extra draw costs a read and a write of the lit target per pixel: at 1.65 MP (2560×1440 with the upscaler on balanced) about 26 MB, around 0.03 ms of bandwidth on an RTX 4090. Measured, in an editor paced at 15 frames per second (see the note at the end), the scope covering it read 0.32 / 0.34 / 0.36 ms with the setting off and 0.31 / 0.37 / 0.32 ms with it on, which is within the noise.

It did what it was supposed to do. On the far mountains red went up and blue went down. But only a little: the sRGB mean of the far mountain crop went from (147, 161, 173) to (150, 161, 172). The reference is (183, 186, 194). At these distances most of the pixel is the air's own light, so making the transmittance under it more accurate barely moves anything. Against the reference, the `far` station actually got worse by our metric, 35.98 to 37.50 with the sky masked out, and a second capture gave 37.35.

We kept it on. It's the physically correct behaviour, it costs nothing we can measure, and a worse score here mostly tells us the error is somewhere else. You can argue with that last point, and we're not completely sure of it. What we found next supports it, though.

## The aerosol was absorbing 45% of the light

Look again at the reference's haze, reading its code (`main.rgen`) this time instead of its pictures:

```
col * T + hazeColor(dir) * (1 - T),   T = exp(-((5.8, 13.5, 33.1) + 2) × 1e-6 /m × t)
```

That's Rayleigh at sea level plus 2×10⁻⁶ per metre of aerosol, at constant density. The aerosol in it only scatters. `hazeColor` is a fixed pale blue, 0.95 × (0.47, 0.58, 0.72), with a forward lobe around the sun.

Ours integrates in-scattering through the atmosphere. The bench's aerosol was 0.004 per km of scattering and 0.0033 per km of absorption. That's a single-scattering albedo of 0.55: of what the aerosol intercepts, 45% is absorbed instead of being scattered toward the eye. It's a value in the bench level's atmosphere settings.

The measurement that pointed at it was a ratio. On the `far` station, mountain brightness divided by horizon-sky brightness is 159.7 / 197.5 = 0.81 in ours and 185.9 / 230.3 = 0.81 in the reference. The far land sits in the same relation to the horizon in both, so the in-scatter and the colour transmittance weren't the gap (the previous section fixed a real error, just not this one). The gap was the horizon sky itself. Ours was (175, 202, 221), darker and more saturated than the reference's (221, 232, 241). The zenith was 171 against 227.

An absorbing aerosol darkens and saturates exactly that: the horizon and every distant haze. The reference has none. We set `mie_absorption` to 0.00044 per km, a single-scattering albedo of 0.9, which is the usual value for a clear continental day. The reference's is 1.0; we stopped short of it because real aerosol does absorb some light.

![Three panels of the far station's mountains, top to bottom: ours with the aerosol absorbing (single-scattering albedo 0.55), ours with it at 0.9, and the reference. The change is small: the far ranges and the horizon are slightly lighter in the second panel](./assets/far_absorption_before_after_reference.jpg)

![The same comparison from the aerial station: absorbing aerosol, single-scattering albedo 0.9, reference. The far ridge and the haze over the forest are a little lighter; the reference's sky and mountains are still much brighter and warmer](./assets/aerial_absorption_before_after_reference.jpg)

Measured on the same build with one restart in between:

| Station | No-sky before | No-sky after | Sky before | Sky after |
|---|---|---|---|---|
| floor | 61.76 | 61.74 | 75.43 | 72.18 |
| canopy | 46.24 | 46.32 | 31.80 | 27.92 |
| ridge | 43.63 | 43.89 | 39.38 | 35.48 |
| aerial | 32.49 | 31.86 | 8.16 | 5.86 |
| high | 26.20 | 25.20 | n/a | n/a |
| far | 37.38 | 36.77 | 41.62 | 38.17 |

The sky got closer at every station that has sky in it, by 2 to 4 levels. The land at the distant stations got closer by 0.6 to 1.0; ridge got slightly worse (0.26). The far mountains went from (150, 161, 172) to (153, 164, 175), and the horizon from (175, 202, 221) to (180, 206, 224).

That's 3 or 4 levels of a gap of about 30 on the mountains. We kept it. The rest is the clear sky's own brightness and whiteness. The reference paints its sky and haze as fixed colours, and ours computes them from a physical atmosphere at exposure 1. Closing that is a question about exposure or the sky model for the whole picture (the floor station is already too dark relative to the sky), and it's not something to fix in the haze. We haven't decided what to do about it.

## River banks from the reference's other layer

The second layer in `terrain.bin`, the byte for how near a node is to water, is what the reference uses to shade the banks. Pebble bars between 0.9 and 0.97, mud between 0.66 and 0.86, wet grass between 0.2 and 0.55, and darkening of the wet ground above the waterline.

The layout tool now writes that layer into the terrain's `uv1.y`. A new terrain material (115 nodes) adds the three layers with the reference's thresholds and noise, plus the darkening as `mix(1, 0.62, smoothstep(0.86, 1, bank))`. Pebble and mud are flat placeholder colours because we don't have a scan of either.

![Three panels from the high station looking down on the forest, top to bottom: ours before the banks (the river is drawn but cannot be seen), ours with the banks (the river corridors read as pale lines through the trees), and the reference, which also shows white water on the rapids at the top right](./assets/high_banks_before_after_reference.jpg)

That's the first time the rivers are clearly visible in ours from above. The pale line is mostly the banks, with the water being 10 to 30 m wide and partly under crowns. The reference also has white water on its rapids.

## The white zigzag

The reference's rule for white water on a river is one line in `main.rgen`:

```
foam = smoothstep(0.14, 0.02, waterDepth) × lace noise,   mixed in at 0.6
```

Water shallower than 14 cm starts going white, and under 2 cm it's fully white. Our `.watersurface` vertices already carried the depth in their fourth float. So `vs_mesh` passed it through as a vertex output, `fs_above` raised the foam source to `smoothstep(0.14, 0.02, depth)` on mesh surfaces, and the existing foam material turned that into lace.

From the high station, every bank turned into a dotted white line:

![Three panels from the high station: ours before white water, ours with the depth-based foam (every river edge is a dotted white line, on both banks, along every channel), and the reference, where only the rapids are white](./assets/high_whitewater_before_after_reference.jpg)

The mesh's edge vertices are at depth 0, so the shallow band runs along every shore, and from up here a band a metre or two wide fills whole pixels. That alone might have been fixable with a tighter threshold. Then we looked at it from the ground:

![Two panels of the hero_river showcase camera at ground level, beside the river; the labels "before" and "after" belong to an unrelated lighting comparison, and both panels have the foam on. A solid white zigzag runs across the river, its corners at the river mesh's vertices](./assets/hero_river_zigzag.jpg)

That's the river mesh's triangulation, drawn in foam. The depth is interpolated per vertex across triangles that are about 50 m on a side. Any triangle with a 0-depth vertex on the bank is "shallow" over tens of metres of its area, so the foam fills a wedge from the bank to the far vertex, and the wedges alternate along the river. The reference doesn't have this problem because it evaluates depth per ray hit, against a terrain grid of 3 m cells near the camera.

We removed it: the vertex output, the depth plumbing and the foam term. `surface.wgsl` went back to exactly what it was before. Doing it properly needs depth per pixel, meaning the surface height minus the terrain height under that pixel, either from the scene depth or from a bed heightfield stored next to the `.watersurface`.

An uncommitted version of that now sits in the water plugin's working copy. It reconstructs the ground behind the water fragment from the depth buffer and takes `surface.y - bed.y` as the depth, with a threshold on the volume, `shallow_foam_depth` (0.14 gives the reference's numbers), defaulting to 0, off. We have no capture of it yet, so we're not showing anything or claiming it works. The depth buffer behind a pixel isn't always the bed: a leaf or a rock in the water will look like shallow water to it. We'll find out how much that matters when we look.

One more self-inflicted problem from this stretch: an agent editing the water shader through a PowerShell string got an escape sequence wrong and left a control character in `surface.wgsl`, the water surface shader. The editor reads its shaders from disk, so the next one started on that tree just sat on its loading screen. About ten minutes later it was found and fixed, and the water shader test now runs before every rebuild. Not the last time an edit through a shell string will bite us.

## A note on the GPU times

Every GPU time above came from an editor paced at 15 frames per second: a focused viewport whose only moving things are wind and water runs at `viewport.ambient_fps`, which defaults to 15, and the GPU sat between 825 and 1965 MHz. There's now an environment variable, `PULSAR_VIEWPORT_AMBIENT_FPS`, read once at startup and never saved, to lift that for one process. At 0 the editor ran at 146 Hz with the GPU at 2670 to 2700 MHz, and with a viewport of about 2760×1225 the whole frame's passes summed to 7.8 and 8.7 ms at `aerial`, 3.8 and 4.1 ms at `high`, and 7.6 and 6.3 ms at `far`. We haven't measured the river alone at full clock.

## What is not done

- The river is mostly hidden from the aerial station. Our crowns close over the channels, because our stand-in species are wider than the reference's.
- White water. The per-vertex attempt is gone. A per-pixel version is uncommitted, off by default, and hasn't been looked at.
- The far land's brightness. The aerosol fix closed 3 or 4 of about 30 levels on the far mountains. The rest is the clear sky's brightness, which is a decision about exposure or the sky model that we haven't made.
- The aerial volume's near slices. The 32 slices are spread over the whole range to the horizon (1238 km from 0.9 km up), so only four of them fall in the first 15 km. With the square-root slice mapping, the in-scatter at 1 km is read as if it were at about 1.3 km, which is 30% too much. That's a smaller error than the grey transmittance was. It isn't fixed.
- A mesh river can't be entered. No underwater view, no caustics, no planar reflection. A river 0.49 m deep on average doesn't need them. A deep mesh lake would.
- Banks are flat colours. No pebble or mud textures.
- The frame origin and materials. A material graph that reads `world_position` gets it relative to the frame origin, so a noise or altitude computed from it jumps when the camera crosses a 1024 m cell. The new mountain material takes every world coordinate from the mesh to avoid that. The old lawn's patch noise still has the flaw. It's the same origin that was behind the black screen, and it would be good to stop running into it.
