---
title: "Smart Impostors: Drawing Distant Meshes from a Baked Atlas by Ray Marching"
date: "2026-12-05"
author: ["tristanpoland"]
tags: ["rust", "helio", "impostors", "foliage", "octahedral", "ray-marching", "shadows", "rendering", "pulsar"]
description: "How Pulsar draws far away meshes from a baked octahedral atlas: the view layout, the GPU bake, the switch rule shared by every culling pass, the ray march that writes real G-buffer surfaces, impostor shadow casters, the settings, the measurements we have and the target we do not yet reach."
thumbnail: ./assets/thumb.png
---

A forest is the hardest thing we ask a renderer to draw. Every tree is a few million triangles of thin, alpha-cut leaves that overlap in depth, move in the wind, and have to be shadowed by the sun and lit by the sky. A few hundred of them fill the screen, a few thousand fill the view, and past a certain distance a tree covers less area than the triangles it is built from. At that point the geometry is almost entirely wasted: nobody can see the triangles, and the renderer still has to cull them, rasterise them, shade them and, worse, draw them again into every shadow cascade.

This post describes our answer, as it stands today. A mesh with impostors switched on is photographed once, from a grid of directions, into an atlas that stores for every texel its colour, its depth, its surface normal and its material. When the mesh is small on screen the renderer stops drawing its triangles and draws a box instead. Each pixel of that box marches a ray through the atlas, finds the surface the baked views describe, and writes a real G-buffer surface and a real depth, so the rest of the frame (lighting, shadows, global illumination, temporal resolve) cannot tell the difference between a tree and its stand-in. We call the result a smart impostor to separate it from a flat billboard, which is a picture, and from the impostors of older engines, which are pictures with a depth offset.

We wrote it for the forest case, but nothing in the design knows what a tree is. The same atlas draws rocks, buildings, bushes and anything that is rigid, which is why the system lives in the meshes plugin and not in the foliage code.

This is a description of a working system and of its limits, and the limits matter. It does not yet reach our performance target for it, which is 60 frames per second at native 1440p on an RTX 3060. Section 13 says where it stands and what is measured. Other parts of the design are written down but not built, and where this post mentions one it says so.

> [!IMPORTANT]
> Every timing in this post was measured at 2560 by 1440 on one RTX 4090 in a Windows machine that was also running the editor and other programs, in release builds of the engine, from a small number of runs that alternated the two variants being compared. The milliseconds describe that machine on that day. They are comparisons of one setting against another, and we label the conditions of every table. Images are screenshots from the editor's viewport.

## 1. Why Not Just Use Level of Detail

An engine already has a way to draw things cheaply when they are far away: level of detail. Replace the mesh with a simpler mesh. For a rock or a wall that works well, because simplification keeps the silhouette and discards detail nobody could see.

Foliage breaks the assumption. A tree's leaves are not a surface. They are thousands of small, separate cards, and each one is an island: it shares no edge with the card next to it. A mesh simplifier collapses edges, so a mesh made of islands has few edges to collapse and nothing to merge. Remove half the leaves and the tree loses half its density. Merge leaves into larger ones and the tree grows opaque. The coverage of the canopy, the thing the eye reads from far away, does not scale with triangle count.

Our own virtual geometry system is a good test of this. It draws clustered, hierarchical level of detail and is excellent on solid meshes, but on the trees we tried its coarsest cuts still show between 18 and 88 percent of their triangles, depending on the tree, because the hierarchy cannot simplify what has no shared edges. On one tree of 1.68 million triangles the simplifier stopped at about 104 thousand, because nearly all of the geometry was floating leaf islands, and on another, of 365 thousand triangles, at about 146 thousand, with most of the vertices locked.

The usual escape is to give up on triangles at a distance and draw a picture. The question is what picture. A single billboard facing the camera is cheap and obviously flat. A set of billboards, one per viewing angle, is better but pops when it switches and has no depth, so it cannot sit correctly in a scene full of other trees. What we want is a representation that costs a roughly fixed amount per pixel it covers, whatever the triangle count of the original, and that is correct enough in depth, lighting and shadow to be mixed freely with real geometry.

## 2. Prior Work, and What We Took

The idea that an image can stand in for geometry is older than real-time rendering of forests. Maciel and Shirley described textured clusters standing in for groups of objects in 1995, in *Visual Navigation of Large Environments Using Textured Clusters*. Schaufler and Stürzlinger built dynamically generated impostors as an image cache for virtual reality in 1996, and Schaufler's nailboards (1997) added a depth value per texel so that an impostor intersects the geometry around it correctly. Tom Forsyth wrote up runtime-refreshed impostors as used in a shipped game, StarTopia, in an article from 2001, [Impostors: Adding Clutter](https://tomforsyth1000.github.io/papers/gem_imp_filt.html). Those impostors are rendered at runtime and reused for a few frames, which is a different trade from ours: ours are baked once and used for as long as the mesh does not change.

The nearest relative to our ray march in the academic literature is Eric Risser's [True Impostors](https://developer.nvidia.com/gpugems/gpugems3/part-iv-image-effects/chapter-21-true-impostors), in GPU Gems 3. A billboard's pixel shader casts a ray through volumes stored in textures, so that the billboard shows the right thing from any angle. Bruneton and Neyret's 2012 paper, [Real-time Realistic Rendering and Lighting of Forests](https://doi.org/10.1111/j.1467-8659.2012.03016.x), is the strongest published treatment of forests specifically: nearby trees as depth fields with light fields, a distant forest drawn from shader maps on the terrain, and a seamless transition between the two.

The best-known and most openly documented production implementation of octahedral impostors that we found is Epic Games', through Ryan Brucks' Impostor Baker. Epic's [documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/impostor-baker-plugin-in-unreal-engine) describes full-sphere, upper-hemisphere and traditional billboard impostors, blending of the three nearest captured frames, and parallax modes. An [80 Level article from April 2018](https://80.lv/articles/impostor-baker-for-ue4) introduces the plugin and credits Brucks as its creator, and its [source](https://github.com/ictusbrucks/ImpostorBaker) is public. Brucks' GDC 2018 talk, announced as [a session on realistic foliage impostors and forest rendering](https://www.gamedeveloper.com/art/make-like-a-tree-and-leave-time-at-gdc-2018-for-this-talk-on-ue4-foliage-rendering), covered pixel depth offset for shadows and intersections and a more expensive ray-marched variant. We did not find a way to say what any shipped title does in its distance bands, and we are not going to guess. We also did not call anyone the first: the octahedral layout we use is a long way downstream of the 1990s work above, and Epic's is the most widely used implementation of it that we know of.

The design that came closest to what we wanted is [SmartImposter](https://github.com/SamG-Coder/SmartImposter), an open source (MIT licence) Rust and Vulkan forest renderer that draws millions of plants from octahedral impostors whose parallax is evaluated by hardware ray tracing. A [WebGPU version](https://github.com/SamG-Coder/SmartImposter-WebGPU) of it exists as well. We took several things from SmartImposter's design, and they are the reason this system is called by the same word. The view mapping, the cropping of every frame to what the mesh can cover, the coverage-weighted mip chain, the "shell" of solid behind each baked surface, the rule that only a free-to-solid crossing counts as a hit, the stochastic choice of one view and one coverage test per crossing, and the idea of storing the spread of the normals so that foliage can be lit properly are all in its README and shaders, and our shaders keep its copyright notice where they follow its code.

We differ from it in the part that matters for an engine. SmartImposter intersects an axis-aligned box with a ray tracing shader, which needs ray tracing hardware and a ray tracing pipeline. Ours rasterises a proxy box and marches in the fragment shader, which runs on any GPU the rest of the renderer runs on, writes depth and G-buffer data like any other geometry, and works in the shadow pass and the visibility passes that the rest of the engine already has. The bake is also ours: it traces our own bounding volume hierarchy in a compute shader and evaluates our materials with the same evaluator the engine's ray tracer uses, so material graphs, cut-outs and textures are captured as they are drawn.

We have not copied any image from either repository into this post.

## 3. The Idea in One Page

An impostor atlas is a grid of 12 by 12 orthographic photographs of a mesh. Each photograph looks at the mesh from a direction on the upper hemisphere (for a rooted mesh) or the whole sphere (for anything else), and the directions are laid out so that neighbouring cells of the grid are neighbouring directions. A photograph is not just a colour. It stores depth, coverage, normal, roughness, metallic, transmission and ambient occlusion, one value of each at every texel.

At runtime the renderer decides per instance, per view, whether it should draw triangles or the atlas. For an instance that takes the atlas, nothing is drawn at the mesh's own geometry. A box that encloses the mesh is drawn instead. In every fragment of that box the shader builds the ray from the eye through the pixel, converts it into the frame of one of the three photographs nearest to the viewing direction, and walks it through the box in a few tens of steps, comparing the ray's depth with the depth stored in the photograph. At the first place the ray goes from free to inside, it refines the crossing, reads the other maps there, and writes them to the G-buffer along with the depth.

Three properties follow from this, and the rest of the post is about how they are kept.

First, the cost per instance depends on how many pixels it covers and not on its triangle count: to first order, a tree of two million triangles and one of two thousand cost the same when each covers 50 pixels. Second, because the box writes true depth and the march honours the surface, impostors sit correctly among other impostors, among real trees, and among the terrain. Third, because the output is a G-buffer, the lighting pass has nothing to know: sun, local lights, sky, probes and reflections shade it exactly as they shade a mesh.

| Stage | What happens | Where it lives |
|---|---|---|
| Turn it on | A switch on the mesh asset seeds a property on each instance | Mesh asset settings and the static mesh component |
| Bake | Views are traced by a compute shader, materials evaluated, texels filtered, mips built | The meshes plugin: bake crates, the `ImpostorBake` pass |
| Store | One file beside the mesh, or the capped cache | The impostor store |
| Choose | One function of projected size decides per view | The mesh API's representation contract |
| Draw | A box per instance, one march per fragment, into the G-buffer | The `ImpostorGBuffer` pass |
| Shadow | The same march draws the sun's far shadow faces | The impostor shadow drawer and the shadow pass |

## 4. The Octahedral View Layout

How do we choose the directions of the photographs? We want a set that covers the sphere (or the hemisphere) evenly, and we want the cell to look up for a direction to be cheap and to give the three nearest photographs without searching.

The octahedral mapping does both. Take a unit direction $d$ and normalise it by its L1 norm, which puts it on the surface of an octahedron:

$$
\hat d = \frac{d}{|d_x| + |d_y| + |d_z|}
$$

The upper half of the octahedron projects to the square by dropping $y$: the point is $(\hat d_x, \hat d_z)$, remapped from $[-1,1]$ to $[0,1]$. The lower half is unfolded into the corners, with the signs reflected:

$$
p = \begin{cases}
(\hat d_x,\ \hat d_z) & \hat d_y \ge 0\\[2pt]
\big((1-|\hat d_z|)\,\operatorname{sgn}\hat d_x,\ (1-|\hat d_x|)\,\operatorname{sgn}\hat d_z\big) & \hat d_y < 0
\end{cases}
$$

The decode is the same arithmetic run backwards. Because an octahedron's faces are flat and equal, the grid cells of the square are cells of nearly equal solid angle, which is not true of a latitude-longitude layout, whose cells bunch together at the poles.

A mesh that stands on the ground is never looked at from below, and storing views from below would spend a third of the atlas on directions that never occur. For those meshes the atlas uses the hemi-octahedral layout, which keeps only the upper half and rotates the square by 45 degrees so that all of it is used:

$$
u = \tfrac12\,(\hat d_x + \hat d_z) + \tfrac12,\qquad v = \tfrac12\,(\hat d_x - \hat d_z) + \tfrac12
$$

with $d_y$ clamped to zero before the normalisation. Meshes that are rooted use this by default (`Hemisphere`), and everything else gets the full octahedron (`Sphere`). Both live in `helio-impostor-format`, and the encode and decode exist twice, in Rust for the baker and in WGSL for the draw, with a test that checks that they round-trip over a few hundred directions on the sphere.

An atlas of $N \times N$ views, $N = 12$ by default, places a view at each grid point: the view $(i, j)$ looks at the mesh from direction $f(i,j) = \operatorname{decode}\big(\tfrac{i}{N-1}, \tfrac{j}{N-1}\big)$. A viewing direction $d$ lands between grid points, at $a = \operatorname{encode}(d)\,(N-1)$. The four grid points around $a$ form a square, and we split it on its diagonal, so the three corners of the triangle that contains $a$ are the three views that surround the direction. Their barycentric weights come directly from the fractional part $f = a - \lfloor a \rfloor$:

$$
w = \begin{cases}
(1-f_x-f_y,\ f_x,\ f_y) & f_x + f_y < 1\\[2pt]
(f_x+f_y-1,\ 1-f_y,\ 1-f_x) & \text{otherwise}
\end{cases}
$$

Those three views and their weights are all the information the renderer needs to turn a direction into photographs. Section 8 explains why we then use only one of the three at a time.

Each photograph is orthographic, looks along the negative of its direction, and is the square view of the mesh's bounding sphere. The basis of the view uses world up as its up, except for the one view that looks straight down, where the up vector would be degenerate and the basis switches to $-z$. Because every frame sees the same bounding sphere at the same scale, a texel is the same size in every view, a fact the march relies on.

:::gallery
![The colour map of an atlas of a tree, 12 by 12 views of the upper hemisphere; each cell is one orthographic view of the tree](./assets/atlas/atlas_colour.jpg)
![The depth and coverage map of the same atlas, displayed with depth in red and coverage in green, so a texel with no surface is dark](./assets/atlas/atlas_depth_coverage.jpg)
:::

## 5. What an Atlas Holds

An atlas is four RGBA8 textures of the same size, which hold the surface in these channels.

| Map | Red | Green | Blue | Alpha |
|---|---|---|---|---|
| Colour | $\sqrt{\text{albedo}_r}$ | $\sqrt{\text{albedo}_g}$ | $\sqrt{\text{albedo}_b}$ | ambient occlusion |
| Depth | depth along the view, $-1$ to $1$ radii | coverage | unused | unused |
| Normal | octahedral object-space normal, x | normal, y | unused | unused |
| Surface | normal spread | roughness | metallic | transmission |

Albedo is stored as its square root so that eight bits go further in the dark, and squared again when it is read. The normal is stored object-space and octahedrally encoded, which is why the view layout and the normal encoding share their arithmetic. The surface map's red channel is the interesting one, and it exists because of leaves.

A leaf texel in a distant view covers many leaves, each with its own normal. Averaging the normals gives a vector shorter than one, because normals that disagree cancel, and the length of the average tells you how much they disagree. Lighting that average as if it were a single surface normal makes the foliage too dark: in our tests, lit that way, a tree came out at 0.74 of the luminance of the same tree drawn with triangles. We store the average and its length, and at runtime draw one normal per sample from the cone of directions that has that average, which brings the luminance ratio to between 0.98 and 1.05 on two trees. Section 8 shows the draw.

:::gallery
![The normal map of the same atlas: object-space octahedral normals, colour coded](./assets/atlas/atlas_normal.jpg)
![The surface map of the same atlas: normal spread, roughness, metallic and transmission](./assets/atlas/atlas_surface.jpg)
:::

### 5.1 Cropping, Resolution and Mips

A mesh does not fill its bounding sphere, and a tree fills a tall narrow part of it. Storing a square frame for every view wastes most of the texels on empty space. Instead the baker finds how far the mesh reaches from the sphere's centre in any view and crops every frame to that reach, rounded up to whole blocks of the coarsest mip level, with a margin. A mesh that fills its sphere gains nothing from the crop, and the sizes below are those of the uncropped default.

The default frame, before cropping, is 256 texels square. A texel is therefore the bounding sphere's diameter divided by 256, and the atlas has six mip levels: the mip chain continues while a level is at least eight texels across and a multiple of four, which ends it at 8 after 256, 128, 64, 32 and 16. The multiples-of-four rule is there for block compression, which we do not yet use (section 14).

An atlas holds $12 \times 12 \times 256^2$ texels in each of four maps with four bytes per texel, which is $3072^2 \times 4 \times 4$ bytes, or 144 MiB for the top level and 192 MiB with the mips. The file of the tree in the figures above is 201,277,532 bytes, which is that size. It is large, and section 14 is candid about it.

The mips are not box filtered. Averaging the depth of a texel next to an empty one gives a depth that belongs to neither, so every level is built weighted by coverage: a texel with no surface contributes nothing, and its neighbours' colour, depth and normal are averaged only among the texels that have surface. The same averaging applies to the normal: the more the normals that went into a coarser texel disagree, the shorter their average, so the spread channel matters more at the coarse levels, which is where distant foliage is read from.

After the mips are built the edges of each level are dilated outward by up to eight texels. Bilinear filtering at the edge of a leaf would otherwise blend in the background colour, which gives the characteristic dark fringe of an alpha-cut object, and dilation lets the filter read a plausible colour a texel past the silhouette.

## 6. Turning It On and Baking

### 6.1 The Switch

The editor's way to turn impostors on is a setting on the mesh asset. The mesh's details panel carries it, in the same way that the setting for virtual geometry is carried. When an instance of the mesh is placed in a level, the asset's setting seeds a property of the static mesh component, `impostor`, and from then on the instance's own property decides, so a level can turn impostors off for one tree or on for a mesh whose asset left them off.

Switching it on starts the whole chain with no further action. A host in the meshes plugin follows the change journal of the scene, and for every instance that wants an impostor and has no current atlas it starts one background task: load the stored atlas if the stored key is current, bake it otherwise, upload it, publish it as ready. Until it is ready the mesh draws as it did before, which means nothing about a scene changes while the bake runs, and a mesh with a failed bake keeps drawing triangles and raises a finding in the Problems panel with the reason.

<!-- TODO(screenshot): the mesh details panel with the impostor switch on a mesh, and its state. The panel shows the switch today; showing the state of the bake (off, baking with progress, active, failed with the reason) is on the plan's missing list, so check what exists on the day this goes out before describing it. -->

### 6.2 Where an Atlas Lives

An atlas is large, so where it is stored matters. It is not embedded in the `.mesh` file, because every load of the mesh would then read the whole file, atlas included, even for a mesh that is only ever drawn near.

Today an atlas is a separate file next to the mesh: `tree.mesh.impostor` holds the atlas for the mesh's own materials, and `tree.mesh.<variant>.impostor` holds one for each set of materials that an instance assigns over them. The files are part of the project, are versioned with it, and ship with the mesh when the game is packaged. Where a file cannot be written next to the mesh (a generated mesh, a source format that has not been imported, a read-only folder), the atlas goes to the project's capped cache, whose size is a declared limit like every other thing the engine writes to disk.

A file begins with the `PIMP` marker, a format version, and an identity of three parts.

| Part | Covers | Changes when |
|---|---|---|
| shape | the geometry, the sections, the baker and format revision | the mesh is edited or the baker changes |
| content | the shape, the slots, and the file the atlas belongs to | the above, or the slot assignment changes |
| materials | the definitions of the materials and the bytes of the files they read | a material or one of its textures changes |

The editor accepts a stored atlas only when its content and its materials both match, and it rebakes a resident atlas when a material it was baked from changes: an impostor that outlived a change of leaf texture would show the old leaf until someone noticed. A packaged game has no source materials to compare against, and its materials are the cooked ones, so it checks the shape and the baker only. It never fingerprints, and it never bakes: it reads the file beside the mesh and uses it. The cook handler for `.mesh` assets ships the atlas files and raises a warning when a mesh has impostors on and no file.

### 6.3 The Bake

An atlas is made on the GPU, by a compute shader, on whatever adapter the editor is already using. The CPU builds a bounding volume hierarchy of the mesh (a binned surface-area-heuristic build) and plans the views; the GPU traces the primary rays of a batch of texels through that hierarchy with a software walk, evaluates the materials at the hits, traces occlusion rays from them, and filters the result into 64-byte texels. Only the finished texels are read back to the CPU, which builds the mip chain.

The defaults are those of the format: a 12 by 12 grid, 256 texel frames, three sub-samples per texel on each axis (nine rays per texel), and four occlusion rays of length 0.25 of the bounding radius per hit, whose unoccluded fraction is the ambient occlusion stored in the colour map's alpha.

Two parts of the bake exist because the thing being baked is foliage.

**Cut-outs.** A ray that reaches a leaf texel the material rejects (alpha below its threshold) has not hit anything. The bake traces such a ray on from the rejected hit and tries again, for as many layers as the mesh has: a ray through forty overlapping sheets with holes in each must find the first sheet where it does not pass. The bake runs a batch with the rays still unresolved again with twice as many layers, up to 192. A test sends rays through 40 sheets of holes and compares the result to the CPU reference tracer.

**Materials.** The bake does not approximate the surface: at every hit it runs the material the way the engine's own ray tracer does, through one shared compute evaluator (`helio_mats::compute`), so the same graph produces the same albedo, roughness, metallic, normal and transmission in the bake as in the frame, including a material that reads textures. The evaluator is given explicit texture coordinate gradients, because a compute bake has no screen-space derivatives to take them from.

Textures are the part that could make a bake wrong without anyone noticing. A texture that has not finished streaming is a blurry low-resolution texture, and an atlas baked from it would carry that blur forever. The bake therefore uses the engine's texture streaming: it requests the levels its footprint needs and waits for them, with no second copy of any texture. A batch is accepted only when every level it read was resident both when it was sent and when it came back; otherwise the host asks the residency for the levels and the batch runs again. The streaming budget bounds how fine a level can get, and a bake whose textures never reach the level it asked for saves no atlas, says why in the Problems panel, and leaves the mesh drawing its geometry. After 120 seconds of drawn frames without progress the bake fails with that reason.

A host loads or bakes two atlases at a time and queues batches on the renderer's impostor runtime, at most four recorded per frame, so a large bake does not take the frame from the editor.

| Check (RTX 4090, 512 px frames, a bumpy sphere of 76,800 triangles, one light) | Flat slot colours | Graph material with a 1024 px texture, lower half cut out |
|---|---|---|
| First bake | 4.0 s | 7.9 s |
| Far view, impostor against triangles: pixels covered differently | 1.5% | 8.0% |
| Luminance ratio | 1.006 | 0.983 |
| Mean colour difference, of 255 | 0.35 | 1.36 |

The right-hand column is the case that shows what the bake is for. In the frames below, the same bumpy sphere carries a graph material with a checkered texture and its lower half is cut out. The left frame is drawn from triangles and the right from the atlas, both seen far enough away for the impostor to draw. The cut-out, the checks and the colours come out of the bake and not from anything the drawer knows about the material.

:::compare
![A textured, cut-out sphere seen from far away, drawn from its triangles (512 px frame, editor viewport with its grid)](./assets/checks/textured_far_triangles.jpg)
![The same sphere drawn from its impostor](./assets/checks/textured_far_impostor.jpg)
:::

The harness draws frames far less often than the editor does, so the times are paced by it and are not a measure of the bake pass. We have not yet measured the bake pass's own GPU time, and the bake of a real tree takes longer than a bumpy sphere: loading the first forest level for the first time, which bakes four atlases and the clusters of the same trees for virtual geometry, took 192 to 247 seconds with frames of 50 to 200 ms in the meantime. With the atlas files present that level was ready in about 20 seconds.

<!-- TODO(measurement): bake time per asset of the forest's trees on the GPU baker as it is now (the table above is a synthetic sphere, the forest numbers are of an earlier build), and the bake pass's GPU time. The debug stats the other work adds should give per-atlas load timestamps. -->

## 7. Choosing an Impostor

Whether an instance is drawn from its triangles or its atlas is decided every frame, for every view, by a function of the projected size of the instance's bounding sphere. A sphere of radius $r$ at distance $d$ in a view $H$ pixels high whose projection has $P_{11} = 1/\tan(\varphi/2)$, with vertical field of view $\varphi$, has a diameter on screen of

$$
\text{size}_{px} \;=\; \frac{r\,P_{11}\,H}{d}
$$

pixels. The function the engine evaluates is the ratio of that to the switch size $S$ (256 pixels by default):

$$
\rho \;=\; \frac{r\,|P_{11}|\,H}{S\,d}, \qquad \text{an impostor draws the instance when } 0 \le \rho \le 1.
$$

Inside the sphere, the ratio is treated as enormous so a mesh around the camera never turns into an impostor; with no impostor switch set, it is negative and nothing switches; and an orthographic view does not use distance, because its pixels are the same size everywhere. For a tree of 9 m bounding radius at 1440p with a 60 degree vertical field of view the switch distance is about 88 m, and for a bounding radius of 16 m about 156 m.

The default of 256 pixels is not arbitrary: it is the size of a frame of the atlas. An impostor shows the baked photograph at a scale of one texel per pixel at the switch size, and softer as the instance comes closer to the switch, and the decision therefore is the one that keeps the atlas texel no larger than a screen pixel. Past a texel per pixel an impostor looks softer than the mesh would, and a higher `switch_pixels` setting draws the impostor sooner, which is a quality trade the user can make. The setting's own description says so.

### 7.1 One Function, Three Callers

There is one danger in a system where two representations draw a thing. A mesh that is drawn by both would be doubled; a mesh drawn by neither would vanish. The way to avoid both is for the callers to ask the same question of the same data. The function above is a WGSL function in the mesh API (`mesh_impostor_switch_ratio`), and it is called by:

- the geometry cull, which skips instances that the function says an impostor takes;
- the impostor cull, which draws exactly the instances the same function says it takes;
- the cluster cull of virtual geometry, which skips them when a virtual geometry instance has an impostor ready.

Both culls evaluate it against the same camera, at the same bounds, in the same frame, so an instance has exactly one drawer in a view. The virtual geometry instance is marked in a bit the instance derivation sets by looking up whether an impostor is ready for it (`VG_INST_IMPOSTOR`), and the cluster cull consults it. An instance outside the root space, and the copy of an instance seen through a portal, keep drawing their clusters.

Sharing the function has a second benefit that matters for shadows, covered in section 10: the shadow pass can ask what a given receiver would draw at a given distance without maintaining a second copy of the rule.

### 7.2 What the Cull Does Not Do

The impostor cull is a compute pass over every section row of every instance that has an impostor, and it tests the frustum and the switch rule. It does not test occlusion: a tree behind a hill is still marched where the hill's pixels will overwrite it. There is no distance ordering either, and no hysteresis around the switch, so an instance exactly at the switch size on a moving camera could in principle flip. Section 14 lists these.

## 8. The March

### 8.1 The Proxy

An impostor is drawn as the bounding box of its baked mesh, padded by a texel, as twelve triangles per instance drawn from a list the cull wrote. The vertex shader transforms the box's corners by the instance's own transform, with the mirror case handled by flipping the winding, and passes the box point in mesh space to the fragment.

The fragment shader's job is to find, along the ray from the eye through this pixel, the surface the atlas stores. If it finds none the fragment is discarded, and the box leaves no trace; that is how a leafy tree has holes. If it finds one, it writes the depth of the hit with `frag_depth`. This costs early depth testing for the box, which is a real expense and one we list in the limits.

### 8.2 Setting Up the Ray

The ray is built in mesh space, the space the atlas is defined in: the eye, and the direction from the eye to the box point, transformed back through the instance's transform and its coordinate space. For an orthographic view (a shadow face, for instance) the direction is the view's forward direction and the origin is placed behind the box by four radii.

The pixel's size at the mesh is the distance to the mesh centre times the angular size of a pixel,

$$
\text{footprint} = \frac{2\,\|e - c\|}{|P_{11}|\,H},
$$

and the mip level of the atlas read is the one whose texels are no larger than that footprint:

$$
\ell = \min\!\Big(\big\lfloor \log_2 \max\big(\text{footprint}\,/\,\tau,\ 1\big)\big\rfloor,\ \text{mips}-1\Big),\qquad \tau = \frac{2R}{\text{square}}.
$$

A distant tree thus reads a coarser level and samples a smaller area of memory, which is both cheaper and less aliased. The level is chosen once per fragment, not per step.

### 8.3 Picking a View

Blending the three nearest photographs is what other implementations do for the colour of a fragment, and it ghosts: the blend of a leaf seen from two directions is two half-transparent leaves. We pick one. The three weights $w_i$ from section 4 are sharpened to $w_i^4$ and normalised, and a random number picks one of the three views with that probability. Near a view, its weight dominates and the pick is nearly deterministic; between views, the pick varies from pixel to pixel and from frame to frame. A single frame has a little noise at transitions, and the temporal resolve that the frame already runs averages the picks of successive frames into a smooth blend without any ghost in any single frame.

The random numbers are a hash of the pixel, the frame number and the instance. A second one draws the coverage threshold, and a third and fourth draw the normal. All four are fresh each frame for the G-buffer, which is what lets the temporal resolve integrate them.

### 8.4 Walking the Depth

In the frame of the picked view, the ray is a line in a box whose $x$ and $y$ run from 0 to 1 across the photograph and whose $z$ is depth in bounding radii, positive towards the viewer. Position along the ray is linear in $t$, so the ray is $s(t) = s_0 + t\,\Delta s$ in those coordinates, computed once per fragment.

A point $s$ is solid in this view when it lies behind the stored surface and in front of its back face:

$$
\text{solid}(s) \iff \text{coverage}(s_{xy}) > 0 \ \wedge\ s_z \le z(s_{xy}) \ \wedge\ s_z \ge z(s_{xy}) - \sigma, \qquad \sigma = 0.3.
$$

The last term is the shell. A photograph records only the surface nearest to its camera, so behind a leaf it knows nothing. Treating everything behind the leaf as solid to the back of the bounding box would make the leaf a long extruded wall seen from the side; treating it as nothing would let rays that pass the leaf's edge slip through without hitting at a grazing view. We give each surface a thickness of 0.3 of the radius: thick enough that a ray at a grazing angle that would otherwise pass between samples is caught, thin enough that it cannot make walls. The thickness differs from SmartImposter's: on three trees, a shell of 0.3 raised coverage by 2 to 5 percent against 0.12 with equal or lower coverage error, so we use the thicker one.

The march takes between 6 and 64 steps, and the count adapts to the ray: enough that no step crosses most of the shell in depth, and enough that no step crosses more than two texels sideways:

$$
n = \operatorname{clamp}\!\left(\left\lceil \max\!\Big(\frac{|\Delta s_z|\,(t_1 - t_0)}{0.8\,\sigma},\ \frac{\|\Delta s_{xy}\cdot \text{frame}_\ell\|\,(t_1 - t_0)}{2}\Big)\right\rceil,\ 6,\ 64\right)
$$

where $[t_0, t_1]$ is the ray's span inside the box, and $\text{frame}_\ell$ is the frame size in texels at the level read.

A surface is only where the ray goes from free to solid, in that order, after the first step. A ray that enters the box already behind the stored depth would otherwise hit the side walls of the extruded silhouette, a wall that does not exist. At a crossing the march refines the position with six steps of bisection between the last free and the first solid sample, so the final position is accurate to $1/64$ of one step, and then reads the atlas there.

The final test is coverage. The coverage channel at the hit is a number between 0 and 1: the share of the texel's sub-samples that found a surface. A texel on the edge of a leaf is half covered. We draw a threshold $\theta = 0.03 + 0.94\,\xi$ for a random $\xi$, and the hit counts only if the coverage exceeds $\theta$. The fragment is therefore discarded for a half-covered texel half the time, so a thin feature fades out through the proportion of the pixels that discard, and the temporal resolve turns that proportion into a smooth edge. The limits 0.03 and 0.97 keep the nearly empty and nearly solid cases from being decided by noise. If the test fails, the march continues along the ray, so a ray that passes through a half-covered leaf edge can still hit the leaf behind it.

### 8.5 The Normal

On a hit the march reads the four maps at the hit's coordinates and has the albedo (the colour map squared), the ambient occlusion, the roughness, the metallic and the transmission. For the normal, it decodes the stored average $\bar n$ and its length $\ell_n$ (the spread), and returns a direction drawn uniformly from the cap of directions around $\bar n$ whose mean is $\bar n$ itself.

A uniform cap with half-angle $\theta_{max}$ has the mean direction along its axis of $\tfrac12(1 + \cos\theta_{max})$, so for a cap that averages to length $\ell_n$ we need $\cos\theta_{max} = 2\ell_n - 1$. Drawing a direction on that cap, with $\xi_1,\xi_2$ uniform:

$$
\cos\theta = 1 - \xi_1\,(2 - 2\ell_n),\qquad \phi = 2\pi\,\xi_2,
$$

$$
n = \bar n \cos\theta + (e_1 \cos\phi + e_2 \sin\phi)\sin\theta,
$$

with $e_1, e_2$ a basis perpendicular to $\bar n$ (the Duff et al. construction, which the CPU reference shares). A texel with a spread of 1 returns its axis exactly. A texel of a canopy, whose normals disagree, returns something anywhere in a wide cap. Lit by the sun, the average over frames is that of the triangles' normals, which is why the luminance ratio against triangles comes out at about one rather than at 0.74. The cost is noise at one frame, which the temporal resolve removes. The `drawn_leaf_normals` setting turns the draw off and lights the axis instead, which is smoother and darker; it is on by default.

### 8.6 Into the G-Buffer

A hit writes what any mesh fragment writes. The albedo, the roughness (clamped to the engine's minimum of 0.045 so a baked zero does not produce a singular highlight), the metallic, the ambient occlusion, and the transmission, as an albedo-tinted transmission term. The normal is rotated back through the instance's normal matrix and coordinate space into the frame's space.

The depth written is that of the hit, not of the box, and the motion vector is computed the way geometry computes it: the hit point in mesh space is carried through the previous frame's transform and the previous frame's camera, and the difference of the two screen positions is the velocity, with a bit saying whether the instance itself moved. A tree that does not move writes the camera's motion alone. This is what lets the temporal resolve and any motion-vector consumer treat an impostor as a surface, not as a decal, and a moving camera does not make the impostor shimmer against geometry.

## 9. Where It Sits in the Frame

The impostor drawer is a node in the G-buffer phase, ordered before virtual geometry's raster, and it uses the G-buffer targets and the depth buffer that all the passes share, so no copy is made. After the G-buffer, nothing in the frame is specific to impostors.

- **Lighting.** The deferred lighting pass reads the G-buffer and shades an impostor pixel with the sun, the local lights, the sky and the global illumination, exactly as it shades a pixel from triangles. The ambient occlusion in the colour map's alpha goes to the occlusion channel, the transmission to the transmission term, and the spread is already used by the normal draw.
- **Global illumination and reflections.** The screen-space parts read the same G-buffer and depth, so they see impostors as surfaces. How far impostor trees are seen by the ray-traced parts of the engine, which trace the scene's geometry and not the atlas, is something we have not measured, and it is on our list (section 14).
- **Temporal resolve.** The per-pixel randomness of the view, the coverage threshold and the normal is designed for it: it needs a history to be smooth, and the motion vectors above let it have one.
- **Virtual geometry.** An instance with both virtual geometry and impostors on is drawn by one of them in a view, per section 7.1; the switch from clusters to impostor happens at the same distance for both.
- **Materials.** The impostor does not run a material. It reads the bake's result, which is why a changed material has to rebake (section 6.2), and why a material that animates is frozen at its baked state. A mesh with deforming or translucent materials gets a finding in the Problems panel rather than an atlas.

## 10. Shadows

Most of the cost of a forest's shadows is the triangles of trees that are very far from the camera. A tree whose impostor draws it covers 256 pixels at most on screen, but the sun's cascades are rendered from the sun's point of view and every tree in their volume is a caster: each cascade draws every tree's triangles into its depth map. A tree 300 m from the viewer still costs all of its triangles in a far cascade. If the tree is drawn as an impostor in the main view, drawing it as triangles into the shadow map is the same waste in another place.

So the impostor also casts the sun's far shadows. The shadow pass draws the same proxy box into a cascade's depth map, with the same march along the light's ray instead of the eye's, and writes the depth of the hit, and the cost per caster is that of the pixels it covers in the shadow face.

The condition under which an atlas may cast into a face is the interesting part, because an atlas is an approximation and a mesh must never be shadowed by its own approximation: the depth in an atlas has an error of a few texels, which as a shadow caster for the mesh itself would produce acne or leaking all over the tree. The pass therefore decides per face, on the GPU, and an instance casts through its atlas into a face only if all of these hold:

1. the face is orthographic, which is the case for the sun's cascades;
2. no receiver that reads this face can be a triangle of this instance. At the nearest distance from the eye at which any receiver could read the face (the cascade's own near boundary, less the instance's radius) the view already draws the instance as its impostor, tested with the geometry cull's own function;
3. a texel of the face is no finer than a texel of the atlas.

The second condition is the one that makes it work without a bias. If every pixel that reads the shadow of a tree is itself drawn as an impostor, the tree's shadow is cast by its impostor onto impostors and onto the ground, and a tree is never shadowed through its own atlas depth. Because the decision depends on distance from the eye and not on where the camera is, the cached shadow faces stay valid as the camera moves. No distance and no size is tuned: the cascade splits, the switch size, the atlas's frame size and the face's texel decide. With the default cascade splits, the first cascade never takes a proxy, and the second does only for meshes whose switch distance is within its range.

For a shadow, the view of the atlas and the coverage threshold are hashed from the texel of the light plane and the instance, and not from the frame, so redrawing a cached face gives the same depth every time, and the filter on the receiving side averages neighbouring decisions to the atlas's coverage. No slope bias is added.

The setting is `impostors.cast_shadows`, on by default; off, every shadow is cast by triangles, which is exact and costs more over many meshes.

### 10.1 How Close Is the Shadow

We compared the impostor casters against triangle casters on the first forest level (1,840 trees on a textured height field, 2560 by 1440, each pair the mean of 48 frames, with two pairs per view so that a pair of identical settings gives the noise floor). The numbers are the mean absolute difference over 255, the 99th percentile of the difference of 16 by 16 block mean luminance, the fraction of pixels differing by more than 12, and the luminance ratio:

| View | Triangle against triangle (noise floor) | Triangle against impostor |
|---|---|---|
| Walk | 0.17, 0.45, 0.003%, 1.0004 | 0.15, 0.50, 0.001%, 1.0002 |
| Canopy | 0.41, 0.78, 0.001%, 0.9997 | 0.51, 2.6, 0.13%, 0.9990 |
| Aerial | 0.64, 0.82, 0.001%, 0.9999 | 0.99, 5.6, 0.38%, 0.9975 |

The walk is at its noise floor. From above, the differences are tree shadows on the ground whose patches are displaced by a few texels, because the atlas view nearest to the light is not the light's direction, and slightly darker and grainier shadow under the farthest trees. The crops below show an aerial shot and a canopy shot, each with triangle casters on the left and impostor casters on the right, and the difference image shows where the two disagree.

![Aerial view, far trees, a crop: triangle shadow casters on the left, impostor shadow casters on the right](./assets/shadows/aerial_far_triangle-left_impostor-right.jpg)

![Aerial view, the difference of triangle and impostor shadow casters, four times: red where the impostor casters give darker shadow, green where lighter. Differences are patches of ground under trees; the foreground differs least.](./assets/shadows/aerial_diff_x4.jpg)

![Canopy view, crop with triangle casters on the left and impostor casters on the right](./assets/shadows/canopy_crop_triangle-left_impostor-right.jpg)

The cost is the reason to do it. On the same forest, with the setting toggled between interleaved runs of 900 frames walking the same path, the 95th percentile of GPU frame time fell from about 52 ms to about 24 ms, the 99th from 55 to 40, and the worst frame from about 101 to 47. The median did not move, because it is a frame where the shadow faces are cached and not redrawn.

| Walk, 900 frames, 2560x1440, RTX 4090, GPU ms | p50 | p95 | p99 | max |
|---|---|---|---|---|
| Impostor casters (two runs) | 14.6, 14.7 | 23.7, 24.1 | 40.1, 40.0 | 47.2, 47.2 |
| Triangle casters (two runs) | 14.6, 14.6 | 51.7, 51.7 | 55.2, 55.2 | 101, 102 |

Still views are unchanged in cost by the setting, because a still camera does not redraw cached faces.

### 10.2 What Else the Shadow System Needed

Impostor casters solved the part of the shadow cost that grows with the number of trees. Walking through a forest also exposed that the sun's static shadow layer, the cached depth of everything that does not move, was being redrawn in single frames of 100 ms or more. Two changes in the shadow pass, not specific to impostors, took most of that out, and a forest of multi-million triangle trees needs both.

A texture streaming event that rebinds the material table used to invalidate every cascade at once. A rebind now marks the faces as behind, and a face is redrawn once the table has been quiet for 30 frames and the face is 240 frames old, or once it has been behind for 600 frames, while a change of light, of caster membership or of proxy set still redraws at once.

A face whose casters hold more triangles than a budget (default 150 million per frame, a setting) is no longer redrawn in one frame. Its matrix is frozen, one slice of its casters is drawn per frame into a back depth tile, and when the last slice is in the finished tile and its frozen matrix replace the published pair in one frame. Meanwhile the dynamic layer is drawn against the published matrix. A test checks that the result is bit for bit equal to a redraw in one frame.

On the second forest level (section 13.2), walking the same path, the first change took the 95th percentile of GPU frame time from about 151 ms to about 25 ms, and the second took the 99th percentile from about 43 ms to about 33 ms and the worst frame from about 178 ms to about 38 ms, with the 95th percentile at about 31 ms; the figures come from separate alternating runs of the code before and after each change, and a spread slice costs about 9 ms in the frames it appears in.

## 11. Settings

The system has one group of settings, Mesh Impostors, and a switch on every mesh.

| Setting | Default | What it does |
|---|---|---|
| `impostors.enabled` | on | Draw meshes that have impostors on from their atlas where they are small on screen |
| `impostors.switch_pixels` | 256 (8 to 4096) | The projected width of a mesh's bounds at or under which it is drawn as its impostor. Past the atlas's frame size of 256 an impostor looks softer than its mesh |
| `impostors.drawn_leaf_normals` | on, live | Draw each sample's normal from the atlas texel's spread: foliage as bright as its triangles, with noise a temporal resolve removes. Off: one averaged normal, smoother and darker |
| `impostors.cast_shadows` | on, live | Cast the sun's far shadows from the atlases where the conditions of section 10 hold. Off: every shadow is cast by triangles |
| `impostors.count_pixels` | off, live | Count the marched fragments, shaded pixels and march samples into the frame statistics, at a small GPU cost while on |

The per-mesh switch seeds the instance's `impostor` property, and a level can override it on an instance.

<!-- TODO(editor screenshot): the Mesh Impostors group in the settings window, and the switch in the mesh details panel. -->

## 12. Seeing What It Is Doing

An effect that reconstructs surfaces in a shader needs ways to look inside it, because most of what can go wrong looks the same from outside: a tree that is a little too soft, too dark, too noisy, or simply gone. The debug views that the renderer already has for virtual geometry and for materials are the model, and impostors get a group of their own.

<!-- TODO(debug views): the impostor debug views and frame statistics are in progress and not final. When they land, this section should show, each as a screenshot of the forest from one fixed camera and a sentence on how to read it: representation per pixel (triangles, clusters, impostor) and the switch band; march steps per pixel; overdraw of the proxy boxes; hit and miss; which of the three views a pixel picked; the mip level read; the cull result per instance; and the atlas channels one at a time. Statistics to quote: instances per representation, culled counts, marched fragments and shaded pixels, the number of march samples, shadow casters by cascade, atlas bytes resident. Use the 8x_debug_*.png captures of the forest once they are checked, not the 7x ones, which belong to a different experiment. -->

<!-- TODO(measurement): with the statistics on, per-pass GPU time of the impostor cull, the G-buffer drawer and the shadow drawer on the walk, the canopy and the aerial cameras, interleaved with impostors off. This is the number the post cannot yet give, and the one the scaling work needs. -->

## 13. What It Costs and What It Saves

All numbers in this section are on one RTX 4090 at 2560 by 1440, the default deferred pipeline, in a machine also running other programs.

### 13.1 The First Forest

The first forest level has 1,840 trees of four species, between 1.1 and 2.1 million triangles each, on a 340 m textured height field with one sun. The trees are CC0 models from Poly Haven, adjusted copies with leaves authored as cut-outs. Each has virtual geometry and impostors on. We compared it with the same level with impostors off.

:::compare
![Walk camera, 1.8 m above the ground, impostors off (virtual geometry)](./assets/forest/walk_geometry.jpg)
![Walk camera, impostors on](./assets/forest/walk_impostor.jpg)
:::

:::compare
![Canopy camera, 28 m above the ground, impostors off](./assets/forest/canopy_geometry.jpg)
![Canopy camera, impostors on](./assets/forest/canopy_impostor.jpg)
:::

:::compare
![Aerial camera, 110 m above the ground, impostors off](./assets/forest/aerial_geometry.jpg)
![Aerial camera, impostors on](./assets/forest/aerial_impostor.jpg)
:::

<!-- TODO(recapture): these three pairs were captured on different days and the shadow-caster setting of each was not recorded. Recapture each pair in one session with the casters set the same, and with fixed exposure, and use the capture for an error figure against the geometry frame (the forest pairs have no computed error yet; the figures in the shadow section are of a different capture set). -->

The three views differ very little by eye and no image error was computed for these particular frames. The medians of GPU frame time, camera still, were:

| View | Impostors | Virtual geometry only |
|---|---|---|
| Walk, 1.8 m | 14.9 to 18.2 ms | 27.1 to 28.1 ms |
| Canopy, 28 m | 9.5 to 11.8 ms | 22.6 ms |
| Aerial, 110 m | 5.5 to 6.3 ms | 17.9 to 18.0 ms |

The ranges are repeats of the same view with other programs using the GPU, which is the noise of this machine. With impostor shadow casters on, the still-view numbers become 15.0 to 15.5 ms for the walk, 9.5 to 9.7 for the canopy and 5.4 for the aerial, and the moving walk, 900 frames along a fixed path, is the table of section 10.1: median 14.6 ms, 95th percentile 24, 99th 40.

Two things about these tables. The comparison is of impostors against virtual geometry, which is already a strong baseline for the nearer trees, and the gain comes from the far ones, so a scene with fewer far trees gains less. And the "virtual geometry only" column was measured on a different day from the impostor casters, with other programs using the GPU, so it is a rough baseline and not an interleaved comparison.

### 13.2 A Larger, Denser Forest

We then built a second forest, from Fab marketplace assets, with about 21,500 trees and shrubs, a river, grass out to 75 m, a far land ring to 5 km, and 16,940 trees in the range from 285 to 800 m drawn as impostors. These are the frames from that level, which show what the system is for.

:::gallery
![Walk camera in the Fab forest, impostors from 285 m outward](./assets/fab/walk.jpg)
![Canopy camera in the Fab forest](./assets/fab/canopy.jpg)
![Aerial camera in the Fab forest](./assets/fab/aerial.jpg)
:::

The levels are heavier than anything the first forest asked of the renderer, and on it we are still not where we want to be:

| 2560x1440, RTX 4090, GPU ms | Walk | Clearing | Canopy | Aerial |
|---|---|---|---|---|
| Still view, median | 22.4 | 18.9 | 21.4 | 14.4 |

Walking 900 frames along the path, the median was 23.0 ms, the 95th percentile 33.5, the 99th 37.2 and the worst frame 47.1 (first run), in two runs that agreed to within two milliseconds. Adding the 16,940 far trees costs 1.1 ms of the median on the walk, 1.6 on the canopy and 2.2 on the aerial camera, measured by removing them. The slices of the spread shadow redraws appear in 170 of the 900 frames at about 9 ms each.

### 13.3 The Target We Do Not Reach

The target for this forest is 60 frames per second at native 1440p on a GeForce RTX 3060, which is 16.7 ms a frame. On the 4090 the walk's median is 23 ms. A 3060 is, for this workload, roughly two and a half to three times slower than the card these numbers come from, and on that rough ratio the walk would take 58 to 69 ms a frame. That figure is an estimate of ours and was not measured on a 3060. We are far from the target, and impostors alone do not close the gap: our own analysis of where a frame goes (a reading of the code, not a measurement) says the frame would need to shrink by about three and a half to four times, and that virtual geometry, shadows, lighting and global illumination must all be cut as well as the trees.

Memory has the same shape. The peak across the whole card while the Fab forest ran was 15,175 MiB, about 3.7 GB of which belonged to other programs, which is too much for a 12 GB card. We did not isolate the contribution of the impostor atlases and the textures from the other costs.

The load time of the Fab forest is about 330 seconds, up from 135 s before the far trees were added. We have not traced which part of the extra time is the impostors' atlases.

## 14. Limits and What Is Not Good Yet

**Memory.** An atlas is 192 MiB for a tree at the default frame size, in four uncompressed RGBA8 maps, and a copy is kept in main memory as well (read from the code, not measured). Every distinct baked mesh costs that. There is no block compression yet (the format rules for it, whole four-texel blocks at every mip, are in place), no residency budget, and no streaming of mip levels: an atlas is resident whole while it is used. A forest of ten species costs about 1.9 GiB of video memory at the uncropped size before anything else is counted.

**Softness.** An impostor is drawn from frames of 256 texels, so a mesh that covers more than 256 pixels is sharper as triangles. The default switch size sits at that point, and moving it earlier draws impostors where they are softer. At 384 pixel views the atlas is visibly softer than the triangles.

**No transition.** The switch from triangles to impostor is instant, without a dissolve and without hysteresis, so a tree can be seen to change representation as the camera passes the switch distance. A cross-fade needs both representations resident and drawn for a while, and a later change to the switch based on texel density would need larger atlases first.

**No occlusion culling of impostors.** The cull is by frustum alone, so impostors behind hills or other trees are still marched. The march writes depth, which stops early depth rejection for the box, and the impostor drawer runs before virtual geometry in the G-buffer, so pixels that virtual geometry would have covered cheaply are paid for. Moving the drawer after virtual geometry and testing impostors against the depth pyramid are the next items on our list, and they are written down, not built.

**CPU cost at scale (by our reading of the code).** Each instance's atlas key is serialised and hashed on every write, and the virtual geometry host rebuilds its wanted list over all instances each frame. Neither is a problem at a few thousand instances; at hundreds of thousands they will be.

**What an atlas cannot hold.** A mesh that deforms (skinned, morphed, wind-animated) or that has translucent materials cannot be baked as a single static picture, and the host raises a finding instead of an atlas. Wind in particular is not applied to impostors, so a forest in a gale has moving near trees and still far ones. A texture streamed too coarse at bake time is detected and refused, not repaired.

**Missing in the editor.** An instance seen through a portal keeps drawing its clusters. There is no selection outline and no picking against an impostor, and the panel does not yet show the state of a bake as it runs. Impostors in an XR view have not been checked.

**Shadows.** Impostor casters differ from triangle casters by a few texels in tree shadows seen from above (the table in section 10.1), and layered transmission (light passing through thin leaves) is not built. A prototype that traces impostor shadows per pixel instead of drawing them into the shadow maps exists behind a setting that is off, and measured against our best shadow maps it came out far too dark under foliage, so it is not a feature of this system.

**The shell is a compromise.** A shell of 0.3 radii gave the best coverage on the three trees we measured, and a thicker shell makes thin parts slightly fatter from the side; we have not measured how much on other shapes.

**Evidence.** The error comparisons in this post are on specific trees, scenes and cameras. We have not run a general error sweep over many assets, and the forest comparisons (section 13.1) have no image error yet.

## 15. Looking Back at the Design

An impostor of this kind is a few decisions that fit together, and it is useful to say what they are, because each one is something a reader building a similar system can take or reject.

One decision is that the stand-in produces surfaces, not pictures. Everything downstream is unchanged because the G-buffer cannot tell. A second is that the choice between representations is one function of one quantity that every pass calls, so that no pass can disagree about who draws what. A third is that randomness is spent on views, coverage and normals per fragment per frame, and a pass the frame already runs (temporal resolve) pays it back. A fourth is that the bake uses the engine's own material evaluator and its own streaming, so there is no second description of a material to get out of step. A fifth is that the atlas lives in a file beside the mesh, with an identity that says what it was made from, so that a stale one is detected and a shipped game can trust it without the machinery to check.

And a few things we expect to change. The atlas should be compressed and its levels streamed to a budget. The switch should be softened by a dissolve with hysteresis. The drawer should run after virtual geometry and be culled by the depth pyramid. The remaining cost of a forest is not in the impostors alone, and we will say so again when we have the numbers.

## 16. Credits and Further Reading

- Ryan Brucks and Epic Games, for the Impostor Baker and the documentation of octahedral impostors: [documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/impostor-baker-plugin-in-unreal-engine), [80 Level on the plugin](https://80.lv/articles/impostor-baker-for-ue4), [source](https://github.com/ictusbrucks/ImpostorBaker).
- SamG-Coder, for [SmartImposter](https://github.com/SamG-Coder/SmartImposter) (MIT) and [SmartImposter-WebGPU](https://github.com/SamG-Coder/SmartImposter-WebGPU). Our shaders and format follow its view mapping, cropping, coverage-weighted mips, shell, crossing rule and stochastic reconstruction, and keep its copyright notice where they follow its code.
- P. Maciel and P. Shirley, *Visual Navigation of Large Environments Using Textured Clusters*, Symposium on Interactive 3D Graphics, 1995 ([DOI](https://doi.org/10.1145/199404.199420)).
- G. Schaufler and W. Stürzlinger, *A Three Dimensional Image Cache for Virtual Reality*, Computer Graphics Forum, 1996 ([DOI](https://doi.org/10.1111/1467-8659.1530227)); G. Schaufler, *Nailboards: A Rendering Primitive for Image Caching in Dynamic Scenes*, Rendering Techniques '97.
- T. Forsyth, [Impostors: Adding Clutter](https://tomforsyth1000.github.io/papers/gem_imp_filt.html), 2001.
- E. Risser, [True Impostors](https://developer.nvidia.com/gpugems/gpugems3/part-iv-image-effects/chapter-21-true-impostors), GPU Gems 3, 2007.
- E. Bruneton and F. Neyret, [Real-time Realistic Rendering and Lighting of Forests](https://doi.org/10.1111/j.1467-8659.2012.03016.x), Computer Graphics Forum, 2012.
- The trees of the first forest are CC0 models from Poly Haven. The Fab forest uses assets from the Fab marketplace under their licences; its screenshots are renders, and no asset files are redistributed with this post.
- The global illumination that lights these frames is described in [How Global Illumination Works in Pulsar, Held Up Against a Path Tracer](/2026-12-05-global-illumination-against-a-path-tracer) and [Indirect Light at a Pixel](/2026-11-25-indirect-light-at-a-pixel).

<!-- TODO(before publishing): re-read every number against the plan's tables on the day it goes out; replace the three forest pairs; add the debug views and statistics; confirm the source and licence of the tree in the atlas figures (tree_small_02) and of the trees in the first forest; decide whether to keep the Fab frames. -->
