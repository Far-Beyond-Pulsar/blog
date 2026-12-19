---
title: "Every light in Helio now goes through one path"
date: "2026-12-18"
author: ["tristanpoland"]
tags: ["rust", "helio", "pulsar", "rendering", "lighting", "shadows", "restir", "path-tracing", "wgsl"]
description: "Our outdoor test scene had no shadows on the ground and the regression suite was guarding it. Helio had four ways to light a pixel. We replaced them with one: a light tree on the GPU, resampled light choice, and occlusion rays that every tracer answers."
thumbnail: ./assets/thumb.jpg
---

This is one of a set of posts about what went into Pulsar this week.

- [We joined a full project from an empty folder](/2026-12-18-joined-from-an-empty-folder): how a second editor gets the project, and why it can't touch anything until it has it.
- [Moving an object took 150 ms to show up on the other screen](/2026-12-18-150ms-to-move-an-object): what happens once you are both in the same level.
- [Everyone in the same Blueprint](/2026-12-18-everyone-in-the-same-blueprint): sharing graphs and other editors' documents.
- [Editing one object shouldn't stop the whole scene](/2026-12-18-editing-one-object): writing one object while the frame reads the level.
- [It took 57 files to move an object while the frame reads it](/2026-12-18-57-files-to-move-an-object): why the editor needed per-row writes, the readers that had to change, and what it costs.
- This one: the renderer's lights and shadows, rebuilt around one way of choosing a light.

On 1 December our rendering regression suite stored an image of its outdoor scene. It is a small forest: thin brown trunks, leaf cards overhead, a few pale buildings behind, a flat olive ground and a clear sky with a sun in it. There is not one shadow on the ground. Hundreds of leaves hang between that ground and the sun, and the ground under them is one even colour from the camera to the tree line.

The suite compared every later build against that picture. If a change had given the forest its shadows, the case would have failed.

![A forest of thin trunks with leaf cards on flat olive ground under a blue sky. The ground has no shadows at all](./assets/outdoor-before.png)

That was the worst picture in the set, and the explanation turned out to be two things stacked. The scene's sun was set up without a shadow map: the example's helper filled its `shadow_index` with `u32::MAX`, which means "none". And the old lighting path only shadowed a light that had a map. So the scene never asked and the renderer never offered. Nobody had noticed, because an image suite can only say that a picture has not changed.

On 16 December the same camera, after the work this post is about, looked like this.

:::compare
![1 December: no shadows on the ground](./assets/outdoor-before.png)
![16 December: the sun's visibility is traced at every pixel](./assets/outdoor-rays.png)
:::

The second picture is darker partly because a change to the tone curve landed on our main line in the middle of this work. The shadows are the part that belongs here. They come from the sun's visibility being traced at every pixel, which is the rule for every directional light, whatever any shadow setting says.

A note on the pictures before we go on. Most renders here are the suite's own stored references, which it keeps at 320 pixels wide, scaled up three times for reading. Where an edge looks soft, check that against the scale before blaming the renderer. Some we captured again on 18 December, at full size and on an RTX 4090, mostly as raw scene colour (no exposure, no tone curve) so they sit fairly beside the path tracer. All timings are from one RTX 3060 in release builds at 1280x720 unless a line says otherwise.

## What was there

Helio is the renderer in Pulsar. It knows the frame (views, draw phases, the G-buffer, the lighting inputs, the graph) and knows no object kind. Lights, meshes, voxels, sky, fog, water and foliage are plugins that bring their own data and passes. That split is why a lot of what follows is about contracts. A light is a plugin's business, and so is a glowing mesh, and the renderer has to light a pixel from both without knowing what either is.

Before this work there were four places that computed direct light.

The deferred lighting looped over the lights of the pixel's 16 pixel tile. For each it multiplied the incident light by the BSDF and by a shadow atlas lookup, then by a short march through the depth buffer for contact shadows (16 steps, half a metre), then, for the first 32 slots of the tile, by the voxel terrain's own visibility. The sun got terrain and cloud shadows only if its direction matched the one stored in a texture, to within a dot product of 0.99999. A second sun got none. Lights contributing under 0.002 were skipped, which is harmless for one of them and wrong for ten thousand. A surface with subsurface scattering let 30% of the light past its own shadow.

The second was a stochastic many-light estimator we had built earlier, a separate pipeline you could select instead of the deferred one. It had its own copy of the light row, its own falloff, its own BRDF, its own decode of the G-buffer, the deferred shadow code copied line for line, its own contact trace (a different algorithm from the first one), its own history and filters and its own noise texture. All of its GPU tests were marked `#[ignore]`.

The third was a forward shading function for transparent things, with a 64 slot light list and no shadows at all. The fourth was at ray hits: global illumination and the reference path tracer asked a light sampler for one light and traced one occlusion ray.

Under those sat three shadow systems (the shadow atlas and its cascades, the terrain's private walks with a paged clipmap for the sun, and ray traced occlusion for hits only) and three denoisers. The light sampler that the ray hits used was a grid of six nested levels centred on the eye, between 32 metres and a kilometre wide. Lights with a range over 32 metres, or further than a kilometre away, went into a global list that every shading point weighed. On a city or a planet the global list is the light list.

And the data itself stopped early. A light component had an `Area` type, a source radius, a source length, an IES profile and a light function material. The GPU row had none of the shape. `Area` was mapped to `Point`. There were no rectangle, disk, sphere or tube lights anywhere in the renderer.

Glowing surfaces were the last gap. An emissive mesh lit a pixel only when one of the global illumination rays happened to hit it. Small bright emitters flickered.

## What we read first

Most of the pieces we needed have been worked out by other people, and worked out well.

The core idea for the pixels is ReSTIR DI (Bitterli and others, SIGGRAPH 2020), with NVIDIA's RTXDI SDK as the production form. A pixel draws a handful of candidate lights from a cheap distribution, keeps one by resampled importance sampling against what it would contribute if nothing blocked it, traces one ray to it, and then borrows the kept samples of its own past frame and of its neighbours. The cost per pixel does not grow with the number of lights. The part we leaned on hardest later is pairwise multiple importance sampling (Wyman and Panteleev, HPG 2021), which is how you combine neighbours' samples without paying a ray for every one of them. More on how that went.

RTXDI draws its candidates from presampled tiles of lights chosen by power. That is coherent and fast, and blind to distance: looking at a city from a hill, most candidates are lamps that cannot reach you. ReGIR (Boksansky, Jukarainen and Wyman) fixes that with a grid of small reservoirs in world space, which has a fixed extent. Conty Estevez and Kulla's light BVH (HPG 2018), in the form pbrt-v4 implements it, descends a tree over the lights by each node's likely importance to the point. It costs a logarithm, it has no extent, and the probability of any light can be recomputed afterwards by walking its path. That last property is what you need to combine light sampling with BSDF sampling, and it decided the choice.

For shadows of the sun, NVIDIA's SIGMA denoiser and the ratio estimator of Heitz and others (2018) gave us the shape: trace the visibility, keep the unshadowed lighting analytic, filter the ratio of the two. For shaped lights without rays there are linearly transformed cosines (Heitz and others, SIGGRAPH 2016). For the culled light list on hardware with no rays, Drobot's z-binning from Call of Duty. For noise, the spatiotemporal blue noise of Wolfe and others.

One thing all the mature renderers agree on is that there is one sampler interface for every light they know, and that the dominant directional light is kept out of the lottery.

## The design

We wrote it on 30 November. The decisions that mattered:

The frame owns how a light is chosen. Every light kind publishes its lights as records, and the frame builds one tree over all of them. A plugin only evaluates the light the tree chose, and answers, when asked, how likely a ray that hit its light was to have been sampled.

Suns and moons are not in the pixels' reservoirs. Each is sampled at every traced pixel on its own. The reason is a known weak case of ReSTIR DI: with one kept sample per pixel, a bright light and many weak ones compete, and in the sun's shadow the unshadowed estimate still prefers the sun, so the lamps that are actually lighting that pixel are rarely kept. Daylight is the common case of every outdoor scene, so this one could not be left to chance.

Emission counts exactly once, with multiple importance sampling from the first day. An emitter in a mirror is exactly where light sampling is at its worst, so dropping the reflection ray's emission (the easy way to avoid double counting) loses the emitter there.

There is one shadow path. A consumer writes an occlusion ray into a stream and every tracer answers it: meshes through the acceleration structure, the voxel terrain through its own walk. The terrain's private shadow system would be deleted once the tracer had been shown to cost no more.

And the closed form stays available as a setting, for scenes with few lights and for hardware that cannot trace rays.

![A diagram. The lights plugin, the meshes plugin and any later kind publish light records into one light tree built by the frame. A light is chosen and its owner asked for a point on it. Ray hits, local lights at pixels and suns at pixels use the same code. Occlusion rays are answered by every tracer. A denoiser and the deferred composite finish the frame](./assets/one-path.svg)

## Measuring first

Step 0 built the cases before any renderer code changed. The main one is a city two kilometres across at night with street lights, half point and half spot, at 1,000, 10,000 and 50,000 lights. The total power is fixed, so each lamp is fainter as there are more of them. Camera still, direct light only. The reference for each is Helio's own path tracer at one bounce over 2,400 frames, the same tracer we used for [global illumination against a path tracer](/2026-12-05-global-illumination-against-a-path-tracer).

Against that reference the old path read 0.633 of the reference brightness at 1,000 lights, 0.812 at 10,000 and 0.866 at 50,000, with mean relative errors of 0.419, 0.563 and 0.544. The city was a third too dark at its sparsest. The old tiled loop capped a tile at 64 lights over tiles with no depth limit, so a tile looking down a street held every lamp along it and dropped the rest. That loop was going to be deleted, so the number stands as its baseline.

We require a reference case to print the settings it ran with into its own log.

Step 0 also timed one occlusion ray from every visible pixel through every tracer on the voxel meadow, to know whether the terrain's private sun path could ever be replaced. At one camera pose a ray from every pixel cost 1.43 ms against the 1.66 ms the terrain was already spending. On an Earth sized planet it cost 3.30 ms against 1.76. So the answer on the meadow was yes, and on a planet it was "trace a quarter of the pixels" (0.94 ms) or fix the walk. At another pose on the meadow the two were simply level, 1.85 against 1.88.

## The groundwork

### One hash and our own noise

There were at least six copies of the same integer hash in the shaders, under different names, in different plugins. They are now one snippet the frame owns. Our ownership checker flags any WGSL function containing all the large constants of another owner's function, which is how you tell a hash apart however it is spelled.

We generated our own blue noise masks, 128x128x64, because the licence on the published textures was not something we could settle. Void-and-cluster for the scalar mask, a swap optimiser for the two component one. The scalar mask's low frequency power came out at 0.0013 in space and 0.039 in time against white noise at 1. The vector mask is weaker in time (0.216) and takes about four minutes to generate, so we commit the 3 MiB result.

The resampling code does not use them. A mask's stratification does not survive resampling many candidates down to one, so the direct pass hashes its own numbers.

### Shapes

Then light shapes went into the data: sphere, rectangle, disk and tube, in a row that grew to 160 bytes. Each gets a sampled form (spherical rectangle sampling from Ureña, Fajardo and King for rects, the cone for spheres) and a closed form through linearly transformed cosines, with a fit table we generated ourselves from the frame's own BRDF. The GPU test compares the sampled integral against a quadrature. A rectangle reads 2.245148 against 2.245148, a sphere 5.461986 against 5.461993, a tube 7.032867 against 7.031187.

### The specular and diffuse lobes

The diffuse lobe's share has to be consistent with the specular lobe, or a white dielectric seen at grazing returns more light than it receives. We fitted the lobe's directional albedo ourselves (a degree 5 polynomial in three variables, 56 terms, within 0.0048 of quadrature), coupled the diffuse lobe to it in the reciprocal form of Kelemen and Szirmay-Kalos, and added multiple scattering compensation in Fdez-Agüera's form. The white furnace test reads 0.9971 to 1.0021 for dielectrics across 26 surfaces and five view angles, and 0.9928 to 1.0037 for metals.

## The tree

The grid went. In its place every kind writes one 48 byte record per light: the box of the emitting shape, its power, its range, the axis and two cones for which way it emits, a stable id and a space slot. The frame sorts them by Morton code on the GPU, builds Karras's hierarchy over them, and computes each node's bounds level by level. It does that only when the set of lights changes. A moved light refits its ancestors. A shift of the frame's origin shifts every node and record.

A shading point walks down from the root, and at each node asks how much each child could matter. The importance is Conty and Kulla's bound in pbrt-v4's form, with two additions of ours. A node whose box is further away than the longest range under it gets zero, so a street lamp a kilometre off costs nothing. And each node carries a 64 bit mask of the spaces its lights live in.

This is the descent, from `light_tree.wgsl`:

```wgsl
for (var level = 1u; level < 128u; level++) {
    let n = light_tree_nodes[node];
    if (n.second & LIGHT_TREE_LEAF) != 0u {
        return LightTreeChoice(n.first, n.second & ~LIGHT_TREE_LEAF, probability);
    }
    let a = light_tree_importance(q, light_tree_nodes[n.first]);
    let b = light_tree_importance(q, light_tree_nodes[n.second]);
    let sum = a + b;
    if !(sum > 0.0) { return light_tree_none(); }
    if scale < 1e-4 {
        u = light_query_uniform(q, 16u + level);
        scale = 1.0;
    }
    let p_left = a / sum;
    if u < p_left && a > 0.0 {
        node = n.first;
        probability *= p_left;
        u = min(u / p_left, 0.99999994);
        scale *= p_left;
    } else {
        if !(b > 0.0) { return light_tree_none(); }
        let p_right = b / sum;
        node = n.second;
        probability *= p_right;
        u = min(max(u - p_left, 0.0) / max(1.0 - p_left, 1e-30), 0.99999994);
        scale *= p_right;
    }
}
return light_tree_none();
```

Two things in there are worth a sentence. One random number steers the whole walk: after choosing a side, `u` is stretched back over the unit interval and used again. Each stretch eats some of its precision, so `scale` tracks how much is left and a fresh number is drawn when it runs low.

The other is that the walk can end with no light. A parent's bound can be nonzero where neither child's is, because boxes are looser than what they contain. That is allowed. The probabilities then sum to a little under 1 and the estimate stays unbiased, since any node above a light that reaches the point gives that node a nonzero importance.

The test for this draws 200,000 choices at each of four points among 3,000 records and compares the frequencies with the computed probabilities by chi-square. Another puts 100,000 lights over 50 kilometres, eight cities with roads and floodlights, and checks the sampled estimate against the brute force sum within five standard errors.

The cost, per batch of one path per pixel in the reference view:

| lights | old grid | tree |
|---:|---:|---:|
| 1,000 | 7.6 ms | 12.9 ms |
| 10,000 | 82.0 ms | 25.4 ms |
| 50,000 | 435.6 ms | 61.9 ms |

At a thousand lights the tree loses. The grid only looped over the few lamps a point could see, which is cheaper than two 64 byte reads and two importance evaluations at every level. Past that the grid's loop grows with the lights and the tree's does not, and the tree also has no edge of the world.

## Emitters are lights

A glowing mesh section is now a light. It goes into the top tree as one record with a second tree underneath it, over its triangles, in the object's own space. A moving emitter moves its top record and its transform. The bottom tree is rebuilt when the mesh or the material's emission changes and never because something moved.

Two choices here were worth testing hard. The tree needs a number for how bright each triangle is, so the meshes plugin bakes it: the material's own shader program runs at 16 stratified points per triangle and the mean is stored. It is tempting to shade with that mean too, since it is already there. The test is a sign one metre wide, bright on its left half and dark on its right, hanging over two points. With the emission evaluated at the sampled point the estimate matches a fine quadrature within 0.7 standard errors at both points. With the mean it is 45 and 49 standard errors off, too dark at one point and too bright at the other, because every triangle then lights both points alike. So shading takes the exact emission at the point, and the mean only decides where to look.

The second is how to pick a point on a triangle. Uniform by area has a density that grows without bound as the receiver gets close to the triangle, so a sample taken right beside a light panel lands with an enormous weight. In the closed room case that shows as soft bright spots on the ceiling beside the panel's 4 cm edges, with the worst tile at 0.0349 against an allowed 0.0086. So we use Arvo's uniform solid angle sampling inside pbrt-v4's bounds, which reads 0.0061.

Emitters also had to survive the acceleration structure's culling. A panel two kilometres away is dropped from the traced set and still lights a point beside it: 10.756 measured against 10.718 by quadrature.

This is a frame from the closed tunnel scene, lit only by glowing panels, stored on 1 December. At that point the emitters were in the tree but the pixels did not yet sample it, so what you see is what the global illumination rays happened to meet. The path tracer is on the right.

:::compare
![The pixels get emitter light only through the indirect rays: blotchy green patches on walls, floor and ceiling](./assets/tunnel-before-direct.png)
![The same view in the path tracer: smooth falloff from the panels](./assets/tunnel-reference.png)
:::

We went back and shot it on the merged build on 18 December, this time on an RTX 4090. Both pictures here skip exposure and the tone curve, so they can be compared directly. Real time is on the left.

:::compare
![The same tunnel on 18 December with the direct pass on: smooth light along the walls and floor](./assets/tunnel-now.png)
![Path tracer on the same build](./assets/tunnel-now-reference.png)
:::

The green blotches are gone, and over eight frames it reads 0.976 of the path tracer with a mean relative error of 0.030.

The two far panels are smaller than a pixel from this camera and the capture has no anti-aliasing, so they drop out of the real time image.

## Reuse, and what a sample is

With the tree in place the plan for the pixels was: draw some candidates per pixel, keep one, reuse it over time and between neighbours.

A light sample has to be reusable at another pixel, and the obvious way to report one does not allow that. Say the sampler reports "the point on the light" as two 16 bit numbers, the random numbers it used. The mapping from those numbers to a point depends on where you are looking from: a rectangle is sampled by the solid angle it covers from the receiver, a sphere by its cone as seen from the receiver. Hand the same two numbers to the pixel next door and you get a different point. Every reservoir reused that way would be silently biased, and nothing would crash.

So a sample's point is stored in the light's own coordinates: a position across a rectangle, a direction from a sphere's centre, a triangle and barycentrics on an emitter. It follows the light when the light moves. A second kind of query asks a plugin "what does your light number N send from this point of itself to this receiver", with no tree walk.

A reservoir is 36 bytes: which light, which point on it, the weight, the target it was weighed against, how many samples it stands for and where the receiver was. The pairwise weight itself is short:

```wgsl
fn reservoir_pairwise(m_self: f32, p_self: f32, m_other: f32, p_other: f32, share: f32) -> f32 {
    let mine = m_self * p_self;
    let denominator = mine + m_other * p_other;
    return select(0.0, share * mine / denominator, denominator > 0.0);
}
```

We capped a reservoir's history at 8 frames. The design had said 20 times the candidate count, which in our units would have kept one sample alive for up to 160 frames, far longer than the denoiser's 32 frame memory.

The old many-light pipeline was deleted before this pass was built, whole, with its examples and its two pipeline ids migrated so a level that named it still opens.

## Rays and memory

The first matter is bias. Our design said pairwise weights let you combine neighbours without tracing a ray per neighbour. That holds only if a neighbour could have produced the sample. But we kill a candidate that fails its shadow ray before anyone reuses it, so a neighbour's reservoir only ever holds samples it can see. Counting its unshadowed target then gives it credit for samples it could never have produced, and the image goes dark where a neighbour is shadowed from a light that this pixel sees. We now trace those rays: two per neighbour, which also means the winning sample's visibility is already known at the end.

The second is memory. A reservoir is small, but with each light kind evaluating its lights in a pass of its own, every light query is a 32 byte row with a 32 byte answer, and every ray 48 bytes. At 8 candidates a traced pixel would carry 1,512 bytes, which is 1.4 GB at 720p and 3.1 GB at 1080p.

The renderers we had read evaluate candidates inside the same kernel that resamples them. So each light kind registers its evaluation as a piece of WGSL with a list of its bindings, and the frame composes a kernel from whatever kinds are present. A project without the meshes plugin has no emitter code in the shader at all. Per traced pixel memory is 520 bytes, the same at any candidate count, and parity tests check that the inline evaluation gives the same answer as the batch pass for every light type.

## Suns get their own rays

For each of the brightest directional lights (four by default) a traced pixel picks a point on the disc and sends one ray. What gets denoised is a pair: the light that would arrive with and without the blocker. The composite multiplies the analytic lighting by their ratio:

```wgsl
fn denoise_visibility_ratio(out0: vec4<f32>) -> f32 {
    if out0.y <= 0.0 {
        return 1.0;
    }
    return saturate(out0.x / out0.y);
}
```

Highlights and shading therefore carry no noise, and where the shadow is uniform across the filter the result is exact. The filter's width comes from how far away the blocker is and how large the disc is, so a shadow stays tight where an object touches the ground and spreads for something high up.

This was the test we built for it: a pillar standing on matte ground and, to the right, a block held well above it.

:::compare
![Real time, raw colour: soft shadows at the pillar's foot and under the floating block](./assets/penumbra.png)
![Path tracer: a hard shadow at the pillar's foot and a solid dark core under the floating block](./assets/penumbra-reference.png)
:::

Both written as raw scene colour, the real time image reads 1.000 of the path tracer with a mean relative error of 0.047.

The two differ where the blocker is close: the filter rounds off the sharp foot and lifts the darkest part of the core.

The shadows are no longer tied to the sun matching a stored direction within 0.99999. A directional light is found by its id. The sky plugin takes the sun its atmosphere names instead of "the first directional light", and a second sun gets a shadow like the first.

Traced pixels for the local lights default to one in each 2x2 block. The suns trace every pixel. We tried the block for both, and on the voxel forest, at a camera that had just turned a full radian so that much of the screen was new, the count of speckled pixels per frame went from about 12 to 42. Distant foliage edges against a sun cannot be shared between four pixels without showing it.

## Turning it on

The composite stopped looping over local lights. It adds the denoised diffuse and specular, and adds each sun's analytic term times its visibility. On the city, in the resampled path, the deferred lighting's own time fell from between 2.6 and 6.0 ms to 0.135 ms at every light count. The closed form loops, and its deferred time grows with the lamps.

And the frame got much slower.

| city | old loop, whole graph | new path, first version |
|---:|---:|---:|
| 1,000 lights | 4.8 ms | 41.2 ms |
| 10,000 lights | 4.0 ms | 82.0 ms |
| 50,000 lights | 6.8 ms | 235.1 ms |

The old loop was cheap because it was not doing the work: no shadows for any of these lamps, a cap of 64 a tile, and faint ones skipped. Between 87 and 92% of the time was drawing candidates. Every pixel walked the tree 8 times, each walk a chain of dependent memory reads that no two neighbouring pixels share.

The design had named this risk and written the fallback down with a condition: measure the descents first. So we had.

## Sharing the walk

Instead of each pixel walking the tree for itself, each tile of 8x8 traced pixels now draws 32 lights once, using the tile's bounding box as the receiver, and each pixel picks its 8 candidates from that set. Where a tile straddles a depth edge (the far side more than 1.5 times the near) it splits into a near and a far box, 32 each, so a tree trunk in front of a distant wall does not poison both.

The box version of the importance function has to stay conservative, since a light that any pixel of the tile could receive must have a nonzero chance. It drops the receiver's normal entirely and widens the emission cone by the box's radius. A test lights a tile with opposing normals and an eleven fold depth jump and checks all 36 tiles against brute force within five standard errors.

| city | candidates before | candidates after | whole graph before | whole graph after |
|---:|---:|---:|---:|---:|
| 1,000 lights | 35.8 ms | 3.5 ms | 41.2 ms | 11.5 ms |
| 10,000 lights | 72.7 ms | 6.5 ms | 82.0 ms | 18.2 ms |
| 50,000 lights | 215.9 ms | 16.8 ms | 235.1 ms | 21.6 ms |

Here is the city's GPU time at the three stages, with the gate's final figures.

![A bar chart of GPU frame time at 1,000, 10,000 and 50,000 lights. The old tiled loop takes 4.8, 4.0 and 6.8 ms. The first resampled version takes 41.2, 82.0 and 235.1 ms. At the gate it takes 11.9, 18.4 and 21.2 ms](./assets/city-gpu-time.svg)

That is two to five times what the old loop cost. It shadows 50,000 lamps, which the old loop never attempted at any price, and the cost grows by less than a factor of two while the light count grows by fifty.

## The terrain gives up its own shadows

The voxel terrain had computed its own sun and local light shadows per pixel, with its own denoiser, since before any of this. It now answers the frame's occlusion rays like the meshes do, and the private path is deleted: its shadow passes, its local light walks, a mask it published for the deferred lighting and the code there that read it.

The gate we had set was that the terrain's shading, denoising and sun occlusion together at camera pose 11, at 1080p, had to cost no more than 1.58 ms. They came to 0.818 ms, down from 1.44 to 1.76. That sounds like a clear win, and the same measurement says why it is not the whole story: the frame's new sun rays through the voxel tracer add 3.116 ms at that pose. The terrain's own cost fell and the total shadow cost rose. What we bought with it is that the terrain shadows meshes and meshes shadow terrain through one path, that a second sun works, and that there is no longer a second shadow system to keep in step with the first.

The traced direct light on the meadow, against the reference:

:::compare
![Voxel meadow, direct light only, real time](./assets/voxel-direct.png)
![Same view in the path tracer, direct only. The stepped ground shows dark speckled dots](./assets/voxel-direct-reference.png)
:::

The dots in the reference are the risers of the voxel steps shadowing the treads. Our real time image leaves them out on purpose: the terrain's filtered normal already stands for the steps, so shadowing by them again counts the effect twice. You can argue that the reference is the honest picture of a world made of cubes. We chose the smooth one and it shows up in the numbers: the ground reads 1.035 of the reference.

The mask below is how the suite splits those numbers: canopy where green, ground where black. A single number over the whole frame hides a canopy that is too dark behind ground that is too bright.

![A mask of the voxel meadow view. Tree canopies are green, ground is black](./assets/voxel-surface-mask.png)

## What happens at a ray hit

Pixels are only half the consumers. Global illumination, reflections and the path tracer all land rays on surfaces and need those surfaces lit. A hit has no neighbours on screen to borrow from, so it takes one choice from the tree and one occlusion ray, and a few rules change what that means.

Emission first. Once a glowing panel is a light, a surface can receive it twice: from the light sample, and from a bounce ray that happens to hit the panel. The rule every consumer follows is that emission met by a ray is weighted against how likely the light sample was to have picked it, if the point the ray left took a sample and some plugin owns that emitter. Otherwise it counts in full. A plugin answers that question for its own hits, so the frame never learns what a triangle or a tube is. The probes go further and drop sampled emission altogether, since whoever reads a probe at a pixel already has that light as direct light.

A sun needs one more thing. A ray hit returns its surface's emission in a packed format that tops out at 65,408. A physical sun's disc is far brighter than that, so a BSDF ray into the sun would bring back a clipped value while the light sample brings back the true one, and the two halves of the estimate would disagree. The light's plugin therefore returns the unclipped radiance alongside the density. The test drives a sun whose radiance is around 157,000 and checks that the packed surface saturates and the estimate does not.

We also tested the three ways of estimating the same thing against each other: light samples alone, BSDF samples alone, and both weighted. Over a ground that is half rough and half smooth, under a large rectangle, a small one and the sun, the rough half reads 32.291 combined against 32.285 from light samples alone, with a standard error of 0.011. If those had disagreed, one of the two densities would have been lying.

Second, hits reflect with the surface's real albedo, since plain Lambert on the diffuse colour gives a black mirror nothing and a rough dielectric a little less than it should. Third, a hit that is finer than the radiance cache cell it falls in takes its own direct sample and shadow ray instead of the cell's blurred one, so a lamp's shadow in a mirror is a shadow. The mirror test reads 1.1148 against the reference's 1.0971.

Fourth, a gather hit draws four light candidates and keeps one before tracing. The split we measured in step 0 said visibility was only 14% of the cathedral's frame to frame variance, so a second shadow ray could not have bought much.

## Without ray tracing

Ray queries are now a renderer setting. With it off, the device is created without them and the same occlusion streams are answered by a tracer that marches the shadow atlas. Everything upstream of the ray is unchanged: the same tree, the same reservoirs, the same suns and the same denoiser.

The atlas itself moved from the meshes plugin to the lights plugin, since it is now built only when something needs it. The old cascade splits were four constants, 16, 80, 300 and 1400 metres, which mean nothing on a planet or in a room. They are now computed each frame from the depth range of the last frame's depth pyramid:

```wgsl
fn pssm_splits(d_near: f32, d_far: f32) -> vec4<f32> {
    var out = vec4<f32>(0.0);
    let ratio_base = d_far / max(d_near, 1e-3);
    for (var i = 0u; i < 4u; i++) {
        let frac = f32(i + 1u) * 0.25;
        let c_uni = d_near + (d_far - d_near) * frac;
        let c_log = d_near * pow(ratio_base, frac);
        out[i] = mix(c_uni, c_log, PSSM_LAMBDA);
    }
    return out;
}
```

That is the usual practical split scheme, weighted 0.92 towards the logarithmic one. The part that took care is that the measured near and far are snapped to a lattice of eight steps per octave. A depth range that wobbles by a fraction of a percent would otherwise move the splits every frame and make a still camera shimmer. With the lattice, a still camera gets bit identical splits. Sky pixels are left out of the range, and without a depth pyramid it falls back to 0.5 to 1,400 metres.

The softness of an atlas shadow used to be a number per cascade. It now comes from the light's size: the disc's angle for a sun, the half diagonal for a rectangle, the radius or length for the others.

The closed form and the forward shaders share a new light list. The screen is cut into tiles with one bit per light, depth is cut into 64 logarithmic bins, and a pixel intersects the two. The 64 light cap is gone (a test puts 128 overlapping lights in one tile), and so are the 0.002 cut and the 30% subsurface leak.

On the outdoor scene the two tiers and the closed form are close to indistinguishable. The closed form gets its sun shadows from the atlas here, because this sun has a map.:

:::gallery
![Outdoor scene, ray traced occlusion](./assets/outdoor-rays.png)
![The same without ray queries: shadow atlas and view depth cascades](./assets/outdoor-no-rays.png)
![The closed form setting](./assets/outdoor-analytic.png)
:::

And on the meadow:

:::compare
![Voxel meadow with ray queries](./assets/voxel-rays.png)
![Voxel meadow without them](./assets/voxel-no-rays.png)
:::

The no ray tier cost 14.9 ms on the outdoor scene at the gate and 41.5 ms on the meadow. On the 1,000 lamp city it is the cheap setting: 5.25 ms for the frame, 0.82 ms of deferred lighting, and light culling at 0.004 ms. It shadows local lights only with what the atlas holds, which for 1,000 lamps is not much. Raw against raw it reads 0.993 of the reference with a mean relative error of 0.101.

:::compare
![1,000 street lights, closed form, raw colour](./assets/city-1k-analytic.png)
![1,000 street lights, path tracer, same build](./assets/city-1k-analytic-reference.png)
:::

For the next two pictures we tinted the shader by hand. In the first, red, green, blue and yellow are the four cascades of the sun's atlas, on the outdoor scene in closed form without ray queries.

![The forest tinted by cascade: red near the camera, then green, then blue, with the distant buildings yellow](./assets/shadow-cascades.png)

The second is the 1,000 lamp city. Colour is the number of local lights the pixel's tile and depth bin hand it, grey for none, blue through cyan to green as it rises (green is about 8). Every other depth bin is darkened, which gives the vertical and horizontal bands.

![The city coloured by lights per pixel, mostly blue and cyan, grey rooftops, a few green patches far away, with darker stripes marking alternate depth bins](./assets/depth-bins.png)

A tier that nobody runs rots, so the outdoor scene without rays, the meadow without rays, the meadow and the city in closed form are all cases in the suite now.

## The gate

The last step ran all 24 rendering cases on the merged branch. Seventeen were recorded again, five were new, two were unchanged. Recording again is the risky move in a suite like this, because it is how a shadowless forest gets to stay. Each re-recorded case has a written reason from the code.

## Against the path tracer

The city, 1,000 lamps. On the left is the old loop's image from the day the cases were written, in the middle the first version of the new path, on the right the path tracer.

:::gallery
![1,000 lights: old tiled loop](./assets/city-1k-loop.png)
![1,000 lights: resampled, first version](./assets/city-1k-direct.png)
![1,000 lights: path tracer](./assets/city-1k-reference.png)
:::

These three date from before the new tone curve, so they compare fairly with each other.

10,000 lamps:

:::gallery
![10,000 lights: old tiled loop](./assets/city-10k-loop.png)
![10,000 lights: resampled, first version](./assets/city-10k-direct.png)
![10,000 lights: path tracer](./assets/city-10k-reference.png)
:::

50,000, captured again on 18 December with both sides raw:

:::compare
![50,000 lights, real time, resampled path, raw colour](./assets/city-50k-now.png)
![50,000 lights, path tracer](./assets/city-50k-reference.png)
:::

The closed room with one panel, where a cube's contact shadow is the thing to look for:

:::gallery
![Closed room, before: no contact shadow under the cube](./assets/box-before.png)
![Closed room, now, through the tone curve](./assets/box-now.png)
![Closed room, path tracer](./assets/box-reference.png)
:::

Now the numbers. The main line gained a new tone curve and local exposure partway through, and the reference view does not go through them, so we compare with both written as raw scene colour: the city on the merged build, 16 frames against 2,400, at 320 wide. The capture is an 8 bit surface, so anything above 1.0 clips (1.3% of pixels at 1,000 lamps).

| city | resampled: ratio, error | closed form: ratio, error |
|---|---:|---:|
| 1,000 lights | 1.079, 0.926 | 0.993, 0.101 |
| 10,000 lights | 1.005, 0.313 | 1.004, 0.136 |
| 50,000 lights | 0.995, 0.226 | 1.008, 0.130 |

The brightness is close to the reference. What is left in the resampled column is mostly noise, and it is worst where lamps are sparse. The closed form, rendered in the same run, has the lower error at every count.

The other cases, as a ratio to the path tracer: the meadow with direct light only reads 1.005. The cathedral with direct light only reads 1.115, which is mostly 78 pixels of chandelier, and outside them it reads 1.009. The closed room with a panel reads 1.00037 in linear radiance, before post processing.

One build can compare the resampled path against the closed form, so here that is, in milliseconds on an RTX 4090 at 1280x720, on the same city. These are medians over 540 frames, and a second interleaved round agreed to about 1%.

| pass | 1k resampled | 1k closed | 10k resampled | 10k closed | 50k resampled | 50k closed |
|---|---:|---:|---:|---:|---:|---:|
| light choice | 0.91 | | 1.79 | | 3.57 | |
| reuse, combine, shade | 0.22 | | 0.22 | | 0.23 | |
| denoisers | 0.26 | | 0.25 | | 0.25 | |
| deferred lighting | 0.04 | 0.11 | 0.04 | 0.57 | 0.04 | 2.70 |
| post processing | 1.24 | 0.49 | 1.63 | 1.05 | 1.70 | 1.27 |
| whole graph | 3.00 | 1.14 | 4.76 | 2.04 | 6.47 | 4.91 |

The light choice is still the part that grows with the lamps. The closed form's deferred lighting grows faster, from 0.11 to 2.70 ms.

## Adding a light kind

All the choosing now happens in one place, so when the next kind of light arrives (voxel terrain that glows is the obvious one) it writes records, says how to evaluate a point on itself, and gets shadows, reuse, denoising and a place in the reference from the frame. The plugin that has to change is the one that owns the light.
