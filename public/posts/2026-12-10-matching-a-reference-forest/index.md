---
title: "Matching someone else's forest, one diff at a time"
date: "2026-12-10"
author: ["tristanpoland"]
tags: ["rust", "helio", "foliage", "impostors", "rendering", "lighting", "atmosphere", "water", "pulsar"]
description: "We rebuilt SmartImposter's 4-million-tree map in our engine, pointed both renderers at the same six cameras, and diffed the pictures until the remaining gaps had names. Most of what we fixed was data. Here is the bench, every finding with its cause, the numbers, and the dead ends."
thumbnail: ./assets/thumb.jpg
---

In the early hours of 10 December we took a fresh set of side-by-side pictures, and the `far` station of ours had no trees in it. Bare hills, a checkerboard of ground textures, a few clouds. The reference picture next to it, from the same camera on the same terrain, was forested to the skyline. Our picture had looked like that in every capture of that station so far, and nobody had noticed, because until that night there had been nothing to hold it up against.

That picture is the start of this post. Over the next day and a half we went through the gap between our forest and Sam's forest one cause at a time: six fixed cameras, a pixel diff, and the other renderer's source code open in the next window. Some of what we found was a bug in our engine. More of it was a wrong number in our copy of his scene, or a wrong assumption about how to read his pictures. A few things we found, measured, and decided to keep different.

![Station far, first capture. Left to right: ours, the reference, the absolute difference times four. Our forest stops at the edge of the hills in front of the camera; past it there are no plants at all](./assets/far_b0_no_forest.jpg)

## The reference, and why we needed one

The reference is [SmartImposter](https://github.com/SamG-Coder/SmartImposter) by Sam ([SamG-Coder](https://github.com/SamG-Coder)), an MIT-licensed Rust and Vulkan renderer that draws forests of millions of plants from octahedral impostors with hardware ray tracing, and its [WebGPU port](https://github.com/SamG-Coder/SmartImposter-WebGPU), also MIT, which draws the same forest in a browser without ray tracing. We have written about SmartImposter before: our own impostors borrow a lot of its design, and our shaders keep its copyright notice where they follow its code. The native project grows a forest on an eroded terrain (seed dispersal and succession, `world.rs`), traces every pixel with up to 64 accumulated frames, and stores the result as reference pictures. The web port takes that grown forest as data, draws it with raster techniques, and compares every one of its own frames with the desktop engine's picture of the same camera.

That last part is why we picked it. The web port's README reports its result as a mean absolute difference from the desktop picture, in 8-bit levels, at six fixed benchmark views, with a second number taken over 8 x 8 pixel blocks. The project reports about 200 measured experiments made that way. Its 4,007,012-tree scene lands 11.41 levels from the desktop picture. So there was already a method, a scene, six stations and a set of ground-truth pictures, all published, and a number that says what "close" looks like when the assets are the same.

We needed it because our own forest work had reached the point where we could not tell whether a change was better. Impostors, far points, traced shadows of millions of plants, a cover grid for the sky light: each one was built and tested against our own triangles, and each one looked fine in isolation. The forest as a whole looked off in ways we could describe ("pale in the middle distance", "flat", "too green near the ground") and could not measure. Tuning by eye against your own memory of a forest does not converge. Tuning against Sam's picture, pixel by pixel, at least tells you which direction is wrong.

There was also a rule from earlier in the week, written into our divergence ledger before any of this started: anything that gives a different picture or a different cost from the two references has to be justified, and if it cannot be, the reference's original is used. That rule did a lot of the deciding below. It is also why some changes stayed in the bench project and never touched the engine's defaults: the bench is a copy of one scene, and the engine has to serve every scene.

The machine for everything that follows is one RTX 4090 on Windows, running our editor alongside other work. Where that matters for a number, the number says so.

## Building the same map

The first question was whether we could have the same forest at all, or only a similar one. The native reference grows its forest procedurally, so we expected to reimplement a growth simulation. We did not have to. The web harness does not grow anything; it reads the desktop engine's export, and its `docs/HARNESS.md` describes the pack format. The live site serves that pack. We fetched only the four files we needed (`pack.json`, `plants.bin`, `terrain.bin`, `scene_4m.bin`), about 114 MB of the pack's brotli parts instead of the 420 to 730 MB that come with atlases and meshes. Plain HTTPS from a shell was enough.

What is in those files:

- `scene_4m.bin` is the forest: a 48-byte header, then 24-byte upright records (x, y, z, scale, yaw in radians, a `data` word) and 32-byte tilted ones (the same plus an up vector's x and z). The `data` word packs the variant in bits 0 to 8 and a per-tree tint seed in bits 8 to 21.
- `plants.bin` holds the eight variants, one per species. The pack is called `temperate8`: Baltic Pine, Common Hazel, English Oak, European Beech, Norway Spruce, Silver Birch, Heather, and a Wild Grass patch.
- `terrain.bin` is a plain heightfield, 2271 x 2271 grid lines, 3 m cells within 2048 m of the origin growing to 200 m cells at 60 km, with the Earth's curvature in the heights. It also carries a water depth layer and a water-nearness layer. Hold on to that last sentence; it took us most of a day to use it.
- `pack.json` holds the light of the stored pictures: sun azimuth 35 degrees, elevation 38, intensity 4.6, exposure 2.2, clouds off, 1920 x 1080, 64 accumulated frames, a 60-degree vertical field of view.

The counts in the 4 M scene: 690,204 pines, 1,483,155 hazels, 134,769 oaks, 1,225,850 beeches, 25,141 spruces, 447,893 birches (4,007,012 trees), 27,099 heather and 147,532 grass patches.

Our engine stores plants as 16-byte records in a file beside the level, in 128 m cells, so the job was a converter. `ref_layout.rs` is about 400 lines of std-only Rust, built with `rustc -O` and no cargo, so it needs no workspace, no lock file and no target directory. It reimplements our version 1 stored-foliage format (magic `PULFOLI`, a type table, 32-byte cell headers, 16-byte records, an FNV-1a checksum) so that it can write and verify files without linking the engine. A record keeps the reference's own y (its terrain), turns yaw from radians into our 16-bit turn, quantises x and z to 16 bits across the cell and y to 16 bits across the cell's height range, and puts the tint seed into our `variant` field. Tilted grass records carry an up vector; ours stores two tilt angles, so the converter solves for them (`ux = -sin tz`, `uz = cos tz sin tx`). The worst packing error over four million plants was 1.5 mm.

The terrain went the same way: `ref_layout terrain` writes the heightfield as one of our mesh assets (3.2 M vertices, 6.39 M triangles, 205 MB, covering plus or minus 11.9 km), using the reference's own triangle split (each cell cut from `(i+1, j)` to `(i, j+1)`, the same diagonal its `height_at` interpolates on). With the same split, a plant whose base the reference put on the ground lands on our ground too. The water agent later measured every grass patch's root at exactly 3.0 cm under our surface, which is where the reference's grass recipe puts it.

The stations come from the web harness's benchmark, as camera positions above the ground and a yaw and pitch:

| Station | Where | Height above ground | Yaw, pitch (degrees) |
|---|---|---|---|
| floor | eye level in the start clearing | 1.8 m | 25, 4 |
| canopy | just over the crowns | 38 m | 300, -10 |
| ridge | a hillside, every distance from 100 m to the forest's edge | 160 m | 75, -9 |
| aerial | an aircraft over stands and clearings | 700 m | 215, -24 |
| high | the whole forest in the frustum | 3000 m | 0, -38 |
| far | a grazing view across the forest to the mountains | 420 m | 140, -5 |

`forest_ref_layout.json` resolves each one against the terrain so that it can be sent to our editor's `level_editor_set_camera` over the engine's MCP server. Our viewport camera turned out to use the same forward vector as the reference (`sin yaw cos pitch, sin pitch, -cos yaw cos pitch`), so yaw and pitch carried over unchanged.

Two things could not be copied.

The first was the field of view. Ours was a constant 45 degrees vertical in `frame_steps.rs`. For the first comparison the diff tool cropped the reference to our narrower field (the same camera, so the centre `tan 22.5 / tan 30` = 0.717 of the reference's width and height is the same picture). Then we added a project setting, `rendering.camera_fov_y_degrees`, set it to 60 in the bench project, and stopped cropping. That setting later caused its own bug: picking and the transform gizmo still assumed 45 degrees, so clicks in the viewport missed at 60. The renderer now keeps the field of view it last drew with, and the pointer ray reads that.

The second was the trees. Our beech (`Tree_European_Beech_01_B`) and hazel (`Tree_Common_Hazel_01_B`) are the same Megascans assets as the reference's, by name. Our hazel's bounds are within 3 percent of the reference's. Our beech is the right width but 14 percent taller, and we do not know why (a different cut of the asset, or stray geometry in our flatten; not checked). The grass patch is the same Megascans family. For oak, spruce, birch and pine we had nothing, and the native reference's `docs/QUIXEL_DOWNLOADS.md` lists them as assets to export separately. So the converter picks stand-ins: for each missing species, the unused tree of ours whose radius, scaled to the reference's height, is nearest. Pine became aspen A, oak became aspen B (scaled 1.64 times), spruce became beech A, birch became alder C. Heather was dropped. The stand-ins keep each species' count, height and position, and do not look like the species. That fact sits under every number in this post. About 68 percent of the trees (2.71 M of 4.01 M) are the real species; a third of the forest, including every conifer, is something else wearing its coordinates.

Loading the result in the editor (4 M plants and a 205 MB terrain) takes a while, and we ran a memory guard script beside it the whole time.

## The diff, and how we learned not to trust one reading

`imgdiff.ps1` is a hundred lines of PowerShell with an inline C# loop, written that way because the shell on that machine had no Python. It takes our capture and the reference's stored picture, crops the wider one if the fields differ, scales both to 1920 x 1080, optionally multiplies ours by an exposure gain in linear light, and prints the mean absolute difference per channel in 8-bit levels, the share of pixels off by more than 16 levels, and the two mean luminances. It writes a side-by-side sheet, always in the same order: ours, the reference, then the difference multiplied by four. Every sheet in this post is one of those.

The luminance ratio is printed first on purpose. If ours is 20 percent darker overall, every other number is dominated by that, and the first thing to settle is whether the light is wrong or the exposure is.

The whole-picture number has an obvious problem: the sky. A clear blue sky against a sky with painted clouds is a large difference on a third of the pixels, and nothing about the forest. So in the second pass the tool learned to take the reference's `debug1` picture as a mask. The reference's debug view paints the sky one flat colour, so a pixel within 14 levels of (89, 115, 153) is sky; a pixel dominated by red or green is a plant; anything else is ground. With the mask the tool prints the difference without the sky, on plants alone, on the ground alone, and an 8 x 8 block mean over blocks with no sky pixel in them:

```csharp
bool sky = Math.Abs(mr - 89) < 14 && Math.Abs(mg - 115) < 14 && Math.Abs(mb - 153) < 14;
bool plant = (mr > mg + 20 && mr > mb + 20) || (mg > mr + 20 && mg > mb + 20);
```

The 8 x 8 number is the one the web port uses, and it is the more useful of the two for a forest. Per-pixel difference punishes any leaf that is one pixel to the left of where the reference put it; two renderers drawing four million trees with different noise will never agree per pixel. The block mean asks whether a patch of forest has the same tone, which is what the eye reads at a distance.

From here on the scoreboards give three numbers per station: diff (whole picture), no-sky, and no-sky 8x8. Lower is closer. None of them will reach zero with stand-in species, and nobody should read our 25 to 65 against the web port's 11.4, which was measured with every asset identical.

The GPU numbers taught us something less pleasant. The first scoreboard read the editor viewport's `gpu` figure and called it 1920 x 1080. It was not. The viewport panel was 1861 x 1074, and with temporal upscaling on (TSR at the `balanced` preset, a 0.67 scale) the frame rendered internally at 1247 x 720, 0.9 megapixels. Worse, the editor ran at 6 to 8 frames a second because its UI was the bottleneck, so the GPU clocked down between frames and single readings swung by 2 to 3 ms. A reading from a slow-clocked GPU makes every pass look slow. One column of the first table ran at 8 frames a second and every pass in it read high.

From that night on, GPU time meant the mean of per-pass timestamps over a 6 s recording, with the top-level passes summed and sub-scopes left out, at a stated internal size. Later in the day we found that even that was not enough. The editor paces a focused viewport whose only motion is wind and water at an ambient 15 frames a second, the GPU sat at 825 to 1965 MHz, and nudging the camera over MCP did not lift the cap. The fix was an environment variable, `PULSAR_VIEWPORT_AMBIENT_FPS`, read once at startup by one editor process and never saved, so the shared editor setting stayed untouched. With it at 0 the editor ran at the display's 146 Hz and the GPU at 2670 to 2700 MHz. The full-clock table is near the end.

The image numbers needed the same care. Repeat captures of one unchanged state differed by up to a level (ridge 42.6 then 42.2, far 32.7 then 33.7). So a change worth less than a level is noise unless it repeats, and from the fourth pass on every A/B was interleaved inside one editor session: off, on, off, on, minutes apart, the same build. When we did not do that, we misled ourselves. One reading put the floor station at 5.75 ms in `GBufferClassicSources` with `switch_pixels` at 320. We built a theory around it. The next editor, at 140 frames a second, listed 20 near plants at 320 and spent 0.62 ms; the 83 near plants of the earlier reading came from a larger internal frame in an editor whose tabs had been duplicated and docked differently. Our switch is in pixels of the internal frame, so the near set grows with the viewport's height. The 5.75 ms was real and was not about grass.

## The first night: things that were simply broken

The first scoreboard (A, with a per-tree tint added that evening) put the floor at 67.1, canopy 37.5, ridge 41.8, aerial 31.7, high 28.7 and far 33.1, whole-picture diff. The structural pass that night started from a fresh capture (b0, nearly identical) and read the frame's pass list at the aerial station.

The biggest pass was global illumination's hit surfaces, 3.0 to 3.7 ms at every station. We assumed it was the impostors. It was the ground. The ray scene held one instance, the reference terrain mesh, and the GI probes' roughly 178,000 rays a frame evaluated its material at every hit: 37 `sample_texture` nodes, 11 layers and 4 masks, most of them read even at the diffuse-only detail level. The references have no GI at all; their ambient is a fixed hemisphere, sky colour above and ground colour below. Turning GI off in the bench saved 2.85 ms and moved the aerial diff from 31.67 to 31.58. The engine default stays on (our lighting model is not going to become a constant hemisphere), but on this map it was paying 3 ms for nothing measurable, which is worth knowing about any project that puts a heavy material on a large terrain.

Texture feedback, the passes that tell our streamer which mips a frame wanted, drew the 6.4 M-triangle terrain again at a quarter resolution, 0.8 to 2.3 ms between them. The references stream nothing; every texture is resident. Off in the bench.

The clouds were the next surprise. The level drew volumetric clouds, and their shadows were the large dark blotches across the forest in our aerial pictures. The reference pictures were made with `--clouds off`. Off in the bench.

The stored-plant cull was 0.8 to 3.3 ms, and the cause was one line. Each plant that fell into the far-point tier took a global atomic on a single counter to reserve its slot, which at the aerial station meant millions of atomics a frame on one address, serialised in the L2. The fix keeps the same decision per plant (`stored_decide` is unchanged), then lets each round of 64 plants reserve its points and its listed plants with one global `atomicAdd` each from lane 0, placing plants within the round through workgroup atomics. The lists are the same, only the order inside a round changes, and nothing reads that order. The cull went to 0.18 ms. The references do no per-plant work for far points at all (static ranges built on the CPU); ours still does, but it is cheap now.

Then the far station. Our stored-foliage file had about 13,500 cells of 128 m, covering 15 km, and the cull's first pass dispatched one lane per cell up to a constant, `MAX_CELLS_PER_LAYER`, which was 8,192. The last third of the forest was never culled, so it was never drawn, and the far station had had no trees in every picture ever taken of it. The constant is 32,768 now (23 km of 128 m cells), and a file with more cells fails to load with that reason instead of losing cells in silence. The silent part bothers us more than the limit did.

Two lighting pieces went in that night as well, both straight from the reference. Stored plants became traced sun casters: every tree's atlas is marched along each pixel's ray to the sun, layered, with 16 coverage thresholds a march, which is SmartImposter's own shadow. Our impostor feature already had that tracer for single mesh instances; its grid now accepts casters from any source with their own placement, and stored foliage offers its plants. The grid only rebuilds when its 4 km window across the sun moves (every 512 m of eye travel), when the sun turns, or when plants or atlases change. And impostors gained the reference's mean normal: instead of drawing one normal per pixel from the spread of normals stored in the atlas, the crown takes Lambert on the texel's shortened mean normal, which is the exact mean diffuse and has no noise. It fits in an unused G-buffer field, so no new channel.

Writing the traced casters turned up a bug that predated all of this. The tracer picked its sun as the brightest light with a shadow-map index. A ray-traced sun, which is both the bench's and the engine's default, has no shadow-map index, so in that mode the tracer had never run, for any impostor. It now reads the lights' own primary sun.

After all of that, the scores went up:

| Station | b0 start (diff / ms) | s3: traced plants, sun fix, all cells | s5: + GI and feedback off | Reference GPU ms (web, RTX 5080, native 1080p) |
|---|---|---|---|---|
| floor | 67.3 / 12.5 | 76.2 / 8.8 | 76.6 / 4.4 | 9.00 |
| canopy | 38.0 / 12.5 | 50.2 / 9.3 | 50.7 / 5.3 | 8.67 |
| ridge | 41.8 / 11.9 | 45.0 / 8.9 | 45.0 / 4.6 | 8.28 |
| aerial | 31.8 / 11.3 | 33.4 / 8.8 | 33.4 / 4.5 | 9.63 |
| high | 28.0 / - | 27.6 / 6.8 | 27.6 / 2.4 | 9.86 |
| far | 33.1 / 10.3 | 38.6 / 8.1 | 38.6 / 3.7 | 6.80 |

(Our GPU ms here is the pass sum at 0.9 MP internal; the b0 column ran at 8 frames a second and reads high. The reference's column is the web port's own number at a full native 1080p, so the two columns are not the same measurement. We include it because it is the budget we were aiming at, not because the comparison is fair in either direction.)

The pictures had moved toward the reference and the numbers had moved away. The far station now had a forest, and a forest that is not quite the reference's forest differs from it on more pixels than bare hills do. Removing our volumetric clouds left a clear blue sky where the reference's sky has painted clouds, and that dominates canopy and far. It was the first lesson about the metric: a number that gets worse can mean you fixed something, and the only way to know is to look at the sheet.

## Far points, and a whitish band in the middle distance

Below about 2 pixels, a tree in both renderers stops being an impostor and becomes a point. The web port's default is 2 px, ours was too. At the aerial station that left 359,000 plants drawn as impostors. Raising our point threshold to 6 px in the bench moved the impostor G-buffer pass from 6.8 to 1.8 ms and the expansion from 2.1 to 0.24 ms, drew 47,000 impostors instead of 359,000, and left the image difference where it was (31.67, then 31.58, then 31.53 at 10 px). Equal picture, six to seven milliseconds less. The divergence ledger accepted that as a justified difference.

Except the picture was not equal. Look at the middle distance in this aerial capture:

![Station aerial after the first night (s5). Ours, the reference, the difference. Between about 1.5 and 5 km our forest is a whitish pale band where the reference's is dark green; near the bottom a dark ring marks where our traced sun shadow ended](./assets/aerial_s5_one_mean.jpg)

The mean difference did not see it because the band is a tone shift on a small share of the frame. The eye sees nothing else. At 2 px it was green like the reference's, at the 2 px cost. The cause was in what a far point is. Ours was one mean colour of the whole atlas, with its normal pulled toward the sky by the shortness of the mean normal and no baked occlusion, so it was lit like a sunlit roof. The web port's far point (`tf_far_core.wgsl`) samples the mean texel of the atlas view that faces the eye: albedo with occlusion, that view's normal, that view's visibility.

So now each resident atlas carries one 64-byte mean row per view (the coarsest mip of that view's frame, averaged over its covered texels: albedo and foliage share, mean normal, baked occlusion, spread, roughness, metallic, transmission), about 9 KB an atlas at 12 x 12 views. The view mapping, the code that turns a direction into three neighbouring views and their weights, moved out of the impostor feature into the meshes API so that the march and the far points include the same file. Each point blends the three views' rows around the eye's direction in the plant's space. That is the expected value of the reference's one randomly picked view, without its noise.

![The same station with per-view means in the far points (s7a), still at 6 px. Ours, the reference, the difference. The pale band is gone](./assets/aerial_s7a_view_means.jpg)

Aerial 33.34 to 31.89 whole-picture, 24.07 to 21.60 no-sky 8x8. High 27.57 to 25.70. Far 38.60 to 36.33. And now the 6 px points measured as the 2 px ones did (aerial 31.89 against 31.99, far 36.33 against 36.23) at 4.5 ms against 10.2. The bench keeps 6 px; the plugin default stays at the reference's 2.

The white speckles on the far hills survived the fix, and they are a different thing. In the albedo debug view, our far plants' brightness varies 2.5 times as much from pixel to pixel as the reference's. Single pale pixels are whole stand-in trees: aspen where the reference has 690,000 dark pines, alder where it has birch, light deciduous greens where it has conifers. That is an asset gap, and no shader change will close it.

The ring in the first aerial picture turned out to be two bugs, which the second pass found. Traced shadows sometimes vanished entirely after a station jump: the grid holds casters in the frame's space, its key had no world origin, and when the origin moved with the eye the window could come out the same and nothing rebuilt. The origin now folds into the grid's revision. And the traced reach stopped at 1400 m whenever the shadow cull left instance casters out of the cascades (which is the bench and the default), because the reach function returned the last cascade's end while the cover stand-in for distant shadows starts at 1800 m. Ground between 1.4 and 1.8 km had neither shadow, and that was the light band round the eye. With the reach set by the grid window, aerial moved from 33.55 to 32.48 no-sky, far from 36.42 to 35.98, for 0.1 ms.

We also tried doubling the trace cell to 16 m, which traces to 3.6 km instead of 1.8. It was worse at aerial (32.48 to 33.34) and far, and cost 0.2 to 0.3 ms more. Past 1.8 km on this map the cover stand-in is closer to the reference than a traced shadow at that resolution. The setting exists (`impostors.traced_cell_metres`) and stays at 8 m.

One more from that pass, because it cost an evening: setting TSR's quality to `native` made the viewport's frame panic with no message in the log. The real error was wgpu's "Attachments have differing sizes": a TSR preset change rebuilds the render graph off the frame thread, and the resize path left the old graph unresized while it kept drawing against a depth buffer made at the new internal size. It resizes now.

## The ground, the tonemap, and a sweep that refused to close

With the forest in place, the floor, canopy and ridge stations were dominated by the ground. Ours was the project's 11-layer terrain material on a mesh its masks had never been authored for, and it read as pale dirt. The reference's ground is green. We made a bench lawn material from two of the project's own layers (grass and moss over forest floor) in ragged patches of two value noises, tiled at 2.5 m like the reference terrain's UVs, and checked its colour against the reference's albedo debug picture on ground pixels at the canopy station: ours 93, 102, 53 against 84, 83, 48 in sRGB levels. Close enough.

Result: canopy 51.15 to 49.47, ridge 43.79 to 43.92, high 25.70 to 26.91, floor 76.61 to 77.67. The sum of the six no-sky numbers went from 274.97 to 275.40. Neutral. Near the camera it was closer, far away it was greener than the reference's ground, which the desktop paints by moisture, slope and height. We kept it as the near ground and moved on. That colour check was wrong, by the way, and the next section is about why.

The tonemap was next on the list. The bench level already used the reference's operator (the fitted ACES curve with the same constants), and sun times exposure was 10 x 1 for us against 4.6 x 2.2 for them, the same product. We swept exposure anyway:

| Exposure | canopy no-sky / 8x8 | aerial no-sky / 8x8 |
|---|---|---|
| 0.8 | 51.09 / 40.72 | 34.68 / 22.35 |
| 0.9 | 53.92 / 43.91 | 33.70 / 21.47 |
| 1.0 | 56.75 / 47.09 | 33.69 / 22.26 |

Canopy wanted 0.8, aerial 0.9 to 1.0, and the floor was already too dark at a luminance ratio of 0.74. No single exposure closed it. When different stations want the exposure moved in different directions, the problem is how the light is split (sun against sky, the insides of crowns) and exposure stays at 1. That was the right conclusion for a reason we did not yet understand.

## Reading Sam's pictures correctly

The third pass began by reading how the desktop reference writes its debug views, which we should have done on the first day. `resolve.comp` skips the tonemap for debug views and writes `clamp(hdr, 0, 1)` into an 8-bit UNORM image, with no gamma. And the albedo view in `main.rgen` is not the albedo:

```glsl
col = sqrt(alb) * 1.4;
```

So the reference's albedo picture decodes as `alb = (v / 255 / 1.4)^2`, and its sun-visibility picture as `v / 255`. Every "albedo matches the reference" statement up to this point had compared our sRGB-encoded albedo with a square-rooted, scaled, linear one. The lawn's 93, 102, 53 against 84, 83, 48 compared the wrong numbers. Decoded correctly, our leaf albedo was 1.6 to 1.9 times the reference's and our ground's was 2 times.

To get further we wrote three more small tools (session scripts, not in any repository). `lightfactor.ps1` inverts both tonemaps per pixel (ours: sRGB decode then ACES; theirs: `pow 2.2` then the same ACES with their exposure folded in) and divides the recovered radiance by the decoded albedo, per class of the reference's mask. That gives "light over albedo": how much light a surface received, independent of its colour. `split.ps1` reads our direct-light and indirect-light debug views over our albedo view. `simsplit.ps1` rebuilds our picture as `ACES(ka (direct + kb indirect))` so an albedo or ambient change can be tried offline before anyone touches a material.

We read the reference's lighting of a plant or ground hit line by line (`main.rgen`, the forest scenes). Direct light is `alb / pi x E x max(ndl, 0) x sh`, with `E = (1, 0.92, 0.80) x 4.6`. Leaf transmission is `trans x 2 / pi x E x transW x sh`, where `transW` is `0.25 (1 - ndl)` on an impostor hit and `max(-ndl, 0)` on a mesh leaf. Impostors get a Fresnel-only sheen. Ambient is `alb x mix(ground, skyUp, n.y / 2 + 1/2) x ao`, with ground (0.05, 0.06, 0.035) and skyUp (0.13, 0.20, 0.36), and no `1/pi` because the constants are already radiance. The ground gets 30 m ambient-occlusion rays. Then exposure 2.2 and ACES. Ours is a BSDF on the light's radiance (sun 10, colour (1, 0.95, 0.88)), the atmosphere's cosine-convolved sky as ambient, exposure 1, the same ACES.

Measured per class at the canopy station before any change: on the crowns, light over albedo 1.33 for us against 1.45 for the reference; on the ground, 1.44 against 0.99. Albedo on the crowns 0.140 against 0.082, ground 0.125 against 0.061. So the crowns received about the same light and were too bright because of their colour. The floor station was stranger: the lawn there received 0.94 against 4.6. Most of it sat under a shadow the reference does not have.

### The sun was on the wrong side

Here is the floor station as it stood after the second pass:

![Station floor after the second pass (s7i). Ours, the reference, the difference. A stand of trees to our right throws a shadow over half of our lawn; the reference's lawn is in sunlight and its crowns are back-lit](./assets/floor_s7i_mirrored_sun.jpg)

That big dark shape had been in every floor capture. We had read it as a tree shadow and moved on. In the reference picture the camera looks toward the sun: grass and crowns lit from behind. In ours the sun was behind the camera.

When the layout was built, the sun direction was set from the level's sky rotation as `[-38, 215, 0]`, reasoning that a heading is the azimuth plus 180. But our object yaw turns counter-clockwise about +y (right-handed), and the reasoning assumed clockwise. The sun stood at azimuth 145, south-east, instead of the reference's 35, north-east. We confirmed it from shadows, on a top-down view of an isolated tree in the sun-visibility debug view: they fell to the north-west. Every station had been lit from the mirrored side for two passes, and every finding about light before this point was measured against the wrong sun. The fix was one number in the level file, `[-38, 145, 0]`. For anyone driving our editor over MCP: `level_editor_set_camera` takes a clockwise yaw, and an object's rotation is counter-clockwise. That is a trap, and we fell in it.

![Station floor with the sun at the reference's azimuth (u7). Ours, the reference, the difference. The big shadow is gone and both pictures look into the light](./assets/floor_u7_sun_fixed.jpg)

Floor went from 77.7 / 77.3 / 62.9 to 66.5 / 64.4 / 44.2 (diff / no-sky / 8x8) with the sun fix and the changes below. It remained the worst station by 20 levels.

### Albedo calibration

The reference does not use its foliage textures as they come. `textures.rs` normalises every species' foliage texture to a mean linear luminance of 0.09 (`FOLIAGE_LUMINANCE`; 0.085 for grass), and the hit shader multiplies by the species' material tint `mix(1, 2 tint, 0.6)`, with tints from `plants.bin`. The comment on the constant says it is Black Alder's luminance, the one the lighting was tuned on.

We measured our rendered leaf albedo per species on an isolated tree of each, in the albedo debug view, and the near mesh and the impostor agreed: 0.13 to 0.17. The reference's targets were 0.071 to 0.090. Our textures could not tell us that by themselves, because ours carry no alpha (the reference's have the leaf mask), so an unmasked texture mean misleads: our alder texture averages 0.067, and the same alder renders at 0.13. Grass did match the reference's texture (0.212 against 0.213), so its gain is simply the reference's own 0.40.

The correction went into calibrated copies of the leaf materials (`assets/fab/calib/*.material`, a colour multiply before the base colour), assigned per type through the foliage file's material slots with a second small tool, `retype.exe`. The atlases key on their materials, so they rebaked on their own, about 10 s each. Gains: aspen A (as pine) 0.52, hazel B 0.64, aspen B (as oak) 0.46, beech B 0.56, beech A (as spruce) 0.68, alder C (as birch) 0.56, grass 0.40. Bark unchanged, because the reference does not normalise bark. The lawn got its own calibrated copy at a gain of 0.5, which brought ground albedo to 0.075 against the reference's 0.061 at canopy.

None of this is an engine change, and we think that is right. An engine should render the material it is given. The reference made an artistic decision (all foliage at one luminance) and baked it into its loader. Matching it is a property of this scene's data.

One live edit of the ground's material slot made the editor rebuild the terrain's 6.4 M-triangle acceleration structure and lose its device to a GPU timeout. After that, material changes were made in files and the editor was restarted.

### Haze, the first time

Our up-facing ambient over albedo was 0.165 against the reference's 0.43, and our sky was 4.8 times darker than the reference's painted one. The reference's haze is a uniform extinction (Rayleigh at sea level plus 2e-6 per metre) toward a bright in-scatter colour. The engine knob that raises sky, ambient and aerial perspective together is the atmosphere's Mie (aerosol) scattering, so we swept it in the bench level: 0.004 per km (the Earth default), 0.012, 0.02, 0.03, 0.045. 0.02 won on the sum of the no-sky 8x8 numbers. After calibration and haze, more ambient stopped helping: rebuilding the canopy picture offline at ambient times 1.5, 2 and 2.6 was worse each time. So the engine's ambient was left alone. Keep the 0.02 in mind; we took it back later.

| Station | s7i (start) | u4: albedo calibrated | u5: + haze 0.02 | u7: + sun at azimuth 35 |
|---|---|---|---|---|
| floor | 77.7 / 77.3 / 62.9 | 81.8 / 82.3 / 69.6 | 79.8 / 81.8 / 69.1 | 66.5 / 64.4 / 44.2 |
| canopy | 49.4 / 55.8 / 45.9 | 44.1 / 48.1 / 37.4 | 42.7 / 47.9 / 37.5 | 40.4 / 45.5 / 35.7 |
| ridge | 43.9 / 46.0 / 30.8 | 41.6 / 42.8 / 28.2 | - | 42.5 / 44.6 / 31.0 |
| aerial | 30.9 / 32.5 / 19.8 | 30.5 / 32.1 / 18.8 | 27.6 / 29.1 / 16.7 | 26.8 / 28.7 / 16.0 |
| high | 26.9 / 26.9 / 19.8 | 25.5 / 25.5 / 16.3 | - | 24.1 / 24.1 / 15.7 |
| far | 36.0 / 35.0 / 20.6 | 35.5 / 34.2 / 20.6 | 31.1 / 32.6 / 19.7 | 36.4 / 33.9 / 21.3 |

(Diff / no-sky / no-sky 8x8. Ridge and high were not captured at u5.)

Calibration made the floor worse before the sun fix made it much better. A darker lawn in a shadow that should not exist is further from a sunlit one. And the sun fix moved ridge and far back by one to two levels: with the sun now behind-left at `far`, our clear sky away from the sun is darker than the reference's painted, cloud-lit one (sky alone 28 to 41 levels), which leaves the stand-in species and the ground's paint as what differs there. The GPU cost was unchanged, since all of it was data: 2.2 to 4.9 ms at 0.9 MP.

## The floor: a lawn the reference does not draw

The third pass ended with a plan for the floor. The native reference has a lawn layer: `src/lawn.rs` and `shaders/lawn.glsl` bake one small square of real blades like a plant impostor, tile it across the terrain, and march a ray through that height field in a slab one blade high above the ground, with the nearest blades drawn as geometry. It is a nice technique. The plan was a ground-layer parallax feature in our foliage plugin, several days of work. We were ready to start it.

The fourth pass read the reference pictures' own capture arguments first. `reference.json` in the web repository lists them: `--species Tree_,Shrub_,Wild_Grass --frames 64 --views ... --radius 7450 --clouds off`, and no `--lawn`. In the native engine, `ImpostorSettings::lawn` is false by default (`src/main.rs:161`); only `--park` turns it on. The reference's floor grass is its `Wild_Grass` patches, 147,532 of them, real alpha-tested cards to about 20 m and impostors beyond. Building the lawn would have added a look the reference pictures do not have. It was not built, and that is the cheapest decision in this post.

What did differ, in order of size:

The patch itself. The reference builds each patch with `tools/grass_to_mtree.py`: the Megascans asset's eight LOD0 clumps on a jittered grid inside a 2.6 m disc with a ragged edge, random yaw and scale, normals bent up (`0.45 n + 0.55 up`). That is 105 clumps and 449,000 triangles, plus or minus 1.5 m by 0.51 m. Ours was 48,000 triangles of sparser cards. We wrote `grass_patch.js` following the same recipe with its own seeded generator (the same distribution, not the same clumps), imported the result through the editor, and gave the ground cover the new mesh. Floor 8x8 44.1 to 41.3, for 0.3 ms.

The material. The reference shades every leaf top glossy (`rough = 0.35`) and transmits about 2.4 times the albedo through a blade. Our bench copy took roughness 0.35 and transmission 1, which at the time was the engine's cap. Measured neutral (40.3 against 39.9 at the floor), kept because those are the reference's values.

The alpha test. Our near leaves default to hashed alpha, which keeps a card's average coverage; on the clumps' fine blades that reads as a thin wisp. The reference tests a fixed threshold, lowered with the mip. Bench set to `test`: floor 41.7 to 40.3, no station worse. The plugin default stays hashed, which is the better default for an engine that does not know what it will be drawing.

The switch distance. The reference draws grass cards to 20 m and trees to 50 m scaled by height. Ours switches by projected pixel width, and at the bench's 720 internal pixels and 60 degrees a 16 m tree switches at about 16 m and grass at about 8 m. Setting `switch_pixels` to 200 reproduces the reference's distances: floor 8x8 40.3 to 39.0, for 7 ms more (`GBufferClassicSources` at 7.6 ms). On an 8.3 ms budget, 1.3 levels for 7 ms is a bad trade, and we rejected it. That is the kind of decision the ledger exists for: a measured difference with a measured reason to keep it.

What remained at the floor was light. On the reference's mesh pixels its radiance over albedo was 4.9, 5.5 and 7.1 (red, green, blue); ours 3.0, 2.7, 3.4. And the reference's own direct term, at most `(4.6 x 0.93 / pi x sin 38 + 0.2) x 2.2`, gives about 2.3 times the albedo on a sunlit flat surface. The reference's grass was brighter than the reference's own formula allows. We wrote that down as not settled and moved on. It got settled at midday, two sections from now.

### Sky visibility, folded into a channel we already had

The reference bakes a fourth atlas map: a visibility fit from 12 rays a texel over the whole sphere, applied in its hit shader as `ao x mix(0.7, 1, skyVis)`, with `skyVis = a + 2/3 b.y`. Our estimate in the second pass was 2 to 4 levels on far plants, and it needed an atlas format version and a new map.

It needed neither. A rooted plant only turns about the vertical, so `skyVis` is one number a texel, and the reference's `ao` scales only the sky's light, exactly as our stored occlusion does (it multiplies the indirect diffuse alone in our deferred lighting). So the factor is baked into the occlusion channel that already exists: the bake traces the visibility rays after the occlusion rays through the same queue and multiplies. No new map, no runtime read; the march, the view means and the far points all read the same texel. The setting, `impostors.bake_visibility_rays` (default 12, the reference's), joins an atlas's stored identity only when above zero, so old atlases kept their keys and every atlas baked once more. The bench's eight took about a minute.

Interleaved in one editor: ridge 2 levels closer, far 1 closer, aerial 0.5 to 1 further, the floor 0.3 to 0.5 further (darker crowns where ours was already near the reference's brightness). Net over the four stations no-sky -2.5, 8x8 -0.8. Kept: the reference's value, a net gain, no runtime cost.

### Too much sky under the trees

The fourth pass's per-class table pointed at one more thing:

| Station | Class (share) | Radiance ours / ref | Albedo ours / ref | Light over albedo ours / ref |
|---|---|---|---|---|
| canopy | plants 56% | 0.84 | 0.083 / 0.082 | 1.20 / 1.45 |
| canopy | ground 10% | 1.58 | 0.060 / 0.061 | 1.59 / 0.99 |
| ridge | plants 53% | 0.89 | 0.105 / 0.081 | 1.42 / 2.10 |
| ridge | ground 17% | 1.49 | 0.089 / 0.053 | 1.74 / 1.96 |
| far | plants 39% | 0.90 | 0.121 / 0.083 | 1.18 / 1.92 |

At canopy, with equal albedo, the forest floor was 1.58 times the reference's radiance. The reference's ground takes `skyUp x ao` with `ao` from 30 m rays per pixel; its comment says the canopy overhead blocks most of the sky. With GI off in the bench, nothing occluded our sky light at that scale, since screen-space AO is short-range. Turning GI back on did not help (canopy 44.7 to 45.0, ridge 42.2 to 43.9, for 1 to 2 ms).

The web port solves this without rays: it stores a crown cover index per tree and computes sky visibility from it with a gap model over four zenith bands. We built the same thing on the cover grid we already had for distant shadows. Each 31 m grid cell carries the crown discs of the stored cells under it (`count x pi r^2 / edge^2`), and a full-screen pass in the meshes plugin multiplies the canopy's sky visibility into the frame's indirect occlusion, using the web port's four bands and its gap law. We made two choices that differ from it: our cells have no side index, so the side index equals the top one (it only matters toward the horizon, where the cosine weight is small), and the crown area is the bounding disc, an upper bound. We also leave thin two-sided surfaces (leaves, blades, crowns) out, as the native reference gives them only short rays.

The pass costs 0.01 ms at the canopy station. The combined AO over the canopy view's ground went from 0.78 to 0.28, as strong as designed. The ground's brightness ratio went from 1.94 to 1.81 times the reference's at canopy and 1.63 to 1.54 at ridge. The picture difference was neutral within noise (no-sky sum 237.4 to 238.9, 8x8 155.8 to 155.2).

The estimate had been 1 to 3 levels, and it was wrong. The fourth pass's split had already said why, and we had not read our own table carefully: of the canopy floor's 1.6 light over albedo, 1.2 is the sun's direct term. Even a black sky would leave the canopy floor about 1.4 times the reference's. We kept the occlusion on (both references darken the floor's sky light under the canopy, ours now does too, physically and nearly free), and the remaining gap moved to a line in the "not done" list: the floor's direct term, cause not settled.

## Grass: transmission, contact shadows, and a choice

By midday the trees looked right in the sheets and the ground cover did not. So we audited every foliage tier (near geometry, impostor, far point, painted blades, hard surfaces) against every lighting technique the trees used, from the code, with file and line. Our lighting has no per-kind branch anywhere: a kind gets a technique through what its drawer writes into the frame's surface (flags, subsurface colour, occlusion, normal), and the deferred pass lights every pixel the same way. So a shrub, a flower and a grass patch are the same row of that table. They differ only in their material data. The audit found three gaps.

Painted blades wrote a plain opaque surface: a back-lit blade got no light through at all. Near stored plants wrote no tint seed, so a plant's near mesh was the species' mean shade while its impostor and far point were tinted, which gave a colour pop at the switch and identical near grass patches. And the grass's brightness, the item left open in the fourth pass, turned out to be transmission.

The reference's `Wild_Grass` patches are mesh leaves. Their transmission is `albedo x transTint x (mask x transTint.w)`, where `transTint` is `2 x TRANS_GAIN x translucency_tint` (`renderer.rs`; `TRANS_GAIN` is 8, the tint neutral at 0.5) and the mask is normalised to a mean of 0.33. That is a mean transmission of 2.64 times the albedo. `main.rgen` lights it as `trans x 2 / pi x E x max(-ndl, 0) x sh`, after turning the normal toward the eye. So a back-lit blade gives `5.3 x albedo / pi x E x cos`: five times a front-lit Lambert surface of the same colour. That is where the 4.9, 5.5 and 7.1 came from.

Ours was `subsurface_color / pi x cos`, with `subsurface_color = albedo x transmission`, and transmission capped at 1 with the comment that a thin surface lets through at most its own colour. Our back-lit grass got at most a fifth of the reference's light through.

The cap was not physics. A thin leaf's energy bound is that reflectance plus transmittance is at most one, per colour channel. Nothing requires transmittance to be at most reflectance. The reference's leaf colours are normalised dark (mean luminance 0.09), so its light through is several times its colour and still inside the bound (0.09 + 0.48). So the engine changed: transmission now goes up to 8 (the reference's gain, `TRANSMISSION_MAX`), and the frame clamps what a surface lets through to `1 - albedo` per channel, in the one function every drawer writes through. Existing materials with a share of at most 1 are unchanged unless their colour is above 0.5. Impostor atlases store transmission over a scale of 8 now, which bumped the atlas format from 3 to 4, so everything baked again. Near plants take the tint seed through a field a stored plant never used, and painted blades transmit (`foliage.blade_transmission`, default 1).

Then we measured the reference's 2.64 on the bench grass, swapping the ground cover's file live between copies whose material differs only in transmission, in the order k 1, 2.64, 5.3, 1, 2.64:

| | k 1 | k 2.64 | k 5.3 | k 1 again | k 2.64 again |
|---|---|---|---|---|---|
| floor no-sky | 61.75 | 61.30 | 62.30 | 61.77 | 61.26 |
| floor luminance ours / ref | 0.850 | 0.886 | 0.923 | 0.850 | 0.885 |
| canopy no-sky | 46.17 | 47.38 | 49.42 | 46.20 | 47.36 |

The reference's own number brings the floor halfway to the reference's brightness and half a level closer. At canopy, where the grass is mostly impostors in the crowns' shadow, it costs 1.2 levels. Net over the two stations it is worse, so the bench keeps 1. The engine change stays, because it removed a cap that had no physical basis and changes nothing for existing data. That is an uncomfortable result to publish: the faithful value measures worse. We think the reason is downstream. Our canopy floor is already too bright from the direct term, and adding light anywhere under the canopy makes that worse.

We also checked the floor's hue, because ours read yellower. In albedo it is not (green over red 1.11 for us against 1.03 for the reference; per class ours is slightly brighter). The yellow is in the light. The reference's translucency tint for this grass is (0.362, 0.5, 0.325), so light through a blade is green, red and blue at 0.72 and 0.65 of green; ours is a neutral scalar. Since our transmission is linear in its share, the effect can be simulated from two captures without building anything. A green tint was worth 0.3 to 0.4 levels, under the noise. A coloured transmission would be the right material feature, but it needs a colour in the material row and the atlas, which have no free channel. Not built.

### Contact shadows

Then came a report from the user: grass near the ground looked like it floated, with no shadow at its base. A standing clump cast a traced shadow, blobby and a little off its base, and low or sparse blades cast none. The causes, read from the code: under the traced sun, the lighting took the traced visibility alone, so the screen-space contact-shadow march, which the shadow-map path applies, never ran. The traced march starts 5 cm plus a quarter pixel off the receiver and skips a texel of the atlas, and a patch's atlas holds its blades as partial coverage, so anything within a blade's height of the ground is below its scale. And the bench's sun had `cast_contact_shadows` false, the light component's default.

The fix takes the contact march's visibility together with the traced one (`min`, the nearer occluder). The first build applied it to every receiver, and it went wrong:

![Grass at the floor station, looking down, from the first contact-shadow build. Left: the sun's contact shadows off. Right: on, applied to every receiver. The clumps are grounded, but the blades shade each other through the depth buffer and the whole patch goes olive](./assets/grass_contact_ab.jpg)

Every clump was grounded with a crisp shadow at its base, and the blades also shaded each other through the depth buffer, which has no thickness. Floor no-sky went from 61.75 to 64.26, the grass olive, and lighting cost 0.3 ms more. So the second build skips thin two-sided receivers: blades and leaves keep the traced term, while the ground, bark, rocks and buildings take the contact march.

![The second build, looking down at the same grass. Left to right: base (contact off, ground conform off), contact on with blades skipped, contact on plus ground conform. The blades keep their brightness; the ground between them now carries their shadows](./assets/grass_contact_skip_conform.jpg)

Interleaved twice at the floor:

| Floor station | no-sky (run a / run b) | Luminance ours / ref | GPU pass sum ms |
|---|---|---|---|
| base (contact off, conform off) | 61.99 / 62.02 | 0.849 | 3.0-3.4 / 3.0-3.1 |
| contact on (blades skipped) | 63.61 / 63.60 | 0.835 | 3.1 / 3.1-3.6 |
| contact on + ground conform | 63.55 / 63.64 | 0.835 | 3.1 / 3.2-3.5 |

The contact march looks better. Every clump sits on the ground. And it measures 1.6 levels worse at the floor, because the ground inside a patch now takes its blades' shadows and the patch reads darker, while the reference's floor is already brighter than ours. At canopy and ridge it was neutral (46.18 against 46.19; 43.50 against 43.46). We kept the engine change, since it only acts for a light that casts contact shadows, and left the bench's sun at false. A level that wants grounded grass turns it on for its sun. It is a look decision, and the numbers for it say "neutral to slightly worse against this one reference". We would turn it on in a game.

### Ground conform: where we go further than the reference

A stored plant stands on one plane through its root. The reference's grass patch is a flat 3 m disc tilted to the slope and rooted 3 cm under the surface, and ours sits at exactly 3.0 cm, as its recipe puts it. On uneven ground the disc's edge floats or sinks by a few centimetres. Ours now does more than the reference here. After the near drawer writes its rows, a compute pass traces nine short rays per row down through a 3 x 3 grid across the row's radius, against the traced scene's ground, and stores the heights relative to the centre in the row's previous-transform field (a placed plant never moves, so its previous transform is its transform). The vertex stage lifts each vertex by the bilinear height under it, fading out from the root to the plant's height, so roots follow the ground and tips stay put. The reference's trees stand 15 cm into the ground; the same lift applies to any stored plant in the near set.

It costs nine rays per near row (83 near grass patches at the floor in one editor: about 750 short rays a frame) and a few ALU per vertex. On this bench it measured as no change at all, because the reference's ground is smooth under a 3 m patch. We kept it on by default anyway. That is our one deliberate deviation in the ledger marked "quality": the reference does not do it, it costs almost nothing, and on a rougher ground it is the difference between grass that sits on the ground and grass that floats.

## Distance: mountains, rivers, and the colour of the air

By late morning two gaps at the distant stations were obvious from the sheets. The reference had rivers, clearly visible from the air, and we had none. And our distant mountains were softer, flatter and hazier than the reference's.

The rivers were sitting in data we already had. The native reference has no water object. Its terrain mesh carries the water in a UV channel per vertex: `u` the water's depth over the bed, `v` the bank nearness, the two layers of `terrain.bin`. Where the interpolated depth exceeds 1 cm, the hit is the bed (albedo times 0.55), and the ray generation shader puts the surface at that depth above it and shades water there: refraction of the lit bed with Beer-Lambert absorption `(0.42, 0.10, 0.075)` per metre, in-scatter, three octaves of flowing ripples, a ray-traced reflection by Schlick Fresnel with F0 0.02, and a sun glint. Within our plus or minus 11.9 km there are 26,893 wet nodes, a mean depth of 0.49 m, and a surface falling from 409 m to 86 m along its course: a river dropping 300 m.

Our converter had written only the bed heights; the layout notes literally said "depth layers in `terrain.bin` not used". And our water plugin could not have drawn the result anyway. A water volume's surface was one flat rest height, an ocean grid or a box, at most eight of them. One flat height per body cannot draw a river that falls 300 m.

So a water volume's surface can now be a mesh. A `.watersurface` file (vertices as x, y, z and depth, plus triangle indices) decodes on a SceneDB worker into two GPU pools, and the surface pass draws every mesh surface in one non-indexed draw over the index pool: the vertex stage pulls an index, finds the volume whose range holds it (at most eight tests), and places the vertex at the volume's owner. The shading is the existing water's. The CPU never learns the meshes' sizes, so nothing is read back and nothing runs per frame. A mesh surface is only seen from above: no planar capture, no crests, no underwater medium. `ref_layout water` writes the reference's water layer over the whole 60 km as one such file: every terrain cell with a corner under water, the terrain's own diagonal, each vertex at `bed + depth - 1 cm`, so that the surface rises above the ground exactly where the interpolated depth exceeds 1 cm, the reference's own test. 97,912 vertices, 132,586 triangles, 3.2 MB, with the reference's river optics on the volume.

Turning the river on made some frames go black. That story, the unused water rows that read as an endless ocean at the frame origin's height, has its own post. Here it is enough to say the bisection found it, the fix is in, and a software-adapter test now fails on the old functions.

While building the water we also found that distant water had never received aerial perspective, sea included: water is drawn after the sky's composite, so the land beside it was hazed and the water was not. The aerial-perspective volume is now a frame contract that the sky publishes and the water reads.

The mountains came next. The reference's terrain is the same graded grid out to plus or minus 60 km. Ours stopped at 11.9 km, so at aerial, ridge, high and far our skyline was the cut edge of our mesh, while the reference's highest peaks, 1.2 to 2.0 km high, stand 14 to 40 km out. `ref_layout terrain --half 60000 --hole 11880.6` writes the rest as a ring with the same grid lines, so it meets the inner mesh without a seam: 1.96 M vertices, 3.91 M triangles, 126 MB. Both meshes now carry the true altitude in a second UV channel, with the Earth's curvature taken back out, and a bench terrain material uses it for the reference's own mountain zones from `tri.rchit`: alpine 1250 to 1450 m, rock where steeper than 0.3 (0.2 alpine) or above 1600 to 1800 m, scree in the alpine zone, snow above 1650 to 1780 m on gentler slopes. Every world coordinate in that material comes from the mesh, because the material graph's world position is relative to our frame origin, which moves in 1024 m cells. An altitude read from it would change when the eye crosses a cell. (The bench lawn's patch noise has exactly that flaw. We noted it and left it.)

![Station aerial. Top: ours at the start of the water and distance pass (x0). Middle: ours at its end (x4), with the terrain to 60 km, mountain zones, the river on and haze C. Bottom: the reference. The skyline is now the reference's ridges. The river is drawn but hidden under our crowns at this grazing view](./assets/aerial_x0_x4_ref.jpg)

![Station far, the same three: ours at x0, ours at x4, the reference. The far ranges on the right appear in ours now. Our mountains stay paler, bluer and flatter than the reference's warm brown ones](./assets/far_x0_x4_ref.jpg)

With the terrain and the zones, every station where distance is seen got a little closer (high 24.32 to 23.43 no-sky, aerial 29.05 to 28.79, far 34.15 to 34.04). The river corridors still did not show from the aerial station: our crowns close over the 10 to 30 m channels where the reference shows open water and pale banks. Our stand-ins are wider (oak at 1.64 times) and our beech is taller, and the reference paints pebble bars and mud from the bank-nearness layer, for which our ground had no layer. So the converter learned to write the nearness into the terrain's UVs too, and a second bench material adds pebble bars, mud and wet grass at the reference's thresholds, with the wet ground darkened above the water line. Pebble and mud are flat stand-in colours; we have no scan for either.

![Station high. Top: ours at x4, river on, no banks. Middle: ours with the banks (x5). Bottom: the reference. The river corridors read as lines through the forest now; before the banks they did not show at all](./assets/high_banks_x4_x5_ref.jpg)

### The haze that was hiding our forest

Then the haze. The third pass had raised the bench's aerosol from 0.004 to 0.02 per km "to bring the ambient up with the sky". Now we split what that did with an A/B in one editor: A is 0.02 with a 1.2 km scale height (current), B 0.004 / 1.2 km (Earth default), C 0.004 / 6 km (the same aerosol column as A, a fifth of it near the ground), D 0.002 / 20 km (the reference's 0.002 per km, nearly uniform). Besides the station scores, a crop of the mountain band alone, measuring its mean luminance and its local contrast (the mean over 8 x 8 blocks of the luminance's deviation):

| Mountain band (luminance / contrast) | Reference | A | B | C | D |
|---|---|---|---|---|---|
| aerial | 187.6 / 7.58 | 195.3 / 7.14 | 183.8 / 9.89 | 183.6 / 9.48 | 176.6 / 10.23 |
| far | 170.2 / 14.60 | 169.1 / 9.35 | 160.1 / 11.14 | 160.0 / 10.94 | 154.0 / 11.31 |
| ridge | 199.0 / 8.52 | 194.0 / 5.75 | 189.1 / 7.04 | 187.8 / 6.91 | 182.7 / 7.25 |
| high | 181.8 / 6.77 | 187.2 / 4.02 | 183.0 / 4.62 | 181.7 / 4.47 | 176.1 / 4.73 |

At the ground stations, where the air between eye and surface is short, A against C changed luminance by 2 percent. That is all the "ambient" the 0.02 had ever added. At the distant stations it added 7 to 8 percent: a veil of bright aerosol light over every surface 1 to 15 km away. The reference's mountains have 1.3 to 1.7 times our local contrast, and every lower-aerosol variant moved our contrast toward theirs while keeping the band's brightness within 2 to 6 percent.

On the final terrain the same A/C gave this:

| Station | A no-sky / 8x8 | C no-sky / 8x8 |
|---|---|---|
| aerial | 28.80 / 15.52 | 32.44 / 19.01 |
| far | 34.00 / 20.95 | 37.33 / 24.38 |
| ridge | 43.94 / 28.98 | 44.09 / 28.13 |
| high | 23.43 / 14.57 | 26.00 / 16.70 |

A wins the whole-picture numbers by 2.6 to 3.6 levels at aerial, far and high. It wins because its veil lifts our mid-distance forest, which is darker than the reference's for a different reason: the stand-in species, whose light over albedo the earlier passes measured at 0.6 to 0.8 of the reference's. C is the reference's kind of air, and it gives the mountains 12 to 35 percent more of the reference's contrast.

We took C. This is the decision in the post we would most like a second opinion on, so here is the reasoning. The ledger's rule is that a difference needs a reason. A's reason is that it hides another gap. If we keep A, the day the real pines and spruces arrive the veil will be wrong and we will have forgotten why it was there. With C, the scores lost 3 levels at three stations, and the stand-in species' gap became visible instead of fogged over. We accepted that.

### Grey air, then coloured air, then the wrong suspect

What was still wrong with the mountains was their colour: lavender and flat against the reference's warm brown. We had a theory, and it was a good one. Our aerial-perspective volume stores the mean of the three channels' transmittance in its alpha, and the composite blends `scene x a + in-scatter`. Over the 15 to 60 km the terrain now reaches, that grey number is a large error: at 30 km and about 0.7 km up with haze C the true transmittance is about (0.76, 0.62, 0.36), and the grey one is 0.58 for all three. The distant rock loses 24 percent of its red and keeps 61 percent too much blue. The reference applies `exp(-beta t)` per channel.

The textbook fix is dual-source blending, which our device does not request and which is not universal on Quest, Android or the web, all targets we care about. So the aerial kernel now also writes the per-channel transmittance into a second 32^3 volume (256 KB), published as its own frame contract, and the composite draws twice with plain blending: one draw multiplies the destination by the per-channel transmittance, a second adds exactly what the single draw used to add. Both draws run in the same render pass on the same target. The single-draw path stays for the setting's off position (`sky.aerial_colour_transmittance`, default on).

It did what it should: red up, blue down, by 1.5 to 3 levels on the far mountains. It moved us away from the reference by the per-pixel metric at `far` (no-sky 35.98 to 37.50, reproduced at 37.35). The colour path was correct and the theory was wrong. At these distances the air's own light is most of the pixel, so the transmittance's colour barely shows. The measurement that said so: the far mountains over the horizon sky are 159.7 / 197.5 = 0.81 in ours and 185.9 / 230.3 = 0.81 in the reference. Our far land sits in the same relation to our horizon as theirs does to theirs. So the integration and the transmittance were never the gap. The horizon sky itself was: ours (175, 202, 221) against the reference's (221, 232, 241), and at the zenith 171 against 227.

We kept the colour path (it is physically right and its cost was below the noise, under 0.03 ms) and went back to the reference's code for the sky:

```glsl
col = col * T + hazeColor(dir) * (1.0 - T);
```

That is the whole of the reference's forest haze: `T = exp(-beta t)`, with `beta` Rayleigh at sea level plus 2e-6 per metre of aerosol at constant density, and the aerosol only scatters. `hazeColor` is a fixed pale blue, 0.95 x (0.47, 0.58, 0.72), plus a forward lobe round the sun. Ours integrates in-scattering through a real atmosphere, with the bench's aerosol at 0.004 per km scattering and 0.0033 per km absorption. That is a single-scattering albedo of 0.55: nearly half of what the aerosol meets is absorbed instead of scattered toward the eye. It darkens and saturates the horizon and every far haze. The reference has no absorption at all.

So: `mie_absorption` 0.0033 to 0.00044 per km, a single-scattering albedo of 0.9, the usual clear-day continental value (the reference's is 1). Measured with one restart between:

| Station | no-sky before | after | 8x8 before | after | sky alone before | after |
|---|---|---|---|---|---|---|
| floor | 61.76 | 61.74 | 39.07 | 38.97 | 75.43 | 72.18 |
| canopy | 46.24 | 46.32 | 35.08 | 35.12 | 31.80 | 27.92 |
| ridge | 43.63 | 43.89 | 27.52 | 27.92 | 39.38 | 35.48 |
| aerial | 32.49 | 31.86 | 18.98 | 18.11 | 8.16 | 5.86 |
| high | 26.20 | 25.20 | 16.87 | 15.96 | - | - |
| far | 37.38 | 36.77 | 24.45 | 23.67 | 41.62 | 38.17 |

![Station far, mountain band. Top: ours before the absorption change. Middle: ours after. Bottom: the reference. The horizon and the far land lift a little; the reference's sky and haze are still brighter and whiter](./assets/far_absorption_before_after_ref.jpg)

It is right, and it closed 3 to 4 of roughly 30 levels on the sky. Far mountains went from (150, 161, 172) to (153, 164, 175) against the reference's (183, 186, 194). The rest of that gap is the reference's sky. `skyColor` in `main.rgen` is a painted gradient between a horizon colour (0.40, 0.56, 0.80) and a zenith colour, plus a sun glow, plus, when the volumetric clouds are off, a layer of fair-weather cumulus painted on a flat plane so that still frames can accumulate. Its haze colour is a constant near that horizon colour. Ours is computed from an atmosphere at exposure 1. You can make an atmosphere look like a painted sky by changing the sky model or the exposure of the whole picture, but the floor station is already too dark against its sky, so raising exposure to brighten the sky would push the floor further off. This is open, and the decision is not ours to make in a bench.

![Station canopy at the end (x6). Ours, the reference, the difference. Our sky is computed and clear; the reference's is a painted gradient with painted cumulus. The difference panel shows the sky carrying most of the error at this station](./assets/canopy_x6_painted_sky.jpg)

### White water, and a zigzag

One more water item, because it went wrong in a way worth showing. The reference's river rule for foam is `smoothstep(0.14, 0.02, depth)` times a lace noise, mixed at 0.6. Ours passed each vertex's depth through to the fragment and raised the foam source the same way. From the air, every bank turned into a dotted white line:

![A crop of the ridge station from the final capture set (x6), ours only. The banks of the river carry a dotted white line: the per-vertex foam term, before it was removed](./assets/ridge_foam_dots_crop.jpg)

Close up, in the showcase level, it was a solid white zigzag across the river. The river mesh's triangles are about 50 m across, and a triangle with a dry edge vertex is "shallow" over tens of metres once depth is interpolated per vertex. The reference evaluates depth per pixel, where it is real. We removed the term entirely, and the surface shader is back to its earlier text. Done properly it needs depth per pixel: the surface height minus the terrain height under that pixel, from the scene depth or a bed heightfield beside the `.watersurface`. Not built.

## The scoreboard, start to end

Whole-picture diff across the whole run, per station, from the first scoreboard to the last capture set (x6, after the absorption change):

| Station | A (first scoreboard) | b0 | s7i | u7 | v7 | w2 | x4 | x6 |
|---|---|---|---|---|---|---|---|---|
| floor | 67.1 | 67.3 | 77.7 | 66.5 | 65.3 | 64.7 | 65.0 | 64.2 |
| canopy | 37.5 | 38.0 | 49.4 | 40.4 | 39.7 | 40.7 | 41.6 | 40.5 |
| ridge | 41.8 | 41.8 | 43.9 | 42.5 | 41.0 | 41.7 | 42.4 | 41.4 |
| aerial | 31.7 | 31.8 | 30.9 | 26.8 | 27.0 | 27.0 | 30.2 | 29.5 |
| high | 28.7 | 28.0 | 26.9 | 24.1 | 23.4 | 24.3 | 26.0 | 25.2 |
| far | 33.1 | 33.1 | 36.0 | 36.4 | 35.6 | 36.6 | 38.8 | 37.2 |

And the masked numbers (no-sky / no-sky 8x8), which only exist from the second pass on:

| Station | s7i | u7 | v7 | w2 | x4 | x6 |
|---|---|---|---|---|---|---|
| floor | 77.3 / 62.9 | 64.4 / 44.2 | 63.1 / 41.3 | 62.0 / 39.5 | 61.7 / 39.1 | 61.7 / 39.0 |
| canopy | 55.8 / 45.9 | 45.5 / 35.7 | 44.5 / 35.1 | 45.9 / 34.9 | 46.2 / 35.1 | 46.3 / 35.1 |
| ridge | 46.0 / 30.8 | 44.6 / 31.0 | 42.6 / 28.8 | 43.5 / 28.4 | 43.7 / 27.6 | 43.9 / 27.9 |
| aerial | 32.5 / 19.8 | 28.7 / 16.0 | 29.0 / 16.4 | 29.0 / 15.7 | 32.4 / 18.9 | 31.9 / 18.1 |
| high | 26.9 / 19.8 | 24.1 / 15.7 | 23.4 / 15.1 | 24.3 / 15.6 | 26.0 / 16.7 | 25.2 / 16.0 |
| far | 35.0 / 20.6 | 33.9 / 21.3 | 32.7 / 20.6 | 34.2 / 21.2 | 37.3 / 24.4 | 36.8 / 23.7 |

Read this table with the story next to it. From the first scoreboard to now the floor moved 3 levels whole-picture and the far station moved 4 the wrong way. Without the story, that looks like a day and a half for nothing. In between, the far station gained a forest it did not have, the floor lost a shadow from a sun on the wrong side, the bench lost the clouds the reference did not draw, and the bench took the reference's kind of air, which cost 3 levels at three stations on purpose. The masked floor went from 62.9 to 39.0 on 8x8 blocks, which is most of what was fixable there. The distant stations' last numbers are worse than their best (u7 and v7) because of the haze choice, and we expect them to recover when the species do. What every sheet shows is that the remaining difference now has a name at every station.

![Station aerial at the end (x6). Ours, the reference, the difference. Mountains, river and air are the reference's; the forest's tone in the middle distance is where the stand-in species show](./assets/aerial_x6_final.jpg)

![Station floor at the end (x6). Ours, the reference, the difference. The reference's conifers on the left are our stand-in broadleaves; the reference's lawn is brighter and greener under back light](./assets/floor_x6_final.jpg)

GPU time at full clock, from the last pass. The editor ran at 146 Hz with the GPU at 2670 to 2700 MHz, a viewport of about 2760 x 1225 (3.4 MP output, 92 percent of 2560 x 1440's pixels), TSR balanced, pass sums over two 5 s windows:

| Station | switch_pixels 640 (ms) | 320 (ms) |
|---|---|---|
| floor | 8.2 | 13.3 / 13.4 |
| canopy | 9.8 / 9.7 | 10.0 / 10.2 |
| ridge | 9.1 / 9.1 | 8.9 / 9.0 |
| aerial | 7.8 / 8.7 | 9.2 / 8.7 |
| high | 3.8 / 4.1 | 4.1 / 3.7 |
| far | 7.6 / 6.3 | 7.4 / 7.5 |

Against our 8.3 ms target, high and far pass, aerial is on the line, and ridge and canopy are 0.6 to 1.7 ms over. The project's `switch_pixels` of 320 costs the floor 5 ms, all of it in `GBufferClassicSources` (grass patches as near geometry, 449,000 triangles each); at 640 that pass is 0.5 ms. The largest pass at canopy, ridge, aerial and far is the impostor G-buffer, 2.6 to 4.7 ms. At a true 2560 x 1440, add about 5 to 8 percent. The web reference measured 6.8 to 9.9 ms on an RTX 5080 at native 1080p. A pulsar build was running on the CPU during the first of these timing windows; it changed the frame rate (90 to 140) but the GPU pass sums were not affected.

## Where we differ on purpose

The ledger ended the day with a list of places where we deliberately do not match the reference, and each one has a measurement behind it:

- Far points at 6 px in the bench, 2 px in the plugin. Once the points take per-view means they measure the same as 2 px, for 5.7 ms less at the aerial.
- Hand-over by projected pixel width, at 640 in the bench. The reference's distances (`switch_pixels` 200) gain 1.3 levels at the floor for 7 ms.
- Hashed alpha as the engine default, fixed-threshold test in the bench. Hashed keeps coverage, which a generic engine should prefer; the bench matches the reference.
- Transmission bounded by energy (`1 - albedo` per channel). The reference's 2.64 is inside that bound and allowed now; the bench keeps 1 because 2.64 measured worse overall.
- Ground conform for near plants. The reference does not do it; it costs nine rays a row and measured neutral here.
- Contact shadows available under the traced sun. They look better and measure worse; off in the bench, a per-light choice.
- A computed atmosphere instead of a painted sky. The sky is measured out of every no-sky number. Whether the engine should offer a painted sky for scenes that want this look is the open decision.

The bench project carries most of the matching. The engine got the fixes that would have been bugs in any scene, and the features any scene can use. A default only took the reference's value where that value belongs to the technique (12 visibility rays in the bake, for example) and never where it belongs to this map.

Most of the gaps were data. We expected shaders. The sun was mirrored. Sam's debug pictures were encoded in a way we had not read. His albedos are normalised by a loader we had not opened. His terrain was five times wider than ours, his rivers were in a layer we had dropped, and his air does not absorb. The shader bugs we did find were real and some were embarrassing (a third of the forest never culled; a traced shadow that never ran in the default sun mode), but we found them because a fixed camera and Sam's picture made them visible. We had looked at our own pictures for weeks without seeing them.

## Credit where it belongs

Almost everything we measured against in this post was built by one person: Sam ([SamG-Coder](https://github.com/SamG-Coder)). He wrote SmartImposter, the ray-traced forest renderer this whole bench copies, and its WebGPU port, and he did the part most renderers never do: he published the method that judges them. The six stations, the ground-truth pictures, the block-error metric and the record of roughly 200 measured experiments are all his, and all in the open. When we say a number of ours is "close", we are using his definition of close.

Our own impostors started from his design, our shaders keep his copyright notice where they follow his code, and the far-field points, the traced impostor shadows and the canopy sky term in this engine were ported from his work. Both projects are MIT-licensed, which is the only reason a post like this could exist. Thank you, Sam.

<!-- TODO(user): add what you know of Sam beyond the public profile (how we know him, anything he'd want said) and check he is happy with this wording before publishing. -->

The plant models in both of his projects are Quixel Megascans from Fab, used under Fab's Standard License. His repositories license only their code, not those assets, and the same holds for our bench copy and the pictures in this post.

## What is not done

- The stand-in species. Oak, spruce, birch and pine are other trees wearing their coordinates, and heather is missing. Every distant station's remaining gap is mostly this, and the haze choice made it more visible on purpose. It needs those assets exported the way the beech and hazel were; nothing in the engine will close it.
- The sky. The reference paints its sky and haze as fixed pale colours; ours is an atmosphere at exposure 1. Whether to offer a painted-sky mode or change exposure for the whole picture is undecided.
- The floor's direct light under the canopy, 1.2 times the albedo against the reference's whole 1.0. Sun visibility shows no large gap between the two; the cause is not found.
- The open ground's radiance at the floor, 0.46 of the reference's. The reference's terrain is shaded with layers its debug albedo does not show, so it cannot be matched from its debug views.
- Coloured transmission through leaves (the reference's green light through grass). Worth 0.3 to 0.4 levels in simulation; it needs a channel the material row and the atlas do not have.
- River white water done per pixel. The per-vertex version is removed.
- The aerial-perspective volume's near slices: 32 slices to the horizon put only four in the first 15 km, so in-scatter at 1 km reads as at about 1.3 km.
- Painted far forest past the grown 7.45 km, which the reference paints on the ground from a mask we do not have.
- Our beech is 14 percent taller than the reference's beech, cause unknown.
- A real 2560 x 1440 frame. Our numbers are a 3.4 MP editor viewport scaled by pixel count.
