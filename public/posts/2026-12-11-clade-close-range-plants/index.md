---
title: "Clade draws the near trees of a 5 trillion triangle forest from instanced pieces"
date: "2026-12-11"
author: ["tristanpoland"]
tags: ["rust", "helio", "foliage", "clade", "virtual-geometry", "lod", "wgsl", "dx12", "gpu-driven", "pulsar"]
description: "Our reference forest is 5.02 trillion triangles if every plant is its full mesh. Clade draws the plants near the camera as a trunk plus instanced branch and leaf pieces, each with its own cooked levels, culled and rasterized on the GPU. How the cook passes a quarter-pixel fidelity gate, how the A/B suite tries to tell it from the classic mesh, and the DX12 bug that drew a tree in our forest as a cloud of bark flecks. One beech is the worked example."
thumbnail: ./assets/thumb.jpg
---

At seven minutes past nine on the morning of 11 December, the editor drew a tree from our test forest, beech_B, through Clade, the engine's new close-range plant renderer, as a few hundred flecks of bark floating over an empty meadow. No trunk, no branches, no leaves. Just small slivers of twig, hanging in the air roughly where a crown should be, and under them a perfectly good tree-shaped shadow.

![A high view across a forested valley, with a river winding through the trees and mountains on the horizon under a clear sky](./assets/forest-level-hero.jpg)
*The forest level in the editor, from high above.*

By the afternoon, after the shading fix described below, the same camera showed this:

:::compare
![Classic: beech_B drawn whole by the classic near drawer from its 1,995,772 triangle classic mesh](./assets/level10-classic-now.jpg)
![Clade: the same tree and camera through Clade, after the DX12 and shading fixes](./assets/level10-clade-now.jpg)
:::

Left is the classic mesh. Right is Clade. Drag the line. The trunk, the branches and the leaves match closely.

Clade is how the engine draws a plant when you are close to it: a trunk, plus branch and leaf pieces that are drawn many times over, each piece with its own cooked levels of detail, culled and rasterized on the GPU, so that the result is indistinguishable from the full plant (the composed source, defined below) and costs less. The forest it is built for is the reference layout in our bench project: 4,007,012 trees of six kinds and 147,532 ground-cover instances. Draw every plant as its full classic mesh, one copy per plant, nothing culled, nothing simplified, and no instancing counted as a saving, and the frame is 5,024,825,533,639 triangles, about 5.02 trillion. That is the number in the title. What a frame actually draws is far smaller: at eye level in the start clearing we measured about 31 million triangles of plants, 2.3 million of them from Clade ([the table is near the end](#what-one-frame-of-the-forest-draws)). The bug turned out to have nothing to do with plants, and it is the best story in this post, so it gets its own section after the Clade ones. Before it makes sense, though, you need to know why a beech is drawn as 743 separate things.

| Plant | Triangles in its mesh | Instances | Triangles in the forest |
|---|---|---|---|
| beech_B | 1,995,772 | 1,225,850 | 2,446,517,106,200 |
| aspen_A | 1,447,942 | 690,204 | 999,375,360,168 |
| hazel_B | 596,664 | 1,483,155 | 884,945,194,920 |
| alder_C | 932,377 | 447,893 | 417,605,131,661 |
| aspen_B | 1,147,580 | 134,769 | 154,658,209,020 |
| beech_A | 2,203,598 | 25,141 | 55,400,657,318 |
| wild_ref ground cover | 449,486 | 147,532 | 66,313,568,552 |

The six trees add up to 4,958,501,659,287 and the ground cover to 66,313,568,552. The two terrain meshes add 10,305,800 and the shrubs file is empty. We counted these from the layout and mesh files, nothing estimated. "Full mesh" in this post means the classic mesh in that table. "The full plant" or "the composed source" means the original asset it was made from, which the next section gets to, and which is far larger.

The machine for everything here is one RTX 4090 under DX12 on Windows, in release builds of the engine, with the editor or our headless A/B harness doing the rendering. Each number says which.

## The problem up close

Our forest work so far has been about distance. Trees far away are [smart impostors](/posts/2026-12-05-smart-impostors), a box per tree that ray-marches a baked atlas of 12 x 12 views and writes real G-buffer surfaces. Trees further still are points. Both are cheap per tree, and both stop being acceptable when you walk up to one. An atlas texel on a 20 m tree is several centimetres; at walking distance it is magnified 8 to 10 times. Impostors up close look like impostors.

Inside the hand-over distance, then, a tree has to be geometry. Until this week that meant the classic near drawer: the whole tree's mesh, drawn at full detail, every frame. And that gets expensive fast. We measured it on 10 December on the bench map, the floor and canopy cameras, with `impostors.switch_pixels` at 640 (how the bench was set) and at 200 (roughly where the reference renderers we compare against hand trees over):

| Station | `switch_pixels` | Near plants | `GBufferClassicSources` |
|---|---|---|---|
| floor | 640 | 14 | 0.35 ms |
| floor | 200 | 138 | 7.61 to 7.62 ms |
| canopy | 640 | 0 | 0.00 to 0.01 ms |
| canopy | 200 | 22 | 3.95 to 4.17 ms |

![A dense stand of tall slender trees seen from the ground, with sunlit leaves overhead, a dirt path and low undergrowth in shadow, and a river showing blue between the trunks](./assets/forest-level-floor.jpg)
*The forest level in the editor, from the ground. A 2560 x 1440 capture, resized.*

Moving the hand-over in costs 7.1 ms at the floor and 4.0 ms at the canopy. Per near plant that is about 55 microseconds at the floor (mostly hazel) and 180 at the canopy (beech). Those are 0.9 MP internal frames; at 2560 x 1440 it is worse.

A second probe that afternoon varied the render scale with everything else fixed, to find out what that time actually was. The cost per near plant stayed within 49 to 70 µs at the floor and 134 to 171 µs at the canopy across a 4x change in pixels per plant, and if anything fell as the plants got more pixels. So the near drawer's cost follows its triangles: about 2.0 M triangles (the classic mesh, 1,995,772) in 165 µs for a beech, roughly 11 to 12 billion triangles a second through the hardware path. Shading and G-buffer bandwidth weren't the limit, which made triangle count the budget unit.

So the goal for Clade: draw a tree inside the hand-over with real geometry, indistinguishable from the full plant, for a fraction of the triangles. The budget came from arithmetic. With every piece at about a pixel of error the near field's triangle count follows covered pixels, and we bounded it at 8 M triangles for the whole frame. The canopy camera has 22 near plants at `switch_pixels` 200, so 8 M / 22 is about 364 k triangles a plant. That number shows up a lot below.

## What the full mesh turned out to be

Before building anything we went to find out what "the full mesh" was. That took most of the first session and changed the plan.

The trees on our bench are scanned assets authored in USD. Our engine's USD importer can't read them. The library's files use the chunked form of USD's LZ4 compression (a chunk count, then size-prefixed blocks), and our loader only handles the single-block form. Even where it does read a file, it composes nothing: references, payloads, point instancers and instanceable prims aren't read at all. So the trees in the bench level had come in another way, through a bench tool that composes the USD correctly and then reduces it: each variant to a triangle target, leaves simplified one by one, instanced parts thinned with the survivors enlarged, everything flattened into one glTF with painted substitute textures (the real ones weren't downloadable).

What the bench tool had thrown away was the interesting part. Composed properly, beech_B is 32 prototypes. 28 of them are single leaves or small sprays of leaves, 90 to 454 triangles each, placed 234 to 40,733 times. Three are bark branches of 11 k to 28 k triangles. One is the trunk, 115 k triangles, placed once. Expanded, that is 52,455,966 triangles, the composed source. Stored once, it is 177,294.

![A stand of tall trees with lit trunks and light green crowns over a grassy floor](./assets/forest-level-stand.jpg)
*The forest level in the editor, looking across a stand.*

Our beech_B in the level was the 1,995,772-triangle classic mesh counted in the forest total above, and that is 3.8% of the real thing, the 52.5 million triangles of the composed source, and when we measured it against the composed source it was distinguishable at every distance: the thinned crown lacked 4.3% of its covered area. So everything below compares against the composed source, never against the mesh we had been drawing. The 5 trillion in the title is the forest counted with the classic meshes, the scene as it is; counted with every plant as its composed source it would be far larger, and we have not added that up.

The bigger realisation was that the asset was already shaped the way we wanted. Our plan had a section on recovering twig clusters from a flat mesh by connected components, a thickness split for twigs fused to leaves, and fitting prototypes with Horn's closed-form method. None of that was needed for these trees. A beech is a trunk plus 742 placements of 3 branch prototypes, each branch carrying its own instancer of 183 to 301 leaves and sprays. A hazel is a trunk plus 344 placements of 8 whole-twig prototypes. The tree's authors had built the decomposition. Our importer had been flattening it.

That's Clade's shape: a plant is a few prototypes and many placements, read as authored. Fitting stays as a fallback for flat meshes, which we haven't needed yet.

We wrote our own source format for it, `.plantsrc`: meshes, prototypes (meshes placed in the prototype's space), placements (prototypes placed in the plant's space), materials with a role (solid or foliage). beech_B's file is 6.26 MB. The bench tool writes it from the composed USD. The proper fix, composition in the engine's USD loader, is half done: a patch handles the chunked compression, and the reader then trips on two more gaps (integer-coded sections and compressed float arrays). That loader lives in another repository, so `.plantsrc` from the bench tool is how real assets get in today.

## How do you tell if a tree looks the same?

Our plan for the gate said: render the full plant and its stand-in at the same camera, 48 cameras (8 yaws, 2 pitches, three distances: 100%, 50% and 25% of the hand-over), compute coverage IoU, mean colour difference and 99th percentile, and pass at IoU ≥ 0.985, colour ≤ 2.0 levels, p99 ≤ 24.

We built the harness (a CPU rasteriser with alpha test, bilinear albedo and a fixed sun, 768 px high, 2x2 samples, 16 jittered frames averaged as a stand-in for the temporal pass) and the first thing we did with it was compare the full plant against itself with the eye moved a quarter of a pixel. Nobody can see that. The temporal pass's own jitter moves the view more than that every frame.

![A path running between slender trees toward a river in the distance, with sunlit crowns overhead](./assets/forest-level-path.jpg)
*The forest level in the editor, along a path toward the river.*

The plant failed its own thresholds. Beech at the hand-over: IoU 0.911, colour 4.93, p99 22.8. Hazel: 0.930, 4.36, 26.7. Foliage is all edges, and a quarter-pixel shift changes a lot of pixels. Without the 16-frame average it's worse still (beech IoU 0.795, colour 15.9): a single-frame comparison of a tree mostly measures aliasing.

So we changed the rule. A representation passes a camera when its IoU, colour mean and p99 are no worse than the quarter-pixel floor's at that camera, and its covered area is within 1.5% of the full plant's. Area is the one thing the floor doesn't move, so it keeps the fixed bound. We printed the old thresholds alongside anyway. The new rule is still strict enough to bite: under it the old near mesh fails all 48 cameras, and so did our first geometry levels.

From here on, "16/16" means all 16 cameras at that distance are within the floor.

## Real geometry, all the way down

The obvious way to make a cluster of leaves cheaper is a card, or several cards: billboard clouds, as in Décoret, Durand, Sillion and Dorsey's 2003 paper. We built one. A greedy billboard cloud per prototype, each plane baked with albedo, coverage and normal. A whole beech at its hand-over came out at 124 k triangles (trunk 115 k, all 742 clusters as cards about 9 k). Exactly the kind of number we wanted.

It lost about 9% of the covered area at every distance and in every configuration, and failed every camera. A card holds one layer of each cluster, so leaves that overlap along the card's normal and separate in an oblique view vanish. More planes didn't help. We then decided not to have flat cards inside the hand-over at all. The impostor is already the flat representation, past the hand-over; inside it, a tree is real leaves and real branches. The card code was deleted.

That left geometry levels. The cook gives every piece its own chain:

- meshoptimizer's simplifier by halves;
- then its sloppy (vertex clustering) simplifier where topology stops edge collapse, which is most of a tree: thin bark tubes, separate leaf islands;
- foliage levels drawn grown back to their L0 area (a simplified leaf shrinks; growing it about its centre restores the coverage); bark not grown, because growing a branch about its centre moves it.

At draw time each placed piece takes the cheapest level whose error projects under `pixel_error`.

![A graph of level error projected to pixels against distance: four curves fall as distance grows, a dashed pixel_error line crosses them, and bands below the axis name the level drawn at each distance](./assets/diagram-level-selection.png)
*How a piece takes its level: the cheapest one whose error, projected to pixels at this distance, is under pixel_error. A schematic, not measured data.*

The sloppy simplifier had a trap in it. Its own error estimate misses geometry that disappears: a 14 k-triangle branch simplified to 76 triangles reported 4 mm of error. With that estimate, beech failed every camera on area. So a sloppy level's error is now measured, as the one-sided Hausdorff distance from every source vertex of that material to the simplified triangles. With measured errors beech passed.

At `pixel_error` 0.5 px, beech_B passed 16/16 at all three distances. That was the first time anything had: 2.83 M triangles at the hand-over (1.81 M bark, 1.02 M leaves), out of the composed source's 52.5 M. Hazel passed at 329 k.

2.83 M is still 7.8 times the 364 k budget. Twenty-two beeches near the hand-over would be about 62 M triangles.

We tried occlusion culling next, because that's the textbook GPU-driven lever: a hierarchical max-depth test of every placed piece against the plant's own depth, an ideal two-phase cull. It culled 1 to 3% of a beech and nothing of a hazel. A crown is porous at pixel scale. Sky shows between leaves in nearly every texel, so a max-depth pyramid almost never occludes anything. The research we read afterwards agreed: published systems don't rely on occlusion for crowns either.

Merging a branch's leaves and twigs before simplifying, the instance-merging idea in van Antwerpen, Gautron, Biddulph, Kubisch, Schmid and Stich's 2026 paper on path-traced foliage, also lost here: beech's merged branches needed 3.2 k, 8.3 k and 2.7 k triangles at the hand-over's error, against about 410 a branch with pruned pieces.

## Drawing fewer pieces, differently every frame

Below about a pixel, a leaf can't be drawn correctly as triangles at any count. Either you draw it, and pay per leaf, or you drop it, and lose coverage. Every published system we found that handles this stops drawing sub-pixel elements individually and draws an aggregate: voxels with coverage, points, or a random subset with corrected area.

The last of those is stochastic pruning, from Cook, Halstead, Planck and Ryu's SIGGRAPH 2007 paper on stochastic simplification of aggregate detail: draw a random subset of the elements, scale the survivors so the expected area is kept. We already had a version of it from earlier work (a stable rank per piece, survivors enlarged by `1/sqrt(density)`). On beech it failed: thinning leaves at 1.5 px took foliage from 1.02 M to 0.30 M triangles and failed 10 of 16 cameras at the hand-over on IoU, by 0.004.

![Four rows of ten dots, one row per frame; in each row a different three dots are large and filled and the rest are small and empty](./assets/diagram-thinning.png)
*Thinning a sub-pixel piece: a different subset is drawn each frame, the survivors are enlarged, and the temporal pass adds the frames up.*

What changed it was rotating the subset every frame. Each frame the rank threshold moves by a golden-ratio step, so a piece at density 0.3 is drawn in 30% of frames, evenly spaced, and the temporal pass integrates the full set's coverage. This isn't in the 2007 paper. We inferred it from hashed alpha testing (Wyman and McGuire, I3D 2017), which leans on temporal accumulation in the same way.

At the same settings and the same triangle count, the static subset failed every camera at every distance (IoU 0.863 against the floor's 0.911 at the hand-over). The rotated one passed 16/16.

Twigs got the same treatment. The cook splits each bark mesh into its connected pieces: beech's three branch meshes are 39, 99 and 44 tubes, the trunk 173 pieces, and 339 of its 355 bark pieces are tubes. A tube whose width projects under a pixel is thinned by rank, and the survivors are widened about their axis so the expected covered width is kept. Coarser tube levels are widened back to their area as well: every vertex moves along its normal, the axis and length stay put. Needles, anything six times longer than it is wide, are widened across their axis only, because growing a needle uniformly makes it longer as well as fatter.

![A large trunk in the foreground and a stand of slender trees behind it, with a river at the right](./assets/forest-level-trunk.jpg)
*The forest level in the editor, a trunk up close with the stand behind it.*

The rotation is integer arithmetic (`rank + frame × 0x9e3779b9` against a threshold), so the GPU and CPU agree bit for bit. A test runs 65,536 inputs on a software adapter against the Rust rules, and another runs 20,000 random pieces through the full per-piece decision on both. Zero survival flips.

With all of that, beech_B came in at 348 k triangles at the hand-over, 16/16 at all three distances.

That number didn't survive. Two days later we found the CPU twin had been drawing widened twigs about 15% too narrow: it offset by the tube's area radius, and a three-sided twig's vertex rings reach 1.21 times further. Fixed, the beech failed (3/16, area +1.7%). Capping twig widening at 4 instead of 8 passed again at 640 k. The earlier 348 k had leaned on a bug.

Getting back under budget took per-plant tuning. The cook now solves, for each plant, an exponent on the survivors' area-keeping enlargement (separately for leaves and twigs), a twig widening cap (4, 8 or 16), and a thinning size (2, 1.75, 1.5 or 1.25 px), against eight views at the hand-over and four each at 50% and 25%, and stores them in one word of the cooked file's header. The GPU reads that word. The cooked plants as of this week:

| Plant | Clade triangles at the hand-over | 100% | 50% | 25% |
|---|---|---|---|---|
| beech_B | 363 k | 16/16 | 16/16 | 16/16 |
| beech_A | 344 k | 16/16 | 16/16 | 16/16 |
| hazel_B | 296 k | 16/16 | 16/16 | 16/16 |
| aspen_A | 114 k | 16/16 | 16/16 | 16/16 |
| aspen_B | 80 k | 16/16 | 16/16 | 16/16 |
| alder_C | 121 k | 16/16 | 16/16 | 16/16 |
| pine (generated) | 364 k | 16/16 | 16/16 | 16/16 |
| oak (generated) | 95 k | 16/16 | 16/16 | 16/16 |
| birch (generated) | 52 k | 16/16 | 16/16 | 12/16 |
| heather (generated) | 111 k | 15/16 | 16/16 | 16/16 |
| spruce (generated) | 1.36 M | 10/16 | 15/16 | 16/16 |

These are CPU harness results against each plant's composed source, not frames from the engine. The engine's version of the same question is the A/B suite, further down.

alder_C was the odd one out on the way. Its branch meshes hold bark and leaves in one mesh, so the cook kept each branch as a single piece and thinned nothing. Before the cook learned to split a mesh of both roles into bark tubes and separate leaves, alder_C drew 2.56 M triangles at the hand-over. After, 121 k.

Spruce still doesn't fit. Its needles hit the thinning floor (a density of 1/9 at `max_boost` 3) at every distance, 1.3 M leaf triangles. Raising the boost to 6 gets it to 390 k, but a needle is a flat blade widened across its axis, so how much it covers depends on whether you see it face-on or edge-on, and the worst camera stays 2 to 4% off whatever exponent we pick. We tried three-sided needles and needle aggregates per shoot. Both were worse, and both were reverted. Handing spruce to impostors nearer doesn't help either, because its cost per plant is flat from 25% to 100% of the hand-over. It's open.

The engine run of the same six species is in the A/B suite section. They are measured there, and they do not pass.

## Levels you choose by looking at them

![A flow from the .plantsrc source through splitting into pieces, per-piece level chains, and accepting and tuning by rendering, to the .clade and .cladevg outputs](./assets/diagram-cook-pipeline.png)
*The cook in one picture: source in, a .clade and a .cladevg out.*

One more piece of the cook belongs here, because it's the part that decides what a level is allowed to be.

The generated species kept failing on area, and the beech didn't. Isolating levels showed why. Oak's folded, lobed leaf went from 32 triangles to 1. A pine needle made of two crossed blades lost a blade. Each simplified level matched its L0 coverage summed over all directions, but not per direction: the fold and the second blade cover what a camera at crown height sees of upward-facing leaves.

So a level is now accepted by rendering it. Each simplified level, drawn exactly as it will be drawn (grown, widened across a needle, or widened along a tube's normals), is rendered against L0 from the 26 cube directions (faces, edges, corners), orthographically, at the pixel size where it would first be chosen. It's kept when its summed soft IoU is no lower than L0 against itself moved a quarter pixel: the gate's floor rule, applied per piece. Otherwise it's dropped and the choice falls to a finer level.

We tried stricter rules and they were all worse. An area bound per piece refused beech's 10- to 40-triangle leaf levels that the whole plant passes with, and pushed beech to 2.3 to 3.1 M triangles. A per-direction bound did the same at 1.3 to 2.6 M. "Coverage calibration", setting each level's growth to restore its projected area, moved the generated plants' area the wrong way. We deleted those and kept the IoU floor alone. On the generator side, leaves became flat and a needle one tapered blade, so in-plane simplification scales coverage the same from every direction, the way it does for beech's flat scanned leaves.

The cooked result is `<name>.clade`, beside the source, with an FNV-1a 64 checksum and a 256 MiB cap. beech_B's is 9.10 MB and hazel_B's 16.59 MB as cooked today (9.24 and 16.74 MB when the format first landed). It's written by an `AssetPreparer`, which means the editor and packaging cook it and a game never does; a game loads what shipped.

How long a cook takes depends on when you asked. The first `.clade` cooked beech in about 0.2 s. The per-plant tuning solve made it much slower: 98.5 s for beech_B in the harness, and 107.7 s in the editor on the preparation thread, against 12.9 s for hazel_B and 79.8 s for alder_C. The editor's byte-identity test, which cooks each plant twice in a release build, put it at 118.8 s a cook for beech_B and 13.8 s for hazel_B. A cook now takes about two minutes for a beech, not a fifth of a second. No frame waits on it. But the preparation thread is one queue shared with impostor atlas bakes, so a Clade can sit for minutes behind an atlas. We hit that, and the fix (below) only covers plants that are already cooked.

![Looking through the crowns of a stand of trees at mid height, with light green leaves and a grassy floor below](./assets/forest-level-crowns.jpg)
*The forest level in the editor, at the height of the crowns.*

## Clade on the GPU

Clade draws through our virtual geometry path. The stage probe is why: if the near drawer is bound per triangle, the place to put a million tiny triangles is the compute rasteriser, which writes a visibility buffer with 64-bit atomics and shades once per pixel afterwards. The published figure we had, from a 2026 paper by Schütz, Lipp, Kristmann and Wimmer describing Karis, Stubbe and Wihlidal's 2021 SIGGRAPH Advances work, is about 3x the hardware path on pixel-sized triangles. We already had that rasteriser, a hardware tier for larger triangles, a dense-overlap tier, and a shade pass that writes the shared G-buffer with the classic material evaluator. So Clade reuses all of it rather than adding a drawer.

What it had to add was a way for a virtual geometry instance to be something other than a static mesh. A Clade piece has no object row. Its transform is plant × placement × piece, and its scale depends on this frame's thinning. We called it a composed instance (nothing in the VG crates knows the word plant):

- `GpuVgInstance` gained a flag, `INST_COMPOSED`. With it set, the instance's object row indexes a table of composed rows instead of the scene's static objects, through one WGSL accessor that every object read in the cull, raster, shade and dense passes now goes through. With the flag clear, every path reads exactly what it read before.
- Each `.clade` prototype is cooked once more into a virtual geometry asset (a `.cladevg` beside the `.clade`), with each cluster carrying the index of the piece it belongs to.
- Composed rows are one per near plant per placement: about 743 a beech. We considered one per piece instance and rejected it: 213 k pieces a beech, 4.7 M rows for 22 beeches, about 1.2 GB with the BVH leaves.
- The stored-foliage cull lists near plants on the GPU every frame, and the stored virtual geometry pass writes their composed instances and rows directly. No CPU sees the near set.
- Survival is decided only in the cull. Raster, shade and the dense tier recompute the enlargement from the piece's 48-byte row instead of reading a per-cluster buffer the cull would have to write, so stages can't disagree.

![An aerial view over a forest canopy with a river winding through it and hills on the horizon](./assets/forest-level-aerial.jpg)
*The forest level in the editor, from above the canopy toward the river.*

The first 4090 frame through this path, on 10 December, failed both ways at once. At 7 m the trunk drew at levels 4 and 5 and the branches at 7: flat shards, bark triangles floating in the crown. And Clade's passes cost 26.2 ms at 7 m against 13.3 ms for the classic near drawer at 2560 x 1440.

The shards came from the cull's budget valve. When the visible bins overflow, the valve raises the error target for every instance, 1.25x a frame. At 7 m the foliage cull tested 11.5 M clusters and emitted 2.3 M into bins of 1 M, so the valve climbed to about 1000 and every plant went coarse. Under that: one cluster per piece. A leaf of a few triangles filled a cluster on its own, so cluster count scaled with leaves.

The next build bundled pieces of the same class and chain length into shared clusters, up to 512 of their finest triangles, with one byte per vertex naming which piece it belongs to. Thinning and enlargement went per vertex: a thinned piece's vertices collapse to its centre, so its triangles cover nothing. Branches came back. Shards stayed. The valve now sat at its ceiling of 4096 with 2.77 M clusters emitted, because 45,323 composed instances (about 500 placements times about 90 beeches) each walked about 60 clusters even at their coarsest.

The third build added a global Clade budget. The stored cull counts near Clade plants' placements by depth bin, keeps the nearest bins that fit `foliage.clade_max_placements` (4096), and gives every plant past that to the classic drawer. It never raises the error target for everyone. The valve stayed at 1, clusters fell from 2.77 M to 243 k at the close station, and the shards were gone. Quality passed at 7 m and at the hand-over. At 30 m the few Clade beeches read lighter and thinner than classic.

![A high view over rolling forested hills with a stream running through them and mountains behind](./assets/forest-level-high.jpg)
*The forest level in the editor, from high above, from another side.*

Cost still failed: a Clade beech cost about 0.6 ms against about 0.15 ms classic. And then we found out the trunk was missing, which made every cost number up to then wrong in our favour.

![A view from above over a continuous canopy of leafy crowns out to a distant ridge of hills under a clear sky](./assets/forest-level-canopy.jpg)
*The same level from higher up, looking toward the horizon.*

First numbers, with a caveat. On the reference forest (3440 x 1440, editor flags, BC textures), the frame interval p50 at the walk, floor and canopy stations was 19.92, 17.30 and 12.80 ms with Clade off, 20.00, 17.36 and 12.94 in a second off run, and 21.30, 18.06 and 15.36 with Clade on. Clade is slower here by 1.3, 0.7 and 2.5 ms. The extra time is in the culling (VgCullEarlyFoliage, about 0.9 to 1.1 ms more), the raster (VgRasterEarlyFoliage, 0.2 to 1.95 ms more, the most at the canopy) and the shade (VgShadeFoliage, 0.2 to 0.4 ms). The classic drawer's GBufferClassicSources saves 0.6 to 1.0 ms. The composed-instance counts were 2,972, 3,715 and 4,017 with no overflow, so at the canopy the placement budget of 4,096 is nearly used. Peak process VRAM was 7,723 MB with Clade on against 7,661 and 6,684 in the two off runs, so that comparison is too noisy to read. The images differ at noise level (mean luminance difference at the canopy 1.40 against a noise of 1.04).

Only one valid Clade-on run exists. A second one lost the GPU, which a later section comes to.

## Proving Clade in the engine with an A/B suite

The CPU harness answers whether a cooked plant can look like its source. It can't say whether the engine draws it that way. For that we wrote an A/B suite that runs the real renderer headless.

It loads a level with one plant per species, 300 m apart, each on a real patch of ground, with shrubs and ground cover emptied. The tree layer has three modes: A is the classic mesh, B is Clade, and C turns the layer off so the empty frame gives each plant's pixel mask.

Cameras, per species:

- 16 azimuths at three elevations: looking up from eye height at the crown, level with the crown, and down from 45 degrees;
- straight down at 4 yaws, and straight up from under the crown at 3 offsets x 4 yaws;
- distances from 1 m to 80 m, plus hand-over - 5 m, the hand-over, hand-over + 5 m, 1.5x and 2x the hand-over, up to 3x.

![A glade floor of grass tufts on bare earth in the foreground, with tree trunks in light and shadow rising behind](./assets/forest-level-glade.jpg)
*A glade in the forest level, at eye height.*

The hand-over is computed as the engine computes it in `stored_cull.wgsl` and `representation.wgsl`: `max(reach, 4) × cot(fov / 2) × view height / switch_pixels`, with reach the larger of the radius and half the height. Frames are 1440 x 1440 at the project's own settings, which is TSR balanced at render scale 0.75, what a player sees. Every run is also made with TSR off.

Per pose it measures coverage IoU, Clade's coverage over classic's, mean colour difference over the union, an edge figure (pixels covered by one side only, over the classic outline's length, so silhouette error in pixels), and GPU ms for each side. Then two motion tests. Still: 32 frames at a fixed camera, flicker being the plant pixels whose frame-to-frame deviation in B is over 4 levels and over twice A's. Moving: a dolly from 1 m to 3x the hand-over at 1.5% a frame, and turns of 1 degree a frame at 5 m, 20 m and either side of the hand-over. A pop is the share of the plant's pixels that change by more than 24 levels in B and not in A.

The threshold for every metric is `max(3 × the A/A floor's 95th percentile, a minimum)`. The A/A floor is classic against classic. Since 11 December each mode runs in its own process (C, A, B, then A2, a second classic process), so the floor includes process-to-process noise. The minimums are 0.02 IoU, 3 colour levels, 0.5 px of edge, 0.03 cover, 0.002 flicker, 0.01 pop and 0.05 ms. A pose fails when B is visibly different or costs more.

Looking straight up through a crown is noisy even for classic against classic: an A/A colour difference of about 11, against about 1 for every other pose. So thresholds are kept per class.

### The suite's first job was finding its own bugs

The suite was wrong in five ways before it said anything useful about Clade:

- A plain world insert skipped the component's property hook, so A and B were the same mode. It sets properties through the registry now.
- Nothing waited for impostor atlases headless, so past the dissolve band both modes drew nothing.
- Leaving B lets Clade's geometry go, so each switch back to B has to wait for it to land again.
- It didn't load the project's settings, so the first "valid" run used schema defaults: render scale 1 and GI on.
- It asked the device for the engine's required features only, which left out BC texture compression. Textures fell back to RGBA8 and the compressed impostor atlases failed to load. Every cost and far-pose number from the first three runs is void.

Each mode is now asserted from the renderer's own counters before a frame is scored.

The first result that counted for look, beech_B on the quick tier, failed everywhere. Every pose with the plant in view failed. Clade's leaves came out bright, flat yellow-green against classic's darker, varied leaves: a colour difference of 18 to 30 levels from 2 m to 40 m, against an A/A floor of 0.6 to 2.2. Leaf and branch positions matched, so the difference was in how the leaves were shaded. Looking up, Clade covered 1.23 to 1.38 times as much as classic. We read that as too many fine twigs against the sky. That reading was wrong; the passage below says what we do know. Still-camera shimmer after TSR was 34 to 41% of the plant's pixels looking up, against 3 to 6% for classic.

The shimmer was the per-frame rotation of thinned survivors, the thing that made the CPU gate pass. With TSR off, a still camera looking up into the beech changed 22 to 50% of the plant's pixels between frames, against 0.6 to 3% for classic. With the rotation off, zero.

An earlier note said that under TSR at 0.75 rotation on came out quieter than classic (7 to 12% against 55 to 60%). It doesn't survive. Those runs had wind running by wall time, so classic's own motion was in the number. The rerun freezes the animation, uses one build for both halves, keeps the camera still, and uses TSR balanced at render scale 0.75 on beech_B, quick tier. Share of the plant's pixels that shimmer, Clade over classic:

| Pose | Rotation off | Rotation on |
|---|---|---|
| up, 2 m | 0.071 / 0.100 | 0.160 / 0.077 |
| up, 10 m | 0.082 / 0.114 | 0.165 / 0.088 |
| up, 20 m | 0.096 / 0.113 | 0.153 / 0.088 |
| up, 40 m | 0.082 / 0.112 | 0.128 / 0.085 |
| level, 10 m | 0.043 / 0.045 | 0.072 / 0.040 |
| level, 20 m | 0.051 / 0.044 | 0.076 / 0.037 |
| level, 40 m | 0.045 / 0.052 | 0.070 / 0.042 |

With rotation off, Clade shimmers about as much as classic, and less when looking up. Past the hand-over (64 to 74 m) both sit at about 0.02 to 0.04. With rotation on, Clade is about twice classic: under TSR the per-frame choice of survivors doesn't average out the way we expected. Pops, the pixels that change by more than the threshold in Clade and not in classic, were zero in both. So `clade.temporal` stays off by default. Rotation is still what lets the thinned crown pass the CPU gate; the engine just doesn't average it.

That leaves a question we haven't answered: if static thinning fails the gate and rotation flickers under TSR, what does? The plan's candidate is a stochastic mask for thinned pixels, so TSR widens its clip box there. It isn't built.

### Where it stands today

After the DX12 fix (next section), a smaller case set runs against the editor's own device flags: beech_B level, up and down, at 5, 10 and 20 m, TSR off. It checks that Clade draws the whole tree. All nine poses pass at 3440 x 1440 and again at 1440 x 1440: Clade's coverage is 1.013 to 1.057 of classic's, every pose draws all 743 composed instances, and IoU is 0.80 to 0.91.

That case only asks whether the tree is all there, and it is. The colour difference before the shading fix was 13.8 to 22.3 levels, and in the difference images it was mostly leaves: Clade's leaves were lighter and yellower.

### Why the leaves were the wrong colour

The composed pieces inherit their source mesh's surface settings (two-sided, alpha cut-off), so the leaf graphs reach the masked bin and cut out correctly. The colour was a different problem, and when we found it, it was simple. The virtual geometry shade pass built each material class's shader from the class template with an empty graph. Pixels were binned by class alone. A leaf's material graph, the thing that makes classic's leaves darker and varied, never ran on virtual geometry at all. Every leaf got its row's flat factors.

The fix doesn't add graphs to the VG shade. It deletes the VG shade's own binning (its bin shader, its three pipelines, its 16 class bins and the per-class pipeline worker) and makes the shade one more kernel of the engine's shared compute material evaluation, the same one the ray-traced hits and the impostor bake already use. Each material's graph is compiled into its own program off the frame. The pixel resolve looks up the winning row's class and graph hash in a table and writes which program shades that pixel. A program that isn't compiled yet is covered by the table-driven one for those frames. A GPU test on DX12 with empty instance flags (the lesson from the next section) checks that an unlisted material gets the row's factors and a listed, compiled one gets its graph's albedo.

Here is the beech from under the crown after the fix: classic, Clade, and the difference between them.

![Three panels: classic beech from under the crown, Clade after the fix, and the difference between them](./assets/leaf-after-sheet-under3.jpg)
*beech_B from 3 m, looking up, in the 4090 editor on 11 December. Classic, Clade after the fix, difference.*

The mean colour difference between classic and Clade, before and after the fix, from the 4090 run on beech_B:

| Pose | Before | After |
|---|---|---|
| under the crown, 3 m | 17.3 | 13.1 |
| looking up, 10 m | 8.6 | 6.4 |
| level, 10 m | 20.1 | 16.0 |

![Classic, Clade after the fix and their difference, level with the crown at 10 m](./assets/leaf-after-sheet-level10.jpg)
*Level at 10 m, after the fix.*

![Classic, Clade after the fix and their difference, looking up at 10 m](./assets/leaf-after-sheet-up10.jpg)
*Looking up at 10 m, after the fix.*

The leaf tone matches now. It isn't zero: the numbers fall by 2 to 4 levels, not to the A/A floor. What is left is, in our reading, leaf-level sampling and the missing Clade shadow, which the next sections come to.

### What the suite still fails on beech_B

The TSR run with the rotation off is also the suite's current look at beech_B, and it still fails:

- Colour: the median difference is 14 to 20 levels at 2 to 20 m. That is the leaf-shading remainder.
- Coverage looking up: Clade covers 1.27 to 1.37 times classic's at 2 to 10 m. Not a thinning problem; more on it below.
- Cost: Clade costs 2 to 8 ms more than classic per frame (median GPU) at 2 to 10 m, and 0.3 to 1.9 ms more at 40 to 74 m.

At level 10 m in that run Clade's crown looks airier than classic's. We checked whether the leaves were lost, and they weren't: the plant-piece-level debug view (116) shows them drawn.

![Debug view 116 of the same pose: branches in dark blue, thin twigs in cyan and leaves in green and yellow over a dark landscape](./assets/tsr-level-10m-view116.jpg)
*Debug view 116, plant piece level, same pose.*

So the difference looks like shading and shadowing of backlit leaves, not a loss in the cook or the culling. That points at the missing Clade shadow (below). We are reading that from the image and the debug view; it is not yet tested.

The coverage numbers are not a thinning problem either, and it took a control to see that. The suite's project has one-sided leaf graphs. Looking up from 5 to 20 m, Clade's coverage is 1.18 to 1.35 times classic's there. Switch the same project to two-sided leaves (what real foliage uses; same frame size, same flags) and the ratio is 1.01 to 1.04. So it was never twigs and never thinning. What we haven't established is the cause. Our first guess was that classic culls a leaf's back face and Clade draws both sides, but reading the raster code says the masked bins already honour each material's sidedness. The candidates are a one-sided leaf graph reaching a bin that ignores its sidedness, a placement that flips the winding while two stages disagree about it, and a tier that draws without the test. The fix we've decided on is to make Clade's facing match classic's for one-sided materials, generically, read from the material. It is queued and not built.

### All six species

The same suite on all six bench species at once: beech_A, beech_B, hazel_B, aspen_A, aspen_B and alder_C, 1,192 poses, two-sided leaves, TSR balanced, quick tier, animation frozen. Scored with separate thresholds for the "under" poses (camera below the canopy, looking up) and the rest, it reports 71 look failures and 4 cost failures. The run's first pass reported fewer; we dropped it.

That is a measurement of where Clade differs from classic, not a pass or a fail for any species, and most of the count can't be trusted. The reason is the floor. Every threshold is three times the 95th percentile of classic against classic, run in a second process. At far poses that floor is unclean: aspen_B looking down from 40 to 57 m, classic against classic, covers only 0.78 to 0.90 of itself, with an IoU of 0.47 to 0.67. 37 of the 1,120 orbit floor poses have a colour difference over 20 or an IoU under 0.5: aspen_B at 40, 47 and 57 m, hazel_B at 28 and 40 m, beech_A at 79 and 89 m. Thresholds derived from a floor that loose (IoU loss 1.17, colour 51, edge 3.4, cover 0.34) let almost anything through the orbit gate. We found most of the reason in the logs. Five species (hazel_B, beech_A, aspen_A, alder_C and aspen_B) had no current impostor atlas stored when the first classic process started, and their atlases were baked partway through that run. So the first process drew those plants without the far impostor tier for part of the run, while the second classic process and the Clade process started with the atlases ready. aspen_B was baked last: 81 of its 208 poses have an unclean floor. aspen_B's 7 far-pose failures, where Clade covers 0.49 to 0.65 of classic's, are therefore not Clade's. That doesn't explain all of it: beech_B, whose atlas was already there, still has 7 unclean floor poses at 64 to 74 m, and aspen_A at 37 to 48 m and hazel_B at 18 to 40 m have some too. A rerun will show whether those remain.

The scoring now handles this. A pose where classic differs from classic by more than 0.25 of IoU or 0.15 of coverage is left out of the thresholds and reported as unjudged, and the suite prints SUITE INVALID when more than 10% of poses are unjudged. On this run 140 of 1,176 are (12%), so it says invalid, which is right. The runner now reruns a mode on its own if an atlas was saved during it.

So we keep one finding. Every species has failures on the "under" poses that don't depend on the loose thresholds: the colour and edge difference is 12 to 17 against a clean under-pose threshold of 9.95. aspen_A fails 12 of 12, hazel_B 12, beech_A 12, beech_B 12, alder_C 5 (on cover), aspen_B 2 (on colour, 12.0 and 11.6 against 9.95). Looking up through the crown from below is where Clade differs from classic, in every species we have.

| Species | Look failures | Cost failures |
|---|---|---|
| aspen_A | 12 of 180 | 0 |
| hazel_B | 19 of 208 | 0 |
| aspen_B | 9 of 208 | 0 |
| beech_B | 13 of 208 | 3 |
| beech_A | 13 of 208 | 0 |
| alder_C | 5 of 180 | 1 |

Of those, only the "under" poses are the finding. hazel_B's other 7 (at 2 m), beech_B's and beech_A's one each, and aspen_B's 7 far poses are not ours to claim until the rerun.

The four cost failures are single poses with large spikes over the 11 ms threshold: beech_B under, 8.2 ms for classic and 19.3 for Clade; beech_B at 2 m from above, 6.7 and 18.3, and 7.3 and 18.4 for two azimuths; alder_C under, 13.5 and 56.4. We haven't rerun them, and they could be first-use hitches.

The still-camera flicker comparison is a single run per pose. Clade's is close to classic's in most cells, and above it at 10 to 40 m for some species: beech_B 0.045 against 0.023 at 20 m looking up, beech_A 0.049 against 0.021, aspen_A 0.036 against 0.026 at 20 m and 0.084 against 0.052 at 37.6 m, aspen_B 0.075 against 0.032 at 40 m up, and alder_C 0.150 against 0.046 at 40 m up. The only pops over the threshold are in aspen_B's dolly at 91 to 156 m, and classic shows the same values there.

The worst hazel_B pose is at 2 m looking up, and the difference image is mostly sky with a few leaves and twigs in it: Clade looks to be missing some leaves and twigs, and its colour looks slightly off. This is not an "under" pose, so under the reconciliation above it is not yet a reliable finding. The far aspen_A pose is near identical, with a thin outline as its difference.

For aspen_B, the worst pose is from above at 57 m, and its difference image is dominated by the river in the frame, not by the tree. That fits what the atlas finding above explains: a floor problem, not a Clade one.

## The trunk Clade lost only in the editor

Now the bug.

On 10 December, in the editor check of the six bench species, every near plant drawn by Clade showed leaves and no trunk or branches. With or without the budget, with thinning off. The CPU gate drew the same cooked plants with their bark. The headless A/B harness drew the trunk too, at the same pose, in its saved debug views.

Then we spent a morning ruling things out, each by measurement. The stored `.cladevg`: the CPU cut of it covers the full 8 x 21 x 8 m tree and every part row index is in range. The CPU piece rule keeps every trunk piece at 3 m and at 10 m. Not the tile density limit, the page budget, two-phase occlusion, the dense tier, the twig rule, impostors on or off, a layer toggle, or a rebuild from the current tree. No cull bin or job overflow, budget scale 1.00. The debug view of surviving clusters showed no trunk clusters at all, just a few specks along its axis.

So the editor and the harness ran the same code, on the same GPU, with the same files, and drew different trees. The question became what differed between the two processes.

The answer was one argument. The editor creates its wgpu instance with `InstanceFlags::empty()`, which is also Helio's release default. The harness and the tests used wgpu's default flags, which turn on indirect-call validation.

The VG hardware raster draws its bins with `draw_indirect`, one draw per bin, and puts the bin's first visible row in the indirect arguments' `first_instance`. The vertex shader adds nothing to `@builtin(instance_index)`, expecting it to start at `first_instance`. On DX12, `SV_InstanceID` doesn't include `StartInstanceLocation`; it starts at 0. wgpu covers that by writing the offset into a root constant, but only on the validated path. With validation off, nothing adds it, while the adapter still reports `INDIRECT_FIRST_INSTANCE` as supported.

So every bin re-read bin 0's rows. Bin 0 holds the smallest clusters, which happen to be twig pieces, and those drew, in the right places, from the wrong rows: the flecks described at the top of this post. The trunk was 500 of its 701 visible clusters in bin 3, and the leaves in bin 6. Neither ever drew. (That explains the 09:07 frame described at the top. Our notes don't say why the 06:25 build still drew leaves, and we didn't go back to find out.)

![Three rows of seven draw boxes, one per bin, each pointing at a row range: the intended mapping, the editor where every draw points at bin 0, and the fixed mapping](./assets/diagram-dx12-bins.png)
*Which rows each bin drew. With validation off on DX12 every bin read bin 0's rows; after the fix each bin reads its own.*

The proof took one environment variable: the old binary with `WGPU_VALIDATION_INDIRECT_CALL=1` drew the whole tree.

The fix doesn't rely on `first_instance` at all. The indirect arguments' `first_instance` is now 0. Each bin draw binds that bin's range word `{first, count}`, which the cull already writes into its state buffer, as a vertex attribute with instance step mode and stride 0, so every instance reads the same value, and the shader adds it to `instance_index`. The cull state buffer gained `VERTEX` usage for it. An instance-rate vertex attribute is offset by `StartInstanceLocation` on DX12, which is why classic meshes were never affected: they already read their slot as instance-rate vertex data.

The regression test runs the composed masked raster on DX12 with `InstanceFlags::empty()`. It fails before the fix and passes after, and it now checks which cluster each pixel drew, not only that something covered it. Then the editor:

:::compare
![Classic beech from below, looking up past the trunk into the crown](./assets/up10-classic-now.jpg)
![Clade beech, same camera, after the fix](./assets/up10-clade-now.jpg)
:::

*Looking up at the crown from 10 m in the 4090 editor, 11 December, after the fixes in this post.*

Then the audit, because the rule is general. Any indirect draw whose vertex shader indexes data with `instance_index` and whose arguments carry a nonzero `first_instance` reads the wrong rows on DX12 when the wgpu instance has no indirect-call validation. We went through every producer in the tree. Classic meshes, particles and impostors use the slot-as-attribute helper; foliage, sprites, voxel seeds and impostor boxes write 0. Nobody else was affected. The rule is now written down next to the virtual geometry plan's bug list, with both safe patterns, and with the part we think matters most: a test that exercises an indirect draw must create its instance with empty flags. The default flags hide the bug.

The audit turned up one more DX12 difference, which we haven't fixed. The raster clears its `R32Uint` visibility target to `0xffffffff` through the render pass's load operation. On DX12 empty pixels read back 0, on Vulkan `0xffffffff`. Nothing draws wrong today: the resolve also requires a depth test against a reversed-Z clear of 0, so an empty pixel never wins. But any new reader that trusts the empty value alone would shade cluster 0 there. It's also why our older raster test can't serve as a DX12 gate. The fix is to clear with a compute pass or a draw.

What we took from it. Our tests ran on a configuration the product never uses. We'd treated validation as a safety net, something that only catches more, and here it changed behaviour. And the debugging went slowly because both programs were "the same renderer". It went fast once we diffed how the two created the device.

## The forest that reset the GPU

The trunk bug cost a morning. The next one cost us the forest-scale numbers.

Two benchmark levels lost the device outright: the showcase level, and the reference forest with Clade on. Both did it at the same moment, when the impostor atlases became resident. A few frames of 0.7 to 1.3 s, then DXGI's device-removed error. Before that, the run that should have measured Clade across the whole forest had panicked in warm-up.

The suspect was in the impostors' traced sun shadows, not in Clade. Each shadowed pixel looks up its cell in a grid of tree references and walks every reference in that cell, and each reference can run a whole ray march through that tree's atlas. Nothing bounded that walk except the reference buffer's capacity, 8 M. A cell crowded with trees made one pixel's work effectively unbounded, and one pixel taking long enough is all a GPU watchdog needs.

The fix puts two bounds on a lookup: at most 512 references walked, and at most 328 march steps a pixel, which is eight whole marches. Both are mirrored on the CPU and tested to match the shader. A ray that is already fully shadowed is never counted as cut. Two GPU counters show what the bound costs: how many pixels stopped with trees left unwalked, and the most steps any one pixel took. A test stacks 3000 trees within a metre of each other and puts 4096 receivers under them. The 2048 that sit above the stack pass every tree by depth along the sun, so they walk the reference bound, and they are cut. The most steps any one lookup took was 46 to 60. A trace of every tree takes 17,598. A second test checks that on a realistic scene the grid and a trace of every tree agree, with 0 differing and 0 cut (most steps 40 and 51).

On the reference forest it cost nothing we could measure. At 3440 x 1440, before and after, `ImpostorTrace` (GPU ms p50):

| Station | Before | After | Lookups cut |
|---|---|---|---|
| walk | 0.891 | 0.896 | 0 |
| canopy | 0.829 | 0.820 | 0 |
| far | 0.634 | 0.625 | 0 |

The most steps one pixel took sat at 114 to 117, against a bound of 328, and the images were within run-to-run noise.

The bound did not stop it. The Clade-on forest run was repeated with the bound in the build, and the second run lost the GPU after one 1,663 ms frame, while atlases 3 to 6 of 8 were arriving. The first run survived. So the loss is intermittent, and it follows one very long frame (1.3 to 1.7 s, under the 2 s reset limit) when atlases become resident. We haven't named the pass that takes that long. The bound is still correct to keep: it removed an unbounded loop. It is not the fix for this.

Then we went looking for the same shape elsewhere: a loop in a shader whose trip count is set by what's in a buffer, not by a constant. We read the shaders for it and found 12 such sites, the traced lookup being one. Fog loops over every light when a froxel holds more than 64. Deferred lighting walks a tile list the cull wrote, with no clamp in the shader. Water lighting loops over the whole light buffer for every water pixel. The lightmap bake tests every texel against every triangle, with no BVH. The other eleven are not fixed, and the audit is a reading of the code: nothing in it was run on a GPU, and its risk ratings are judgments, not measurements. None of them has reset anything we know of. Each is fine until a scene gives it a big enough buffer. A GPU has no exceptions and no timeouts you can catch. A shader loop needs a bound in the code, and a counter that says when it was hit.

One more process note from the same day. Several agents were benchmarking from one shared tree, and shader changes that hadn't been tested landed in it while their runs were going. Nothing failed. The changes altered what was being measured, and the runs were invalid without anyone being told. Since then each risky change goes into the tree in its own window.

## Where Clade hands over to impostors

Clade covers the range inside the hand-over. Past it, the plant becomes its smart impostor and, further out, a point. Clade doesn't change those tiers. It has to meet them without a seam.

The hand-over rule is the one every drawer uses: a plant whose bounding sphere is wider on screen than `switch_pixels` (internal pixels) is near. In a band just past it, `impostors.dissolve_band` as a fraction of the switch width, both representations draw, and each pixel belongs to exactly one of them. The geometry's share falls across the band; a pixel is the geometry's where a 16 x 16 Bayer dither value, shifted by a key hashed from the plant's bounds, is under the share. It's all integer arithmetic, so the impostor shader, the classic shader and every virtual geometry raster stage agree on every pixel. The composed instances carry the plant's sphere and impostor share, so a Clade plant dissolves into its impostor exactly as a classic one does.

How far that is depends on the plant. For spruce, 29 m tall, the hand-over is 8.7 sphere radii, about 131 m.

![A bar of four regions along a distance axis: Clade, a dissolve band, the smart impostor, and a point, with switch_pixels marked at the start of the band](./assets/diagram-handover.png)
*Where Clade stops: the plant is near inside switch_pixels, both representations draw across the dissolve band, and the impostor takes over past it.*

Two things don't match yet. Shadows: a Clade plant casts no geometry shadow. The composed instances draw only in the main view. A stored plant's sun shadow comes from its impostor proxy or from the traced sun shadows, for classic and Clade alike, so a near tree's shadow has the atlas's shape. You can see it under the floating flecks at the top of this post. The design for a geometry caster is decided: the shadow drawer's source interface grows a geometry variant, the same VG cull runs with each face's orthographic planes and an orthographic error projection (2 texels by default), the depth-only hardware raster draws into the face, and a plant inside the band casts as both. It lands in the static shadow layer until wind exists.

The second is transitions inside Clade. The GPU cut switches a prototype's levels with no dither or fade between them; a prototype's chunks switch together, and the only thing keeping it quiet is that each level is under the error target and passed the coverage acceptance. The plan's design is a per-piece fade band through the same dissolve function with a per-piece key. It's in the build order after shading and shadows, now with hysteresis. There's also a one-frame swap when a plant crosses the Clade placement budget and moves to the classic drawer, with no dissolve yet.

Lighting across the hand-over is the third, unmeasured. The impostor bakes occlusion and sky visibility into its atlas; a near mesh has neither, and in the web reference renderer we compare against, that mismatch measured 11.6 levels. The plan has a per-piece sky visibility bake and a crown-normal blend for it. None of that is built, and we haven't measured our own step.

## Loading, toggling, and a 3 second frame

A few smaller things the editor turned up, mostly in the order they happened.

Landing a plant was expensive. The first frame that shaded virtual geometry built every material class's shade pipeline (six bins, about 2.1 s) on the frame thread, one after another, and the first masked draw built the masked raster pipelines (about 0.75 s). When alder_C landed that was one 3.0 s frame. Each compile is now a registered task on a worker, compiling side by side, and while it runs the stored cull lists every plant virtual geometry would draw as classic. The classic drawer draws it in the meantime, so nothing waits. beech_B's landing also showed 45 frames of 42 to 83 ms in code no span names yet. We've added spans to find it; we haven't found it.

Turning the layer's Clade off and on left the classic fallback drawing for minutes. A plant's holder asked the preparation queue first and loaded the stored plant only once the ticket answered, and that queue is shared with impostor bakes, which were all running after the graph change. Now a plant whose cooked files are current loads at once and only a missing one is prepared. A unit test gives a held load a preparer that panics if it is asked. A smaller hole remains: switching back to Clade leaves the plant undrawn for about 1.6 to 3 s, because the classic draw stops at once. The fix is to keep classic until Clade's first frame is resident, and it comes with the transition work.

And a decision: Clade has its own switch. `clade.enabled`, on by default, runs the virtual geometry machinery for Clade plants even when the project's virtual geometry mode is off, while ordinary meshes stay classic. The bench project had virtual geometry off, which is why our first build drew the beech with the classic drawer and every foliage VG pass read 0.00 ms.

## Generated species for Clade

The bench map's forest has eight species in the reference layout and we hold scans of three: beech, hazel and grass. Pine, oak, spruce and birch are stand-ins (aspen and alder variants, scaled), and heather is dropped. The stand-ins show in every parity comparison.

So there is a species generator, CPU-only and deterministic: the same parameters and seed give the same bytes, and that's tested. Broadleaves and shrubs grow by space colonisation (Runions, Lane and Prusinkiewicz, 2007) inside a crown envelope, with pipe-model radii. Conifers grow as whorls in the manner of Weber and Penn's 1995 paper: a stem with annual whorls, branch angle and droop per order, upturned tips. Twigs are 6 to 10 prototypes per species, so a generated plant has the scanned assets' structure: cluster prototypes with nested pieces. The output is `.plantsrc`, which goes through the same cook. Generation takes 0.1 to 0.4 s a plant.

All fifteen presets (five species, three variants) meet their targets for height and crown radius within 10% and leaf area index within 15%. Spruce A is 28.96 m against 28.8, for example. That says nothing about whether they look like a spruce. The generated plants have no textures yet, only base colours not calibrated against anything. Pine's bark is one material where real pine's changes colour up the trunk. They haven't been on the bench map. The table in the cook section is their cook results on the CPU harness against their own sources, which is a different question from "is this a convincing oak".

## Why a Clade editor

Every problem in this post was found by an agent running a script, reading a number, and writing it into a plan document. Most of them were things a person would have seen in a minute with the right view open: the shards, the missing trunk, the bright leaves, birch losing area, oak's leaf going from 32 triangles to one.

So we built one. It was designed twice before anything was drawn: first as a viewer with an A/B panel, then, after a review, around three jobs: seeing what Clade does, changing every Clade setting live, and editing where the twigs and leaves are placed. On the evening of 11 December the window opened on beech_B and we looked at it.

![The whole Clade editor window open on beech_B in Clade mode: the plant tree and Clade report on the left, the viewport with a beech in the centre, the cook table below it, and properties and settings on the right](./assets/clade-editor-window.jpg)
*The Clade editor on beech_B, the whole window at its native 1568 px width. The text is small at this size; the panels below are the same window, cropped.*

The left column is the plant. The tree lists beech_B's four prototypes and its 743 placements, with the materials and a filter box, and under it the Clade report: the levels drawn as bars, and the funnel of how many placements were composed (743 of 743) and how many pieces were drawn and how many thinned. The centre is a viewport on the plant with its own private scene, so it works with no level open and costs nothing while its tab is hidden. A button group switches it between Clade, Classic and Wipe. In Wipe the classic mesh is on the left of a draggable divider and the Clade on the right, labelled A and B. Along its bottom edge are the distance stops and a Level control (Auto, or 0 to 7) and a Thinning switch, so a level can be forced and thinning turned off while the plant is on screen. A tool group at the top has select, move, add and delete. Orbiting the camera captures the mouse the way the level editor's viewport does. The right column has the Clade settings as the project has them, live in the preview, with a search box, and the project's impostor settings beside them, read-only. The bottom panel is the cook: a table with a row each for preparing the Clade, composing it, the impostor atlas and the queue, with phase, progress, output size and key.

![The plant panel for beech_B: a filter box, the materials, four prototypes and the placements group](./assets/clade-editor-plant-panel.jpg)
*The plant panel: beech_B, 743 placements, its four prototypes with their bark tubes, leaves and triangle counts, and the materials. The top row reads 52.46 M drawn and 177 k stored: the composed source expanded, and stored once.*

![The Clade report panel: bars for levels L0 to L7 with counts, then rows of counters, several showing a dash](./assets/clade-editor-report-panel.jpg)
*The Clade report: levels drawn as bars with piece and cluster counts, 743 of 743 placements composed, and dashes in the rows whose renderer counters are not bound yet.*

![The Wipe viewport with seven numbered regions: the toolbar mode switch, the tool group, the A label, the divider handle, the B label, the debug view menu and the distance, level and thinning bar](./assets/clade-editor-viewport-map.jpg)
*The Wipe viewport at native size, with its controls numbered: 1 the Clade, Classic and Wipe switch, 2 the tool group, 3 the A label (classic mesh), 4 the divider handle, 5 the B label (Clade, level error 0.50 px), 6 the debug view menu, 7 the distance, level and thinning bar. Two renderers draw the two sides.*

Two renderers draw Wipe. The interactive one is the Clade preview, and a second, passive one draws the classic mesh with its impostors from the same scene file; the divider clips the second. A single renderer drawing both would need a scissor per layer in every pass, which no pass has. That would halve the cost and we haven't built it. Wipe is the part we have seen least: two renderers at once, the clip and dragging the divider had not been run on a GPU before this window, and what we have since is this one capture.

What is in the window but empty is easy to read off the screenshot. Several rows of the Clade report show a dash: placements culled by frustum and occlusion, clusters tested, the hardware and software raster split, the bins, the budget scale. The renderer's counters don't carry them yet, so the report prints the ones it has. The line for GPU time per Clade pass says the passes are not bound to it. Of the tools, rotate, scale and picking a tube are greyed out with the reason as their tooltip. The "Used by" tab is empty with a note that it needs a query from the foliage plugin. A card that answers "why is this piece at this level" exists: click a piece and it lists the level drawn, the cut, the parent, the thinning test and the enlargement, recomputed on the CPU by the same function the GPU runs. We haven't captured it.

![The cook table with rows for preparing the Clade, composing it, the impostor atlas and the queue](./assets/clade-editor-cook-table.jpg)
*The cook table: one row each for preparing the Clade, composing it and the impostor atlas, plus the queue, with phase, progress, output size and key. Its sizes are in MiB: 8.7 is the 9,101,794 byte beech_B.clade (9.10 MB) and 13.5 is the 14,118,236 byte .cladevg.*

![The properties panel for beech_B listing source, cooked, composed and bounds values](./assets/clade-editor-properties.jpg)
*Properties for beech_B: the source and its hash, the cook revision and per-plant tuning, the composed file, and the plant's bounds. Values as of this build.*

![The Clade settings panel with level error, thinning and decision settings and their values](./assets/clade-editor-settings.jpg)
*The Clade settings as the project has them, live in the preview: level error, thinning values and the decision settings. Values as of this build.*

The first slice, a read-only viewer, was built earlier and its tests still stand. It opens a `.plantsrc` or `.clade` in a docked tab. All 17 bench plants open; beech_B opens in 0.05 s. To get the cook report out, the cook gained a reporting variant, and a test checks that it writes byte-for-byte the same `.clade` as the plain cook for hazel_B and beech_B.

Editing is the third job, and it is the least seen. Its edits live in one file, `<name>.plantedit`, a layer beside the untouched `.plantsrc`: the per-plant overrides, plus moved, deleted and added placements, in the order they were made so that undo survives a save and reload. Placements are keyed by their prototype and authored position rather than by index, so a re-import that reorders the source keeps every edit; an edit whose placement is gone is shown as an orphan, never dropped silently. Unit tests cover those: undoing every edit gives the source back exactly, and reordering the prototypes keeps every edit. The selection and drag are wired to the editor's undo history, one undo step per drag. We haven't watched a drag in the viewport. One consequence is unresolved: the classic mesh and the impostor are made from the original import, so after a placement edit the far tree is the unedited plant, and the editor says so in a warning until the impostor is baked from the Clade. The A/B gate panel and the species editor come after, as C4 and C5.

## What one frame of the forest draws

We read these from the editor on 25 December, on an RTX 4090, with fog off, the hand-over to impostors at 320 pixels, a 3052x1169 viewport rendered at 2045x784 and upscaled, and the camera held still at three of our bench stations.

| Station | Near trees (Clade) | Shrubs and ground cover (full meshes) | Far plants (impostors) | Total |
|---|---|---|---|---|
| Floor, eye level | 2,340,000 | 27,418,646 | 1,261,000 (105,086 boxes) | 31,020,000 |
| Canopy, 38 m up | 257,000 | 0 | 1,249,000 (104,102 boxes) | 1,506,000 |
| Ridge, 160 m up | 0 | 0 | 915,000 (76,221 boxes) | 915,000 |

At the floor station the same frame with Clade switched off draws 61.7 million triangles of near plants where Clade and the shrubs together draw 29.8 million, so the near trees went from about 34.3 million to 2.3 million. Most of what is left there is shrubs and grass, which Clade does not touch yet.

How to repeat it: open `forest_ref_layout.level` with virtual geometry on for the tree layer, hold the camera at a station, call the `clade_frame_report` tool over the editor's MCP server twice a few seconds apart and take `triangles`; then read `foliage.stored.near_triangles` and `foliage.stored.as_impostors` from `show_performance`. An impostor is one box of 12 triangles. Clade's number is what its cull emits, after culling; the other two are what is submitted after view culling. Shadow casters and the terrain are not counted.

## Where this leaves Clade

Clade is in the engine and in the editor now. A near beech is drawn through the virtual geometry passes with its own cooked levels, hands over to its impostor through the same dissolve as a classic tree, and shows up in the editor with the levels it chose. Each of those came out of the problems above, in the order we met them, and the numbers for each are where we met them.

The papers this builds on, the ones we read and leaned on: Cook, Halstead, Planck and Ryu, "Stochastic Simplification of Aggregate Detail" (SIGGRAPH 2007); Wyman and McGuire, "Hashed Alpha Testing" (I3D 2017); Décoret, Durand, Sillion and Dorsey, "Billboard Clouds for Extreme Model Simplification" (SIGGRAPH 2003), which we built and removed; Loubet and Neyret, "Hybrid Mesh-volume LoDs for All-scale Pre-filtering of Complex 3D Assets" (CGF 2017), whose split rule we applied to twigs; van Antwerpen et al., "Real-Time Path Tracing of Massive Dynamic Foliage" (Proc. ACM CGIT 2026); Schütz, Lipp, Kristmann and Wimmer, "CuRast" (arXiv 2026); Burns and Hunt, "The Visibility Buffer" (JCGT 2013); Haar and Aaltonen, "GPU-Driven Rendering Pipelines" (SIGGRAPH 2015 Advances); Runions, Lane and Prusinkiewicz, "Modeling Trees with a Space Colonization Algorithm" (2007); Weber and Penn, "Creation and Rendering of Realistic Trees" (SIGGRAPH 1995). And [meshoptimizer](https://github.com/zeux/meshoptimizer), which does every simplification in the cook.
